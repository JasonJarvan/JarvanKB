# SP-3 知乎 Skill — 设计

> **中文翻译版**。权威版本为同名英文 `2026-06-02-SP-3-zhihu-skill-design.md`（A2A，
> 依 `docs/RepoMem/persist/config.md` 语言策略，agent / writing-plans 消费英文版）。
> 本文件为 H2A 便于用户阅读；两版内容须保持同步（`translation_sync_policy: ask-after-persist-change`）。
> 状态：设计（brainstorming 产出）。SP-3 实施计划的权威范围。
> 模块：`Skill/crawl/zhihu-crawl/`（type=skill）。父会话：ZhihuCrawl SubOrche。实施者：SP3Impler。
> 来自 SP-3 handoff §1 的已锁定跨 SP 边界在此复述，不重新争论。

## 1. 目的与范围

给定知乎 URL，通过**已冻结的 SP-2 引擎**抓取内容，并以 Markdown 保存到用户指定位置。当所选路径模糊时，在配置的输出根目录下将内容分类到子文件夹。SP-3 也是共享 `LLMClient` 的**首个真实消费者**，因此落地真实的 `litellm` 实现体并冻结，供 SP-6 复用。

**范围内（v1）：**
- URL → 从 SP-1 主动拉取 cookie → 调用已冻结 SP-2 `fetch()` → `to_markdown()` → 保存。
- `save_path` 基于规则的模糊检测；模糊 → LLM 分类到子文件夹。
- `Engine/common` 中的真实 `LLMClient` 实现体（litellm），可导入（见 §7），冻结并文档化。
- 可导入的 Python API + 薄 CLI，外加一份符合 agentskills.io 的 `SKILL.md`（见 §3）。

**范围外（禁止）：** vault/Obsidian/GBrain/Thino 语义（SP-6/SP-7）；收藏轮询（SP-5a）；
v1.1 评论全树；编辑 SP-2 引擎（`Engine/zhihu/`，已冻结——纯消费者）；SP-1 推送
接线（已取消，仅拉取）；将真实 LLM 凭据写入仓库；`git push` / merge-to-main /
rebase（仅在 `feat/agentcrawl-bootstrap` 上本地提交）。

**已锁定的跨 SP 边界（遵守，不重新决定）：**
- Cookie = 主动 **PULL**，永不 push（SP-1 推送路径永久取消）。
- 输出 = 可配置的**输出根目录，与 vault 无关**（无 GBrain frontmatter / Obsidian 分类 / Thino）。
- 与兄弟 SP-5a **自包含、可并行独立**；接受少量 cookie 拉取/保存重复；
  SP-3 拥有的唯一共享件是 `LLMClient`。

## 2. Brainstorming 中确认的决策（2026-06-02）

| # | 决策 | 选择 |
|---|---|---|
| 1 | 打包形式 | 可导入 Python 包 + 薄 CLI（通用基底）**+ 一份 agentskills.io `SKILL.md`**（Claude Code = P0；同一文件供 Codex / OpenClaw / Hermes 复用） |
| 2 | vague_path 分类体系 | **从输出根下已有子文件夹推断**；无合适项时提议新子文件夹名 |
| 3 | 保存路径交互 | **`save_path` 参数 + 基于规则的模糊性**；交互式询问由调用方 agent 负责，非 skill 职责 |
| 4 | Cookie 拉取机制 | **HTTP `GET /get/:uuid` + 客户端解密**（纯 Python、自包含；支持 `legacy` + `aes-128-cbc-fixed`） |
| 5 | LLMClient 配置路径 | **`<root>/config/llm.yaml`**（共享资源；`.example` 已存在） |
| 6 | Engine/common 打包 | **添加 `pyproject.toml`**，使 `LLMClient` 真正可导入，与按模块 pip 包约定一致（Engine/zhihu、Engine/bilibili） |

## 3. 多 Agent 打包面

依据用户调研（2026-06-02）：Claude Code / OpenAI Codex CLI / OpenClaw / Hermes Agent 均实现
**同一开放的 agentskills.io `SKILL.md` 标准**——一份合规文件即可在四个运行时复用；无需格式分叉。
（记录在跨会话记忆 `agentskills-skill-md-standard`。）

| 层 | 产物 | 服务对象 |
|---|---|---|
| 通用基底 | 可导入 `zhihu_crawl` 包 + 薄 CLI `zhihu-crawl`，带 `--json` 结构化输出 | Hermes（pip 安装 Python：`import` / `subprocess`）、脚本化客户端、Codex、OpenClaw |
| Agent skill 描述符 | **一份** agentskills.io `SKILL.md`（frontmatter `name`/`description`/`version`/`license`/`tags`；正文驱动 CLI） | Claude Code（P0）、Codex、OpenClaw、Hermes —— 同一文件 |
| 发现契约 | `docs/sendbox/toAgent/handoff.md` 中的 SP-3 条目（CLI/import I/O）——经 Step-8 HITL 合并推广 | 任意调用方 agent |

