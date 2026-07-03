# SP-4b Bilibili Skill — 设计

> **中文翻译版**。权威版本为同名英文 `2026-06-07-SP-4b-bilibili-skill-design.md`（A2A，
> 依 `docs/RepoMem/persist/config.md` 语言策略，agent / writing-plans 消费英文版）。
> 本文件为 H2A 便于用户阅读；两版内容须保持同步（`translation_sync_policy: ask-after-persist-change`）。
> 状态：设计（brainstorming 产出，2026-06-07）。SP-4b 实施计划的权威范围。
> 模块：`Skill/crawl/bilibili-crawl/`（type=skill）。父会话：BilibiliCrawl SubOrche。实施者：SP4bImpler。
> 来自 SP-4b handoff §1 的已锁定跨 SP 边界在此复述，不重新争论。
> **结构镜像 = SP-3（知乎 Skill，⚫ 已完成并于 2026-06-07 合并）。** 复用，勿重造。

## 1. 目的与范围

给定 Bilibili 视频引用，通过**已冻结的 SP-4a 引擎**转写，并以 Markdown 保存到用户指定位置。当所选路径模糊时，在配置的输出根目录下将内容分类到子文件夹。SP-4b 是已冻结 SP-4a 引擎（`Engine/bilibili`）与共享 `jarvankb_common.LLMClient`（由 SP-3 落地并冻结）的**纯消费者**——既不编辑二者，也不持有任何 LLM 连接配置。

**范围内（v1）：**
- 视频引用（BV id / `bilibili.com` URL / av id）→ 从 SP-1 主动拉取 cookie → 构建
  `BilibiliCredential` → 调用已冻结 SP-4a 引擎 `transcribe(ref, credential=cred) -> BilibiliResult`，
  再 `result.render(RenderOptions(...))` → 保存 `rendered.main_markdown`（启用 `split_transcript` 时
  同时保存拆分后的 transcript 文件）。
- `save_path` 基于规则的模糊检测；模糊 → LLM 分类到 `output_root` 下的子文件夹。
- 可导入的 Python API + 薄 CLI，外加一份符合 agentskills.io 的 `SKILL.md`（见 §3）。

**范围外（禁止）：** 收藏轮询 / 任何 watcher 行为（SP-5b）；编辑 SP-4a 引擎
（`Engine/bilibili/`，已冻结——纯消费者）；重新实现 `Engine/common` 的 LLMClient（SP-3 已落地，
复用 `jarvankb-common`）；vault/Obsidian/GBrain/Thino 语义（SP-6/SP-7）；SP-1 推送
接线（已取消，仅拉取）；将真实 LLM 凭据写入仓库；知乎垂直域或任何非 Bilibili 的 SP；`git push`
/ merge-to-main / rebase（仅在 `feat/agentcrawl-bootstrap` 上本地提交）。

**已锁定的跨 SP 边界（遵守，不重新决定）：**
- Cookie = 主动 **PULL**，永不 push（SP-1 推送路径永久取消）。在内存中临时解密，
  永不持久化明文。
- **Cookie 域 = `bilibili.com`（无前导点）** —— 已于 2026-06-02 验证（`credentials.md §Bilibili`）。盒子中存有
  `SESSDATA` + `bili_jct`（无 `buvid3`）。`.bilibili.com` 返回空。（引擎 `interface.md §5`
  仍写 `.bilibili.com` —— 该行**已过时**；以 `credentials.md` 为准。）
- 引擎对公开视频**可无 cookie 运行**（元数据 + bcut ASR 无需 SESSDATA）；SESSDATA
  仅用于字幕优先路径。缺失/过期的 cookie **优雅降级**，非致命失败。
- 输出 = 可配置的**输出根目录，与 vault 无关**（无 GBrain frontmatter / Obsidian 分类 / Thino）。
- 与兄弟 SP-5b **自包含、可并行独立**；接受少量 cookie 拉取/保存重复；
  唯一共享件（LLMClient）已存在，直接消费，不重建。

## 2. Brainstorming 中确认的决策（2026-06-07）

