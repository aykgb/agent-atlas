# 远端汇入流量优化

术语：「远端」指 `remotes.json` 配置的其他机器上的 stats_server；「汇入」指本机服务主动 GET 远端 `/api/export` 拉取用量与轮次写入 `.stats/remote-*.sqlite`；「全量重拉」指从 cursor=0 重新拉取远端全部轮次（含词频）。

## 背景与实测（2026-12-17）

进程监控显示 `python3.12`（stats_server.py）累计接收 ≈79.9MB、发送 ≈7.3MB（运行 2 天 6 小时）。分解：

- 接收 ≈ 两次全量重拉：wrk-ubuntu（:28763，远端 18763 实例镜像库 1,300 轮，pi 39.4MB / opencode 24.0MB 占大头）≈68MB、vps（:48763）≈5.5MB（按本地镜像库 `turns.output + terms` 估算导出体积，加 JSON/TCP 开销后与实测吻合）。
- 发送 ≈ 看板 60 秒轮询 `/api/meta` 的响应（空闲实测单次 ~3.7KB）、同步请求与 TCP ACK。
- 监控中 ssh 行的 76.3/76.4MB 是 wrk-ubuntu 隧道（`ssh -L 28763→远端:18763`）的 WAN 侧与回环侧两条腿，与上面同一笔流量。
- 空闲速率实测 ≈0；服务不自动同步远端，同步只由页面按钮（`/api/refresh`、`/api/sync`）触发。

全量重拉的触发链（旧协议设计行为）：

1. 远端增量刷新时，若「既有轮次内容/模型/词频变化、轮次被删除、文件消失」任一发生，`store_dataset` 或 `delete_file_rows` 置 `revised=True` 并记录变化事件；
2. `write_meta` 于是更换 `export_revision`；
3. 旧协议导出时把 revision 混入每条轮次的 fingerprint；
4. 旧协议同步方稳定性探针（`cursor-1` 处的 id+fingerprint）对不上，按协议全量重拉。

活跃会话的当前轮次被补全时会修改既有轮次，是常见触发场景。

## 一期：/api/export gzip 协商压缩（已完成）

- 请求 `Accept-Encoding` 含 gzip 且 q 值有效（大小写不敏感，`q=0` 不压缩）时响应以 gzip（level 6）压缩，带 `Content-Encoding: gzip` 与 `Vary: Accept-Encoding`；`fetch_remote` 发送 `Accept-Encoding: gzip` 并按响应头解压。
- 兼容矩阵：新客户端↔新服务端走 gzip；新客户端↔旧服务端（不认 Accept-Encoding）返回明文，客户端按响应头判断；旧客户端↔新服务端不发 Accept-Encoding，返回明文。协商完全由请求头驱动，无状态。
- 实测压缩比：500 轮导出样本 26.49MB → 8.04MB，3.3x（level 4/9 相差 <0.5%）；wrk-ubuntu 升级新版远端后一次全量重拉从 ≈76MB 降到 ≈23MB（旧版远端仍明文回退，未升级前不生效）。
- 验收：契约测试 `test_export_gzip_negotiated_per_request`（服务端协商、q=0/大小写与明文回退）、`test_fetch_remote_sends_gzip_and_accepts_plain_response`（客户端 gzip 与明文两分支）；既有契约全部通过。

## 二期：变化日志定点增量同步（已完成）

目标：既有轮次内容/模型/词频变化或删除时不再全量重拉，改为按 identity 定点补拉。

- 远端变化日志：新表 `turn_changes(seq INTEGER PRIMARY KEY AUTOINCREMENT,identity TEXT NOT NULL,deleted INTEGER NOT NULL,at INTEGER NOT NULL)`（幂等建表，不升 schema 版本）。`store_dataset` 对既有轮次改写记录存活事件、对消失的既有轮次记录删除事件；`delete_file_rows` 记录文件消失轮次；文件切换等删除后重建同一 identity 的情形补记存活事件。事件保留 7 天，`write_meta` 裁剪后把最大已裁剪 seq 写入 meta `changes_pruned_through`。`export_epoch` 在首次迁移/重建时生成随机值，重建后变化用于识别远端重置，普通更新保留。
- 导出协议 `proto=2`（不带 `proto` 的请求保持旧协议输出不变）：
  - usage 页额外返回 `protocol=2`、`epoch`、`change_seq`（历史最大 seq，空表时取 `changes_pruned_through`）、`changes_floor`、`full_required`，以及满足 `seq > since` 时按 identity 折叠为最终状态的 `changes=[{identity,deleted}]`。客户端传 `since`（序号）与 `epoch`；客户端时间不参与判定，避免跨机时钟偏差。`epoch` 不符或 `since < changes_pruned_through` 返回 `full_required=true`。
  - turns 页支持 `proto=2&identities=a,b,c`（每批 ≤500）批量取当前轮次（含 identity、词频与不混 revision 的稳定 fingerprint）。cursor 分页在 `proto=2` 下同样返回 identity 与稳定 fingerprint。
- 同步方：usage 请求携带 `proto=2&since&epoch`；服务端返回 `protocol=2` 时走新协议，否则回退旧 legacy 分支（兼容旧服务端）。本地协议元数据缺失（旧镜像首次升级）、epoch 变化、`since < changes_floor` 或探针失败时自动全量重拉一次，补齐 `turns.identity` 并记录新协议元数据。增量路径先按 changes 删除 deleted identity、按 identities 批量拉存活轮次并原地替换保留本地 rowid，再按 cursor 拉新增轮次；探针校验 `cursor` 的 `id+identity`（既有轮次内容变化由变化日志处理，不因指纹变化回退全量），成功后把 `protocol=2`、`export_epoch`、`change_seq`、`cursor`、`cursor_identity` 写入镜像 meta。
- 边界：删除游标所在最后一轮、cursor id 被其他 identity 复用、journal 超期裁剪、远端重建等均回退全量重拉；失败整事务回滚。
- 验收：契约覆盖仅追加增量、最后轮次模型/正文改写定点补拉并保留行号、移动文件同 identity 复用行 id、同 id 不同 identity 回退全量、journal 裁剪回退全量、旧协议导出与模拟旧服务端回退（`test_proto2_*`、`test_remote_sync_detects_historical_edits_and_deletes_without_moving_cursor` 等），共 77 项全部通过。

## 三期：仅用量远端跳过 turns（已完成）

- `sync_remote` 根据远端 `search`（勾选会话索引；词频会强制包含会话）决定是否拉 turns。仅用量时只请求 `/api/export?section=usage`（不携带 proto），不访问 turns，保留镜像既有游标与协议元数据；重新勾选会话索引后按上次游标/变化日志增量补齐（若日志已裁剪则回退全量）。
- 验收：`test_usage_only_remote_skips_turns_and_catches_up_when_enabled` 覆盖首次仅用量、启用后全量回补、再次仅用量期间远端追加后重新启用走增量。

## 部署与实测（2026-12-17）

- 本机与四台远端（mini :38763、wrk-ubuntu :28763、wrk-windows :28764、vps :48763）均升级至 `92f662f` 并重启；四台远端带 `Accept-Encoding: gzip` 请求 `/api/export` 均返回 `Content-Encoding: gzip` 与 `protocol=2` 元数据（usage 页明文约 72KB → gzip 约 18.6KB）。
- 首次同步（旧镜像向 `proto=2` 迁移，补齐 `turns.identity`）：四台全部成功，7.26s，轮次 574/1302/1688/165；随后二次同步 0.47s，全部无 `sync_error`，镜像 `protocol=2`、`export_epoch`、`cursor_identity` 已落库且 identity 无空值。
