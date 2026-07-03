> **中文翻译版**。权威版本为同目录英文 `handoff.md`（A2A；agent 消费英文版）。
> 本文件为 H2A 便于用户阅读；两版内容须保持同步。
>
> from: root orchestrator generation 4 (Claude Opus 4.8 1M, active 2026-06-07 →)
> recipient: SP6Impler（你即将成为的新 Claude Code 对等会话）
> mode: child-handoff（sendbox-protocol Mode A — root 保持存活；你收敛回 `toOrchestrator/`）
> purpose: 构建 SP-6 CrawlMdSaver — 跨垂直 skill，注册两个 crawl skill（SP-3 知乎 + SP-4b Bilibili），
>   并将爬取的 markdown 与用户笔记合并为单一输出文档
> lifecycle: root 读完你的 `from-sp6impler-done.md` 后 burn
> date: 2026-06-11

# Handoff — SP6Impler（CrawlMdSaver，`Skill/ingester/crawl-md-saver/`）

## 0. 你是谁

你是 **SP-6 实施者**，**root orche g4 的直接子节点** — 不在任一 crawl SubOrche 之下。SP-6 是
**跨垂直**的（它注册并调度知乎与 Bilibili 两个 crawl skill），因此归属 root，而非任一垂直的 SubOrche。
Root 保持存活；你收敛回 `toOrchestrator/`。

任务标识：**`sp6-crawl-md-saver`**。此项**现已解锁**，因为两个硬软件依赖均已落地：**SP-3 知乎 Skill ⚫ 完成**
+ **SP-4b Bilibili Skill ⚫ 完成**（merge `2334698`）。SP-6 本身是 SP-7（ThinoIngester）的硬前置 — 但
**SP-7 不在本 handoff 范围内**（root 在你完成后另行编排）。

## 1. 范围（来自 SP-0 骨架设计 §7，权威 SP 地图）

`Skill/ingester/crawl-md-saver/` — **CrawlMdSaver**，一个 skill（「爬取-笔记整合包装层」/ crawl-to-note
integration wrapper）。按 SP-0 §243：

> 注册其他 crawl skill，输入=URL+笔记 / 源文档+笔记，输出=合并 md，frontmatter 含用户笔记元数据
> （registers the other crawl skills; input = URL+notes / source-doc+notes; output = merged markdown whose
> frontmatter carries the user's note-metadata）

两种输入模式：
- **URL + 笔记** → 路由到正确的 crawl skill，爬取 → markdown，再合并用户笔记。
- **source-doc + 笔记** → 仅合并（不爬取；源 markdown 已在手）。

SP-0 §308 还命名了「整理」步骤：*合并用户笔记与原文的「整理」步骤* — 即存在笔记与原文的对齐/调和步骤，
很可能需要 LLM（见 §3）。

SP-0 已留下骨架（`Skill/ingester/crawl-md-saver/{src,tests,docs/...}`）— 空脚手架，由你填充。

## 2. 你要集成的两个契约（按设计可并行 — 已核实）

两个 crawl skill 暴露近乎相同的公开 API，均返回 `SaveResult`：

| | SP-3 知乎（`Skill/crawl/zhihu-crawl`） | SP-4b Bilibili（`Skill/crawl/bilibili-crawl`） |
|---|---|---|
| import | `from zhihu_crawl import save_zhihu` | `from bilibili_crawl import save_bilibili, SaveResult` |
| entry | `save_zhihu(url, save_path=None, *, with_comments, comment_limit, profile, config_path)` | `save_bilibili(ref, save_path=None, *, profile, config_path)` |
| CLI | `zhihu-crawl`（`zhihu_crawl.cli:main`） | `bilibili-crawl`（`bilibili_crawl.cli:main`） |
| ref 形式 | 知乎 answer/article/question URL | BV id / `bilibili.com` URL / av id |
| save_path | `.md` = 显式写入；dir/empty/None = **模糊 → LLM 分类** | 语义相同 |
| returns | `SaveResult` | `SaveResult` |

