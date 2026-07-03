---
owner: ReachOrche
artifact: SP-8 working scope (pre-brainstorm seed for the eventual handoff/spec)
status: SCOPED, NOT handoff-ready (see §gating)
created: 2026-06-18
created_in: reachorche-2026-06-18
inputs: anysearch 调研报告(2026-06-18) + Agent-Reach 调研(2026-06-17) + user 方向(2026-06-18)
---

# SP-8 Web Search Router — ReachOrche working scope

## 1. 定位
SP-8 = JarvanKB 的**通用网络搜索能力**,做成一个**透明的多-provider router**(不是接一个黑盒 SaaS)。
归属:ReachOrche(搜索=reach 供给侧)。真正消费者 = **v3 deep research / v5 research agent**(非 v1 ingest)。

## 2. 蓝本与后端
- **架构蓝本**:多-provider router 范式(= "搜索界的 LiteLLM")。设计参考 = `dhruv-anand-aintech/anysearch`
  (MIT,2★)的 5 个范式:provider 抽象(prepare/parse+capabilities)、能力对齐(on_unsupported=warn/error)、
  优先级选择+fallback 链(只对可恢复错误下移)、探活健康检查(max_results=1 真查询)、HTTP→统一异常。
  **⚠️ 2★ 成熟度不可信——只借范式不依赖其代码;是否拍 subagent 钻代码核实 = user-gated(2026-06-18,未决)。**
- **后端清单(优先级草案)**:Exa(经 Agent-Reach mcporter,已有)、Tavily、知乎 Skill(垂直)、
  keyless 兜底 SearXNG / DuckDuckGo。**3371★ `anysearch-ai/anysearch-skill` = 可选低优先后端**
  (闭源 SaaS,17 垂直域、匿名可用,但黑盒+查询出境→不当核心,仅备选)。
- **与 Agent-Reach 关系**:Agent-Reach 只给我们 Exa 一个通用后端;SP-8 router 把它泛化成多后端。

## 3. 隐私原则(继承 charter §reach 机制分级)
本地/公开优先;敏感查询走 keyless(SearXNG 自建 / DDG),避免出境单一商业方;黑盒 SaaS(3371★)仅作可选。

## 4. Gating — 为什么现在 NOT handoff-ready
1. **入场条件未满足**:SP-8 entry = "v1 全部完成";v1 未完(SP-6 🟡 在飞、SP-7 ⚪ queued)。搜索的紧迫性绑 v3,非 v1 → 该 gating 正确。
2. **未 brainstorm**:开放问题待与 user 定 = provider 优先级清单 / 形态(库 vs MCP vs skill) / 落点(Service vs Skill)/ 如何服务 v3 deep research / 各 provider 的隐私策略。
3. **蓝本未核实**:2★ code dive = user-gated,未决。

## 5. 达到 handoff-ready 需要
(a) v1 完成(或 user 决定前置)+ (b) ReachOrche 与 user 跑 SP-8 brainstorm + (c) [可选] 核实 2★ 蓝本。
→ 三者齐则我写 `toReachSearchImpler/handoff.md` + 开 Dashboard Type-B 行,user 启动会话。

## 6. 备注
本 scope 是 handoff/spec 的种子;SP-8 unlock 时直接长成 spec。Lane 预判:full(净新公共契约 + 跨模块)。