**跨运行时复用的 SKILL.md 约定：**
- `description` 使用 **「Use when …」** 风格（各运行时自动触发匹配最佳）。
- `tags` 小写连字符（如 `zhihu`、`crawl`、`markdown`、`knowledge-base`）。
- 运行时私有字段放在 `metadata.<runtime>` 命名空间（其他运行时忽略）：
  - `metadata.hermes.required_environment_variables`：`ANTHROPIC_API_KEY` / `DASHSCOPE_API_KEY`（LLM）+ cookie-manager 连接变量。
  - `metadata.openclaw.requires.bins` / `install`：声明 `zhihu-crawl` 控制台脚本 / pip 安装。
- 运行时 hook/插件（Claude Code `plugin.json`、settings）不属于 SKILL.md —— 此处不在范围。

**部署是同步问题，不是格式问题。** 薄脚本 `scripts/sync-skill.sh`（或 `make
install-skill`）将唯一 `SKILL.md` 目录符号链接/复制到 `~/.claude/skills/`、`~/.codex/skills/`、
`~/.openclaw/skills/`、`~/.hermes/skills/` —— 单一来源，多部署目标。v1 附带该脚本；
是否运行由用户决定。

## 4. 模块结构

```
Skill/crawl/zhihu-crawl/
├── SKILL.md                      # 单一 agentskills.io 描述符（驱动 CLI）
├── pyproject.toml                # dist=zhihu-crawl；script: zhihu-crawl = zhihu_crawl.cli:main
├── config.example.yaml           # output_root / cookie 源 / llm profile 引用（真实 → config/，gitignore）
├── scripts/sync-skill.sh         # 将 SKILL.md 部署到四个运行时 skill 目录
├── src/zhihu_crawl/
│   ├── __init__.py               # 公开 API 导出：save_zhihu, SaveResult
│   ├── api.py                    # save_zhihu(...) -> SaveResult（可导入核心）
│   ├── cli.py                    # argparse 薄壳 → api；--out/--json/--comments/--profile
│   ├── cookie.py                 # SP-1 拉取：GET /get/:uuid + 解密（legacy + aes-128-cbc-fixed）；仅内存
│   ├── classify.py               # 模糊检测 + LLM 分类到子文件夹（推断已有 + 提议新建）
│   ├── config.py                 # 加载模块配置（output_root、cookie 源、llm profile）
│   └── saver.py                  # 解析路径 + 写入 Markdown
├── docs/                         # interface.md（在此冻结）、architecture.md、RepoMem/、superpowers/
└── tests/                        # 单元测试，mock 引擎 / LLMClient / cookie 服务
```

## 5. 数据流

```
save_zhihu(url, save_path=None, *, with_comments=False, comment_limit=None, profile="default")
  │
  ├─ 加载配置（output_root、cookie 源、llm profile）
  ├─ cookie.pull()  ── GET {base_url}/get/{uuid} → {encrypted, crypto_type} → 解密 → cookie_data[".zhihu.com"]
  │                     → {name: value} 字典  （明文 cookie 仅驻内存，永不落盘）
  ├─ fetch(url, cookies=cookie_dict, with_comments=..., comment_limit=...)   [已冻结 SP-2 引擎]
  │     → FetchResult          （完全失败时抛出 ZhihuFetchError → 向上层暴露）
  ├─ md = result.to_markdown()  （引擎已输出 YAML frontmatter，含 source: zhihu）
  ├─ 解析目标路径：
  │     save_path 指向 .md 文件（或已有文件）  → 显式写入，原样
  │     save_path 为目录 / == output_root / None/空    → 模糊（VAGUE）：
  │         classify.classify(result, output_root) →
  │             列出 output_root 下现有子目录 + (title, type, snippet) → LLMClient.complete(...)
  │             → 选择已有子文件夹 OR 提议新子文件夹名（slug 化）
  │         target = <output_root>/<category>/<slug(title)>.md
  └─ saver.write(target, md) → SaveResult{path, category, was_vague, title, type, url}
```

## 6. 组件

### 6.1 `api.save_zhihu`（可导入核心）
```python
@dataclass
class SaveResult:
    path: str            # 写入的绝对路径
    title: str
    type: str            # answer | article | question
    url: str
    category: str | None # 分类选定的子文件夹；显式路径写入时为 None
    was_vague: bool       # 若执行了模糊路径分类则为 True
    proposed_new: bool    # 若分类提议了全新子文件夹则为 True

def save_zhihu(url: str, save_path: str | None = None, *,
               with_comments: bool = False, comment_limit: int | None = None,
               profile: str = "default", config_path: str | None = None) -> SaveResult: ...
```
编排：配置 → cookie 拉取 → 引擎抓取 → markdown → 路径解析 → 写入。向上传播
`ZhihuFetchError`（无哨兵值）。纯消费引擎，永不修改引擎。

