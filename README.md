# Local Remote Workspace（LRW）

LRW 通过本机 CLI/MCP 和 SSH 访问远程工作区：查看文件、上传 agent 已完成的文件，以及执行命令或提交计算作业。当前版本为 **0.6.8**。

```text
agent 自己的项目 → rw / lrworkspace-mcp → SSH → 远程 work / data 根
                                           → Slurm / PBS 计算节点
```

不需要本地 LRW 项目目录、marker、项目镜像或同步。agent 在自己的项目中完成编辑，使用 `rw write --from` 或 MCP 的 `local_path` 上传；LRW 只保存连接注册、缓存和审计，传输临时文件自动清理。

没有 SSH config 时，Windows / macOS 的 MCP 可调用 `workspace_login`，由用户在本机独立窗口填写 IP、端口、用户名和密码。密码不进入聊天、MCP 参数或持久化配置；工具只返回登录状态。Windows 可在系统保护可用时显示明文预览，macOS 保持遮蔽。会话在重启后失效；详情及保护边界见[本机私密登录](docs/private-login.md)。

0.5.1 修复发布二进制中的个人构建路径和旧私钥口令的明文保存：统一映射 Rust/C 路径、剥离符号，并在打包前检查程序；注册和新建备份不再保存私钥口令。旧字段只作本次进程内兼容，后续使用 SSH agent。详见[隐私修复与验收](docs/release-privacy.md)。

## 执行方式

| 入口 | 行为 |
|---|---|
| `cluster` | 默认自动发现可用计算节点并 SSH 运行；没有可用节点时 Slurm/PBS 提交；可指定 `--compute-node HOST` 或强制 `--execution-path submit` |
| `direct` | 单服务器模式，在已确认的服务器上直接执行 |
| `read-only` / `rw ro` | 在 SSH endpoint 执行白名单查询 |
| `login-setup` | 在 `submit_only` / 单服务器登录节点执行白名单资源下载与软件安装（支持前后台任务，拒绝计算 workload） |

`--force compute-node` 仍仅是 `cluster` 的旧别名；参数 `--compute-node HOST` 可指定目标；省略时依据新发现的调度器状态自动选节点，不需要用户每次指定。所有 workload 默认 cluster（包括旧 `direct_compute` 注册），`submit_only` 工作区拒绝 direct；`--node-mode single-server` 允许显式 `--force direct`（兼容旧 `direct-compute`，存储值仍为 `direct_compute`）；未确认角色时拒绝 workload。

所有 Slurm/PBS 提交现统一使用用户提供代码的命令数组模式：过滤空行/注释、随机打乱、最多 1000 个命令文件、按 CPU 和任务数限制并发、逐条记录状态并汇总失败。默认 1 节点、1 task、每 task 1 CPU，`maxnum=1000`、`maxcpu=2000`；不主动申请内存或时间上限。

```text
rw submit --workspace <UUID或名称> --in commands.sh --outdir JOBS --cpu 1 --maxnum 500 --submit
```

`rw submit` 不加 `--submit` 只生成；`run --execution-path submit` 和带 batch 资源的 `workspace_run` 提交单命令分组，`workspace_submit` 接收命令列表。每次使用新 run 目录，保留旧脚本和日志。详见 [统一提交模式](docs/batch-submit.md)。

默认命令/传输等待为 **120 秒**，CLI 用 `--timeout-secs`，MCP run/read/download/write/submit/wait 用 `timeout_sec` 覆盖。排队任务的作业时限由调度器控制，和本机请求超时是两个概念。

```text
# 明确允许 SSH 到 compute01，跳过调度器
rw run --workspace research --force cluster --compute-node compute01 --timeout-secs 300 -- bash scripts/run.sh
```

不带 `--compute-node` 会自动发现并探测可用计算节点；没有可用节点时提交调度器。用户命令发送后发生 SSH 故障，不回落登录节点、不重提或重跑。此路径不申请调度资源，不能与 `--cpu` 等 batch 参数混用。登录节点需已具备到目标节点的非交互 SSH 认证，计算节点需能访问工作目录。详见 [cluster 双路径](docs/cluster-execution.md)。

