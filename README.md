# Agent 使用统计

统计本机 Claude、Codex、Pi、OpenCode、Grok、dsh、OMP、agy 的模型 token 用量，并提供会话搜索和用户输入词频。这里的 agent 指这八类客户端；一轮会话指一条用户输入及其后续输出，直到下一条用户输入。Token 是模型处理内容的计量单位，页面展示日志用量，不计算费用。

## 启动

需要 uv（Python 3.12 或更新版本，缺失时由 uv 自动安装）；SQLite 需支持 FTS5 全文搜索扩展及 trigram 分词器，且版本 ≥ 3.43（contentless FTS 的删除支持）。dsh 会话为 zstd 压缩，需要系统有 `zstd` 命令（macOS 可用 `brew install zstd`）；缺失时跳过 dsh 并在页脚提示。

```sh
cd $HOME/agent-atlas
uv sync
.venv/bin/python stats_server.py
```

打开 <http://127.0.0.1:18763>。默认只监听本机；Ctrl+C 停止，或用 `./server.sh start | stop | restart | status` 后台运行（Windows 用 `server.ps1`，命令相同；PID 与日志都在 `.stats/`）。索引构建期间服务 HTTP 尚未监听，start/status 会阻塞到就绪才返回。

启动参数（`--port`、`--host`、`--home`、`--allow-host`）可写入仓库根目录 `local.json`（个人配置，不入库，可手工编辑），服务启动时读取，命令行显式参数覆盖它；文件不存在或字段非法时用默认值。服务**每次启动成功后会把这些参数（含生效的 `home`）写回 `local.json`**，所以 `./server.sh start --port 18764` 只需敲一次，之后 `local.json` 就记住了：

```json
{ "port": 18764, "host": "127.0.0.1", "home": "/home/wangc", "allow_host": ["stats.example.com"] }
```

索引文件按解析后的 `home`（未指定时为当前用户主目录）命名，形如 `.stats/index-<8位哈希>.sqlite`，不同日志根目录各自独立、互不覆盖。服务启动时还把实际访问地址写入 `.stats/server.url`（`0.0.0.0`、`::` 归一为 `127.0.0.1`），`server.sh` / `server.ps1` 据此打印与探测地址；端口只在 `local.json` 里、命令行没有时也能对上。

Windows 与 Linux 共用同一份工作区（例如仓库放在 Windows 盘、由 WSL 挂载）时，`.venv` 只属于创建它的系统：Windows 下是 `.venv\Scripts\python.exe`，Linux 下是 `.venv/bin/python`，两者互不通用。此时 Linux 侧另建一份 `.venv-linux`，命令里把 `.venv/bin/python` 换成 `.venv-linux/bin/python`；`./server.sh` 两种路径都认（先 `.venv/bin/python`，再 `.venv-linux/bin/python`），后台运行方式不变。

共用工作区时，两个系统的当前用户主目录不同，索引文件名也就不同（各为 `index-<8位哈希>.sqlite`），天然互不覆盖、无需额外参数：

```sh
UV_PROJECT_ENVIRONMENT=.venv-linux uv sync
.venv-linux/bin/python stats_server.py
./server.sh start
```

远端经反向代理访问时，用 `--host` 指定监听地址（`0.0.0.0`、局域网或 Tailscale 的 IP），用 `--allow-host` 放行访问用的域名或 IP（可重复；默认已放行 Tailscale 地址 `100.64.216.70`）：

```sh
.venv/bin/python stats_server.py --host 0.0.0.0 --allow-host stats.example.com
```

Host 与 Origin 始终校验，只接受回环地址和放行名单。GET 查询对放行的远端开放；刷新索引、编辑排除词、配置与同步远端仅限本机直连，远端页面会隐藏这些操作。服务本身不带鉴权且远端可见全部会话原文，访问控制交给 Tailscale、内网或反向代理；代理需透传原始 Host 与 X-Forwarded-For / X-Real-IP，否则远端请求会被误判为本机。