### 6.2 `cli`（薄 CLI）
```
zhihu-crawl <url> [--out PATH] [--comments] [--comment-limit N]
                  [--json] [--profile NAME] [--config PATH]
```
- `--out` → `save_path`；省略 → 模糊（在 output_root 下分类）。
- `--json` → 打印 `SaveResult` 为 JSON（任意 agent 可读）；否则人类可读摘要。
- 成功退出码 0；`ZhihuFetchError` / 配置 / cookie 错误时非零 + stderr 消息。
- `console_scripts` 入口 `zhihu-crawl = zhihu_crawl.cli:main`（与 `zhihu` 引擎 CLI 镜像）。

### 6.3 `cookie`（SP-1 主动拉取 + 解密）
- `pull(source) -> dict[str, str]`：`GET {base_url}/get/{uuid}` → `{encrypted, crypto_type}`。
- 按 `crypto_type` 解密（遵从存储返回的类型）：
  - 密钥派生（两种模式通用）：`the_key = md5(f"{uuid}-{password}").hexdigest()[:16]`。
  - `legacy`（默认）：CryptoJS 口令信封 —— base64 → `b"Salted__" + 8-byte salt + ct`；
    以 `the_key` 为口令，经 OpenSSL **EVP_BytesToKey**（迭代 MD5）派生 key(32)+iv(16)；
    AES-256-CBC + PKCS7 去填充。
  - `aes-128-cbc-fixed`：key = `the_key` 前 16 UTF-8 字节，IV = 16 零字节，AES-128-CBC + PKCS7，
    裸 base64（无 `Salted__`）。
- 内层明文 JSON `{cookie_data, local_storage_data, update_time}`；取 `cookie_data[".zhihu.com"]`
  （cookie 对象数组）→ `{name: value}`。关注键：`z_c0`、`d_c0`、`__zse_ck`。
- **明文 cookie 仅短暂驻内存；永不持久化到磁盘。**
- 加密用纯 Python AES 库（`pycryptodome`）；`EVP_BytesToKey` 本地实现（小 MD5 循环）。
- 模块内局部（不在 `Engine/common`）；与 SP-5a 的少量重复可接受（handoff §1）。解密
  例程为**跨 SP 可复用模式** → Step-8 合并将*经验*（非代码）提升到全局。

### 6.4 `classify`（vague_path）
- `is_vague(save_path, output_root) -> bool`：模糊当且仅当 `save_path` 为 None/空，或等于 `output_root`，
  或为目录 / 无 `.md` 文件名成分。显式当且仅当指定了 `.md` 文件。
- `classify(result, output_root, client) -> Category`：列出 `output_root` 的直接子目录；向
  `LLMClient.complete(...)` 提供已有子文件夹名 + `result.title` + `result.type` +
  内容片段；指示返回一个已有子文件夹 OR 提议新的小写连字符子文件夹名。返回 `{name, is_new}`。写入时创建新子文件夹。
- 文件名 = slug 化 `result.title`（+ `.md`）；冲突 → 数字后缀。
- LLM 提示与解析在此模块，便于单元测试注入 mock `LLMClient`。

### 6.5 `config`（模块配置加载器）
- 加载 `config.yaml`（默认；可通过 `--config` / `config_path` 覆盖）；schema 见 `config.example.yaml`：
  - `output_root`：模糊路径写入的基目录。
  - `cookie`：`{base_url, uuid, password_env}` —— 口令从环境变量（`.env`）读取，不入库。
  - `llm`：`{profile}` —— 使用 `config/llm.yaml` 的哪个 profile（默认 `default`）。
- 将 `~` 与相对路径解析到文档化的基路径。
- **Profile 优先级：** 显式给出的 `--profile` 标志 / `save_zhihu(profile=...)` 参数
  覆盖 `config.llm.profile`；否则使用 `config.llm.profile`（否则 `"default"`）。

## 7. LLMClient 真实实现体（Engine/common —— 由 SP-3 落地并冻结）

**打包（决策 #6）：** 添加 `Engine/common/pyproject.toml`（dist `jarvankb-common`），`src` 布局
包 `jarvankb_common`，使 `pip install -e Engine/common` 后
`from jarvankb_common.llm_client import LLMClient` 可用。将当前松散的 `Engine/common/src/{__init__,llm_client}.py`
重组到 `src/jarvankb_common/`。更新 `Engine/common/docs/interface.md` 的 import 行并标记
**「真实实现于 SP-3 落地」**，以便 SP-6 继承可用 import 而不重做。确切 dist/import
名在 writing-plans 时确认（提议：`jarvankb-common` / `jarvankb_common`）。

