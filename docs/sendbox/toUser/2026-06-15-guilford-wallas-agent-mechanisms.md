# Guilford + Wallas → 思考层三件套机制（收敛引擎 / 发散引擎 / 显式切换）

> **受众**：H2A（user 直接读）。**日期**：2026-06-15。
> **来源**：外部「认知科学 + Agent 架构研究助手」会话返回的结果，由 JarvanKB 主会话**整理落盘**，并在 §0 加上**与已核验调研证据的对接**（哪条机制对应哪个被核验过的现成系统）。
> **任务**：个人认知助手 · 思考层设计（收敛阶段的概念资产）。
> **配套**：框架版图调研结论见两轮 deep-research（Codex `/goal`、MiroFlow、Generative Agents reflection、ToT、CreativeDC、SOFAI、Spens-Burgess、open-endedness 等，均带核验票数与引用）。

---

## §0. 一页对接：机制 → 已核验的现成实例（主会话加注）

下表把本报告里的每个机制，对接到两轮调研中**被对抗式核验过**的现成系统。用途：知道每件事「抄谁、抄到什么程度、缺口在哪」。

| 机制（本报告） | 理论根 | 已核验的现成实例 | 状态 / 缺口 |
|---|---|---|---|
| 收敛引擎（目标压缩、约束满足、打分排序） | Guilford convergent | Codex `/goal` 持久状态机；MiroFlow 三层分层分解；Apodex-1.0-H 异步 agent 团队 + 全局 verifier | ✅ 已产品化，直接抄 |
| 显式切换 / 元控制器 | Wallas 状态机 + 创造力三网络（DMN↔ECN↔salience） | SOFAI 独立元认知模块（评估 S1 候选质量再决定是否调 S2）；MAP 的 Monitor=ACC；Talker-Reasoner | 🟡 仲裁器存在，**但只在「快/慢两个收敛模式」间切，从没指向发散模式** |
| 发散引擎 · 离线孵化（Incubation） | Wallas Incubation；Hélie & Sun 连接主义孵化模型 | 「Language Models Need Sleep」的 wake/sleep + **Dreaming 阶段**（arxiv 2606.03979）；Spens-Burgess 生成式巩固（Nature Hum. Behav. 2024，真生成新事件）；Park reflection（在主循环内，非真离线） | 🔴 前沿；**真·离线 + 生成新知**的只有 Spens-Burgess / Dreaming，且都很新 |
| 发散引擎 · 「防遗忘」≠「生成新知」的边界 | 海马 replay / systems consolidation | van de Ven 生成式 replay、Tadros-Bazhenov SRC、Hopfield「dreaming」 | ⚠️ 经核验**全是防遗忘/清理**，不产新高阶知识——**别被名字骗** |
| Illumination 触发（novelty × utility 越阈值） | Wallas Illumination | 无直接产品实例（Park 的 importance 触发最接近） | 🔴 需自建 |

**三角确认的结论**：①仲裁器、②真·生成式离线相、③发散模式——**三块零件都被人单独造出来了，但「并起来、由仲裁器在收敛↔发散间切换」是空白**。这是本设计的差异化空间。

---

## §A. Guilford：发散 vs 收敛思维 → 两引擎的基本「工作模式」

### A.1 精确定义与区别（直接映射到两种引擎）

**收敛思维（Convergent Thinking）**——在已知约束和评价标准下，寻找少数「正确/最优」答案。
- 目标清晰；搜索空间被强约束；评价函数明确（对/错、优/劣）；重逻辑一致性与效率。
- Guilford SOI 中的 convergent production：对输入做规则化、逻辑化加工以得确定解。

**发散思维（Divergent Thinking）**——面对开放问题，自由生成大量、多样、新颖、带细节的可能方案。
- 目标是「尽可能多/尽可能新」而非唯一正确；搜索空间宽、约束弱；暂时弱化正确性、强化探索；强调数量、多样性、新颖度、细化度。

**对三件套意味着什么：**
- **收敛引擎**：必须有显式**目标函数**与**终止条件**（满足约束且评分 > 阈值）。算法层 = 启发式搜索 + 约束满足 + 排序（A\* / MCTS / rule-based / 判别式重排序）。
- **发散引擎**：必须**生成型、非确定性、多路径并行**，关注「产生候选」而非立即收敛。算法层 = 记忆图随机游走 + 生成模型采样。
- **显式切换**：本质是**优化目标的切换**——发散模式 max(数量、多样性、新颖性)；收敛模式 max(任务适配度、逻辑一致性、可实现性)。控制器要能看到当前是「探索不足」还是「已足够可收敛」。