| # | 决策 | 选择 |
|---|---|---|
| 1 | 打包形式 | 可导入 Python 包（`bilibili_crawl.save_bilibili` + `SaveResult`）+ 薄 CLI `bilibili-crawl`，带 `--json` **+ 一份 agentskills.io `SKILL.md`**（Claude Code = P0；同一文件供 Codex / OpenClaw / Hermes 复用）。镜像 SP-3。 |
| 2 | Cookie 拉取机制 | **HTTP `GET /get/:uuid` + 客户端解密**（纯 Python）—— 复用 SP-3 已验证的 `cookie.py` 例程（`legacy` + `aes-128-cbc-fixed`），以 `domain="bilibili.com"` 参数化。将 cookie 字典映射为 `BilibiliCredential`。 |
| 3 | vague_path 分类体系 + 保存路径 | 镜像 SP-3：**`save_path` 参数 + 基于规则的模糊性**（`.md` = 显式；目录 / `output_root` / None/空 = 模糊）。模糊 → **推断已有子文件夹，否则提议新建**。交互式询问由调用方 agent 负责，非 skill 职责。 |
| 4 | 分类输入（视频） | **`metadata.title` + `summary_markdown` 前导片段**（BN 的 AI 笔记 = 最密集、噪声最低的主题信号）。`summary_markdown` 为尽力而为，可能为 `None` → **回退到 `transcript.full_text` 前导片段**。前导长度由 `classify_snippet_chars` 限制（默认 240），复用 SP-3 的 markdown 噪声剥离器。 |
| 5 | RenderOptions 默认值（保存笔记形态） | **单文件**：`include_transcript=True, include_timestamps=False, split_transcript=False` → frontmatter + AI 摘要 + 可读（合并、无时间戳）内联 transcript。**可在 `config.yaml` 中覆盖**（`render:` 块）；将 `split_transcript: true` 切换为两文件渐进披露形态，通过 `SaveResult.transcript_path` 暴露。 |

## 3. 多 Agent 打包面（镜像 SP-3 §3）

Claude Code / OpenAI Codex CLI / OpenClaw / Hermes Agent 均实现**同一开放的 agentskills.io
`SKILL.md` 标准**——一份合规文件即可在四个运行时复用（跨会话记忆
`agentskills-skill-md-standard`）。无需按运行时格式分叉。

| 层 | 产物 | 服务对象 |
|---|---|---|
| 通用基底 | 可导入 `bilibili_crawl` 包 + 薄 CLI `bilibili-crawl`，带 `--json` 结构化输出 | Hermes（`import` / `subprocess`）、脚本化客户端、Codex、OpenClaw |
| Agent skill 描述符 | **一份** agentskills.io `SKILL.md`（frontmatter `name`/`description`/`version`/`license`/`tags`；正文驱动 CLI） | Claude Code（P0）、Codex、OpenClaw、Hermes —— 同一文件 |
| 发现契约 | `docs/sendbox/toAgent/handoff.md` 中的 SP-4b 条目（CLI/import I/O）——经 Step-8 HITL 合并推广 | 任意调用方 agent |

**跨运行时复用的 SKILL.md 约定：**
- `description` 使用 **「Use when …」** 风格（各运行时自动触发匹配最佳）；明确*不*用于
  非 Bilibili URL 或文章/文本抓取（引导 agent 远离知乎 skill 的领域）。
- `tags` 小写连字符（如 `bilibili`、`video`、`transcription`、`markdown`、`knowledge-base`）。
- 运行时私有字段放在 `metadata.<runtime>` 命名空间（其他运行时忽略）：
  - `metadata.hermes.required_environment_variables`：LLM `api_key_env`（用于 vague-path 分类）+
    cookie-manager 解密密码环境变量。
  - `metadata.openclaw.requires.bins` / `install`：声明 `bilibili-crawl` 控制台脚本 / pip 安装。

**部署是同步问题，不是格式问题。** 薄脚本 `scripts/sync-skill.sh` 将唯一
`SKILL.md` 目录符号链接/复制到 `~/.claude/skills/`、`~/.codex/skills/`、`~/.openclaw/skills/`、`~/.hermes/skills/` ——
单一来源，多部署目标。v1 附带该脚本；是否运行由用户决定。（镜像 SP-3 的脚本。）

## 4. 模块结构

