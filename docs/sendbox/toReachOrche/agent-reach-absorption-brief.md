---
owner: ReachOrche
status: DRAFT — 设计输入,尚未上报 root
escalation: DEFERRED — 对 root 的上报推迟到 ReachOrche 完成 reach 域设计或规划之后(user 指示 2026-06-18);完成后由 ReachOrche 提炼出精简版决策信写入 `toOrchestrator/`
created: 2026-06-18
created_in: research-2026-06-18-agent-reach（后升格为 ReachOrche）
source: 全量 clone v1.5.0 (commit 22d7f03, last push 2026-06-16) 通读 ~4700 行源码 + tests + docs
---

# ReachOrche 设计输入 — 吸收 Agent-Reach(Panniantong/Agent-Reach)

> ⚠️ 这不是给 root 的信。原稿是写给 root 的吸收提案,经 user 指示 **defer**:在 ReachOrche
> 把 reach 域的设计/规划做实之前,不上报 root。本文降级为 ReachOrche 自己的设计弹药库。
> 下方"§7 决策"是 **ReachOrche 在设计/规划阶段要自己消化的清单**,消化完再把需要 root/user
> 拍板的部分(尤其"引擎 vs broker"战略)提炼成精简决策信上报。

## 0. 一句话

把 Agent-Reach 当作 **能力跃迁的种子库**。它不是拿来当依赖,而是
**①一张实测过的"13 平台 × 哪个工具能用"路由表 + ②几段可直接复制的基建代码 + ③一个迫使我们做的战略选择(纯引擎 vs 引擎+broker 混合体)**。

事实底牌(2026-06-17 实测):**32,626 ★ / 2,631 fork / 昨日仍 push / v1.5.0 Beta / 纯 Python ≥3.10 / MIT(Copyright 2025 Agent Eyes,可自由商用与二改)**。

## 1. 它是什么(吸收前必须先懂的哲学)

`agent_reach/core.py` 顶部钉死一句:**"selector, installer, health checker and router — never a wrapper."**
它**几乎不自己抓数据**,而是帮 Agent 选好/装好/配好一堆第三方上游工具(bili-cli、twitter-cli、rdt-cli、xhs-cli、OpenCLI、yt-dlp、gh、Exa、Jina Reader…),装完让 Agent 直接 shell 调那些工具。

> 与我们的关系:**JarvanKB 是引擎(自己实现抓取 + 做 MCP 生产者),Agent-Reach 是 broker(路由到上游 + 做 MCP 消费者)。两者定位互补,不重叠。** 这决定了"吸收"= 抄它的选型智慧与基建,而非搬运不存在的爬虫引擎。

## 2. 跃迁菜单 — "把爬取能力全抄过来" 拆成三档

⚠️ 前提:Agent-Reach **大部分平台没有爬虫代码可抄**,它的"能力"= 一张被持续维护的路由表。所以分三种动作:

### Tier A — 真有代码,直接复制(低成本即时收益)
| 模块 | 路径 | 价值 | 落点 |
|---|---|---|---|
| 转写管线 yt-dlp→ffmpeg 压缩切片→Whisper(Groq 免费首选→OpenAI 兜底) | `transcribe.py` | **近独立可复用**,直击我们的 `bn412-bilibili-transcription-blocked` 未结难题 | bilibili-crawl / 新建转写 Skill |
| V2EX / 雪球 完整数据方法 | `channels/v2ex.py`、`channels/xueqiu.py` | 可直接 `import` | 新增两个零成本平台 Skill |
| cookie 提取(rookiepy→browser-cookie3,5 浏览器)+ 0o600 原子写 + shlex 防注入 + PLATFORM_SPECS | `cookie_extract.py` | 几乎照搬 | **SP-1 cookie-manager** |
| 命令三态健康探测(missing/broken(venv 断链)/timeout/error) | `probe.py`(~103 行,零业务耦合) | 直接复制 | 新建 `doctor` 能力(见 §4) |
| RSS(feedparser)/ 任意网页→Markdown(Jina Reader `r.jina.ai`) | `channels/rss.py`、web 兜底 | 几行覆盖海量长尾 | 新增通用兜底能力 |

### Tier B — 没代码,但抄"选型清单"(真正的跃迁所在)
这是它**最贵的资产**:13 个 channel,每个平台写明"2026 年哪个上游工具还能用 + 为什么 + 失败兜底顺序"。采纳同一批工具包成我们的 Skill/MCP,**省掉逐平台踩坑选型的数月成本**:

| 平台 | 它选的上游工具(有序兜底) | 我们抄清单后要做的 |
|---|---|---|
| Twitter/X | twitter-cli → OpenCLI → bird | 包 Skill,套我们的限流层 |
| Reddit | OpenCLI → rdt-cli(**无零配置路径,必登录**) | 同上 |
| 小红书 | OpenCLI(桌面)→ xiaohongshu-mcp(服务器无头)→ xhs-cli | 注意 `xsec_token` 强制机制 |
| YouTube | yt-dlp(+ node/deno JS runtime) | 与转写管线复用 |
| LinkedIn | linkedin-scraper-mcp → Jina | tier-2,成本高,可缓 |
| GitHub | gh CLI | 零配置,直接收 |
| Exa 全网搜索 | mcporter + Exa MCP(免费 1000/月) | **直通 SP-8,见 §4** |

### Tier C — 我们自建的平台,只做交叉校验(不抄,只验)
- **B站**:`channels/bilibili.py` docstring 实测——**yt-dlp 在所有配置下被 412 全面拦截**(最新版/直连/代理/热 cookie 都不行),而 **bili-cli 持续可用**(搜索/热门/详情免登录),**字幕走 OpenCLI 浏览器登录态**。→ 直接验证并补全我们 bilibili-crawl 的后端路线。
- **知乎**:它无知乎 channel,无可校验——这是我们的独占优势区。