### A.2 Guilford 四度量 → 发散引擎的可计算指标

**Fluency（流畅性）** = 单位时间产生的合格想法数（相关、非重复）。
```python
valid  = [i for i in ideas if rel(i, task) > θ]
unique = dedup_by_semantic_similarity(valid, sim_thresh=τ)
fluency = len(unique)
```
用途：发散引擎的**产能监控**。fluency 增长趋平 → 可考虑转收敛。偏低 → 采样温度/噪声不够，或检索太窄。

**Flexibility（灵活性）** = 想法在类别/视角上的多样性（不是计数，是「换了多少种路子」）。
```python
embeddings  = encode(ideas)
clusters    = cluster(embeddings)
flexibility = len(set(clusters))      # 或 1 - avg_cosine_similarity(v_i, v_j)
```
fluency 高但 flexibility 低 → 在「一个坑里挖很多刀」，需引入跨领域记忆。达到预设上限（5–8 视角）→ 维度够，可切收敛。

**Originality（原创性）** = 想法的罕见度/非常规性。
```python
originality_i = normalize(1 / perplexity(i, task))   # LLM 惊讶度 = 新颖性信号
originality   = mean(originality_i)
```
可直接当发散引擎的**奖励函数**（`reward = α·originality + β·task_relevance`），也是 Illumination 触发的一半信号（另一半是 usefulness）。
> ⚠️ 主会话提醒：perplexity 作 originality 高度可被「胡言乱语」刷分，见配套 grill 的问题 #1——更稳的新颖度应「相对 agent 自己的记忆」而非通用 LLM 困惑度来算。

**Elaboration（精细化）** = 想法的细节/结构复杂度（是否展开成可执行方案）。
```python
elaboration_i = token_len(i) + λ * num_subpoints(i)
elaboration   = mean(elaboration_i)
```
设 `min_elaboration`：精细度未达标的想法不进收敛，退回发散继续展开。

**合成「发散质量评分」（给发散引擎 KPI）：**
```python
divergence_score = w_f*fluency_norm + w_fl*flexibility_norm \
                 + w_o*originality_norm + w_e*elaboration_norm
```
权重按任务调（广告语 → `w_o` 高；产品路线图 → `w_e` 高；研究问题设计 → fluency+flexibility 重）。
- 连续几轮提升有限 → 边际收益下降 → 准备切收敛。
- 收敛陷局部最优 → 提升发散权重，再开一轮。

---

## §B. Wallas：四/五阶段 → 引擎状态机 + 后台孵化 + 顿悟触发

### B.1 阶段功能性定义（流程控制模型）
1. **Preparation 准备**——有意识收集信息、定义问题、熟悉材料。
2. **Incubation 孵化**——表面不再刻意思考，无意识层面继续重组记忆、形成新联结。
3. **Illumination 顿悟**——新的、有用的想法突然进入意识（「啊哈」）。
4. **Verification 验证**——对顿悟结果作逻辑核查、应用、修正。
5. **Intimation 前兆**（部分学者从原文提炼）——顿悟前的模糊直觉「感觉快想到了」。

### B.2 Incubation = 发散引擎的「后台离线相」
- **后台运行不阻塞主对话**：用户看像「思考中/先放放」，系统在低资源模式跑发散引擎。
- **基于记忆重组的生成**：维护**长期记忆图**（节点=概念/经验/文档块；边=语义/时间/因果关系）；孵化阶段在图上随机游走、潜空间重采样生成新组合、小模型生成粗草案。
- **隐式-显式双系统**（Hélie & Sun 2010）：显式系统（收敛引擎）暂停正面解题；隐式系统（发散引擎）在背景累积激活模式，通过反复重放强化某些联结。

机制要点：发散引擎需两个模式（在线 / 离线孵化）；为每任务维护 `incubation_budget`（时间、采样次数）；孵化产物写入「候选缓冲区」，不直接暴露。