```
Skill/crawl/bilibili-crawl/
├── SKILL.md                      # 单一 agentskills.io 描述符（驱动 CLI）
├── pyproject.toml                # dist=bilibili-crawl；script: bilibili-crawl = bilibili_crawl.cli:main
├── config.example.yaml           # output_root / cookie 源 / llm profile / render 默认值 / snippet 上限
├── scripts/sync-skill.sh         # 将 SKILL.md 部署到四个运行时 skill 目录（镜像 SP-3）
├── src/bilibili_crawl/
│   ├── __init__.py               # 公开 API 导出：save_bilibili, SaveResult
│   ├── api.py                    # save_bilibili(...) -> SaveResult（可导入核心）
│   ├── cli.py                    # argparse 薄壳 → api；--out/--json/--profile/--config
│   ├── cookie.py                 # SP-1 拉取（domain=bilibili.com）+ 解密 + 构建 BilibiliCredential；仅内存
│   ├── classify.py               # 模糊检测 + LLM 分类到子文件夹（title + summary/transcript 前导）
│   ├── config.py                 # 加载模块配置（output_root、cookie 源、llm profile、render、snippet 上限）
│   └── saver.py                  # 解析路径 + 写入主文件（+ transcript）Markdown
├── docs/                         # interface.md（在此冻结）、architecture.md、RepoMem/、superpowers/
└── tests/                        # 单元测试（mock 引擎 / LLMClient / cookie 服务）
```

## 5. 数据流

```
save_bilibili(ref, save_path=None, *, profile=None, config_path=None)
  │
  ├─ 加载配置（output_root、cookie 源、llm profile、render 默认值、classify_snippet_chars）
  ├─ cred = cookie.build_credential(cookie.pull(cfg.cookie, domain="bilibili.com"))
  │       pull: GET {base_url}/get/{uuid} → {encrypted, crypto_type} → 解密 → cookie_data["bilibili.com"]
  │       build_credential: 存在 SESSDATA → BilibiliCredential(sessdata, bili_jct?, buvid3?)；否则 None
  │       cookie 失败（不可达 / 解密失败 / 无 SESSDATA）为**非致命** → 警告，cred=None  [优雅降级]
  ├─ result = transcribe(ref, credential=cred)            [已冻结 SP-4a 引擎]
  │       → BilibiliResult（失败时抛出 BilibiliEngineError 子类 → 向上层暴露）
  ├─ 解析目标路径：
  │     save_path 指向 .md 文件        → 显式写入，原样路径
  │     save_path 为目录 / == output_root / None/空 → 模糊：
  │         classify.classify(result, output_root, client, snippet_chars) →
  │             列出已有子目录 + (title, summary|transcript 前导) → LLMClient.complete(...)
  │             → 选择已有子文件夹 OR 提议新的小写连字符子文件夹名
  │         target = <output_root>/<category>/<slug(title)>.md
  ├─ rendered = result.render(RenderOptions(include_transcript, include_timestamps, split_transcript, slug))
  ├─ saver.write(target, rendered.main_markdown)
  │       split_transcript=True → 同时写入 <target 去掉 .md>.transcript.md = rendered.transcript_markdown
  └─ SaveResult{path, transcript_path, title, ref, transcript_source, category, was_vague, proposed_new}
```

## 6. 组件

### 6.1 `api.save_bilibili`（可导入核心）
```python
@dataclass
class SaveResult:
    path: str                  # absolute path of the main file written
    transcript_path: str | None # absolute path of the split transcript file; None unless split_transcript
    title: str
    ref: str                   # original request ref (BV / URL / av)
    transcript_source: str     # "subtitle" | "asr"
    category: str | None       # subfolder chosen by classification; None for explicit-path writes
    was_vague: bool            # True if vague-path classification ran
    proposed_new: bool         # True if classification proposed a brand-new subfolder

def save_bilibili(ref: str, save_path: str | None = None, *,
                  profile: str | None = None, config_path: str | None = None) -> SaveResult: ...
```
编排 config → cookie 拉取 + credential 构建 → 引擎转写 → render → 路径解析 → 写入。
向上传播 `BilibiliEngineError` 子类（无哨兵值）。引擎的纯消费者；永不编辑引擎。
Render 选项来自配置（决策 #5）—— v1 无每调用 render 旋钮（YAGNI）。

### 6.2 `cli`（薄 CLI）
```
bilibili-crawl <ref> [--out PATH] [--json] [--profile NAME] [--config PATH]
```
- `--out` → `save_path`；省略 → 模糊（在 `output_root` 下分类）。
- `--json` → 以 JSON 打印 `SaveResult`（供任意 agent 机器可读）；否则人类可读摘要。
- `console_scripts` 入口 `bilibili-crawl = bilibili_crawl.cli:main`（镜像 `bilibili` 引擎 CLI）。

