# 从零安装 Orca + Orca CLI + 三 agent（可移植）

目标：在一台**新 Windows 电脑**上，让另一个 agent 照着把 Orca 装好、把 Claude Code / Codex / CodeBuddy 三个 CLI agent 接上（经 magpie 中转），并能直接跑 fan-out 搜索。
本机（家里）实测版本见文末「已验证基线」。**凡是我这边没法确认的真实下载源/版本，都标了「待补」，不要编造 URL。**

## 0. 先决条件
- Windows 10/11，有管理员权限。
- **Node.js + npm**（三个 agent CLI 都是 npm 全局包）。家里用的是便携版 node-v24.19.0-win-x64；新机装官方 LTS 即可，确保 `node -v`/`npm -v` 能用。
- 一个能联网（必要时走代理/clash）的环境——fan-out 联网搜索要走 `http://127.0.0.1:7897`（见 agent-search-kit）。
- 盘位：家里按用户要求装 **I 盘**；新机按该机约定选盘，下面用 `<ORCA_DIR>` 占位。

## 1. 装 Orca GUI + 内置 CLI
Orca 是一个 Electron 桌面编排器（GUI），**CLI 内置在它的安装目录里**，不是单独的包。
- **安装包来源：待补**——从 Orca 官方/用户已有的安装包获取（家里那份 `orca-windows-setup.exe` 已不在本地，是外部来源）。本机实测版本 **1.4.263**。
- NSIS 静默安装，指定目录（`/D=` 必须是最后一个参数、**不加引号**）：
  ```
  orca-windows-setup.exe /S /D=<ORCA_DIR>\Orca
  ```
- 装完得到：
  - GUI 主程序 `<ORCA_DIR>\Orca\Orca.exe`（约 227MB）
  - CLI `<ORCA_DIR>\Orca\resources\bin\orca.exe`（+ 同目录 `orca.cmd`）

## 2. 把 Orca CLI 加进 PATH
把 `<ORCA_DIR>\Orca\resources\bin` 加到用户 PATH，这样任意终端能直接 `orca ...`。
验证：
```
where orca          # 应打印 ...\resources\bin\orca.cmd 和 orca.exe
orca --version      # 应回 1.4.263（或你装的版本）
```

## 3. 自检：runtime 是否 ready
```
orca status --json
```
看 `result.runtime.state` == `ready`、`appVersion` 对得上。首次 `orca open` 会拉起 GUI、把 `~` 当默认项目、自动起一个 Claude Code 终端。

## 4. 装三个 agent CLI（npm 全局）
家里实测版本：claude 2.1.328、codex-cli 0.170.0、codebuddy 2.185.0。包名：
```
npm i -g --allow-scripts=@anthropic-ai/claude-code @anthropic-ai/claude-code   # 得到 claude
npm i -g @openai/codex                                                         # 得到 codex
npm i -g @tencent-ai/codebuddy-code                                            # 得到 codebuddy
```
> **坑（实测）**：带 postinstall 的包必须用 `npm i -g --allow-scripts=<包名> <包名>`，否则 shim 残缺（claude 只会留一个 `.claude.cmd-<hash>` 临时名，命令用不了）。

确认三个命令可用：`claude --version` / `codex --version` / `codebuddy --version`。
再让 Orca 认到它们：
```
orca agent installed --json     # 应列出 claude / codex / codebuddy（外加 hermes）
```

## 5. 接 magpie 中转（每个 agent 一次）
magpie 是模型路由/中转网关（**不是**同名的游戏超分软件）。它把 BASE_URL+token+模型写进每个 agent 的配置，agent 以为在调官方 API，实际走 `127.0.0.1:3425`。
- **magpie 来源：待补**——本机在 `C:\Users\admin\AppData\Local\Programs\magpie\magpie.com`(+`.exe`)，像是个 per-user 安装的程序；新机需从用户处取得同一个 magpie。
- 接线：
  ```
  magpie ls                      # 看支持的 agent + 当前模型 + 各自配置文件位置
  magpie claude ali/glm-5.3      # 给 Claude Code 写 BASE_URL+token+模型
  magpie codex jiasugpt/gpt-6    # Codex（专用端点 /backend-api/codex）
  magpie codebuddy ali/glm-5.3   # CodeBuddy（端点 /v1/chat/completions）
  magpie models claude           # 列某 agent 的合法模型 id
  ```