已冻结契约：`Skill/crawl/zhihu-crawl/docs/interface.md` + `Skill/crawl/bilibili-crawl/docs/interface.md`。
请阅读两者 — 尤其 **`SaveResult` 形态**（是否携带 markdown *内容* + 写入路径，还是仅路径？）。该答案决定
§3 的 merge-vs-write 决策。

## 3. 关键设计决策 — 与用户 brainstorm（SP-6 无既有设计；SP-0 §386 推迟到此处）

1. **路由 / 注册。** URL 域名 → 哪个 crawl skill（`zhihu.com`/`zhuanlan.zhihu.com` → zhihu；
   `bilibili.com`/`b23.tv`/BV → bilibili）。设计注册表，使**未来 crawl skill 无需编辑 SP-6 核心即可注册**
   （「注册其他 crawl skill」章程）。非 URL 的 `source-doc` 模式绕过路由。
2. **merge-vs-write 张力（核心）。** `save_*()` 当前流程为 fetch→markdown→(classify)→**写文件**。但 SP-6 必须
   将用户笔记注入输出。因此要么 (a) 调用 `save_*()` 后后处理已写文件，要么 (b) 在不写入的情况下取得 markdown，
   合并后一次性写入。根据 `SaveResult` 暴露内容（§2）选择。优先保持 SP-6 为**纯消费者**（不修改 SP-3/SP-4b）
   — 若不可避免需对 crawl skill 返回值做小的只读扩展，则为跨 skill 变更 → 须 flag（触及已冻结契约）。
3. **合并布局 + frontmatter schema。** 用户笔记相对爬取内容放在何处？哪些笔记元数据写入 frontmatter（源 URL、
   fetched_at、用户 tags/notes、…）？这日后是 SP-7 的输入契约 — 须刻意设计。
4. **「整理」步骤（SP-0 §308）。** 若笔记+原文需要 LLM 调和，**复用 `jarvankb_common` 的共享 `LLMClient`**
   （`from jarvankb_common import LLMClient`）— 勿重新实现。必读 `docs/RepoMem/persist/memory/llm-shared-layer.md`。
   Provider `mimo-v2.5-pro` 已配置。决定「整理」是始终开启、可选，还是默认关闭（token 成本）。
5. **打包。** 一份 agentskills.io `SKILL.md`（SP-3/SP-4b 模式 — 见 `llm-shared-layer.md` §packaging）
   + 可导入的 `save_*` 风格入口 + 薄 CLI。
6. **并发提示：** SP-5a v1.2（`ZhihuClassifyImpler`，UN-036）正在将共享 **classifier** 提取到 `jarvankb_common`。
   若 SP-6 需要分类，应协调/复用而非重复 — brainstorm 时检查其状态；勿因此硬阻塞。

## 4. 输入（最低限度 — 按需重新拉取）

| 需要 | 路径 |
|---|---|
| 权威 SP-6 规格 | `docs/superpowers/specs/2026-05-31-SP-0-jarvankb-skeleton-design.md` §7（行 243/264-269/308） |
| 要调用的两个契约 | `Skill/crawl/{zhihu-crawl,bilibili-crawl}/docs/interface.md`（入口 + `SaveResult`） |
| 共享 LLM 层（复用） | `docs/RepoMem/persist/memory/llm-shared-layer.md` + `Engine/common/docs/interface.md` |
| 待填充骨架 | `Skill/ingester/crawl-md-saver/{src,tests,docs/...}` |
| 模块 + 全局记忆（RepoMem.read 两层） | 全局 `docs/RepoMem/persist/` + 模块 `Skill/ingester/crawl-md-saver/docs/RepoMem/` |
| Lane Tiering + grill-with-docs（新 recipe v2 治理） | `CLAUDE.md §3` + `docs/HarnessStack/longterm.md §Lane Tiering (v2)` — **此为 `Lane: full` 任务**（跨垂直、全新公开契约面） |

## 5. 流水线 / 纪律