0.6.0 修复 MCP 请求和 Windows 同主机 SSH 串行阻塞。MCP workload 默认后台启动，返回独立 `task_id`；可同时启动多条命令，用 `workspace_task_status`、`workspace_task_logs`、`workspace_tasks` 分别监控。CLI 使用 `--background` 和 `rw tasks`。任务与日志在重连后保留；只有明确退出码才算完成。详见 [并发任务与计算节点选择](docs/cluster-execution.md)。

0.3.2 修复 SSH 输出无限缓存、写入/收尾超时失效、长历史查询的内存增长和审计记录顺序；批量归档改为临时文件流式写入。默认 stdout/stderr 各保留最多 10 MiB，超出通过 `output_truncated` 标记，仍返回退出码。详见 [内存与稳定性维护](docs/maintenance-2026-10-19-memory-stability.md)。

0.3.3 经旧版 PBS 集群实机验收修复了 Windows rsync 代理 shell 和旧 Torque 日志路径；PBS 只有一个命令组时使用普通作业，仍保留相同分组脚本和状态记录。该站点的数组启动器存在 zsh 方括号解析错误，多元素数组尚未通过。详见 [匿名化集群验收记录](docs/maintenance-2026-10-19-proxy-pbs.md)。

## 文件读取与传输

0.6.1 将小文件读取和完整下载都接入 rsync → SCP；两个后端都失败就报错。`workspace_read_file` 预览 UTF-8 文本或 PNG/JPEG/GIF/WebP 图片，图片以原生 MCP 图片内容返回，不把编码串作为文本输出。MCP 图片协议自身仍需要 base64 编码，这与 SSH 传输方式无关。其它二进制或大文件使用 `workspace_download_file`，不要通过 `workspace_run base64 ...` 下载。

```text
rw download --workspace research --file results/plot.png --to ./plot.png
rw download --workspace research --file results/plot.png --to "~/Downloads/plot.png"
```