- 写入位置：`~/.claude/settings.json`（`ANTHROPIC_BASE_URL`/`ANTHROPIC_AUTH_TOKEN`）、`~/.codex/config.toml`（`openai_base_url`）、`~/.codebuddy/models.json`+`settings.json`（vendor `magpie`，apiKey `magpie-codebuddy`）。
- 冒烟（headless，确认经 magpie 能回话）：
  ```
  claude -p "say OK-CLAUDE"
  codex exec "say OK-CODEX"
  codebuddy -p -y --model custom-local:ali/glm-5.3 "say OK-CB"   # 免登录
  ```
> 走 magpie 的是 GLM/GPT 等**非真 Opus**；能办事但要知道底模。模型自报身份不可信（Codex 配 gpt-6 会自称别的名），以 magpie 配置和实际端点为准。

## 6. 落地搜索套件 agent-search-kit（让三家能联网搜）
三个 agent 是**写代码的 CLI、本身不会联网搜**。要搜，必须给一套搜索脚本 + 方法论，放进它们跑任务的 git worktree 根目录。做法：
1. 建目录（新机的约定盘），放 4 个脚本 + `AGENTS.md` + `TASK.template.md` + `README.md`。脚本清单与内容见 [fanout-search.md](fanout-search.md)（含 websearch/fetch 全文要点）。
2. `git init` + 首次 commit。
3. 注册成 Orca repo：`orca repo add --path <kit路径> --kind git --json`，记下返回的 repo id。
   > 家里这份：`I:\agent-search-kit`，repo id `efe57995-30af-4e66-9826-3ad1990ec571`（换机后是新 id，别照抄）。
4. 冒烟：`cd /d <kit路径> & websearch.cmd "test query" --max 3`，能回真实 JSON 结果即通。
   > 需要代理时脚本内已 `set HTTPS_PROXY=http://127.0.0.1:7897`；新机代理端口不同就改脚本里的端口。

## 7. 跨 agent 的关键认知（务必理解）
`~/.claude/skills` 是 **Claude Code 专有**；Codex、CodeBuddy 不读它。
**跨三家共享能力的唯一正确位置 = worktree 根目录的 `AGENTS.md` + 脚本**。三家进 worktree 都会自动把 `AGENTS.md` 当常驻指令加载——**已实测确认**（复现方法见 fanout-search.md）。所以“装一个 skill 三家都能用”走不通，正解是把方法论写进 `AGENTS.md`。

## 已验证基线（家里，2026-11-25）
| 项 | 值 |
|---|---|
| Orca | GUI+CLI 1.4.263；CLI 在 `<ORCA_DIR>\Orca\resources\bin\orca.exe`，已在 PATH |
| `orca status` | `runtime.state: ready` |
| agents | claude / codex / codebuddy / hermes（`orca agent installed`） |
| magpie | `C:\Users\admin\AppData\Local\Programs\magpie\magpie.com`，网关 `127.0.0.1:3425` |
| 模型路由 | Claude→ali/glm-5.3，Codex→jiasugpt/gpt-6，CodeBuddy→magpie/ali/glm-5.3 |
| 搜索套件 | `I:\agent-search-kit`（repo id efe57995-…），`websearch.cmd` 实测返回真实结果 |

> 跨平台提醒：以上为 Windows 路径与 NSIS 安装。Orca 本身是 Electron，CLI 用法（`orca ...` 子命令）与 fan-out/AGENTS.md 逻辑是 OS 无关的；换到别的系统时只有安装方式和路径不同。
