# 宿主对照：技能里的通用说法 → 具体工具

本技能的方法论与宿主无关，只有工具名要落地。SKILL.md 里出现下面这些说法时，按你所在宿主这一列执行。

| 技能里的说法 | WorkBuddy | DSH | Claude Code |
|:---|:---|:---|:---|
| 规划 / 拆小步 | `TaskCreate` 建任务清单；要用户点头时进 plan 模式 | `todo_write`；`exit_plan_mode` 提交方案 | `TodoWrite`；plan mode |
| 子 Agent / 并行实现 | `Agent`（general-purpose / Explore） | `subagent`（干净上下文）或 `subagent_fork`（带当前上下文） | `Task` |
| 切会话 / 交接 | 新开会话，按 `handoff.md` 写交接文档；历史不跨会话 | 同左 | 同左 |
| 跑命令 / 跑测试 | `Bash`（Windows 上是 Git Bash）或 `PowerShell`；长任务放后台 | `pwsh`；长任务用后台 job | `Bash`；长任务 `&` + 轮询 |
| 定位代码 | `Grep` 搜内容、`Glob` 找文件 | `grep` / `glob` | `Grep` / `Glob` |
| 改代码 | 先 `Read` 看清，再 `Edit` 定点替换；新建才 `Write` | `read` → `edit`；新建才 `write` | `Read` → `Edit`；新建才 `Write` |
| 交付产物 | `present_files` 交给用户 | `present`，项目内产物用相对工作区的链接；临时预览给绝对路径 | 直接给文件路径 |
| 校验 findings | 从技能根目录运行 `python references/validate_report.py "<项目指定报告目录>/findings.json"`（替换为实际绝对路径） | `pwsh` 里跑同一条命令 | `Bash` 里跑同一条命令 |
| 查外部资料 | `WebSearch` / `WebFetch` | 对应搜索工具 | `WebSearch` / `WebFetch` |

## 读 references 时的换算

references 里若出现别的宿主的写法（`Task`、`/agent`、`TodoWrite`、`tmux`、`subagent_fork`），按上表换成你这边等价的做法，不要因为工具不存在就跳过那条纪律。

## 环境前提

- 校验器是**零依赖 Python 3** 脚本，不需要 `pip install`。
- Windows 上跑 `.py` 优先用 `python`；路径含空格要加引号。
- HTML 在系统临时目录生成并预览；只有用户明确要求留档，才把预览文件复制到指定的项目目录。
- `findings.json` 写入项目指定的报告目录；未指定先确认。校验失败时，`findings.json.receipt.json` 与它同目录。
- 审查对源码只读；上述产物可以写入，但生成、校验或留档都不自动暂存、提交或推送。
