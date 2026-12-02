---
name: orca-home-orchestration
description: 用 Orca 并行编排器指挥 Claude Code / Codex / CodeBuddy Code 三个 CLI agent（经 magpie 中转），把「同一个任务扇给多个 agent」（fan-out）做成可复用流程：每个 agent 各自一个 git worktree/分支并行跑，再合并。**可移植**：含从零在一台新电脑装 Orca+CLI、接 magpie、落地搜索套件的完整步骤（见 references/install.md），以及三 agent 联网搜索的端到端 worked example（references/fanout-search.md）。核心认知：跨三家共享能力靠 worktree 根的 AGENTS.md（已实测三家自动加载），不是各装一个 skill。含 Orca CLI 命令参考、CodeBuddy 信任墙/登录红鲱鱼、飞书存档、SSH 中文 argv 乱码等坑。触发词：orca、Orca 编排、并行 agent、fan-out、扇出、同一任务多个 agent、指挥 claude/codex/codebuddy、magpie 中转、orca worktree、家里电脑 orca、安装 orca、从零装 orca、换电脑装 orca、迁移这套 orca、agent-search-kit、三 agent 搜索。
---

# Orca 家用并行编排（Claude Code + Codex + CodeBuddy，走 magpie）

在家里 Windows 电脑（`ssh homewin`，见 [[home-browser-control]]）上用 **Orca** 同时指挥三个 CLI agent：Claude Code、Codex、CodeBuddy Code，模型全部经 **magpie 中转站**。Orca 的招牌能力是 **fan-out**：一句任务 → N 个 agent 各自在独立 git worktree/分支里并行干 → 对比 diff → 合并最好的那个。

> 2026-11-18 装好，2026-11-19 三 agent fan-out 全流程实测跑通（同一任务各写各的 README，三家都落盘）。

## 结论先行（不用每次重新评估）
- **Orca ≠ 多开终端**。它给每个 agent 开一个**独立 git worktree + 分支**，这才是「同一任务交给多个 agent」的正解。GUI「创建工作区」对话框是**单 agent/单 worktree**，没有「勾选三个 agent 一键群发」的按钮——要并行就靠 fan-out（建多个 worktree、同一个 prompt）。
- **magpie 是中转站兼模型路由**，不是放大器（别和同名的 Magpie 游戏超分软件混）。它把 BASE_URL/token 写进每个 agent 的配置，agent 以为在调官方 API，实际走 `127.0.0.1:3425`。
- 软件装 **I 盘**（用户要求）。

## 换电脑 / 从零装这套（可移植）
新机从零装 Orca GUI+CLI、把 CLI 加进 PATH、`orca status` 自检、接 magpie、装三个 agent CLI、落地搜索套件——完整步骤见 **[references/install.md](references/install.md)**。
一次三 agent 联网搜索的端到端流程（建 3 worktree → 过 CodeBuddy 信任墙 → 等 tui-idle → 读 result.md → 合并 → HTML+飞书）+ 可复制命令骨架 + agent-search-kit 脚本设计 + AGENTS.md 自动加载的复现验证，见 **[references/fanout-search.md](references/fanout-search.md)**。
下面是家里这台的实测基线与操作细节。

## Orca CLI 命令速查
`orca` 在 PATH（家里 `I:\Orca\resources\bin\orca.exe`+`orca.cmd`）。常用子命令：

