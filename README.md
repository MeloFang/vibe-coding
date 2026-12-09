# vibe-coding

> 用 AI 结对编程，但每一轮都留下可验证的痕迹。

这个技能只做一件事：把「让 AI 写代码」从一次性的碰运气，变成**每轮只推进一个能被验证的小片，并把结论写进文件**。

没有任何一步依赖你的记忆——你把仓库交给下一个会话、下一个人、或者三个月后的自己，他们能直接从文件里读出：这程序是什么、做到哪了、该接着做什么。

---

## 六拍

```
   ① 问 ──→ ② 定 ──→ ③ 切 ──→ ④ 做 ──→ ⑤ 证 ──→ ⑥ 收
   问清楚     写进文件    查重+切片   最小改动    拿证据     落盘收口
     ↑                                                    │
     └──────────────── 下一片 / 下一轮 ───────────────────┘
```

| 拍 | 干什么 | 挡哪一种翻车 |
|:---|:---|:---|
| **① 问** | 问清目标、非目标、验收、风险 | 代码写完了却不是你要的东西 |
| **② 定** | 先查项目已有的上下文和约定，再按需更新 `AGENTS.md` / `GLOSSARY.md` / ADR | 换会话就失忆，术语各叫各的 |
| **③ 切** | 先搜 GitHub 有没有现成轮子（能抄不写），再切垂直小片 | 过度设计、一次铺开一大摊 |
| **④ 做** | 决策阶梯取最小完整改动，失败测试先红 | 简单的事写出一堆抽象 |
| **⑤ 证** | 测试全绿 + 对着成功标准逐条核对，**人来下结论** | 看着对、一跑崩 |
| **⑥ 收** | 更新活文档、清临时物、决定合并还是丢弃 | 接手的人看不懂、不敢动 |

![vibe-coding 六拍工作流](docs/vibe-coding-six-beats.png)

上图可点开放大；[交互式 HTML 版](docs/vibe-coding-six-beats.html) 支持缩放、拖拽与筛看节点（GitHub 上打开后点 **Raw** 即可在浏览器里交互查看，也可下载到本地离线打开）。

写一段代码走一遍，开一个项目也走一遍——区别只在①问得多深、②写几份文件。这不是流水线，是环：⑤ 失败就退回 ①（方向错了）或 ③（切错了）。

细节、判据、铁律全在 [`SKILL.md`](SKILL.md)；`references/` 是配套材料，默认不读，卡住时才查。

---

## 用法

### 自动触发

说下面任意一句，技能会被加载：

> 开个新项目 / 从零做一个东西 / 我要立项 / 走完整流程 / 生成产品文档 / 做到哪一步了 / 交接给下个会话 / 按 vibe coding 来 / 先对齐 / 烤问 / grill / 深度探针 / 跑 TDD / 写测试 / 诊断这个 bug / 固定上下文 / 先搜 github 有没有现成轮子 / 查重 / 最小实现 / 别过度设计 / 体检架构 / 扫代码质量 / 换人接着做 / 校验报告 / 修 findings

### 主动指定

> 用 vibe coding 帮我开个新项目，做一个批量重命名工具

### 走起来是什么样

```
你：写个轻量脚本，批量重命名文件
我：① 用三行写清这次改什么，例如：
      目标：按编号重命名指定目录里的文件。
      非目标：不处理子目录。
      验收：预览列出新旧文件名，遇到重名不覆盖。
    → ② 先查已有上下文，把这三行记入现有 PLAN.md 或 HANDOFF.md；
      两者都没有才建轻量 PLAN.md，不强制写 PRODUCT.md。
    → ③ 查重，再切出第一个能验证的小片
    → ④ 按决策阶梯做最小实现，先写失败测试（红）再写实现（绿）
    → ⑤ 对着成功标准逐条核对，你下结论 → ⑥ 更新 HANDOFF.md

你：这个 bug 有点怪，诊断一下
我：建环 → 复现最小化 → 假设 → 插桩 → 修复 → 回归（从⑤倒着进）

你：功能做完了，怎么收尾
我：验证 → 清临时物 → 决定合并还是丢 → 复盘一句

你：体检一下这个代码库
我：三类发现（正确性/架构/决策缺口）→ HTML 报告放在系统临时目录，供人查看
    + findings.json 放在被审项目目录，记录三级裁定，用 validate_report.py 校验
    + 校验失败时，repair receipt 与 findings.json 放在同一目录
    + coverage-ledger 双校验，零发现也要显式确认
```

---

## 安装

用户级安装，所有项目可用。

**WorkBuddy**

```bash
git clone https://github.com/MeloFang/vibe-coding.git ~/.workbuddy/skills/vibe-coding
```

或把 `vibe-coding/` 整个目录拷进 `~/.workbuddy/skills/`。

**其他 Agent**

技能就是一个文件夹 + 一个 `SKILL.md`，放进目标 Agent 的技能目录即可：