### 6.3 `cookie`（SP-1 主动拉取 + 解密 + credential 构建）
- `pull(source, domain="bilibili.com") -> dict[str, str]`：`GET {base_url}/get/{uuid}` → `{encrypted,
  crypto_type}` → 解密 → `cookie_data["bilibili.com"]` → `{name: value}`。**逐字复用 SP-3
  例程**（`the_key = md5(f"{uuid}-{password}").hexdigest()[:16]`；`legacy` = OpenSSL `Salted__` +
  EVP_BytesToKey(MD5) → AES-256-CBC；`aes-128-cbc-fixed` = 16 字节 key + 零 IV）；仅默认 `domain`
  不同。明文 cookie **仅在内存中**，永不持久化。
- `build_credential(cookies) -> BilibiliCredential | None`：存在 `SESSDATA` →
  `BilibiliCredential(sessdata=cookies["SESSDATA"], bili_jct=cookies.get("bili_jct"),
  buvid3=cookies.get("buvid3"))`；缺失 → `None`（匿名 / 公开视频路径）。
- 模块本地（不在 `Engine/common`）；与 SP-5b 的少量重复可接受（handoff §1）。解密
  例程为 SP-3 已全局推广的**跨 SP 可复用模式**（`credentials.md`）；SP-4b
  唯一新经验是 `domain=bilibili.com` + SESSDATA→credential 映射。

### 6.4 `classify`（vague_path）
- `is_vague(save_path, output_root) -> bool`：模糊当且仅当 `save_path` 为 None/空，或等于 `output_root`，
  或为目录 / 无 `.md` 文件名组件。显式当且仅当指定 `.md` 文件。（SP-3 逻辑逐字复用。）
- `classify(result, output_root, client, *, snippet_chars=240) -> Category`：列出 `output_root` 的直接子目录；
  通过 SP-3 markdown 噪声剥离器（上限 `snippet_chars`）从 **`result.summary_markdown`（回退
  `result.transcript.full_text`）** 构建分类前导；向 `LLMClient.complete(...)` 提供已有子文件夹名 +
  `result.metadata.title` + 前导；指示返回一个已有子文件夹 OR 提议新的小写连字符名。返回 `{name, is_new}`
  （`is_new` 以文件系统为准，非模型标志）。写入时创建新子文件夹。
- 文件名 = slug 化的 `result.metadata.title`（+ `.md`）；冲突 → 数字后缀。
- LLM 提示与解析在此模块，便于单元测试注入 mock `LLMClient`。复用 SP-3 的 `_lead_text`、
  `existing_subfolders`、`_parse`、`Category`、`slugify` 形态。

### 6.5 `config`（模块配置加载器）
- 加载 `config.yaml`（默认；可通过 `--config` / `config_path` 覆盖）；schema 见 `config.example.yaml`：
  - `output_root`：模糊路径写入的基目录。
  - `cookie`：`{base_url, uuid, password_env}` —— 密码从环境变量读取（`.env`），不入仓库。
  - `llm`：`{profile}` —— 使用 `config/llm.yaml` 的哪个 profile（默认 `mimo-v2.5-pro`，已配置）。
  - `render`：`{include_transcript, include_timestamps, split_transcript}` —— 笔记形态默认值（决策 #5）。
  - `classify_snippet_chars`：int（默认 240）。
- 将 `~` 与相对路径解析到文档化的基路径。
- **Profile 优先级：** 显式传入的 `--profile` 标志 / `save_bilibili(profile=...)` 参数
  覆盖 `config.llm.profile`；否则使用 `config.llm.profile`（否则 `"default"`）。
- **引擎配置不在此：** SP-4a 引擎通过 `transcribe()` / `BilibiliEngine.from_config()` 读取自有
  `config/bilibili-engine.yaml`。SP-4b 依赖该配置已就绪（BN 可达），但不重复引擎参数。

### 6.6 `saver`（路径解析 + 写入）
- `is_vague`（与 classify 共享）、`slugify`、`resolve_target(save_path, output_root, category, title)`、
  `write(target, markdown) -> Path`。对 `split_transcript`：同时写入
  `<target stem>.transcript.md`（来自 `rendered.transcript_markdown`），返回两条路径。冲突 →
  主文件名数字后缀（transcript 文件跟随同一 stem）。