| 命令 | 用途 |
|---|---|
| `orca status --json` | runtime 是否 ready、版本 |
| `orca agent installed --json` | 列已接入的 agent（claude/codex/codebuddy/hermes） |
| `orca repo add --path <p> --kind git --json` / `orca repo list --json` | 注册/列 repo（fan-out 前必做），拿 repo id |
| `orca worktree create --name <n> --repo id:<id> --agent <a> --surface terminal --prompt "<t>" --json` | 建 worktree 并启动 agent（返回 `launch.outcome.handle`） |
| `orca worktree list --json` / `orca worktree ps` / `orca worktree remove --worktree "id:<...>"` | 列/看进程/删 worktree |
| `orca agent launch --agent <a> --worktree name:<n> --prompt "<t>" --surface terminal --json` | 在已有 worktree 里重开 agent |
| `orca agent list --json` | ★每个会话 `state`(working/done)+`lastAssistantMessage`，判断成败最可靠 |
| `orca agent read --session orca_session_id:<id>` | 读某会话完整回话 |
| `orca terminal wait --terminal <h> --for tui-idle --timeout-ms <ms> --json` | 阻塞等终端空闲（即跑完） |
| `orca terminal read --terminal <h> --json` | 读终端当前画面 |
| `orca terminal send --terminal <h> --enter [--text <t>] [--interrupt]` | 给终端发按键（过 CodeBuddy 信任墙用 `--enter`） |
| `orca terminal close --terminal <h> --json` | 关终端 |
| `orca orchestration run-create / worker-start / task-list / worker-read / worker-stop / task-update` | 协调者自动拆活分包（见下文「三点五」，需 `--from <handle>`） |

## 环境速查

| 项 | 值 |
|---|---|
| Orca 主程序 | `I:\Orca\Orca.exe`（v1.4.263，GUI/Electron） |
| Orca CLI | `I:\Orca\resources\bin\orca.exe`（+ `orca.cmd`） |
| 安装包 | `I:\installers\orca-windows-setup.exe` |
| magpie | `C:\Users\admin\AppData\Local\Programs\magpie\magpie.com`，网关 `http://127.0.0.1:3425`，token `magpie` |
| Node/npm 前缀 | `C:\Users\admin\Documents\Codex\2026-08-23\gei-2\work\tools\node-v24.19.0-win-x64` |
| CLI 版本 | claude 2.1.328、codex-cli 0.170.0（`@openai/codex`）、codebuddy 2.187.0（`@tencent-ai/codebuddy-code`，2026-11-27 实测） |
| 远程执行 | `hrun <file.ps1> [waitSecs]`、`hshot <out.png>`、`hcheck`（来自 home-browser-control） |

## 一、安装 Orca 到 I 盘

NSIS 安装包，静默装并指定目录：
```
I:\installers\orca-windows-setup.exe /S /D=I:\Orca
```
`/D=` 必须是最后一个参数、不加引号。装完 `I:\Orca\Orca.exe`（约 227MB），CLI 在 `I:\Orca\resources\bin\orca.exe`。首次 `orca open` 启动后会把 `~` 当默认项目、自动起一个 Claude Code 终端。

## 二、magpie 接线（每个 agent 一次）

```
magpie ls                      # 看支持的 agent 和当前模型
magpie claude ali/glm-5.3      # 给 Claude Code 写入 BASE_URL+token+模型
magpie codex jiasugpt/gpt-6    # Codex，专用端点 /backend-api/codex
magpie codebuddy ali/glm-5.3   # CodeBuddy，端点 /v1/chat/completions
magpie models claude           # 列某 agent 的合法模型 id
```
- magpie 聚合 68 个模型：kilopasswin/anthropic（Claude）、jiasugpt（GPT）、ali（GLM/Qwen/DeepSeek）、devin2api（Gemini）。
- 写入位置：`~/.claude/settings.json`（`ANTHROPIC_BASE_URL`/`ANTHROPIC_AUTH_TOKEN`）、`~/.codex/config.toml`（`openai_base_url`）、`~/.codebuddy/models.json`+`settings.json`（vendor `magpie`，apiKey `magpie-codebuddy`）。

冒烟测试（headless，确认通过 magpie 能回话）：
```
claude -p "say OK-CLAUDE"                                   # ali/glm-5.3
codex exec "say OK-CODEX"                                   # jiasugpt/gpt-6
codebuddy -p -y --model custom-local:ali/glm-5.3 "say OK-CB"   # 免登录
```