### B.3 Illumination = 「高价值候选」触发收敛聚焦
顿悟不是「生成」而是「被发现」：
```python
# 对每个孵化候选算两类分数
novelty(i)        # 用 originality 指标
utility(i)        # critic 网络预测「对当前任务是否有助」，或模拟执行/约束检查近似

illumination_trigger = (novelty(i) > τ_n) and (utility(i) > τ_u)
# 触发 → 从发散切到收敛，把 idea_i 标为「焦点候选」传入收敛引擎
```
**Intimation 前兆**建模：utility 未达阈但 novelty 持续上升、或多条孵化路径收敛到相似结构 → 元控制器输出 `intimation_score` → 提前**预热收敛引擎**（加载工具、知识库）+ 提示界面「快有好想法了」。

### B.4 Verification = 收敛引擎 / 实现器的「校验与落地」
1. **逻辑/约束检查**——规则引擎/规划器/判别模型查硬约束（预算、时间、资源、伦理法规）+ 与用户历史偏好冲突。
2. **任务适配度与质量评分**——任务特定 `quality(i)`（写作=连贯/风格/完整；规划=可执行/风险/性价比）。
3. **迭代改进 & 选择**——分数过低 → 反馈发散引擎生成修正版/带约束再发散，或选下一个高分候选。

---

## §C. 用户补充的发散模型：发散 = 知识间的联想（本设计的差异化核心）

> 用户原话（参考非限制）：认同 Wallas 的 Incubation；补充：发散有点像**完成知识之间的联想**。可能是一个「负责发散」的 Agent **带着多个问题/项目/内容去读内容**，对每段内容判断它和这些问题/项目**有无关系**，**每个关系写一段思考**，借此**产生内容之间的持久化联系**。之后可以消费这种联系：**burn / degrade / upgrade**……这是「随意浏览」时的思维，和「带着一个问题去找答案」（收敛）不同。

主会话定位：这把发散引擎从「生成想法」升级为「**为个人知识图持续增补带出处、带权重、可消费的有向关系边**」——更具体、更可建、更差异化。本质 = **spreading activation（扩散激活）建图** + **边的生命周期管理**。
- 「带 N 个关注点读每段内容」= 以关注点为 query 对内容做扩散激活。
- 「为每个关系写一段思考」= 生成一条**带出处的 typed edge**（边上挂一段推理 = evidence/解释）。
- 「burn / degrade / upgrade」= 边的**权重 + 衰减 + 失效**生命周期（对接 memory-root 的权重、Zep/Graphiti 的 bi-temporal fact-invalidation）。
- ⚠️ 两个工程关键（见配套 grill 问题 #5/#6）：① 关注点 × 内容的组合爆炸，**必须有 embedding 预筛**再花 LLM 算「有无关系+写思考」；② burn/degrade/upgrade 必须有**触发策略**（时间衰减？被新证据推翻？被消费次数？），否则图只增不减、烂成噪声。

---

## §D. 「理论概念 → Agent 机制」映射表

| 理论概念 | Agent 机制 | 所属模块 | 说明 |
|---|---|---|---|
| 收敛思维（Guilford） | 目标压缩、启发式搜索、约束满足、打分排序 | 收敛引擎 | 从候选集找符合约束的最优解 |
| 发散思维（Guilford） | 随机采样、记忆重组、潜空间生成 | 发散引擎 | 生成大量/多样/新颖/带细节候选 |
| Fluency | 候选计数（相关+去重） | 发散后处理 | 监控产能，饱和则切收敛 |
| Flexibility | 嵌入聚类 / 平均相异度 | 发散后处理 | 衡量思路维度数 |
| Originality | 困惑度 / 罕见度评分 | 发散后处理 / 奖励模型 | 衡量新颖性，也是 Illumination 一半 |
| Elaboration | token 数 / 结构深度 | 发散后处理 | 确保想法细化到可收敛 |
| Preparation（Wallas） | 信息检索、摘要、问题表征 | 收敛引擎 | 构建问题向量与约束 |
| Incubation | 记忆图随机游走、潜空间采样（后台） | 发散引擎离线相 | 低资源生成结构多样草案 |
| Illumination | 高 `novelty × utility` 候选触发切换 | 元控制器 | 发现「值得认真对待」的方案 |
| Intimation | 新颖度/效用斜率监控 | 元控制器 | 提前预热收敛引擎或提示用户 |
| Verification | 逻辑约束检查 + 质量评分 + 迭代优化 | 收敛引擎 | 选出并打磨最终输出 |