- Claude Code → `.claude/skills/vibe-coding/`
- Codex / Cursor / OpenCode → 对应的 skills 目录

换宿主后工具名怎么对，见 [`references/host-mapping.md`](references/host-mapping.md)。

---

## 文件结构

```
vibe-coding/
├── SKILL.md                    # 主文件：六拍 + 铁律 + 输出约定 + 材料地图
├── README.md                   # 本文件
├── docs/
│   ├── vibe-coding-six-beats.png    # 六拍工作流静态预览（README 内联）
│   └── vibe-coding-six-beats.html   # 六拍工作流交互版（自包含，可离线打开）
└── references/
    │
    │  ── 走①②③ 时用 ──
    ├── project-lifecycle.md    # 每拍的出口检查项、规模适配、每阶段新会话
    ├── project-docs.md         # PRODUCT / PLAN / HANDOFF 三份模板
    ├── repo-setup-and-tasks.md # 仓库初始化清单 + 任务状态机
    ├── AGENTS-template.md      # 单一文件三段式上下文模板
    ├── CONTEXT-template.md     # GLOSSARY（术语表）模板
    ├── alignment-deep-dive.md  # 设计树对齐 + 深度探针
    ├── github-scouting.md      # 查重：搜什么、怎么评估候选
    │
    │  ── 走④ 时用 ──
    ├── smallest-change.md      # 决策阶梯、Never cut、捷径约定
    ├── tdd-playbook.md         # 红在前、接缝、三个反模式
    ├── deep-module-design.md   # 模块切分、接口设计、浅模块识别
    │
    │  ── 走⑤ 时用 ──
    ├── diagnosing-session.md   # 会话跑偏了怎么诊断
    ├── architecture-review.md  # 代码库体检：三类发现 → HTML + findings.json
    ├── report-schema.json      # findings.json 与 repair receipt 的 Schema
    ├── validate_report.py      # 零依赖校验器（失败即产 repair receipt）
    ├── test_validate_report.py # 校验器自测
    ├── coverage-ledger.json    # 覆盖台账：声明该审哪些维度
    ├── validate_coverage_ledger.py  # 台账良构 + 基线覆盖双校验
    │
    │  ── 走⑥ 时用 ──
    ├── finishing-branch.md     # 功能做完的去向：合并 / 保留 / 丢弃
    ├── handoff.md              # 单次会话交接（不落仓库）
    ├── requesting-code-review.md   # 任务间审查（分级 + 编号 + Verdict）
    ├── receiving-code-review.md    # 怎么响应审查意见
    │
    │  ── 随时可能用 ──
    ├── using-git-worktrees.md  # 并行开发的工作区隔离
    ├── subagent-driven-development.md  # 子 Agent 并行实现
    ├── output-conventions.md   # 每轮回复的完整十条 + 破例场景
    ├── host-mapping.md         # 换宿主时的工具名对照
    └── SKILL-spec.md           # 要把某条纪律拆成独立技能时看
```

---

## 方法论的来源

下表记录历来参考过的九个开源上游及其取舍。它是方法论的历史来源表，不是执行清单；列出某个来源不代表今天仍沿用它的规则。只借鉴方法，不复制源码。

| 上游 | 贡献 | 取舍 |
|:---|:---|:---|
| [tradecatlabs/vibe-coding-cn](https://github.com/tradecatlabs/vibe-coding-cn) | 规划驱动、单一 `AGENTS.md` 三段式、道法术器心法 | 全部吸收，心法压成六拍的判据 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 设计树对齐、GLOSSARY/ADR、TDD 垂直切片、深模块词汇、架构体检、交接、SKILL 写法 | 全部吸收；`CONTEXT.md` 更名 `GLOSSARY.md` |
| [anthropics/skills](https://github.com/anthropics/skills) | `frontend-design`（早期前端设计参考） | 仅作历史出处；前端口号已从 ④ 移除 |
| [obra/superpowers](https://github.com/obra/superpowers) | 7 项工程优化：会话诊断、分支收尾、子 Agent 并行、Worktree、任务间审查、接收审查、TDD 强制 | 全部吸收 |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 决策阶梯、Never cut、shortcut 注释、审查四段式 | **不采纳**"trivial 改动不用测试" |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | 三级裁定、机器可读报告 + schema + 校验器、coverage-ledger | 借裁定思想与产物形态；沙盒全审流程未引入 |
| [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | 十条输出纪律 | 吸收，并补了破例场景 |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | repair receipt、通过才原子替换、自动修复限界 | 借收据形态；自动修复只开 `ids.sequential` |
| [humanlayer/skills](https://github.com/humanlayer/skills)（`rpi`） | 每阶段一个新会话、`NN-` 编号任务目录、`repos:[{sha}]` | 作为可选强度档；**不采纳**"artifacts 不提交" |

---

## 许可证

见 [LICENSE](LICENSE)。