## 三、fan-out：同一任务扇给三个 agent（核心）

**第 0 步——注册项目(最容易漏，漏了必失败)。** 目标目录要先注册成 Orca repo，否则 `--repo path:` 建不出 worktree、报 `agent_session_operation_unknown`：
```
orca repo add --path "I:\orca-demo" --kind git --json   # 注意是 --path，不能位置参数
orca repo list --json                                    # 拿 repo 的 id
```

**第 1 步——扇出。** 对每个 agent 建一个 worktree，用**同一句 prompt**：
```
$orca = 'I:\Orca\resources\bin\orca.exe'
$repo = 'id:<上一步的 repo id>'
$task = 'Append a Hello section to README.md with one greeting line saying which agent you are and the date 2026-11-19, then stop.'
& $orca worktree create --name fan-claude    --repo $repo --agent claude    --prompt $task --surface terminal --json
& $orca worktree create --name fan-codex     --repo $repo --agent codex     --prompt $task --surface terminal --json
& $orca worktree create --name fan-codebuddy --repo $repo --agent codebuddy --prompt $task --surface terminal --json
```
每个生成独立分支 `fan-X` 的 worktree，三家并行跑。实测 Claude（ali/glm-5.3）、Codex（jiasugpt/gpt-6）直接写入各自 README。

**已存在 worktree 里重开 agent**（比如某个 agent 失败要重跑）：
```
orca agent launch --agent codebuddy --worktree name:fan-codebuddy --prompt $task --surface terminal --focus --json
```

**第 2 步——查验。**
```
orca worktree list --json          # 确认三个 fan-* worktree 和分支都在
orca worktree ps                   # 看各终端是否 live
# 直接读产物：
type C:\Users\admin\orca\workspaces\orca-demo\fan-claude\README.md
cmd /c "cd /d C:\Users\admin\orca\workspaces\orca-demo\fan-claude && git status --short"
```
worktree 实际路径在 `C:\Users\admin\orca\workspaces\<repo名>\<worktree名>\`。

**无头读回 agent 结果**（不靠截图，全程 CLI，办公室 Mac 经 `ssh homewin` 直接跑，2026-11-25 复验）：`agent launch`/`worktree create` 返回里的 `outcome.handle`（`term_...`）是后续抓手。
```
orca terminal wait --terminal term_<...> --for tui-idle --timeout-ms 90000 --json  # 等它跑完空闲
orca terminal read --terminal term_<...>        # 读终端画面（可能正显示登录菜单，别被误导）
orca agent list                                 # ★更可靠：每个会话的 status(done) + last reply
orca agent read --session orca_session_id:<...> # 读某会话完整回话
```
以 `agent list` 的 `last reply`/`status: done` 为准判断成败，别只看 `terminal read` 的瞬时画面——CodeBuddy 写完文件后 TUI 会切回「Select login method」，但会话其实已 done。产物再用 `type`/`git status` 核。

**fan-out 做「联网调研」(2026-11-25 实测跑通一次 44 工具的排行榜)**：三个 agent 本质是**写代码的 CLI、不会自己联网搜**(走 magpie 的 GLM/GPT 也不带 web 搜索工具)。要让它们真搜,得在**共享 repo 里备好「搜索工具包」**再 fan-out：
- `websearch.cmd`(ddgs 库,**多后端轮换 bing/brave/ddg/google/yahoo + 重试退避**,否则秒被限流报 "No results found";滤掉 bing `/aclick` 广告)+ `fetch.cmd`(urllib 去标签读正文)。两者都 `set HTTPS_PROXY=http://127.0.0.1:7897`(国外站要走 clash)、`chcp 65001`+`PYTHONUTF8=1`+`sys.stdout.reconfigure(utf-8)`(否则中文在 Windows 控制台/agent 管道里乱码)。
- 一份 `TASK.md` 任务书(要求"真搜不许编"、覆盖数量、输出格式、每条带证据 URL),committed 进 master,三个 worktree 各 checkout 一份。
- prompt 让 agent "读 TASK.md 并用 websearch.cmd/fetch.cmd 执行,写 ranking.md"。实测 Claude/Codex/CodeBuddy 各搜十几组词、抓 20+ 页、各出一版 30KB+ 带真链接的榜,主 Claude 再交叉校准合并。
- **CodeBuddy 的信任墙用 CLI 过**:`orca terminal send --terminal <h> --enter`(选中的"Trust folder only"回车放行);之后它那个"Select login method"菜单是空闲画面,`agent list` 显示 working/done 即后台已在跑(走 magpie 不用登录)。
- **⚠️ 两个屏别搞混(2026-11-27 复测踩到)**:① **信任墙** "Do you trust the files in this folder?" → 用 `--enter` 放行(上一条)。② **"Select login method" 登录菜单** → **千万别发 `--enter`**!实测 CodeBuddy v2.187.0 启动进新 worktree 会直接停在这个菜单,此时发 `--enter` = 选中"Log in via Chinese Site",弹出腾讯 OAuth `Waiting for auth...`(真登录流程,任务根本不需要)。agent 其实已在后台跑,这个菜单只是空闲画面,别碰 Enter、别管它。
- **实证"看文件别看 TUI"**:同次复测,CodeBuddy 即便停在登录菜单、TUI 面板显示 "Recent activity: No recent activity",仍后台跑完了 `git clone`,把公开 repo 拉进 worktree(HEAD = 当时最新 commit)。→ 判断成败一律看 **worktree 里的真实文件变化 / `git log` / `agent list` 的 state**,**绝不信 TUI 的 Recent activity 面板**(它会误导成"没动")。

