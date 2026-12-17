# agent-atlas 状态

任务台账。新特性先写 `docs/tasks/` 任务文档、在此表登记，再实现；完成把状态改为 ✅。说 “status” 时按 `skills/status/SKILL.md` 采集实况并汇报。

| # | 任务 | 优先级 | 状态 | 详情 |
| --- | --- | --- | --- | --- |
| 1 | 搜索：长词去 LIKE、合并计数、只取当页全文 | P0 | ✅ | [io-optimizations.md](docs/tasks/io-optimizations.md) §1：q=mcp 859→21ms；2 字查询持平 |
| 2 | 导出/远端同步：terms 批量化、页 50→500 | P1 | ✅ | [io-optimizations.md](docs/tasks/io-optimizations.md) §2：导出 500 轮 65ms；同步 3 次往返 |
| 3 | 静态资源 ETag/304 | P2 | ✅ | [io-optimizations.md](docs/tasks/io-optimizations.md) §3：二次请求 304，测试覆盖 |
| 4 | 重建：FTS 批量 rebuild | P2 | ✅ | [io-optimizations.md](docs/tasks/io-optimizations.md) §4：13.99→13.43s（-0.56s，未达 -1s）；contentless 无 rebuild，改批量 INSERT…SELECT |
| 5 | 去掉 turns.search_text 重复列（schema v4） | P2 | ✅ | [io-optimizations.md](docs/tasks/io-optimizations.md) §5：本机 -94MB、远端 -50MB；旧索引自动重建 |
| 6 | 小项：dsh 流式解压等 | P3 | ✅ | [io-optimizations.md](docs/tasks/io-optimizations.md) §6：Popen.stdout 迭代，解析不变 |
| 7 | 用量柱状图双击跳转会话搜索并填参数 | P2 | ✅ | [usage-drilldown.md](docs/tasks/usage-drilldown.md)：CDP 冒烟全过 |
| 8 | 每 30 分钟自动检查本机索引（watch_index，不自动同步远端） | — | ✅ | 7ee378c |
| 9 | dsh 第六类 agent：zstd 解压、用量口径、注入消息归入「上下文」 | — | ✅ | 8c21808 |
| 10 | 远端数据独立存放 + cursor/指纹增量同步 + 启停不删数据 | — | ✅ | 0f4b287、ead14c5 |
| 11 | 刷新改增量（水位 + size）、远端面板每台独立启停 | — | ✅ | 0f4b287 |
| 12 | 控制脚本未就绪则阻塞到就绪（server.sh / server.ps1） | P2 | ✅ | [server-wait-ready.md](docs/tasks/server-wait-ready.md) |
| 13 | 用量概览：Agent 与模型使用排名 | P2 | ✅ | [usage-rankings.md](docs/tasks/usage-rankings.md)：CDP 冒烟通过；模型名大小写合并已扩到明细/趋势/占比与筛选（契约 45 项） |
| 14 | 已打开页面自动更新（轮询 meta + 自动检查按挂钟计时） | P1 | ✅ | [auto-refresh-page.md](docs/tasks/auto-refresh-page.md)：CDP 冒烟通过 |
| 15 | 会话详情：Agent 响应统一折叠、段落按原顺序排列 | P1 | ✅ | [turn-output-grouping.md](docs/tasks/turn-output-grouping.md)：CDP 冒烟通过 |
| 16 | 会话列表 tab + 完整会话查看 + 搜索结果跳转 | P1 | ✅ | [session-list.md](docs/tasks/session-list.md)：CDP 冒烟通过 |
| 17 | 词频支持倒序排列（低→高返回频次最低的 N 词） | P2 | ✅ | [words-ascending-order.md](docs/tasks/words-ascending-order.md)：500a1af（契约与实测通过） |
| 18 | 词频只看中文视图过滤开关（隐藏数字与英文） | P2 | ✅ | [words-hide-filters.md](docs/tasks/words-hide-filters.md)：契约33项+node检查通过，实测英文榜首切中文 |
| 19 | CLI 改纯客户端：stats-today.py 从 server /api/usage 读取（含远端） | P2 | ✅ | [cli-server-backed.md](docs/tasks/cli-server-backed.md)：契约34项+node检查通过，单日/周/JSON/server未启动实测一致 |
| 20 | CLI 表格输出优化：对齐表格（\| 分列 + 表头虚线 + 表尾线） | P3 | ✅ | [cli-table-format.md](docs/tasks/cli-table-format.md)：数值与改前逐格一致，--json 不变，契约34项+node检查通过 |
| 21 | 会话列表显示每个会话的 token 消耗（本机 + 远端） | P2 | ✅ | [session-token-usage.md](docs/tasks/session-token-usage.md)：schema v5，契约36项+node检查通过，CDP 冒烟通过；旧版远端显示「—」 |
| 22 | 远端面板显示同步时间 | P3 | ✅ | [remote-sync-time.md](docs/tasks/remote-sync-time.md)：契约36项+node检查通过，四种状态渲染实测 |
| 23 | OpenCode 支持新版 session_message/session_v2（与旧版并存都读） | P2 | ✅ | [opencode-v2-schema.md](docs/tasks/opencode-v2-schema.md)：契约38项+node检查通过 |
| 24 | Windows 与 Linux 共用工作区：Linux 另建 .venv-linux、server.sh 探测解释器并 LF 化 | P2 | ✅ | [cross-platform-env.md](docs/tasks/cross-platform-env.md)：start/status/stop 实测通过，契约38项+node检查通过 |
| 25 | local.json 本机启动参数（读写：CLI 优先，启动后写回；索引统一按 home 命名） | P2 | ✅ | [local-json-config.md](docs/tasks/local-json-config.md)：契约44项+`sh -n`+node 检查通过，写回实测；与任务 24 统一为 `index-<hash>.sqlite` |
| 26 | 远端面板：主机名可点开远端页面、「同步」列对齐 | P3 | ✅ | [remote-row-actions.md](docs/tasks/remote-row-actions.md)：node 检查通过，无头截图 4 行对齐、链接 underline 实测 |
| 27 | 远端主机备注名（label，可空） | P3 | ✅ | [remote-host-label.md](docs/tasks/remote-host-label.md)：契约43项+node检查通过，无头截图实测 |
| 28 | OMP 第七类 agent：解析 .omp/agent/sessions 并入索引 | P2 | ✅ | [omp-sessions.md](docs/tasks/omp-sessions.md)：契约46项+node检查通过；实测 sources omp=4、页面筛选与排名可见；另修 3 项既有失败测试（写死日期窗口×2、/tmp 符号链接哈希×1） |
| 29 | agy（Antigravity CLI）第八类 agent：转录 + protobuf 模型名 | P2 | ✅ | [agy-sessions.md](docs/tasks/agy-sessions.md)：契约48项（1 skip：无 zstd）+node 检查通过；服务重启并刷新后 agents/sources 含 agy、两个会话可打开；另按平台跳过 local.json 权限位断言 |
| 30 | 前端可视化、图表与交互界面升级 | P1 | ✅ | [ui-charts-upgrade.md](docs/tasks/ui-charts-upgrade.md)：KPI 副指标与 Token 构成条；5 项指标口径 + 堆叠/占比/构成趋势切换；固定左 Y 轴+列悬停提示+图例/环形图联动+展开其他；可排序明细表（含合计行/缩写切换）、日期预设、深浅主题与 Chrome 实测通过 |
| 31 | 前端缺陷修复与全仓后端/CLI 性能及健壮性优化 | P0 | ✅ | [repo-fixes-and-perf.md](docs/tasks/repo-fixes-and-perf.md)：修复 data-tip 文本注入、checkFresh 打断编辑、AbortController 竞态与会话跳转时序；补充 SQLite 索引、内存 Set 去重、agy DB mtime 联动、/api/sessions 过滤与 CLI .stats/server.url 读取；契约 55 项+node 检查通过 |
| 32 | 会话搜索功能优化与增强 | P1 | ✅ | [search-enhancement.md](docs/tasks/search-enhancement.md)：拆分 COUNT 与 LIMIT 查询、短词预过滤、引号精确短语/排除词/scope/source/session/relevance/会话分组、多片段命中摘要与展开高亮导航；契约 58 项+node 检查+Chrome 桌面/移动实测通过 |
| 33 | 会话展示与输入词频功能优化增强 | P1 | ✅ | [sessions-words-enhancement.md](docs/tasks/sessions-words-enhancement.md)：`/api/sessions` 补首句 topic/models/排序/合并筛选与总量摘要、`/api/session` 补用量拆解与批展开/倒序/首末跳/MD 导出；`/api/words` 补排序/词性过滤/最少轮次/子串过滤/平均占比与词云+4 KPI+撤销排除；契约 60 项+node 检查+Chrome 桌面/移动实测通过 |
| 34 | 刷新数据耗时优化 | P1 | ✅ | [refresh-performance.md](docs/tasks/refresh-performance.md)：逐轮索引复用、无变化快路径、远端并行及重拉复用；契约 69 项+node 检查通过，服务重启与完整刷新实测通过；历史重拉仍受网络传输限制 |
| 35 | 用量概览：固定 Agent 与模型颜色并区分三套色彩体系 | P2 | ✅ | [usage-color-systems.md](docs/tasks/usage-color-systems.md)：Token 构成/Agent/模型三套独立色系，各 Agent 与模型颜色恒定并同步到趋势、占比、排名与明细表；契约 69 项+node 检查+Chrome 实测通过 |
| 36 | agy 优先索引完整转录（transcript_full.jsonl）与前端复制增强 | P1 | ✅ | [agy-full-transcript-and-copy.md](docs/tasks/agy-full-transcript-and-copy.md)：discover 优先读 transcript_full.jsonl、update_index 先删后插避免切换路径丢轮次、前端补「复制正文」与 copyText 降级；契约 71 项+node 检查+本机增量刷新实测通过（79/79 轮切至 full） |
| 37 | 远端汇入流量优化一期：/api/export gzip 协商压缩 | P1 | ✅ | [sync-traffic-optimization.md](docs/tasks/sync-traffic-optimization.md)：Accept-Encoding（q 值/大小写）驱动 gzip level 6 协商，全量重拉 76MB→≈23MB；旧端点明文回退双向兼容；契约 73 项+服务重启实测通过（usage 页 221KB→54KB，四远端同步成功验证旧端明文回退） |
| 38 | 远端汇入流量优化二期：变化日志定点增量同步 | P1 | ✅ | [sync-traffic-optimization.md](docs/tasks/sync-traffic-optimization.md)：`proto=2` + `turn_changes` 序号日志 + `export_epoch`/裁剪水位回退 + identity 批量定点补拉并原地保留行号 + cursor 探针校验 identity；旧协议与旧服务端回退兼容；契约 77 项通过；四远端升级重启后首次迁移同步 7.26s 全部成功，二次同步 0.47s |
| 39 | 远端汇入流量优化三期：仅用量远端跳过 turns 拉取 | P2 | ✅ | [sync-traffic-optimization.md](docs/tasks/sync-traffic-optimization.md)：`sync_remote` 按 search 开关仅拉 usage 页，保留游标/协议元数据，重新启用会话索引后增量补齐；契约 77 项通过 |

状态：空 = 待办，🔄 = 进行中，✅ = 完成；详情列为任务文档或提交号。