筛选栏下方的「远端主机」面板可配置多台远端（主机 + 端口，可填备注名），每台独立启用/停用，并分别选择汇入用量、会话索引、词频。本机索引与远端数据分开存放：`.stats/index-<8位哈希>.sqlite` 只含本机日志，每台远端一个 `.stats/remote-*.sqlite`。停用只在查询时排除该远端，不删除已同步数据；移除才删除对应文件。远端需放行本机 Host，端口可用 Tailscale 地址或 SSH 隧道映射；新旧版本混用时按导出协议协商（新客户端对旧服务端自动回退旧增量行为，旧客户端对新服务端保持原指纹协议）。新增或点「同步」时主动 GET 远端 `/api/export` 增量拉取：新协议（`proto=2`）下既有轮次改写/删除按远端变化日志（保留 7 天，超期或远端重建 epoch 变化则回退全量）按 identity 定点补拉并保留本地行号，只追加时按 cursor 拉新增；旧协议/旧服务端仍按游标探针与 revision 指纹判断，失效时全量重拉。远端只勾选用量（未勾会话索引/词频）时只拉 usage 页、跳过 turns，重新勾选后按上次游标与变化日志补齐。导出响应在 `Accept-Encoding` 允许 gzip 时协商压缩。查询时合并本机与启用中的远端：用量相加、词频相加、搜索按时间归并分页、轮次 id 带来源前缀，详情按前缀路由。远端不可达时保留上次数据，只在面板与页脚标记失败。词频需要会话索引；勾选词频会自动包含会话。远端配置存于仓库根目录 `remotes.json`（JSON 数组，可手工编辑，不入库；每项字段 `host`、`port`、`label`（备注名，可空）、`enabled`、`usage`、`search`、`words`）。

首次启动全量建立索引；之后点击「刷新数据」按增量更新：只重解析有变化的 session 文件（meta 记录毫秒水位 `indexed_at`，结合 `files` 表的大小判断），并同步启用中的远端（最多四台并行）。没有变化文件时不写本机索引，「更新于」保持不变。服务运行期间每 30 分钟自动检查一次，有新增、变化或消失的 session 文件才更新本机索引（只更新本机，不自动同步远端）；检查按挂钟计时，系统睡眠跨过检查点时唤醒后 60 秒内补查。已打开的页面每 60 秒对比一次数据版本（`updated`、`turns`、`sessions`），有变化自动刷新，切回前台时立即对比。完成前仍可查询旧索引。`.venv/bin/python stats_server.py --reindex` 强制全量重建。

原始日志只读。索引在 `.stats/index-<8位哈希>.sqlite`（按日志根目录命名），包含会话原文，不上传远端，不加载第三方网页资源。删除 `.stats` 后会在下次启动重建（远端数据需重新同步）。中文分词只依赖 jieba，其余后端使用 Python 标准库，前端使用原生 JavaScript 和 SVG。

## 命令行

`stats-today.py` 从本机 server 的 `/api/usage` 读取（含启用中的远端），需先启动服务；不依赖 jieba 或网页索引。

```sh
python3 stats-today.py
python3 stats-today.py 2026-09-18
python3 stats-today.py --week
python3 stats-today.py --days 30
python3 stats-today.py --days 30 --json
```

默认显示 agent × 模型明细（表内合并同一模型的大小写写法）；多日查询额外显示每日各 agent 总量。JSON 返回日期、agent、模型三个维度聚合。`--url` 指定 server 地址（未指定时优先读取 `.stats/server.url`，缺失回退 `http://127.0.0.1:18763`），server 未启动时报错退出。服务支持 `--home /path/to/home` 指定其他日志根目录，索引独立存放（`index-<8位哈希>.sqlite`），不影响当前日志根目录的索引；该参数也可写在 `local.json`。

## 页面操作