- **完整 v2 流水线，`Lane: full`**（在 plan-doc frontmatter 中声明 `Lane: full`）：`RepoMem.read` →
  **与用户 brainstorming**（敲定 §3）→ design（`specs/`）→ **grill-with-docs 有资格**（full-lane 自动评判设计门 —
  注意：该 skill 可能处于替换中，见 UN-034；届时判断可用性）→ writing-plans → worktree + **TDD** → verification
  → finish branch（先问）→ Step 8。
- **验证：** 单元测试（mock 两个 `save_*` 边界 + LLM + 网络）+ 集成/live smoke，实际将一条知乎 URL 与一条
  Bilibili ref 路由到合并文档（Bilibili 全量转录可能遇到 BN-412 下载器限流 — B 站垂直基础设施问题，跟踪于
  UN-035，**不是你的 skill bug**；你须证明的是 LLM/merge/路由路径）。
- **Step 8 RepoMem.merge** 由你负责（HITL）。仅将跨 SP 可复用的 gotcha 提升到全局；机制保留在模块内。多数
  集成事实已在 SP-3/SP-4b — 预期全局提升较轻。

## 6. Worktree / 分支 / 提交纪律

- Worktree 基于**本地** `feat/agentcrawl-bootstrap`（**非** `origin/main`）。`using-git-worktrees`；base =
  当前本地分支。
- **`feat/agentcrawl-bootstrap` 已允许 push 到 origin**（no-push 不变量于 2026-06-10 解除；见
  `version-plan.md §Compatibility`）。照常 merge 到本地 `feat/agentcrawl-bootstrap`；**未经用户明确同意，勿 merge 到
  `main` / rebase / 动 `gstack` 子模块**。
- 共享主树 → 用显式 pathspec 限定提交范围；「modified since read」→ 重读+重试。勿动其他会话进行中的文件
  （GrillDocsImpler / ZhihuClassifyImpler 可能活跃）、`.claire/`，或 `.mcp.json`（gitignored，含 key；**仓库为 PUBLIC**）。

## 7. 范围外（勿做）

- 勿修改 SP-3/SP-4b skill 或引擎 — SP-6 是**消费者/包装层**。若真正不可避免（§3.2）的只读返回扩展，须作为
  已 flag 的跨契约变更，而非静默编辑。
- 勿重新实现 `LLMClient` 或 classifier — 复用 `jarvankb_common`。
- 勿启动 SP-7（ThinoIngester）— root 在 SP-6 落地后编排。
- 勿重新引入 OpenSpec；勿编辑已弃用的 v1 longterm 块。

## 8. 收敛路径（向 ROOT 汇报）

- **父 cwd（绝对路径）：** `/home/shenzhou/Codes/awesome_agent_tools/Tools/JarvanKB/`
- **完成 →** `docs/sendbox/toOrchestrator/from-sp6impler-done.md`（验收表含证据：两垂直路由、merge+frontmatter、
  已采取的 merge-vs-write 决策、测试数 + smoke 结果、面向 SP-7 的输出契约、Step-8 提升、commit 列表）。
  **此举解锁 SP-7** — 须 flag 以便 root 编排 SP-7。
- **阻塞 →** `docs/sendbox/toOrchestrator/from-sp6impler-blocker-<topic>.md`（2–3 个选项 + 你的推荐；停止、等待）。
  对冻结 SP-3/SP-4b 契约的必需编辑（§3.2）是最可能的升级情形。

## 9. Day-1 清单

1. `RepoMem.read`（全局 persist + 模块）+ 读 SP-0 §7 + 两个 crawl `interface.md`（尤其 `SaveResult`）。
2. 与用户 brainstorm：路由/注册表、merge-vs-write、frontmatter schema、「整理」LLM 步骤、打包（§3）。
3. Design（`specs/`）→ grill（若符合资格）→ writing-plans（`Lane: full`）→ worktree + TDD。
4. 构建：dispatch/registry → 各 skill 适配器 → merge + frontmatter → CLI + SKILL.md。
5. Verification（单元 + 路由 live smoke，§5）→ finish branch（先问）→ Step 8。
6. 向 `toOrchestrator/` 汇报 `from-sp6impler-done.md`（注明 SP-7 现已解锁）。

— root orche g4 (2026-06-11)