---

## §E. 何时发散 / 何时收敛 / 如何切换

**何时发散**：① Preparation 完成、有背景但无现成可行解；② 收敛遭遇瓶颈（Verification 评分多轮停滞，或不同策略都收敛到相似且不满意的方案）。
```python
if prep_done and (no_candidate or verification_score < low_thresh): mode = "divergent"
elif verification_score_stagnant: mode = "divergent"
```

**何时收敛**：① 发散「饱和」（fluency 不再快升、flexibility 覆盖够、elaboration 达标）；② 出现高潜力候选（`novelty > τ_n and utility > τ_u`）。
```python
if divergence_score_growth < ε or time_spent > t_max: mode = "convergent"
if exists i: novelty(i) > τ_n and utility(i) > τ_u: focus_on(i); mode = "convergent"
```

**如何切换（把 Wallas 看作状态机）**：`STATE = {PREPARATION, INCUBATION, ILLUMINATION, VERIFICATION}`（+ INTIMATION 作过渡信号）。

| 状态 | 主导引擎 | 主要操作 | 典型转移条件 |
|---|---|---|---|
| PREPARATION | 收敛 | 检索、整理、表征问题 | 信息充分 → INCUBATION |
| INCUBATION | 发散（离线） | 后台生成候选、更新 metrics | 出现高潜力候选 → ILLUMINATION |
| ILLUMINATION | 元控制器 | 选定关键候选、激活收敛 | 选出 `idea*` → VERIFICATION |
| VERIFICATION | 收敛 | 逻辑检查、优化、打分 | 通过阈值 → 输出；否则回 INCUBATION/发散 |

---

## §F. 批评与局限（设计提醒）

**Guilford / 四度量**：
- **新颖 ≠ 有用**：仅优化 originality 易产「炫技但无用」方案 → 必须显式引入 `usefulness`（任务适配度）维度。
- **四度量高度相关**：fluency/flexibility/originality 经验上高度相关 → 别当独立维度，更像多指标 dashboard，可 PCA/加权合并成主分量。

**Wallas 阶段模型**：
- **阶段不严格线性**：准备/孵化/验证可部分重叠并行 → 别做成只能 1→2→3→4 的流水线，应允许收敛与发散并行（主线验证 + 后台孵化）+ 多次「验证失败 → 再孵化 → 新顿悟」循环。
- **Incubation 机制多元**：孵化效应可能来自无意识处理 / 释放错误线索 / 记忆巩固 / 随机刺激 → 可多机制叠加（轻量生成 + 记忆重放 + 切换上下文/知识源）。
- **Intimation 主观难测**：用隐状态统计（新颖度斜率、候选聚类收敛度）作 proxy，**只当软信号，不作硬规则**。

---

## §G. 参考文献

1. Guilford, J. P. (1956). *The Structure of Intellect*. *Psychological Bulletin*, 53(4), 267–293. https://psycnet.apa.org/record/1957-06313-001
2. Guilford, J. P. (1967). *The Nature of Human Intelligence*. McGraw-Hill. https://archive.org/details/natureofhumanint00guil
3. *Tracking Divergent Thinking: Perplexity as a Unified Metric of Surprise*. https://www.sciencedirect.com/science/article/abs/pii/S1871187126000957
4. Wallas, G. (1926). *The Art of Thought*. Harcourt, Brace & Co. https://archive.org/details/in.ernet.dli.2015.218134
5. Dietrich, A. (2004). The cognitive neuroscience of creativity. *Psychonomic Bulletin & Review*, 11(6), 1011–1026. https://link.springer.com/article/10.3758/BF03196731
6. Hélie, S., & Sun, R. (2010). Incubation, insight, and creative problem solving: A unified theory and a connectionist model. *Psychological Review*, 117(3), 823–847. https://pubmed.ncbi.nlm.nih.gov/20658861/
7. Sadler-Smith, E. (2015). Wallas' four-stage model of the creative process: more than meets the eye. https://www.tandfonline.com/doi/abs/10.1080/10400419.2015.1087277

---

> **下一步（主会话）**：以本报告 + 版图调研为基础，写一份「思考层三件套」术语+设计草案 spec 落 `docs/superpowers/specs/`，再用 `grill-with-docs` 对抗式压测术语与矛盾，然后才进 writing-plans / 拆任务。
