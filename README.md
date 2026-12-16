# dsh-interpreter

在 DSH 每条回答下方生成一个独立的「速览」摘要区块，提炼核心结论与要点，在不修改原文、不占用主对话上下文的前提下提升阅读效率。

Generates an independent "Condensed View" summary block below each DSH response, extracting core conclusions and key points to improve reading efficiency without modifying the original text or consuming main conversation context.

[中文](#中文) · [English](#english)

---

## 中文

### 功能概述

擅长执行任务的模型往往会在回答中包含大量推理过程、验证细节与交互寒暄，导致核心结论被拉长。`dsh-interpreter` 通过旁路调用，在每条回答正下方追加一段约原文三分之一长度的「速览」摘要，帮助用户先把握结论（能否实现、如何操作、注意事项），再按需核对原文细节。

### 核心特性

* **结论先行，保留精确项**：输出结论加最多 5 条要点；表格、代码块、命令行、文件路径、数字与报错信息保持原样，不做改写。
* **收起也先给结论**：不展开时折叠行就带上结论句（`› 速览 · 根因是……`），扫一眼就知道这条值不值得打开；展开后仍是完整要点。
* **旁路运行，零上下文侵入**：基于已落盘的回答发起独立调用，输出仅渲染于前端界面。不修改主模型的系统提示词与工具定义，不写入会话日志（Session Log），不影响长上下文与 Prefix 缓存。
* **独立模型路由**：摘要生成可指定与主对话不同的模型（例如主对话使用强编码模型，摘要侧选用表达与概括能力更强的模型），互不干扰。
* **原生样式融合**：排版、字号、代码块、表格与链接样式直接复用 DSH 主题变量，随宿主主题与字号设置同步变化；右下角实时显示本次摘要消耗的 Token 数量（悬停可查看输入含缓存命中、输出含思考的明细，以及这条是怎么生成的）。
* **入口只在有用时出现**：短回答、纯工具轮次、没有正文的轮次不再显示「› 速览」，省得点开只看到一句「这条没什么可压的」；判定在 Host 侧做，一次本地请求、不调模型。
* **一键带走**：速览右下角的复制按钮把整段 Markdown 原文放进剪贴板，粘贴到笔记、工单或聊天里不丢格式；点完图标本身变成一个勾，一秒多后自己变回来，不会多出一行字把 token 花费挤开。
* **长度随手调**：`⋯` 菜单里的「详略」两档快切，选完即按新档重写当前这块，其他块跟着改设置；两档各自缓存，来回切换不重复计费。
* **语言定下来**：速览默认跟原文同语言，也可用「跟随 / 中文 / 英文」固定一种，术语和命令照抄不译；首次生成与收紧那一轮都照办，三种选择各自缓存。
* **两种内置写法可对比**：「提示词」在「基准」和「角色版（实验）」之间切换。基准是一直以来的写法，自己改过的提示词就用在它上面。角色版按「半分钟读完」来写，提示词只管留什么（核对记录收成一句，原理只留核心概念，罗列只挑关键几项），版式由插件代码决定：先扫原文的标题结构，有 3 节以上就按原文顺序合并成 2–4 个带小标题的块，否则写成一句结论加几条要点；原文末尾在等读者做决定时，要求结论之后的第一块就写这件事，原文的问题照原样列出。生成后代码再查一遍排版（开头是不是结论句、块数对不对、小标题是不是「结论」「参考」这类分类名、一段或一条里有没有塞好几件事、一块里是不是碎成太多条、有没有「常用组合：」这种光秃秃的标签行），不合格就带着具体问题重写一次，第二遍用模型最轻的思考档位，两稿里排版问题少的胜出。基准不定版式，但原文末尾在问读者时，同样要求把问题照原样留下。两种各自缓存，同一条回答上来回切换只各花一次。
* **看得到怎么生成的**：生成完之后，`⋯` 菜单里的「复制生成过程」把这条速览的记录复制成 Markdown：预算、代码定的版式、每次调用的指令和查出的排版问题、各次 Token，被替换掉的初稿也附在后面。
* **英文按词算**：长度按显示宽度算（汉字算 1，字母和半角符号算半个），英文回答告诉模型的是「多少个词」，不会因为按字符数算而只剩一半的篇幅。
* **等得久时说出等了多久**：超过 10 秒还没回来，「整理中」后面显示「已等 45 秒」，慢和卡住分得清。
* **开关收进一个角落菜单**：区块右上角的 `⋯` 把「自动速览 / 详略 / 语言 / 提示词 / 模型」五行收进一个菜单，选完就关，界面上只留折起来的那一行。
* **插件自己的设置弹窗**：菜单最后一行「设置」在会话上方弹出「速览设置」小面板，背景压暗、会话位置不动；除自动速览范围外的全部可调项（模型、详略、语言、提示词及各项长度/限额参数）集中在一处改，有改动时点「保存」就地生效并变为置灰的「已保存」，Esc、右上角 × 或点背景关掉，不用去翻 YAML，也不用重启。

### 安装与使用

#### 1. 安装
支持 DSH `0.2.2-rc.3` 至 `0.3.x`（`engines.dsh`: `>=0.2.2-rc.3 <0.4.0-0`）。

* **插件市场（推荐）**：打开 DSH，前往「设置」→「插件」→「市场」，搜索 `dsh-interpreter`（或「速览」），安装后按提示重载页面。
* **手动安装**：在对应 Profile 的 `package.json` 中添加依赖并声明至 `dsh.profile.bundles`，随后重启 DSH：
  ```json
  {
    "dependencies": { "dsh-interpreter": "link:D:/path/to/dsh-interpreter" },
    "dsh": { "profile": { "bundles": ["dsh-interpreter"] } }
  }
  ```

#### 2. 首次配置与运行模式
插件安装后默认处于**手动模式**，不会自动触发调用产生费用：
1. 点击回答下方的「› 速览」展开区块，点区块右上角的 `⋯`，先在「模型」一行选好当前环境中可用的 `provider / model`。
2. 同一个菜单里就能调篇幅、语言和写法：需要控制长度时切「普通 / 详细」，想固定语言就切「跟随 / 中文 / 英文」，想对比两种内置写法就切「基准 / 角色版」。这些都是本机偏好，存进同一个 `config`。
3. 菜单最后一行「设置」打开「速览设置」弹窗，可直接调整基准提示词（支持一键恢复默认；角色版是内置的，只能查看）与各项参数，有改动时点「保存」就地生效（均为 live 字段，插件不重启），Esc、右上角 × 或点遮罩关掉弹窗。
4. 根据使用习惯切换运行模式（选择存进**当前 Profile 目录下**的 `cordis.patch.yml`，即其中 `- id: interpreter` 那一行的 `config`，由界面经 DSH 的配置接口写回。模型、模式、长度档位、语言、提示词与字数参数都是 DSH 的 live 字段，保存后就地生效，插件不重启，正在生成的速览不受影响）：

| 模式 | 行为说明 |
| :--- | :--- |
| `手动`（默认） | 不自动生成，仅在点击「› 速览」时触发请求。在「本会话」模式下切换到它，只把当前会话移出白名单，其他会话不受影响 |
| `本会话` | 仅对加入白名单的会话中，加入之后的新回答自动生成摘要 |
| `全部` | 开启之后符合长度条件的新回答自动生成摘要 |

自动模式只管**开启之后**新写出来的回答：翻开旧会话、或重启 DSH 之后，以前的回答仍然只是一行「› 速览」，点了才生成，不会一口气补跑整段历史；你中途停掉的回答也不会自动整理，点了才整理。同一时间最多 2 个改写在跑，其余排队。

### 参数配置

在**当前 Profile 目录下**的 `cordis.patch.yml` 里，通过 `- id: interpreter` 那一行的 `config` 字段调整参数（优先级：内置默认 < 该行 `config`；界面上的选择也写回这一行）。

日常调参不用改文件：块右上角 `⋯` → 「设置」里的「速览设置」弹窗覆盖了除自动速览范围（`mode` / `sessions`）外的全部调参项，保存就地生效。下表列出这些调参项的默认值与含义，完整字段见 [实现文档](docs/IMPLEMENTATION.md)。

> 注意：插件包里也有一个同名的 `cordis.patch.yml`，那只是安装时的初始值。界面第一次保存后，Profile 里的这一行会带上完整的 `config`（包括当时的 `minChars` 等），从此整份替代插件包里的初始值；之后要调参，请改 Profile 目录下的那份。


| 参数 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `minChars` | `400` | 触发摘要的最小字符数，短于该长度的回答将被跳过 |
| `maxChars` | `40000` | 触发摘要的最大字符数，超出该长度的回答将被跳过 |
| `ratio` | `0.35` | 摘要目标字数占原文长度的比例 |
| `capChars` | `900` | 速览自身的字数上限：按 `ratio` 换算出的目标超过它时，按它算（短回答仍至少留 150 字）。按显示宽度算，字母和半角符号算半个字；英文回答按 3 个字宽折 1 个词告诉模型 |
| `length` | `normal` | 长度档位：`normal`（普通）/ `detailed`（详细）。`detailed` 自带比例和上限（0.5 / 1600），覆盖 `ratio`、`capChars`；`normal` 用配置里的值 |
| `language` | `auto` | 速览语言：`auto`（跟随原文）/ `zh`（固定中文）/ `en`（固定英文）。固定后即使原文是另一种语言也照办 |
| `variant` | `baseline` | 内置写法：`baseline`（基准）/ `roles`（角色版，实验）。自定义的 `prompt` 只替换基准 |
| `temperature` | `0.3` | 摘要生成的采样温度 |
| `prompt` | 内置 | 自己写的改写指令，替换基准提示词。只有和内置提示词不同时才会存进这一行；早先版本存下的内置提示词原文会被认出来，按当前内置版本处理，下次保存时从这一行删掉 |
| `dailyTokenCap` | `0` | 自动模式每天最多花掉的 tokens（按本机自然日算，插件重启后清零；手动生成也计入当日用量），`0` 表示不限。到额度后只是不再自动整理，手动点「速览」不受限制 |

### 模型选择建议

摘要质量取决于模型的**信息重组与表达能力**，而非单纯的推理或编码能力。参考 [Artificial Analysis AA-PersonalityBench](https://artificialanalysis.ai/evaluations/aa-personalitybench/traits/metaphorical) 中的 `Metaphorical`、`Answer First`、`Bottom-Line Summary` 与 `Scannable` 等指标，建议采用「主对话负责精确执行，旁路模型负责结论提炼与高可读性表达」的组合方式。

### 费用与隐私说明

* **计费与缓存**：每次生成对应一次模型调用；若首次生成结果超出字数预算的 1.5 倍，或角色版的草稿没通过排版检查，插件会带着草稿自动再改一遍（界面显示的 Token 数为两次调用之和）；这一遍只是照指令改草稿，用模型提供的最轻思考档位跑。生成结果按「模型 + 会话 + 轮次序号 + 长度档位 + 语言 + 内置写法」缓存，重复展开不重复计费；换了模型、档位、语言或写法会重新生成，切回原来的组合时，之前的结果仍然有效。
* **自动模式费用护栏**：给 `dailyTokenCap` 设一个大于 0 的值后，插件会记下当天自己花掉的 Token 数（手动生成也算），累计花到额度后自动整理停下，在这一轮留下一行提示，点开可看用量并手动生成；手动点击不受额度限制，第二天自动恢复。计数只在内存里，重启 DSH 或插件后从零开始，所以它是防跑飞的刹车，不是精确账单。
* **数据边界**：除将当前轮次已生成的回答发送至用户所选的摘要模型接口外，不向任何第三方上传数据。

### 开发

```bash
npm test
```

测试用 Node 自带的 `node:test`，不装任何依赖：Host 端用模拟的会话日志和模型流驱动四个路由，Client 端测链接过滤和 Markdown 解析。

### 迭代计划 (Roadmap)

按优先级排列。

#### 近期：让结论先到
1. **速览里的代码块**：默认折叠，或仅保留第一条需要执行的命令。
2. **更靠前的位置**：若宿主提供回答顶部插槽，将结论置于回答上方；否则在回答完成时提供「跳到速览」提示。

#### 中期：降低理解成本
1. **模式分层**：全局默认模式移至设置弹窗，块内只保留「本会话自动速览」开关，明确每个控件的作用范围。
2. **首次引导**：未选模型时点击速览，直接弹出模型卡片并标注推荐项，选定后立即生成当前这一条。

#### 后续：扩展价值
1. **引用**：把速览引用到输入框继续追问（仅在用户主动操作时进入对话上下文）。
2. **要点溯源**：每条要点可跳转至原文对应段落，便于核对。
3. **缓存持久化**：生成结果落盘保存（仍不写入 Session Log），重启 DSH 后重复展开不再计费。
4. **质量反馈**：本地记录「有用 / 太长 / 漏了重点」等反馈，为预设调优提供依据。
5. **场景化预设 (Presets)**：将「提示词 + 摘要模型 + 目标长度」封装为预设，按任务类型（代码配置、概念解释、数据分析）匹配，支持 JSON 导入/导出并内置常用模板。

#### 待评估
* **多视角切换**（类比解析、场景化叙述、配合可视化技能生成图表等）：这类视角偏向「解释」而非「压缩」，需先明确产品定位再决定是否推进。
* **本轮变更摘要**：面向 agent 类会话，将整轮的工具调用纳入，汇总改动的文件、执行的命令以及需要用户决定的事项。

### 许可证

MIT

---

## English

### Overview

Models optimized for complex tasks often include extensive reasoning steps, verification logs, and conversational filler in their replies, burying the actual takeaway. `dsh-interpreter` makes a side-channel model call to append a concise "Condensed View" block (roughly one-third the original length) directly below each response. It lets you grasp the conclusion immediately—whether it works, how to do it, and what pitfalls to watch out for—while keeping the original response intact for verification.

### Key Features

* **Conclusion-First with Technical Fidelity**: Presents a bottom-line conclusion followed by up to five key bullet points. Tables, code blocks, CLI commands, file paths, numbers, and error strings are preserved verbatim.
* **The Takeaway Survives Folding**: The collapsed row already carries the one-sentence conclusion (`› 速览 · Root cause is …`), so a glance tells you whether opening it is worth it; expanding still shows the full bullets.
* **Non-Intrusive Side-Channel Execution**: Reads the finalized response from the session log and renders the output only in the UI. It never alters the main model's system prompt or tool definitions, adds no events to the session log, and preserves main context and prefix caching.
* **Independent Model Routing**: Use a dedicated model for summarization without affecting the main conversation's model selection.
* **Native UI Integration**: Typography, inline-code chips, tables, and link styles inherit directly from DSH theme tokens. A token counter in the bottom-right corner reports the exact cost of each rewrite (hover for input with cache hits, output with thinking, the total, and how the rewrite was made).
* **An Entry Only Where It Helps**: Short answers, tool-only turns, and turns without prose get no 「› 速览」 line, so clicking never lands on "nothing to condense"; the Host decides, with one local request and no model call.
* **Take It With You**: A copy button in the summary's bottom-right corner puts the whole Markdown on the clipboard, formatting intact for a note, an issue, or a chat message; the icon itself turns into a check for a moment and then back, so no text pushes the token count aside.
* **Length On Tap**: 「详略」 in the `⋯` menu switches tier in one click; the current block is rewritten at the new size and other blocks follow the setting. Each tier keeps its own cache, so switching back and forth costs nothing.
* **Language, Pinned**: the 速览 follows the answer's own language by default, or 「跟随 / 中文 / 英文」 pins one; terms and commands are copied verbatim, never translated. Both the first draft and the tightening pass obey it, and each choice keeps its own cache.
* **Two Built-In Prompts to Compare**: 「提示词」 switches between 「基准」 and 「角色版（实验）」. 基准 is the long-standing prompt, and a prompt you edit applies to it. 角色版 is written to be read in half a minute; its prompt decides only what to keep (a table of passed checks becomes one sentence, an explanation keeps only its core idea, long lists keep their key items), while the layout is decided in code: the plugin scans the answer's headings, and three or more sections become 2–4 headed blocks in the answer's own order, anything else one opening sentence and a few points; an answer that ends by asking the reader to decide gets that decision in the first block after the conclusion, with its questions listed verbatim. Code then checks the draft's layout (opening sentence first, the right number of blocks, no category words such as 「结论」 as headings, no line packing several points, no block shredded into too many items, no bare label line such as 「常用组合：」) and sends a faulty draft back once with what to fix, at the model's lightest reasoning effort; the draft with fewer faults wins. 基准 is told no layout, but an answer that ends by asking the reader gets the same instruction to keep those questions verbatim. Each keeps its own cache, so flipping between them on one answer costs one rewrite each.
* **See How It Was Made**: once a rewrite finishes, 「复制生成过程」 in the `⋯` menu copies its record as Markdown: the budget, the layout code decided, each call's instruction and the layout problems found, each call's tokens, and the first draft when a second call replaced it.
* **English Counted in Words**: length is measured by display width (a CJK character counts 1, a letter or half-width symbol half), and an English answer is told its budget in words, so it no longer gets half the room a character count would leave it.
* **Long Waits Say How Long**: after 10 seconds, 「整理中」 is followed by 「已等 45 秒」, so a slow rewrite can be told from a stuck one.
* **Switches in One Corner**: `⋯` at the block's top-right folds 自动速览 / 详略 / 语言 / 提示词 / 模型 into one menu that closes on a pick, leaving the folded row to carry the line on its own.
* **A Settings Dialog of Its Own**: the menu's last row, 「设置」, opens 「速览设置」 as a small panel over the conversation — the page behind dims and stays exactly where it was: every tuning option except the automation scope (model, tier, language, prompt, and all length/budget parameters) lives in one place. 「保存」 stays disabled until edited, lands in place without restarting, and turns into disabled 「已保存」 — no YAML to edit, and Esc, the × or a click on the backdrop closes it.

### Installation & Usage

#### 1. Install
Supports DSH `0.2.2-rc.3` through `0.3.x` (`engines.dsh`: `>=0.2.2-rc.3 <0.4.0-0`).

* **Plugin Market (Recommended)**: Go to Settings → Plugins → Market, search for `dsh-interpreter`, install, and reload the page.
* **Manual Installation**: Add the dependency to your profile's `package.json`, list it under `dsh.profile.bundles`, and restart DSH:
  ```json
  {
    "dependencies": { "dsh-interpreter": "link:D:/path/to/dsh-interpreter" },
    "dsh": { "profile": { "bundles": ["dsh-interpreter"] } }
  }
  ```

#### 2. Initial Setup & Modes
The plugin defaults to **Manual** mode so no calls are made automatically upon installation:
1. Click "› 速览" below a response, then `⋯` at its top-right, and pick an available `provider / model` from the 「模型」 row.
2. The same menu carries size, language and prompt: 「普通 / 详细」 for the tier, 「跟随 / 中文 / 英文」 to pin the language, and 「基准 / 角色版」 to compare the two built-in prompts; all are local preferences and land in the same `config`.
3. The menu's last row, 「设置」, opens the 「速览设置」 dialog to edit the 基准 prompt (with one-click restore default; 角色版 is built in and shown read-only) and tuning parameters. 「保存」 stays disabled until edited, writes changes in place (all live fields, no plugin restart), and turns into disabled 「已保存」; Esc, the × or a click on the dimmed backdrop closes the dialog.
4. Switch modes as needed (the choice lives in **the profile directory's** `cordis.patch.yml`, in the `config` of its `- id: interpreter` row, written back by the UI through DSH's config API. Model, mode, length tier, language, prompt and length bounds are DSH live fields: a save takes effect in place without restarting the plugin, so rewrites in progress are not interrupted):

| Mode | Behavior |
| :--- | :--- |
| `手动` (Manual, default) | Generates a summary only when clicked. Under This Session mode, choosing it only removes the current session from the allow-list |
| `本会话` (This Session) | Automatically summarizes new responses in allow-listed sessions, from the moment they were added |
| `全部` (All) | Automatically summarizes every eligible new response after it is switched on |

Automatic modes only cover answers written **after** they were switched on: opening an old session, or restarting DSH, leaves earlier answers as a folded 「› 速览」 line that waits for a click, so history is never rewritten in bulk. An answer you stopped midway is skipped too until you click. At most two rewrites run at once; the rest queue.

### Configuration

Parameters can be tuned in **the profile directory's** `cordis.patch.yml`, under `config` of its `- id: interpreter` row (precedence: built-in defaults < that row's `config`; UI choices are written back to the same row).

For day-to-day tuning there is no file to edit: the 「速览设置」 dialog behind `⋯` → 「设置」 covers every tuning parameter below (automation scope `mode` / `sessions` stays in the block's `⋯` menu), and a save lands in place. The table documents their defaults and meanings; see [IMPLEMENTATION.md](docs/IMPLEMENTATION.md) for the complete config schema.

> Note: the plugin package ships its own `cordis.patch.yml`; that file only seeds the first install. After the first save from the UI, the profile row carries the complete `config` (including the `minChars` and other values in force at the time) and replaces the package's values entirely, so tune the profile directory's copy from then on.


| Key | Default | Description |
| :--- | :--- | :--- |
| `minChars` | `400` | Minimum character count required to trigger summarization |
| `maxChars` | `40000` | Maximum character count eligible for summarization |
| `ratio` | `0.35` | Target summary length as a ratio of the original response |
| `capChars` | `900` | Ceiling on the summary's own length: when the ratio's share exceeds it, the ceiling wins (short answers still keep at least 150 characters). Measured by display width, a letter or half-width symbol counting half; an English answer is told it in words, at 3 width units a word |
| `length` | `normal` | Length tier: `normal` / `detailed`. `detailed` carries its own ratio and ceiling (0.5 / 1600) and overrides `ratio` and `capChars`; `normal` uses the configured values |
| `language` | `auto` | Language of the 速览: `auto` (follow the original) / `zh` (always Chinese) / `en` (always English); a fixed language wins even when the original is in another one |
| `variant` | `baseline` | Built-in prompt: `baseline` (基准) / `roles` (角色版, experimental). A custom `prompt` replaces `baseline` only |
| `temperature` | `0.3` | Sampling temperature for the rewrite call |
| `prompt` | Built-in | Your own rewrite instruction, replacing the 基准 prompt. It is written to the row only when it differs from the built-in; a verbatim copy of an earlier release's built-in prompt is recognised, treated as today's built-in, and dropped from the row on the next save |
| `dailyTokenCap` | `0` | Tokens automatic mode may spend per local day (`0` = no ceiling; the count resets when the plugin restarts and includes manual generations). Over it, automation stops but manual clicks still generate |

### Model Selection

Effective summarization relies on **explanatory clarity and information restructuring** rather than raw coding or reasoning capability. Referring to traits like `Metaphorical`, `Answer First`, `Bottom-Line Summary`, and `Scannable` on [AA-PersonalityBench by Artificial Analysis](https://artificialanalysis.ai/evaluations/aa-personalitybench/traits/metaphorical), we recommend pairing a task-focused model for the main dialogue with an expressive, conclusion-first model for the condensed view.

### Cost & Privacy

* **Billing & Caching**: Each rewrite is a standalone model call. If the initial draft exceeds 1.5× the target length budget, or a 角色版 draft fails the layout check, a second pass runs automatically on the draft (the displayed token usage reflects the sum of both calls); that pass only edits the draft by instruction, so it runs at the lightest reasoning effort the model offers. Results are cached by model, session, sequence number, length tier, language and built-in prompt; reopening a block is free, a new model, tier, language or prompt rewrites afresh, and switching back to a previous combination reuses its results.
* **Automatic-Mode Guard**: With `dailyTokenCap` above 0, the plugin counts the tokens its own rewrites spend today (manual generations included) and stops automatic rewriting at the ceiling, leaving one line in that turn that opens into the usage and a manual generate action. Manual clicks are never capped, and tomorrow starts afresh. The count lives in memory and restarts from zero with the plugin, so it is a runaway brake, not a bill.
* **Data Boundary**: No data is uploaded anywhere except sending the finalized turn response to your configured rewrite provider.

### Development

```bash
npm test
```

The suite runs on Node's built-in `node:test` with no dependencies: the Host routes are driven against a scripted session log and model stream, and the Client's link filter and Markdown reader are tested directly.

### Roadmap

Listed by priority.

#### Near Term: Put the Conclusion First
1. **Code Blocks in the Summary**: Fold them by default, or keep only the first command to run.
2. **Earlier Placement**: If the host exposes a slot above the answer, place the conclusion there; otherwise offer a "jump to summary" hint when the answer finishes.

#### Mid Term: Easier to Understand
1. **Layered Modes**: Move the global default mode to the settings dialog and keep only an "auto-summarize this session" toggle in the block, so the scope of each control is clear.
2. **First-Run Guidance**: When no model is selected, clicking the block opens the model card directly with recommended picks marked, then generates the current answer right after a pick.

#### Later: More Value per Summary
1. **Quote**: Quote the summary into the composer to follow up (it enters the conversation context only when you do this yourself).
2. **Traceable Points**: Each bullet links back to the paragraph of the original it came from, for quick verification.
3. **Persistent Cache**: Save results to disk (still outside the Session Log), so reopening after a DSH restart costs nothing.
4. **Quality Feedback**: Record local feedback such as "useful / too long / missed the point" to guide preset tuning.
5. **Scenario Presets**: Bundle "prompt + model + target length" into presets matched to task types (code/config, conceptual explanation, data analysis), with JSON import/export and curated built-in templates.

#### Under Consideration
* **Alternate Views** (analogy-based explanation, narrative walkthrough, visual diagrams): these lean toward *explaining* rather than *condensing*; the product's positioning needs settling before committing to them.
* **Turn Change Digest**: For agent sessions, cover the whole turn's tool calls and summarize the files changed, the commands run, and the decisions left to the user.

### License

MIT