**常驻搜索套件(2026-11-25 提成独立 repo,以后每次调研直接复用)**：上面那套工具包已从单个调研仓库提取成**常驻套件 `I:\agent-search-kit`**(已 `orca repo add`,repo id **efe57995-30af-4e66-9826-3ad1990ec571**)。内含 `websearch.cmd`/`fetch.cmd`(已配 7897 代理+UTF-8)、`AGENTS.md`(fullweb-search 方法论:真搜不许编、关键词扩展、每引擎多翻、逐个打开候选、S/A/B/C 分级、每条带证据 URL——**放仓库根,三家进 worktree 自动加载**;另有 `CLAUDE.md` 指向它)、`TASK.template.md`(只放本次问题)、`README.md`。**关键认知**:`~/.claude/skills` 是 Claude Code 专有,Codex/CodeBuddy 不读;跨三家共享能力的正确位置是 **worktree 里的 `AGENTS.md` + 脚本**(三家公认的常驻指令文件)。**CodeBuddy 认 AGENTS.md 已实跑确认(2026-11-25)**:它的 Tips 面板原生列出 "CODEBUDDY.md or AGENTS.md";给它一个完全不提 AGENTS.md 用法的 prompt,它能一字不差引用 AGENTS.md 里的「铁律」、认出脚本路径,并声明"只凭已加载上下文、没开文件"。注意两点:① CodeBuddy 跑完后 TUI 停在 "Select login method" 是红鲱鱼,`agent list` 的 `state:done` + `lastAssistantMessage` 才是真相(走 magpie 不用登录,文件工具照常执行);② 它可能嘴上说"已写 result.md",要 `dir`/`type` 核实落盘。**一次调研流程**:① 给每个 agent 一句具体问题(写进启动 prompt,或拷 `TASK.template.md` 为本 worktree 的 `TASK.md`);② 给三个 agent 各开 worktree(分支 s-claude/s-codex/s-codebuddy);③ 启动,方法论由 AGENTS.md 自带,要求写 `result.md`;④ 三份出齐后协调者合并(去重取并集、冲突标注)→ 发 HTML(Artifact)+ 存档飞书。**边界**:本套件只做"搜索引擎召回 + 读网页正文";社交平台评论区深挖(抖音/小红书/知乎/B站 评论楼中楼)仍要在办公室 Mac 用 fullweb-search skill 跑(需登录态 + home-browser-control)。注意三个 agent 走 magpie 的 GLM/GPT **非真 Opus**,但产出搜得出、带证据 URL。