- **用量概览**：支持最近 N 天/周/月、快捷预设与自定义起止日期。周从周一开始，月按自然月，当前周期截至今天。支持切换指标口径（总用量、非缓存、模型输出、新增输入、调用次数）并展示 Token 构成比例条；堆叠柱状图支持「堆叠 / 占比 100% / Token 构成」模式，固定左侧 Y 轴并随图例悬停/点击联动环形图，点击「其他」可展开细分明细；悬停或聚焦柱段显示周期合计与占比，双击或按 Enter 下钻到会话搜索。排名与明细表支持点击筛选及多列排序（含合计行）。
- **会话搜索**：搜索输入、正文、思考、工具调用和结果，支持双引号 `"精确短语"` 与空格分隔多词混合检索、独立排除词（保留 `-v` 等命令行参数搜索）、位置范围筛选（全部 / 输入 / 正文 / 思考 / 工具）、来源主机与会话 ID 筛选，以及按用户输入长度（快捷档位或最短/最长字数）过滤；按 `/` 可快速聚焦搜索框。支持按最新 / 最早 / 相关度排序，并在「按轮次」和「按会话分组」视图间切换；每页 20 轮，结果卡片标注来源主机、命中位置徽章与去重后的多段命中摘要（卡片上的会话标签可一键限定仅搜该会话）。展开轮次后自动展开「Agent 响应」与命中的分段，顶部提供命中位置导航条按「上一处 / 下一处」高亮跳转，内部按原顺序分段并支持一键展开全部段、一键复制全部正文与复制单段文本。原文按纯文本显示。
- **会话**：按创建时间倒序、最近活跃、Token 消耗或轮次列出全部会话（每行含 agent、来源、会话标识、使用模型、轮次数、Token 消耗、时间跨度与首条用户输入主题摘要，上方附汇总条），每页 50 条，可翻页；支持 agent、模型、日期范围、来源主机及「会话 ID / 首句主题」过滤。点开查看该会话全部轮次（头部附模型列表、复制 ID 与会话级 Token 构成，工具栏支持轮内快速过滤、正倒序切换、首/末跳转、分批全部展开/收起、一键导出 Markdown 及「在此会话内搜索」）。搜索结果每张卡片也有「完整会话」入口，本机与远端会话都可打开，详情头部显示来源。
- **输入词频**：仅对人写的用户输入分词；子 agent、审查会话、压缩摘要，以及注入的环境、插件、skill、仓库指令（AGENTS.md）与命令输出等机器生成的 user 消息不计入（仍可搜索）。英文忽略大小写，过滤单字、纯数字和常见中英文停用词。上方展示汇总指标卡与近 7 天/30 天/本月/全部快捷时间预设；支持在「排行条」与「词云」视图间切换，支持按覆盖轮次、出现次数或单轮密度双向排序，以及「全部词 / 仅中文 / 英文与代码」、最少覆盖轮次去噪（`≥2`～`≥10` 轮）、来源主机和词条子串过滤（前 20/40/100/200 词）；悬浮显示出现次数、覆盖轮次与占比详情。点击词语通过倒排索引定位包含该词的轮次（带入当前来源筛选）并高亮命中词。词条「×」或输入框可排除关键词（支持撤销最近一次排除、超 10 词折叠与一键恢复），列表存于仓库根目录 `words-exclude.txt`（一行一词，可手工编辑），只影响词频，不影响搜索。
- Agent 和模型筛选在页面间共用，URL Hash 同步当前页面、筛选与已打开会话（支持刷新保持与前进/后退），页头支持深浅色主题切换。模型筛选不区分大小写（日志里同一模型大小写写法不一）。模型名在排名、明细表、趋势与占比中同样按大小写不敏感合并为一项，显示名取用量最多的写法；搜索与会话详情里的轮次仍显示日志原文写法。

## 数据来源与口径

| Agent | 来源 | 用量字段 |
|---|---|---|
| Claude | `~/.claude/projects/**/*.jsonl` | assistant 的 model、usage |
| Codex | `~/.codex/sessions/**/*.jsonl`、`~/.codex/archived_sessions/**/*.jsonl` | turn_context / world_state 模型；优先 token_usage_record，旧轮次使用 token_count |
| Pi | `~/.pi/agent/sessions/**/*.jsonl` | assistant 的 model、usage |
| OMP | `~/.omp/agent/sessions/**/*.jsonl` | assistant 的 model、usage（与 Pi 同构） |
| OpenCode | `~/.local/share/opencode/opencode.db` | 旧版 `message`/`part` 与新版 `session_message`/`session_v2` 都读（可并存）；tokens 与模型按各自格式取值，正文、工具调用与结果来自 part / content |
| Grok | `~/.grok/sessions/**/updates.jsonl` | turn_completed.usage.modelUsage 按模型拆分，缺少拆分时使用当前模型 |
| dsh | `~/.dsh/sessions/*/session-*/session*.jsonl.zstd`（版本号高者优先） | assistant/message 的 model、usage；压缩摘要调用计入 compaction/summary 的 model、usage |
| agy | `~/.gemini/antigravity-cli/brain/*/.system_generated/logs/transcript_full.jsonl` 与 Orca 隔离会话 `~/.orca/agy-sessions/*/brain/*/.system_generated/logs/transcript_full.jsonl`（缺失时回退 `transcript.jsonl`） | PLANNER_RESPONSE / CHECKPOINT 的 input_tokens、cache_read_tokens、output_tokens 与 created_at；模型从同会话 `conversations/<id>.db` 的 `gen_metadata` 解码（protobuf） |

总量 = 新增输入 + 缓存写入 + 缓存读取 + 输出。会话列表每行的 token 消耗即该会话全部用量记录的总量，去重后一条用量只归属一个会话（同一记录出现在多个文件时归给标识字典序最小的会话，不重复计），该来源未勾选用量时显示「—」。新增输入不含缓存；Codex、Grok 输出已含思考，不重复相加；Pi、OpenCode 单独记录的 reasoning 与 output 相加；OMP 无独立 reasoning 项，output 已含思考（totalTokens = 四项之和，实测可验证）；agy 的 `input_tokens` 不含缓存读取、`output_tokens` 已含思考（只有 thinking 的 step output 仍非零），`CHECKPOINT` 用量同样计入。日期统一为本地时区。调用次数来自用量记录，Grok 使用 modelCalls。