## 3. 这逼出的战略选择(请 rootorc 拍板,本信的核心)

Agent-Reach 证明了 **broker 模型能以极低维护成本覆盖 13 平台**——因为不养脆弱爬虫,平台一变只改"后端顺序/重装处方",不改代码。
JarvanKB 目前是**纯引擎**:每个平台手写抓取,重。

> **决策点:JarvanKB 要不要进化成「引擎 + broker」混合体?**
> - **核心平台(知乎/B站)**:继续自建引擎(我们投入深、要质量与限流)。
> - **长尾平台(Twitter/Reddit/小红书/YouTube/V2EX/雪球/LinkedIn/GitHub…)**:走 broker——路由到上游工具,包成 Skill,套我们更强的限流/编排层。
>
> 这一步是"能力跳跃式前进"的真正开关:用 broker 把覆盖面从 2 个平台拉到 13+,而维护成本不线性增长。**身份决策属于 rootorc/用户,故以本信上呈。**

## 4. 爬取之外,同样值得偷的工程模式

1. **`doctor` 一级自检命令(我们缺)** — 统一"能力健康面板":cookie 有效?工具在?API 通?对长跑 Service(cookie-manager、watchers)价值极高。建议立项一个跨模块 `doctor` 能力,底座用 Tier-A 的 `probe.py`。
2. **`check-update` / 持续追平台漂移的运维模型** — 平台一变即崩是头号失败模式;它整个项目围绕"追漂移"组织。建议把"平台漂移检测"制度化(可挂到 watcher Service)。
3. **`mcporter`(MCP 消费者模式)→ 直通 SP-8 web-search router** — 它用 mcporter 调 Exa 做全网语义搜索,`config/mcporter.json` 是现成接入样板。**SP-8 可直接以 Exa-via-mcporter 起步**,不必从零设计。
4. **SKILL.md 渐进式路由 + 行为规则**(动手前先 doctor、声明用哪个后端、失败走文档化重试链、顺手 check-update)— 我们 crawl Skill 的写法可照此升级。
5. **多后端有序路由 + active_backend 环境自适应 + 用户 `<channel>_backend` override**(`channels/base.py`)— 支撑 broker 模型的核心原语,若走 §3 混合体路线则必抄此抽象。

## 5. 冷水 — 哪些别吸收 / 风险

- **限流/队列/退避:它基本没有**——靠文档让 Agent"间隔 2-3 秒",`probe` 的 retries 只用于幂等健康探测。**这块我们的 harness 编排更强,不要从它这里抄,反而要在 broker 之上套我们自己的限流层。**
- **生产级 MCP server:它的 MCP server 只暴露一个 `get_status`**,是 MCP 消费者;我们是生产者,方向相反,无可学。
- **运行时依赖外部社区 CLI**:broker 模型 = 接受一堆"会随平台风控变化而坏"的外部工具依赖。收益(覆盖面)与代价(脆弱性 + 安装链)要一起评估。
- **身份稀释**:全面 broker 化可能模糊"JarvanKB 是高质量自建引擎"的定位。建议守住"核心自建 / 长尾 broker"的边界(§3)。

## 6. 落到现有 roadmap 的映射(给 rootorc 直接分发)

| 吸收项 | 落到 | 动作建议 |
|---|---|---|
| B站 412 实测 + bili-cli/OpenCLI 路线 | bilibili-crawl / bilibili-watcher | 校验后端,呼应 `bn412-...blocked` 闭环 |
| `transcribe.py` 管线 | bilibili-crawl 或新转写 Skill | 解决转写阻塞 |
| `cookie_extract.py` 提取+安全落盘 | **SP-1 cookie-manager** | 扩展多平台 cookie |
| Exa-via-mcporter | **SP-8 web-search router** | 作为起步实现候选 |
| `probe.py` + 新 `doctor` 能力 | 新增跨模块能力(SP-?) | 长跑 Service 健康面板 |
| Tier-B 选型清单 + 混合体架构 | **新一批平台 SP**(V2EX/雪球/Twitter/Reddit/小红书…) | 先拍 §3 战略,再排期 |

## 7. ReachOrche 在设计/规划阶段要消化的决策清单

(消化完后,把其中需要 user/root 拍板的部分——尤其第 1 条战略——提炼成精简决策信上报 root;在此之前不上报。)

1. **战略**(§3):纯引擎 ↔ 引擎+broker 混合体——能力跃迁的总开关。**属 user/root 拍板**,ReachOrche 给出带证据的推荐方案后上报。
2. **吸收范围**:建议立即收 Tier-A 全部(低成本即时收益)+ SP-8 用 Exa/mcporter + SP-1 收 cookie_extract。ReachOrche 域内可直接规划。
3. **Tier-B 新平台 SP**(取决于 §3 战略结论)——ReachOrche 排期,产能后上报 root 立 SP。
4. **`doctor` 跨模块能力**——ReachOrche 评估是否立项。
5. **与 §E(隐私/数据流)合并**:5 种 reach 机制(本地 CLI+cookie / 真浏览器 / 云外包 / 公开 API)的隐私代价要写进设计,本地优先、云外包逐能力授权。

— ReachOrche(初任,2026-06-18;前身 Agent-Reach 调研 session)
附:本 brief 不落 RepoMem(按用户指示);全量调研证据见 frontmatter source,可复跑 `git clone --depth 1 https://github.com/Panniantong/Agent-Reach`。