## 7. 接口契约（冻结于 `docs/interface.md`）

```python
from bilibili_crawl import save_bilibili, SaveResult
r = save_bilibili("BV1xx...", save_path="~/KB/bilibili")          # vague → classify
r = save_bilibili("https://www.bilibili.com/video/BV1xx...",
                  save_path="~/KB/tech/note.md")                  # explicit → verbatim
```
```
bilibili-crawl <ref> [--out PATH] [--json] [--profile NAME] [--config PATH]
```
`SaveResult` 字段见 §6.1。引擎契约逐字消费自 `Engine/bilibili/docs/interface.md` §3–§5。
支持的引用遵循引擎：BV id / `bilibili.com` URL / av id。

## 8. 错误处理

| 条件 | 行为 |
|---|---|
| 引擎完全失败 | `BilibiliEngineError` 子类（`InvalidVideoRef` / `TranscriptionFailed` / `TranscriptionTimeout`）向上传播；CLI 打印诊断信息，非零退出 |
| **BiliNote 不可达** | `BiliNoteUnavailable` 向上传播（Stage-3 / live-smoke 门禁）；CLI 使用独立退出码 |
| Cookie 服务不可达 / 解密失败 / 无 SESSDATA | **非致命** —— 警告，以 `credential=None` 继续（引擎可无 cookie 处理公开视频）。永不导致保存崩溃。 |
| 模糊路径下 LLM 不可用 | 分类错误向上暴露；显式（非模糊）路径不受影响。**无凭据门禁** —— `mimo-v2.5-pro` 已配置。 |
| 路径冲突 | 主文件名数字后缀（transcript 文件跟随同一 stem） |
| 模糊但 `output_root` 未设置 | 任何网络调用前的配置错误 |

## 9. 测试策略（TDD，subagent 驱动）

单元测试 mock 引擎（`transcribe`）、`LLMClient` 与 cookie HTTP 服务 —— **无需真实凭据**：
- `is_vague` 规则矩阵（文件 vs 目录 vs 根 vs None vs 非 .md）。
- `classify` —— 使用 mock `LLMClient` 测试选择已有与提议新建；**有 summary 路径 AND
  summary 为 None 时回退到 transcript 前导**。
- `cookie` 解密 —— 两种 `crypto_type` 对照已知向量（复用 SP-3 fixture 往返）；
  `build_credential` 映射（存在 SESSDATA → credential；bili_jct 存在、buvid3 缺失；SESSDATA 缺失
  → None）。
- 路径解析 + 文件名 slug + 冲突后缀；**单文件 vs `split_transcript` 双文件写入**。
- render 集成：mock `BilibiliResult` → `render()` → 保存（单文件 + 拆分）。
- `cli --json` 形态；引擎 / BN 不可用 / 配置错误的退出码。
- **优雅降级**：cookie 拉取抛出 → `credential=None`，引擎仍调用一次。

## 10. 验证（handoff §3.D）—— 无 LLM 凭据门禁；仅 BN-up 门禁

- `verification-before-completion`：完整单元测试套件 + lint/类型检查 + **离线 smoke**（显式路径：一个
  ref → mock 或真实引擎接缝 → 保存）+ mock LLM 的模糊路径。
- **Live smoke**：真实 Bilibili 视频 → 引擎 `transcribe` → 保存（显式路径）**以及**通过真实 `mimo-v2.5-pro`
  profile 的 vague_path 分类。需要 BN 在线 —— 容器 `jarvankb-bilinote` 位于
  `127.0.0.1:3015`（`TRANSCRIBER_TYPE=bcut`，provider `mimo-v2.5-pro`）。若 smoke 时 BN 离线 →
  **门禁**（Dashboard 行 + `from-sp4bimpler-blocker-bn-down.md` 发往 `toBilibiliCrawlOrche/`），
  非设计阻塞项。**无 LLM 凭据门禁**（mimo 已配置 —— 直接复用）。

## 11. 自隔离 / 单元边界

每个模块文件单一职责、类型化接口、可独立测试：`cookie`（拉取 + 解密 +
credential 构建）、`classify`（模糊 + LLM 分类）、`saver`（路径 + 写入，单文件/拆分）、`config`
（加载）、`api`（编排）、`cli`（适配）。`LLMClient` 与 SP-4a 引擎为已冻结的上游组件，
逐字消费。任何文件不得侵入其他模块内部实现。