**配置加载器**（`jarvankb_common/config.py`）：读取 `<root>/config/llm.yaml`
（`profiles{model, api_key_env, api_base_env?}` + `active: [...]`）。某 profile *可用* 当且仅当其
`api_key_env` 为空（无需 key，如 ollama）OR `os.environ[api_key_env]` 非空。

**实现体**（签名已冻结，不变）：
- `__init__(profile="default")`：解析请求的 profile；不可用时按 `active`
  顺序回退到第一个可用 profile。
- `complete(messages, **kwargs) -> str`：`litellm.completion(model, messages, api_key, api_base?, **kwargs)`
  → `.choices[0].message.content`。提供商错误时回退到下一个可用 `active` profile；全部耗尽则抛出。
- `stream(messages, **kwargs) -> Iterator[str]`：`litellm.completion(..., stream=True)`；yield
  `chunk.choices[0].delta.content`（跳过空块）。
- `to_opencode()`：保持 `NotImplementedError("opencode integration planned for v1.x")`。

`litellm` 为 `jarvankb-common` 的依赖（非 SP-3 直接依赖）。仓库中无真实凭据；
`config/llm.yaml.example`（已存在，默认 `claude-opus-4-7`，回退 `dashscope/qwen-max`）为
模板；真实 key 放在 `.env`。

## 8. 接口契约（冻结进 `docs/interface.md`）

```python
from zhihu_crawl import save_zhihu, SaveResult
r = save_zhihu("https://www.zhihu.com/question/1/answer/2", save_path="~/KB")  # 模糊 → 分类
r = save_zhihu(url, save_path="~/KB/tech/note.md")                            # 显式 → 原样
```
```
zhihu-crawl <url> [--out PATH] [--comments] [--comment-limit N] [--json] [--profile NAME] [--config PATH]
```
`SaveResult` 字段见 §6.1。引擎契约原样消费自 `Engine/zhihu/docs/interface.md`。

## 9. 错误处理

| 条件 | 行为 |
|---|---|
| 引擎完全失败 | `ZhihuFetchError`（url/attempts/status）向上传播；CLI 打印诊断，非零退出 |
| Cookie 服务不可达 / 解密失败 | 显式错误；仅当调用方选择时才提供匿名抓取回退（默认：大声失败） |
| 模糊路径上 LLM 不可用 | 暴露分类错误；非模糊（显式）路径不受影响（见 §11 凭据门控） |
| 路径冲突 | 文件名数字后缀 |
| 模糊但 `output_root` 未设置 | 任何网络调用前的配置错误 |

## 10. 测试策略（TDD，子 agent 驱动）

单元测试 mock 引擎、`LLMClient` 与 cookie HTTP 服务 —— **无需真实凭据**：
- `is_vague` 规则矩阵（文件 vs 目录 vs 根 vs None vs 非 .md）。
- `classify` —— 选已有与提议新建，mock `LLMClient`。
- `cookie` 解密 —— 两种 `crypto_type` 对已知向量（用已知 uuid/password 加密的 fixture 往返为已知 cookie 字典）。
- 路径解析 + 文件名 slug + 冲突后缀。
- `cli --json` 形状；错误时退出码。
- `LLMClient` —— profile 解析 / 可用性 / active 顺序回退（litellm mock）。

## 11. 验证与 LLM 凭据门控（handoff §3.E）

- `verification-before-completion`：完整单元套件 + lint/类型检查 + **离线 smoke**
  （显式路径：知乎 URL → 引擎 → 保存；引擎对录制 fixture 或 live URL 运行）+
  mock LLM 的模糊路径。
- **Live vague_path 分类**需要真实 LLM 凭据 → 发出 **Dashboard Type-F 行**
  （「填 `config/llm.yaml` LLM 凭据 → 解锁 SP-3 vague_path live smoke」）+
  `from-sp3impler-blocker-llm-creds.md` 便笺到 `toZhihuCrawlOrche/`。仅此一路径被门控；
  fetch→save 路径离线验证。

## 12. 自隔离 / 单元边界

每个模块文件单一职责、类型化接口、可隔离测试：`cookie`（拉取+解密）、
`classify`（模糊 + LLM 分类）、`saver`（路径 + 写入）、`config`（加载）、`api`（编排）、`cli`
（适配）。`LLMClient` 是唯一共享/冻结件，归属 `Engine/common`。任何文件不侵入
其他模块内部。