**第 3 步——看过程/合并。** 用 `hshot` 截家里桌面看 Orca 界面：左侧项目树下三个 worktree 各一条分支，点开能看到各 agent 终端的执行过程；在 Orca 里对比三份 diff，选最好的合并回主分支。

## 三点五、Orchestration 编排（协调者自动拆活、分包，比 fan-out 更自动）

**用途**：大活要拆成子任务、自动分派给多个 worker，不想手动一个个建 worktree。

**关键前提**：编排命令必须有「发送者终端身份」。外部裸 CLI 调 `orca orchestration ...` 会报 `no_active_sender_terminal`。两种解法：
1. 让协调者是**一个活在 Orca 终端里的 agent**（它自带 `ORCA_TERMINAL_HANDLE`）；
2. 外部 CLI 驱动时，先 `orca agent launch --agent claude --worktree path:I:\orca-demo --surface terminal --json` 拿到返回里的 `handle`（形如 `term_...`），后续所有编排命令都带 `--from <handle>`。（GLM 这类较弱模型当协调者常常拆不动，用解法 2 手动驱动更稳。）

**命令流**（2026-11-23 实测跑通）：
```
orca orchestration run-create --from <handle> --objective "<大目标>" --json     # 返回 result.runId
orca orchestration worker-start --from <handle> --run <runId> --spec "<子任务>" \
     --agent <claude|codex|codebuddy> --worktree new-top-level --repo id:<id> --name worker-X --task-title X --json
orca orchestration task-list   --from <handle> --run <runId> --json              # 看状态 dispatched/completed
orca orchestration worker-read --dispatch <ctx>                                  # 读 worker 输出（注意：不吃 --from）
orca orchestration worker-stop --dispatch <ctx>                                  # settle worker（不吃 --from）
orca orchestration task-update --from <handle> --run <runId> --id <taskId> --status completed   # 要先 stop worker 才能标完成
```
每个 worker 落在独立 worktree `C:\Users\admin\orca\workspaces\orca-demo\worker-X\`，各写各的文件，最后和 ③ 一样 `git merge --no-ff` 全部合并回 master。

**坑**：worker-start 的返回里 `dispatchId`(ctx_...)、`taskId`、`terminal` 都要记下来。CodeBuddy 当 worker 一样卡信任墙、且 TUI 不回传 `worker_done`（任务停在 dispatched）——用 headless 在该 worker worktree 里补写文件，再 `worker-stop` + `task-update --status completed`。

## 六、交付到飞书（家里 lark-cli）

把报告 md 建成飞书云盘文档：`lark-cli markdown +create`。两个 Windows 编码坑（实测）：
- `--file` 受白名单限制（只允许 cwd / 临时目录 / 账号 home 的 files 目录），I 盘路径会被拒。改用 **stdin**：`$md = Get-Content x.md -Raw -Encoding UTF8; $md | lark-cli markdown +create --content - --name "<名>.md"`。
- PowerShell 传给原生程序的**命令行参数不走 UTF-8**（即使 `chcp 65001` + `$OutputEncoding=UTF8` 也治不了 argv），所以 `--name` 用中文会在云盘里**乱码**。对策：`--name` 用**纯英文/ASCII**（文档内容和标题仍是中文、打开正常），或建完用 `lark-cli drive +delete --file-token <tok> --type file --yes` 删掉乱码再重建。
- stdin 的**内容**要正确：跑之前设 `chcp 65001` + `[Console]::OutputEncoding=$OutputEncoding=(New-Object System.Text.UTF8Encoding $false)`，否则正文也会乱码（看 size_bytes 是否偏小判断）。

## 七、WebUI（网页发起 fan-out，P1 实测）

把 fan-out 做成网页：浏览器里选 agent + 每 agent 模型 + 合并模型、填关键词、看实时进度、回看历史。底层还是 orca CLI。文件在家里 `I:\orca-webui\`：
- `orchestrator.py` — 无头编排器（P0 内核）：关键词→每 agent checkout worktree→写 TASK.md→`orca agent launch`→轮询 `agent list` 到 done→读各 `result.md`→**一次 magpie 合并**→HTML。支持 `--models claude=x,codex=y` per-agent 覆盖、`--merge-model`、启动即写 `meta.json`（历史/进度中途可读）。中文只走文件、英文 argv。
- `app.py` — FastAPI（`0.0.0.0:8700`），单 Bearer token（`token.txt` 自动生成）。路由：`GET /api/config`（orca 装的 agent + magpie `/v1/models` 全量，给下拉框）、`POST /api/run`（选项→拉起 orchestrator 子进程）、`GET /api/runs` 历史、`GET /api/run/{id}`（含 merged_md）、`/html` 完整结果页、`/stream`（**SSE** tail `orchestrator.log`，出 `status.json` 推 `done`）。无 token→401（实测）。
- `index.html` — 单页前端（marked 渲染，token 存 localStorage）。
- `start_webui.cmd` + 计划任务 **`OrcaWebUI`**（`schtasks /sc onlogon`）。

**必须常驻、不能挂在 ssh 上**：公网/手机访问要求服务脱离发起它的 ssh 会话。`python app.py` 由我的 ssh 拉起时，ssh 一断 uvicorn 就死。改用计划任务：`schtasks /create /tn OrcaWebUI /tr "I:\orca-webui\start_webui.cmd" /sc onlogon /rl highest /f` 再 `schtasks /run /tn OrcaWebUI`。实测计划任务会话里 orca CLI 可用（`/api/config` 能返回 agent 列表即证明能发起 run）。换服务时先 `netstat -ano | findstr :8700` 找 LISTENING 的 PID `taskkill /F`，再起任务（同端口冲突）。token.txt 不变，重启不换 token。orchestrator 子进程是 Popen 出来的、不随 uvicorn 重启而死（Windows 无级联 kill），结果照写盘，新服务从 run 目录读回历史。
**合并模型别用满血 glm-5.3**：P0 实测 `ali/glm-5.3` 合并曾 300s urlopen 超时（有重试兜底）；换 `ali/ZHIPU/GLM-5.3-Flash` 又快又没超时，合并质量够用。
**per-agent 模型覆盖有坑（已实测）**：orca `--model` 收「provider model id」——CodeBuddy 走 magpie 时就是 magpie id（`ali/glm-5.3`）；claude/codex 要各自 provider 的原生 id，直接塞 magpie id 未必映射得上。**而且 orca 对坏 model 照样 `ok:True` 起终端**（`--model ali/不存在` 实测仍返回 ok、起 agent），不在启动时报错——agent 跑起来用不了模型才挂。所以别指望「启动失败」兜底。
**失败可见按产出判定**：真正的失败模式是「已启动但没写出 result.md」。orchestrator poll 后对每个 launched 的 agent 检查 `result.md` 是否为空，空的就进 `launch_errors`（带完成状态 + 若指定过模型则提示该模型可能用不了），写进 status.json，UI 顶部标红。实测：claude 配坏模型→秒 done 但 0 产出→被正确标出。
**Feishu 存档**：合并成功后 `feishu_archive()` 把 merged.md 推飞书云盘，url 进 status.json `feishu_url`，UI 显「📄 飞书存档」。关键——**直接把 UTF-8 字节喂给 `lark-cli markdown +create --content - --name "<ASCII>.md" --format json` 的 stdin，绕开 PowerShell**（六节那些编码坑都是 PowerShell re-encode 造成的，Python subprocess 直喂 stdin 就没有），`--name` 仍须 ASCII（中文 argv 乱码），返回 `data.url`。
**Windows 写 JSON 必带 encoding**：`open(path,"w")` 不带 `encoding="utf-8"` 时走系统默认 GBK，status.json 一旦含中文（launch_errors）就被写成 GBK，而读端按 UTF-8 读 → 乱码。实测踩过，所有写盘 open 都显式 `encoding="utf-8"`。
公网暴露本身在路由器/防火墙那层（端口转发到 8700），服务端已 `0.0.0.0`+token 就绪。

**P1.1：任务模板 + 合并/对比（2026-11-28 实测）**。把 WebUI 从「只能搜索」升级成任务无关的群发器——关键认知：**orca 引擎本身与任务无关，决定 agent 干什么的是 worktree 根的 `AGENTS.md` + 给它的 prompt/TASK.md**。于是 `orchestrator.py` 加 `--task-type`/`--mode` 两个维度：
- **task_type**：`search`（走 agent-search-kit，AGENTS.md=搜索方法论，产排行榜）/ `doc`（写文档）/ `free`（自由任务）。**doc/free 不能复用搜索仓库**——那份 AGENTS.md 会逼 agent 去联网搜。为此新建**中性仓库 `I:\orca-freetask`**，AGENTS.md 只说「读 TASK.md、自主做、写 result.md、没给联网工具就凭知识别编」。`SPECS` 字典把 task_type 映射到 (repo_id, ws_base, prompt)；`write_task()` 和 `merge()` 的 system prompt 都按 task_type 分支（搜索=排行榜表格，doc/free=取长补短融一份）。
- **mode**：`merge`（原行为，magpie 合一份）/ `compare`（**不调 magpie**，三家 result.md 原样并排）。compare 时 `merged.html` 改成三列 `.cols` 布局（窄屏竖排），飞书归档推三家拼接版；`app.py` 的 `/api/run/{id}` 始终返回 `parts`（读 `result-<ag>.md`），前端 compare 时渲染三列、merge 时渲染 `merged_md`。
- 前端加「任务类型」「汇总方式」两个下拉，输入框 label/placeholder 随 task_type 变，历史条目带 `🔎搜索·合并` 这类 tag。
- **实测**：free+compare 两 agent（claude+codex 走 magpie）跑通，各出真内容、无 launch_errors、三列页生成、飞书归档成功。
- **没做（押后）**：⑧协调者编排（`orca orchestration`，见三点五）、代码任务 fan-out、agent 串联（P2）。等前两个用顺手再上。

**P1.2：运维——服务会中途死，加桌面一键脚本（2026-12-02 实测）**。实测故障：机器没重启、计划任务仍在，但 8700 打不开——**uvicorn 进程使用中自己死了，而 onlogon 任务只在登录时拉一次，中途死不会自动重起**。排查：`netstat -ano|findstr :8700|findstr LISTENING` 空=没起 → 看 `server.log` → 直接跑若报 `Errno 10048`（端口占用）说明其实在跑。拉起：`schtasks /run /tn OrcaWebUI`。
- **桌面一键脚本**（给用户双击）：生成器读 token.txt → 取真桌面路径（防 OneDrive）→ 写 **GBK 编码**的 .cmd（中文 echo 才不乱码）。脚本：`netstat` 判断 8700 → 没起就 `schtasks /run` + `ping -n 2` 轮询等绑定 → `start "" "http://localhost:8700/?token=<TOK>"`。
- 前端加 **`?token=` 自动登录**：boot 读 URL token 写进 localStorage，再 `history.replaceState` 抹掉地址栏，用户不用手输。
- **自愈看门狗（2026-12-02 实测）**：onlogon 治不了「中途死」。加每分钟跑的任务 **`OrcaWatchdog`**（`schtasks /create /f /tn OrcaWatchdog /tr "cmd /c I:\orca-webui\watchdog.cmd" /sc MINUTE /mo 1 /it /ru admin`，`/it /ru admin` 从 SSH 能建）。`watchdog.cmd`：8700 在监听就 `exit /b 0`（避免重复绑定报 10048），没在就 `powershell Start-Process -WindowStyle Hidden start_webui.cmd` 拉起。实测 taskkill 杀掉 → ~23s 后换新 PID 拉回、health=ok。

## 四、踩坑（全部实测）

- **fan-out 不建 worktree / `agent_session_operation_unknown`**：目录没 `orca repo add` 注册。先注册再扇。
- **CodeBuddy 卡「Do you trust the files in this folder?」信任墙**：没人按就超时自动「No, exit」，0 行改动、终端退回 PS 提示符。`~/.codebuddy/settings.json` 的 `trustedDirectories` **不做前缀匹配**（有 `C:/Users/admin` 对子目录仍弹窗）。修法：把具体 worktree 路径和 `<path>/**` 加进 `trustedDirectories`，再 `orca agent launch` 重跑即免确认写入。任务写完后 TUI 空闲会显示「Select login method」菜单——走 magpie 自定义模型**不用登录**，不影响已完成的写入。
- **CodeBuddy 交互 TUI 需产品登录**：headless `codebuddy -p -y --model custom-local:<model>` 不需要登录就能跑。
- **npm allow-scripts 受限**：装带 postinstall 的包必须 `npm i -g --allow-scripts=<包名> <包名>`，否则 shim 残缺（claude 只剩 `.claude.cmd-<hash>` 临时名，命令用不了）。
- **重装 claude-code 会清空 `~/.claude/settings.json` 里 magpie 的接线**（表现为 "Not logged in"）：跑一次 `magpie claude <模型>` 自动写回。
- **kilopasswin 上游欠费 402**：Claude 模型改用 `ali/glm-5.3` 或 `jiasugpt/gpt-6`。
- **模型自报身份不可信**：Codex 配成 gpt-6 却自称「我是 GPT-5.2」，这是中转站命名产物，不是配置错，别据此判断接没接对；以 magpie 配置和实际端点为准。
- **WorkBuddy 是 GUI、进不了编排**：用 CodeBuddy Code CLI 替代。
- **经 `ssh homewin` 远程跑时 prompt 引号会碎**：`ssh homewin 'cmd /c "orca ... --prompt \"带空格/冒号的句子\""'` 里的内层引号过 SSH→cmd→orca 三层会被打散，报 `Unknown command: agent launch <prompt尾巴>`。修法：把整条 `orca agent launch ...`（含带引号的 prompt）写进一个 `.cmd`，`scp` 到家里再 `ssh homewin 'cmd /c C:\...\x.cmd'` 跑。PowerShell 里用 `& $orca ... --prompt $task` 变量传则无此问题。

## 五、远程桌面 GUI 自动化注意（来自 home-browser-control）

- 打字别用 SendKeys 逐字（触发中文输入法乱码），改 `Set-Clipboard` + Ctrl+V 粘贴。
- `hshot` 是 DPI-aware：物理 2560×1440 → sips 缩到 1600×900，**截图坐标 ×1.6 = 物理坐标**；`SetCursorPos` 前要 `SetProcessDPIAware()`。
- 截图是独立计划任务、会抢焦点，把 Orca 瞬时下拉菜单弹没——盲点菜单不可靠，多步 GUI 尽量用 CLI，或交用户点。

## 维护
实测出的新坑/新命令，直接补进本 SKILL.md，然后 `git commit && git push`（总仓库 shaoyunhao0107/claude-skills，本机 `~/projectai/claude-skills`）。相关记忆见 Claude 记忆 `orca-home-setup`。