Claude 同一消息的流式 usage 取各字段最大值，只计一次调用；Codex 同轮逐请求与汇总事件不重复计数，旧格式重复累计快照跳过；Pi、OMP 按消息标识、时间、模型去重；Grok 按事件标识和模型去重；OpenCode 旧版 `message`/`part` 与新版 `session_message` 并存时两套都读、按消息标识去重；工具调用的参数记入调用块，输出只记入工具结果，不重复；dsh 的 `inputTokens` 不含缓存读取、`outputTokens` 已含思考（totalTokens 可验证），按 assistant/message 的消息 id 去重，压缩摘要调用单独按 compactionId 计入；agy 按 (会话, step, 记录类型) 去重，`CHECKPOINT` 用量按 step 单独计入。缺少模型时标为 unknown。零用量或错误消息可保留调用记录。

只索引本机存在且可读的数据，不补算缺失历史。损坏或非对象 JSON 行跳过并在页脚提示。仅展示可见的思考文本，不解密隐藏内容。轮次按日志顺序划分；历史分叉复制的输入可能分别出现在不同会话。Codex 有明确内容类型元数据时排除自动注入的环境和规则，缺少标记的旧日志保留原始 user 消息。自动审查、子 agent 会话、压缩摘要，以及注入的环境、插件、skill、仓库指令（AGENTS.md）与命令输出等机器生成的 user 消息保留在搜索中，不计入词频。命令包装消息（如 /clear、/model）不成轮次；有后续输出的命令（如 /improve-writing）保留轮次并显示为可读命令，同样不计入词频。dsh 的注入消息（插件、skill 目录、AGENTS.md）并入当前轮的「上下文」段，压缩摘要单独成轮，都可搜索、不计词频；`system/message`（harness 系统提示）与标题生成请求不入索引。agy 的用户输入从 `<USER_REQUEST>` 包装中提取，`<ADDITIONAL_METADATA>`、`<USER_SETTINGS_CHANGE>` 等注入内容不进轮次；`SYSTEM_MESSAGE`（harness 系统提示）不入索引，`CHECKPOINT` 摘要单独成轮、可搜索、不计词频。

索引含字符三元组全文索引（contentless，不重复保存正文），体积可能为数百 MB。三个字符及以上的搜索走全文索引，不足三个字符的按输入与输出原文拼接后字面扫描，保证中文短词可匹配。输入词频倒排表为 `terms(term, turn_id, count)`。刷新为增量：只重解析 mtime 晚于水位或大小变化的文件，删除已消失文件的行；按轮次比较内容与词频，只更新新增、改写或删除的轮次，保留未变轮次的标识和全文索引。每次更新在同一事务中完成，失败回滚。用量按文件记录后聚合为按天（`usage`）与按会话（`session_usage`）两张表，两者同源于同一份去重结果。数值时间戳按 UTC（协调世界时）解析后转换为本地时区，日期仍归属本地时区。首次运行、schema 升级与 `--reindex` 走全量重建（临时文件后原子替换）。远端数据不写入本机索引，各自独立存放；按天与按会话的用量每次同步全量替换，同步进度按 `cursor` + 轮次 identity 记录。协议 `proto=2` 通过远端 `turn_changes` 变化日志（保留 7 天，裁剪或远端重建换 `export_epoch` 时回退全量）按 identity 批量补拉改写/删除并原地复用本地轮次 id，再按 cursor 拉新增；旧客户端仍走 revision 混入导出指纹使游标探针失效后全量重拉的原协议。远端重建导致 id 重排时同样回退全量；重拉按内容签名复用未变轮次的全文索引，仅更新变化内容及词频、删除消失轮次。失败整事务回滚保留上次数据，状态记录在该远端库的 `meta`。

## 验证

```sh
.venv/bin/python -m unittest discover -s tests -v
node --check static/app.js
```

测试覆盖八类日志的归属与去重、思考计量、输入输出配对、中文搜索与提示词长度过滤、词频范围、日历边界、本机增量更新（水位与 size 判断、文件删除、自动检查的挂钟计时）、dsh 的 zstd 解压与用量口径（缺失 zstd 时降级告警）、OMP 的用量口径（output 含思考、不与 reasoning 重复相加）与去重、agy 的转录用量与 protobuf 模型名（`<USER_REQUEST>` 提取、CHECKPOINT 去重、Orca 隔离 brain 布局发现）、远端指纹增量与重建回退、变化日志协议（改写/移动文件/删除/日志裁剪/旧协议兼容/仅用量跳过 turns）、同步失败保留、查询合并与轮次路由、用量起止日期过滤、会话列表分组排序分页与跨来源路由、会话 token 消耗（去重归属与远端用量勾选），以及 HTTP 的 Host / Origin 白名单、远端只读边界与静态资源的 ETag / 304。
