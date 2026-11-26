# fan-out 联网调研：端到端 worked example（agent-search-kit）

把「同一个搜索问题扇给 Claude/Codex/CodeBuddy 三个 agent 并行跑、再合并」做成可复用流程。
解决单个 agent「搜不全」：三个不同底模 + 多引擎，覆盖面互补。

## 1. agent-search-kit 的构成
一个独立的 git repo（家里 `I:\agent-search-kit`，已 `orca repo add`，repo id `efe57995-30af-4e66-9826-3ad1990ec571`）。换机后重建，拿到的是**新 repo id**。文件：

| 文件 | 作用 |
|---|---|
| `websearch.cmd` / `websearch.py` | 多引擎真实搜索（ddgs），每行一个 JSON `{title,url,body}` |
| `fetch.cmd` / `fetch.py` | 抓网页正文（去脚本去标签，前 ~9000 字） |
| `AGENTS.md` | 常驻方法论——三家进 worktree 自动加载（核心） |
| `CLAUDE.md` | 一行，指向 AGENTS.md（保险起见让 Claude Code 也命中） |
| `TASK.template.md` | 每次只填「本次问题」的模板 |
| `README.md` / `.gitignore` | 说明；`.gitignore` 忽略 `result.md`/`TASK.md`/`results/`（agent 产出不入库，协调者直接读盘） |

### websearch 的关键设计（为什么这么写）
- **多后端轮换** `["bing","brave","duckduckgo","google","yahoo","mojeek","mullvad"]` + `random.shuffle` + 退避重试：默认 `auto` 后端秒被限流报 "No results found"，轮换才稳。
- **去广告**：滤掉 `/aclick`、`doubleclick` 等赞助跳转。
- **代理**：脚本内 `os.environ.setdefault("HTTPS_PROXY","http://127.0.0.1:7897")`；`.cmd` 外壳再 `set HTTPS_PROXY/HTTP_PROXY` + `chcp 65001` + `PYTHONUTF8=1`（否则中文在 Windows 控制台/agent 管道乱码）。
- **真实命令行**：`websearch.cmd "<关键词>" -n <条数>`（**实测真正生效的是 `-n N`**；AGENTS.md 里写的 `--max N` 目前不被解析，会被当成查询词附在后面——两者需对齐，用 `-n`）。
- 依赖 `pip install ddgs`（家里 ddgs 9.16.1，Python 3.11）。

## 2. AGENTS.md 是怎么被三家自动加载的（含复现验证）
`AGENTS.md` 放 worktree 根，三家启动即把它当常驻 system 指令读入。**CodeBuddy 实测确认（2026-11-25）**：
- 它的欢迎 Tips 面板原生写「Run /init to create a **CODEBUDDY.md or AGENTS.md** file」——即 AGENTS.md 是它认的指令文件之一。
- 复现验证：给它一个**完全不提 AGENTS.md 怎么用**的 prompt，只问「你上下文里有没有自动加载到 AGENTS.md？有就原样引用其中『铁律』两条、并说出脚本路径」。它一字不差引用了「铁律」、认出 `websearch.cmd`/`fetch.cmd` 在仓库根，并声明「只凭已加载上下文、没开文件」。
- Claude Code / Codex 本就读 `AGENTS.md`（Codex 的原生约定），无需额外验证。

结论：**不要给每个 agent 各装一个 skill**（skill 是 Claude Code 专有）。把方法论写进 worktree 根的 `AGENTS.md`，一处配置、三家共用。

## 3. 一次调研的命令骨架（协调者执行，经 `ssh homewin`）
> 远程跑时中文/空格/冒号过 SSH→cmd→orca 会碎：**把带 prompt 的 orca 命令写进 `.cmd` 文件再 `scp` 过去跑**；prompt 用英文（中文走 Windows argv 乱码），但在 prompt 里明确要求「用中文写 result.md」。

**① 三个 worktree（逐个建，别在一个 .cmd 里连建——实测连建时第 2、3 个会失败）**
```
orca worktree create --name s-claude    --repo id:<KIT_REPO_ID> --agent claude    --surface terminal --prompt "<ENGLISH BRIEF>" --json
orca worktree create --name s-codex     --repo id:<KIT_REPO_ID> --agent codex     --surface terminal --prompt "<ENGLISH BRIEF>" --json
orca worktree create --name s-codebuddy --repo id:<KIT_REPO_ID> --agent codebuddy --surface terminal --prompt "<ENGLISH BRIEF>" --json
```
每条返回里记下 `result.launch.outcome.handle`（`term_...`）。
ENGLISH BRIEF 模板：
> Your standing instructions are in AGENTS.md and are already loaded; follow them exactly. Research topic: `<topic>`. Use websearch.cmd and fetch.cmd in the repo root to do REAL searches with multiple keywords and open candidate pages with fetch; never fabricate. Produce a ranked list of at least 15 items with the S/A/B/C tiers and an evidence URL for every item, exactly as AGENTS.md requires. Write the final report into result.md at the repo root, written in Chinese.

**② 过 CodeBuddy 信任墙**（只有它有）
```
orca terminal read --terminal <cb_handle> --json      # 确认停在 "Do you trust the files in this folder?"
orca terminal send --terminal <cb_handle> --enter     # 默认选中 "1. Trust folder only"，回车放行
```

**③ 等三家跑完**（真搜要几分钟；`terminal wait` 服务端阻塞，超 120s 会被挪到后台，用 `agent list` 轮询更省心）
```
orca terminal wait --terminal <handle> --for tui-idle --timeout-ms 600000 --json
orca agent list --json      # ★看每个会话 state:done + lastAssistantMessage；比终端瞬时画面可靠
```
> CodeBuddy 跑完 TUI 停在「Select login method」是**红鲱鱼**——`agent list` 的 `state:done` 才是真相（走 magpie 不用登录，写文件照常执行）。它还可能嘴上说「已写 result.md」，务必 `dir`/`type` 核实落盘。

**④ 读三份产物**
```
powershell -NoProfile -Command "Get-Content 'C:\Users\admin\orca\workspaces\agent-search-kit\s-claude\result.md' -Raw -Encoding UTF8"
# s-codex / s-codebuddy 同理（控制台里中文可能显示乱码，但文件是 UTF-8，scp 回来或用 Get-Content -Encoding UTF8 读是干净的）
```

**⑤ 合并 + 交付**
- 协调者把三份 result.md 去重、取并集、冲突标注，合成一张 S/A/B/C 总表。
- 发 **HTML**（Artifact 工具，参考 fullweb-search 的 report 模板）。
- 存档 **飞书**：家里 `lark-cli markdown +create`（编码坑见 SKILL.md「交付到飞书」一节：`--name` 用 ASCII，正文走 stdin/`--file` 并设好 UTF-8）。

**⑥ 清理**（删测试/临时 worktree；有未跟踪文件会拒删，先删掉再移除）
```
del <worktree>\result.md
orca worktree remove --worktree "id:<KIT_REPO_ID>::<worktree绝对路径>" --json
orca terminal close --terminal <handle> --json
```

## 4. 边界
- 本套件只做「搜索引擎召回 + 读网页正文」。社交平台评论区深挖（抖音/小红书/知乎/B站 评论、楼中楼）要在**办公室 Mac** 用 `fullweb-search` skill 跑（需登录态 + home-browser-control）。
- 三个 agent 走 magpie 的 GLM/GPT **非真 Opus**；但产出是搜出来、带证据 URL 的，采买前按每条 URL 复核当前信息。