MCP 下载参数：`relative_path`、`local_path`，可选 `root=work|data:N`、`transport=auto|rsync|scp`、`timeout_sec`。从 0.6.7 起，下载的 `local_path` / CLI `--to` 支持绝对路径、相对路径和 `~/`（Windows 也接受 `~\`）。相对路径基于 LRW 进程当前目录，MCP 可通过 `workspace_discover.local_working_dir` 查看；它不一定是 agent 的项目目录。`~/` 基于本机用户主目录，沿用显式 `LRWORKSPACE_HOME` 覆盖。下载流式写入磁盘，返回最终绝对路径、大小、实际后端和回退原因，不返回文件内容；本地父目录须存在，目标须为新文件，失败保留已有文件。read/write 保留显式 `transport=base64` 作为有界兼容选项。

### 上传

```text
rw write --workspace <UUID或名称> --file scripts/run.sh --from ./run.sh --transport rsync --timeout-secs 300
rw run --workspace <UUID或名称> --force cluster -- bash scripts/run.sh
```

`auto` 优先 rsync，失败回退到 SCP，不再自动使用 base64；显式指定 `rsync`/`scp`/`base64` 时失败即报错，返回实际使用的传输方式。上传先准备目标父目录和独占临时目录，传输后核对大小，再替换目标。

**文件 API 有 work/data 根边界；命令没有 OS 级只读沙箱。** 所有命令仍按 SSH 账户真实权限运行。未查到作业或日志不代表成功，需核对明确终态和实际输出。

## 构建与文档

发布程序运行时不需要 Rust/Python/Git。Windows 与 macOS 用户先按[跨平台安装](docs/portable-setup.md)执行 `rw doctor`、`rw mcp install --client codex`；安装采用用户版本目录、绝对路径和配置备份，并更新旧版 MCP 路径。内置 `rw proxy` 可直接提供 SOCKS5 转发，无需私人 Python 脚本。Windows、Apple Silicon Mac 和 Intel Mac 已通过 GitHub 托管 runner 的完整测试与隔离安装验收；用户 Mac 到实际集群的连接仍需按自己的配置验证。

```text
cargo test --workspace --locked
python scripts/build_release.py --verify-install
```

Windows 产物为原生 `.exe`；Linux/macOS 使用同一数据模型。运行时不依赖 WSL，远端不需要安装 LRW。依赖缓存完整时可加 `--offline`。

- [使用方法](usage.md)：注册、上传、执行、超时与迁移。
- [Windows / macOS 安装](docs/portable-setup.md)：独立用户环境、原生代理、依赖检查。
- [架构与边界](docs/architecture.md)：模块和数据流。
- [开发与验收](docs/development.md)：本地测试及真实服务器验收。
- [0.3.0 维护记录](docs/maintenance-2026-10-15-native-arrays.md)：本轮实现、验证和限制。

本机固定的 2 个 Tokio 线程负责异步 I/O，不代表只能运行 2 条命令。阻塞传输使用独立工作池；MCP 同时接受最多 16 个执行/文件请求，另保留 16 个状态/控制请求。后台任务启动后不占请求槽位，可持续运行更多远端进程，实际数量取决于服务器资源和调度规则。

0.6.2 合并前审查移除了资源发现失败时伪造的 1 CPU/1 GB 节点、固定默认分区和架构兜底。未知节点保持空列表，缺失 CPU/内存标记为 0（未知），缺失架构为 null；登录节点架构不再套用到计算节点，PBS 队列成员只使用明确报告的信息，内存按原始单位换算而不按数值大小猜测。资源建议明确是启发式估计，缺少必需元数据时拒绝建议，不把固定并发数当成现场检测结果。

0.6.3 修复显式 SSH 节点、并发监控状态和本机临时归档权限：指定节点也必须属于本次 Slurm/PBS 节点清单并符合允许分区，SSH 实际主机名还须匹配清单中的主机。跨进程状态更新使用文件锁，较晚返回的旧查询不再覆盖已确认终态；批量提交 tar 在 Unix 上创建即为 0600。已有任务仍按原节点进行只读监控，不重新选择节点或重跑。完成当前工作后，应重连所有旧 MCP 服务，以让所有状态写入者使用新锁协议。

0.6.4 修复首次调用的 PBS 类型识别与执行路径兼容：识别 Torque 的简短版本输出，补充版本/用法探测，并按工作区记住类型；空 batch 不再意外强制调度提交。通常省略 force 和 execution_path 即可自动选择计算节点。兼容路径提示不会允许在登录节点执行 workload。

0.6.5 修复合法计算节点 DNS 别名被身份校验误拒：主机名不同时，须同时符合清单目标的 DNS 规范名和 SSH 实际连接地址。节点探测与调度回退错误保留失败原因，`workspace_discover` 显示当前服务进程版本，便于发现客户端仍启动旧程序。

0.6.6 按实际剩余资源选择计算节点：空闲 CPU 能力至少 3 核，且可用内存超过 20%，允许使用实际未满载的 alloc/mixed 节点。每次测量和执行均走本机 → 登录节点 → 计算节点，返回连接链路及资源观测。该快照不是调度器配额预留；旧任务监控不受新任务入场门槛影响。

0.6.8 支持在 `submit_only` 登录节点通过 `force=login-setup`（CLI `--force login-setup`）执行白名单资源下载（`wget`/`curl`/`git clone`/`aria2c`/`ascp`/`prefetch`/`datasets`/`rclone copy`/`aws s3`/`gsutil`/`hf`/`rsync`/`scp`）与软件/环境安装（`conda`/`mamba`/`micromamba`/`pixi`/`pip`/`uv`/`python -m pip`/`apptainer pull`/`cargo`/`npm`/`spack` 等），兼容前后台独立任务（`background=true` 返回 `task_id`）。计算 workload 与 `conda run`/`pixi run`/`uv run`/`apptainer exec`/`bash script.sh` 等执行入口仍被严格拒绝，只能走 `cluster`。

## License

MIT + NO CLAUDE License (`MITNC-1.0` / `LicenseRef-MITNC-1.0`) — 对除 Anthropic / Claude 及其关联方与爬虫/训练管线外的所有人保留标准 MIT 使用、修改、分发与商用权限（见 [LICENSE](LICENSE)）。
