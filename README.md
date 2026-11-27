# orca-home-orchestration

一个 Claude Code **skill**:在一台电脑上用 [Orca](https://orca.computer) 并行编排 **Claude Code / Codex / CodeBuddy** 三个 CLI agent(经 magpie 中转统一走你选的模型),把「同一个任务扇给多个 agent」(fan-out)做成可复用流程——每个 agent 各自一个 git worktree/分支并行跑,再对比/合并。

典型用途:**三个 agent 同时联网调研再合并**,解决单个 agent 搜不全的问题(见下)。

## 内容
- [`SKILL.md`](SKILL.md) — 主流程:fan-out、无头读回 agent 结果、编排、CodeBuddy 信任墙、飞书存档、Orca CLI 命令速查、踩坑。
- [`references/install.md`](references/install.md) — **换电脑从零装**:装 Orca GUI+CLI、接 magpie、落地搜索套件、跨 agent 的 AGENTS.md 认知。
- [`references/fanout-search.md`](references/fanout-search.md) — 端到端 worked example:三 agent 并行联网搜索再合并的完整命令骨架。

## 核心认知
跨三家(Claude Code / Codex / CodeBuddy)共享能力,**不是**给每个 agent 各装一个 skill(skill 是 Claude Code 专有);而是把能力放到它们共用的 **git worktree 根目录的 `AGENTS.md` + 脚本**——三家进 worktree 会自动加载 `AGENTS.md`(已实测确认)。

## 一键安装
把本仓库直接 clone 进 Claude Code 的 skills 目录,下次启动 Claude Code 即可按触发词调用:

**macOS / Linux**
```bash
git clone https://github.com/shaoyunhao0107/orca-home-orchestration.git \
  ~/.claude/skills/orca-home-orchestration
```

**Windows(PowerShell)**
```powershell
git clone https://github.com/shaoyunhao0107/orca-home-orchestration.git `
  "$env:USERPROFILE\.claude\skills\orca-home-orchestration"
```

已经把仓库 clone 到别处、想用软链接的(改一处两处都生效):
```bash
# macOS / Linux
ln -s /path/to/orca-home-orchestration ~/.claude/skills/orca-home-orchestration
# Windows:用管理员 PowerShell
#   New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\skills\orca-home-orchestration" -Target C:\path\to\orca-home-orchestration
```

装好后,真正把 Orca 跑起来还要装 Orca GUI+CLI、接 magpie、落地搜索套件 —— 从零的完整步骤见 [`references/install.md`](references/install.md)。

> 本仓库是公开副本;原始维护在作者的私有 skills 总仓库,两边同步。

> 注:文中的本机路径(I: 盘、`C:\Users\admin`)、`ssh homewin` 别名、repo UUID、magpie 的 `127.0.0.1:3425` 本机网关都是作者机器的具体值,照搬到你的机器时需替换成你自己的。
