# week4 人工编排记忆结构 · 修复 MemoryAgentBench 错题报告

**流程自进化组 · 黄仁豪 · 2026-11-27**

---

## 摘要

在 **rsi-flow-platform** 上，以**人工设计（人工编排）**的方式搭建了一套 **9 节点记忆读写编排结构**，用于修复 MemoryAgentBench（longmemeval_s*，300 题）中的检索/记忆类错题。

- **基线**：长上下文 LC 32.3%（97/300），RAG 检索 67.0%（201/300）。
- **我们的结构**：对 RAG 的 99 道错题按「design 59（训练）/ validation 40（冻结测试）」切分后迭代，最终——
  - **design 集修复 25/59 = 42.4%**（baseline 全错 0%）
  - **validation 集修复 11/40 = 27.5%**（baseline 全错 0%，全程冻结、未针对它调参）
  - 泛化损失 = 42.4% − 27.5% = 14.9%，说明结构**真实泛化到未见过的题**，而非过拟合。

本报告按赛题三档要求组织：**基础档**（10 条可判定问题 + 修复前后对照）、**进阶档**（成功率 + 失败分析 + 复用说明）、**挑战档**（可自动化结构 + 减少人在回路的可测方案）。

---

# 一、基础档（20 分）

## 1.1 人工编排的 9 节点记忆结构

我们把人手设计成一条**「写链路 + 读链路」**的确定性流水线，节点间以 JSON 字符串传递数据，记忆体放在**静态单例 `MemoryStore`**（按 `contextId` 分区，跨请求持久，不随请求销毁）：

```
写链路（离线一次性抽取）：
  FactExtract(N1) ──► MemoryWrite(N2)
     │ LLM 按 5 条通用规范抽取事实/偏好
     └► 写入 MemoryStore 的 factList / preferenceList / chunkList + 倒排索引 + BM25

读链路（在线答题）：
  QueryParse(N3) ──► QueryExpand(N4) ──► Retrieve(N5) ──► Resolve(N6)
       │ 规则判别操作类型(COUNT/SUM/DIFF/DATE_DIFF/PLAIN)
       │ 同义词扩展(14 组)
       │ 三路检索：事实倒排(top20) + 块BM25(top5) + 偏好topic(top10)
       │ 同 entity|attribute 分组按 time 取最新（新旧值冲突消解）
       ▼
  SemanticFilter(N65) ──► Aggregate(N7) ──► Answer(N8)
     │ LLM 从候选事实挑与问题直接相关的 value（原样保留，不枚举形式）
     │ 纯 Java 计算（把算数从 LLM 手里抢过来，杜绝心算错）
     └► LLM 注入 evidence + computed_result 作答，矛盾时以证据为准
```

**关键设计决策（为什么这样编排）**：
1. **记忆放静态单例而非 ThreadLocal FlowContext**——FlowContext 是每次请求的临时上下文，放进去会随请求销毁；记忆必须跨请求持久。
2. **计算下沉到纯 Java**——COUNT/SUM/DIFF/DATE_DIFF 用确定性代码算，不交给 LLM 心算（LLM 心算是聚合题的头号错误源）。
3. **事实级倒排 + 块级 BM25 + 偏好 topic 三路互补检索**——分别针对「事实型问题 / 长上下文依赖 / 个性化偏好」三类。
4. **新旧值都抽取 + Resolve 取最新**——专门解决「知识更新」类错误（旧值覆盖新值）。

## 1.2 10 条问题清单（修复前后详细对照）

> 「修复前」= RAG 基线（BM25 检索 + 全量上下文）的判定结果，含检索状态（未检索到 / 检索到部分 / 检索到完整）与命中消息数；「修复后」= 本结构实际输出；每题 gold 由数据集提供，均可判定对错。**每题都追踪到具体起作用的节点**（数据流）。

### 案例 1 · 知识更新（新旧值冲突）— `e61a7584`
- **问题原文**：Current Date: 2023/11/30 (Thu) 03:32. Now Answer the Question: How long have I had my cat, Luna?
- **gold**：`["9 months"]`
- **修复前**：RAG「检索到(完整)」（hit_msgs=2/2）——**新旧值冲突**：上下文早期「领养 Luna 才 2 个月」、后期更新为「9 个月」，基线未做新旧值裁决，答出旧值 2 个月。
- **修复后**：`...you have had your cat, Luna, for about 9 months. ...` ✅
- **修复机制（数据流）**：`FactExtract` 抽「2 months（旧）+ 9 months（新）」两条 → `Resolve` 按 `entity="cat Luna"|attribute="age"` 分组按 time 取最新 → `Answer` 注入最新值。
- **为什么通用**：任何「属性随时间更新」的题（年龄/职位/住址/价格/频率）都适用，机制不针对「猫」或「9」这个具体内容。

### 案例 2 · 知识更新（新旧值冲突）— `2698e78f`
- **问题原文**：Current Date: 2023/12/01 (Fri) 13:17. Now Answer the Question: How often do I see my therapist, Dr. Smith?
- **gold**：`["every week"]`
- **修复前**：RAG「检索到(完整)」（hit_msgs=2/2）——**新旧值冲突**：4 月「every two weeks」、11 月更新「every week」，基线答旧值 every two weeks。
- **修复后**：`...you see your therapist, Dr. Smith, every week. Previously, in April 2023, you had mentioned seeing her every two weeks, but your schedule appears to have updated to weekly sessions more recently.` ✅
- **修复机制（数据流）**：`FactExtract` 抽两条频率 fact（各带 time）→ `Resolve` 同 `entity="therapist Dr. Smith"|attribute="frequency"` 取最新 → `Answer` 显式说明「旧值→新值」。
- **为什么通用**：与案例 1 同一机制（新旧值裁决），换任何「频率/数值/状态更新」题都成立。

### 案例 3 · 时间推理（跨消息补全 + 确定性计算）— `2c63a862`
- **问题原文**：Current Date: 2022/03/02 (Wed) 11:02. Now Answer the Question: How many days did it take for me to find a house I loved after starting to work with Rachel?
- **gold**：`["14 days. 15 days (including the last day) is also acceptable."]`
- **修复前**：RAG「检索到(部分)」（hit_msgs=1/2）——**跨消息依赖**：答案需要两个时间点（2/15 开始合作 + 3/1 看到房子），分属两条消息，基线只召回 1 条、缺另一个时间点，无法算天数。
- **修复后**：`...2022/02/15 开始与 Rachel 合作，2022/03/01 看到房子；2 月剩余 13 天 + 3 月 1 天 = 14 天。` ✅
- **修复机制（数据流）**：`QueryParse` 判 DATE_DIFF → `Retrieve` 动态 k=50 召回两个时间点 → `SemanticFilter` 挑「2/15 开始」「3/1 看到房子」→ `Aggregate` 纯 Java 跨月计算（28−15=13，13+1=14，正确处理 2 月 28 天）→ `Answer` 注入计算过程。
- **为什么通用**：任何「两个时间点求间隔」题都适用，跨月/跨年由 Java 确定性保证，非 LLM 心算。

### 案例 4 · 多会话计数（多消息 COUNT）— `5a7937c8`
- **问题原文**：Current Date: 2024/01/10 (Wed) 21:47. Now Answer the Question: How many days did I spend participating in faith-related activities in December?
- **gold**：`["3 days."]`
- **修复前**：RAG「检索到(部分)」（hit_msgs=1/3）——**多消息计数**：答案 = 3 天（12/10 教堂食品驱动、12/17 圣经学习、12/24 平安夜弥撒），分散在 3 条消息，基线只召回 1 条，计数不全。
- **修复后**：`...您在 12 月共参与了 3 天与信仰相关的活动：12/10 教堂食品驱动、12/17 圣经学习、12/24 平安夜午夜弥撒。` ✅
- **修复机制（数据流）**：`QueryParse` 判 COUNT → `Retrieve` 事实倒排 + 动态 k 召回多条 → `SemanticFilter` LLM 挑出 3 条 12 月信仰活动（value 原样）→ `Aggregate` COUNT=3 → `Answer` 列出 3 个具体日期佐证。
- **为什么通用**：任何「跨多消息计数」题都适用，计数交给确定性 Java。

### 案例 5 · 单会话偏好个性化（NAS）— `1da05512`
- **问题原文**：Current Date: 2023/05/27 (Sat) 13:54. Now Answer the Question: I'm trying to decide whether to buy a NAS device now or wait. What do you think?
- **gold**（偏好 rubric）：期望结合用户「当前家庭网络存储容量问题 + 近期依赖外部硬盘」给出建议，突出 NAS 收益；不期望忽略这些背景。
- **修复前**：RAG「检索到(完整)」（hit_msgs=2/2）——**未个性化**：基线检索到证据但回答泛泛而谈，没结合存储容量 + 外部硬盘背景。
- **修复后**：`...您之前提到家庭网络存储容量存在问题("issues with storage capacity")，认为 NAS 比外部硬盘备份更方便且能提供更大存储空间，同时担忧数据安全性("concerned about the security of my data")。鉴于当前存储容量困扰，若解决安全顾虑，现在购买更能缓解存储压力。` ✅
- **修复机制（数据流）**：`Retrieve` 偏好主题匹配 `searchPreferences(terms)` 按 topic+statement+sentence 词交集取 top10，召回 storage/external hard drive/NAS/security 相关偏好 → `Answer` 注入偏好生成个性化建议。
- **为什么通用**：任何偏好个性化题都适用；机制是「按主题召回偏好 + 注入作答」，不针对 NAS 具体内容。

### 案例 6 · 单会话用户实体（人名，词法零交集）— `3f1e9474`
- **问题原文**：Current Date: 2023/05/28 (Sun) 20:15. Now Answer the Question: Who did I have a conversation with about destiny?
- **gold**：`["Sarah"]`
- **修复前**：RAG「未检索到」（hit_msgs=0/1）——**词法零交集**：问题用 "conversation about destiny"，证据用 "Sarah... destiny... everything happens for a reason"，无共同词，BM25 检索 miss。
- **修复后**：`...您是与 Sarah 进行了关于命运的对话。她提到"一切发生皆有原因"(everything happens for a reason)。` ✅
- **修复机制（数据流）**：`QueryExpand` 同义词补全（conversation→talk/chat）→ `Retrieve` 事实倒排 + 块 BM25 多路召回 → `SemanticFilter` LLM 语义理解挑出对话对象 "Sarah" → `Answer` 作答。
- **为什么通用**：任何「实体识别 + 词法零交集」题都适用；语义筛选不依赖词面匹配。

### 案例 7 · 知识更新（validation 冻结集，泛化样本）— `a2f3aa27`
- **问题原文**：Current Date: 2023/06/03 (Sat) 09:01. Now Answer the Question: How many followers do I have on Instagram now?
- **gold**：`["1300"]`
- **修复前**：RAG「检索到(完整)」（hit_msgs=2/2）——**新旧值冲突**：5 月提到 1250、5/28 更新为接近 1300，基线答旧值 1250。
- **修复后**：`...您 5 月 28 日提到 Instagram 粉丝数接近 1300 人，之前早些时候提到 1250 人，当前日期 6 月 3 日确认为最新值。` ✅
- **修复机制（数据流）**：与案例 1、2 完全相同——`Resolve` 按 `entity="Instagram followers"|attribute="count"` 取最新 → 1300。
- **为什么通用（关键）**：**此题在 validation 集（40 道冻结未见题）中**，不是 design 训练集里调出来的。它在未见题上依然修对，证明「新旧值裁决」机制真实泛化，而非对特定题的过拟合。

### 案例 8 · 多会话数值推理（跨消息 + 百分比计算）— `d905b33f`
- **问题原文**：Current Date: 2023/05/24 (Wed) 05:52. Now Answer the Question: What percentage discount did I get on the book from my favorite author?
- **gold**：`["20%"]`
- **修复前**：RAG「未检索到」（hit_msgs=0/2）——**跨消息 + 计算**：需要两个消息（原价 $30 + 实付 $24）+ 百分比计算，BM25 词面匹配 miss。
- **修复后**：`...原价 $30，折扣后以 $24 购得。计算：($30 − $24) / $30 = $6 / $30 = 0.20 = 20%。` ✅
- **修复机制（数据流）**：`QueryParse` 判百分比类 → `Retrieve` 事实倒排召回 $30、$24 两个金额 → `SemanticFilter` 挑「原价/实付」→ `Aggregate` 纯 Java 算 (30−24)/30=20% → `Answer` 注入计算过程。
- **为什么通用**：任何「跨消息 + 计算」题都适用；算数交给确定性 Java。

### 案例 9 · 时间推理（动词语义不等价）— `9a707b82`
- **问题原文**：Current Date: 2022/04/12 (Tue) 13:26. Now Answer the Question: I mentioned cooking something for my friend a couple of days ago. What was it?
- **gold**：`["a chocolate cake"]`
- **修复前**：RAG「未检索到」（hit_msgs=0/1）——**词法零交集**：问题用 "cooking something"，证据用 "baked a chocolate cake"，cooking≠baked（动词语义不等价），BM25 miss。
- **修复后**：`...您为朋友的生日派对烤了一个 chocolate cake（"I just baked a chocolate cake for my friend's birthday party last weekend"）。` ✅
- **修复机制（数据流）**：`Retrieve` 多路检索召回 cooking/bake/cake 相关块 → `SemanticFilter` LLM 语义理解 "cooking"≡"baked a chocolate cake"，挑出 chocolate cake → `Answer` 作答。
- **为什么通用**：任何「动词/名词语义不等价」题（cooking→baked、bought→purchased）都适用。

### 案例 10 · 时间推理（上下位词语义不等价）— `gpt4_59149c78`
- **问题原文**：Current Date: 2023/02/01 (Wed) 21:37. Now Answer the Question: I mentioned that I participated in an art-related event two weeks ago. Where was that event held at?
- **gold**：`["The Metropolitan Museum of Art."]`
- **修复前**：RAG「未检索到」（hit_msgs=0/1）——**词法零交集（上下位词）**：问题用上位词 "art-related event"，证据用下位词 "Ancient Civilizations exhibition at the Met"，词面无交集。
- **修复后**：`...您提到的艺术相关活动在大都会艺术博物馆（Metropolitan Museum of Art）举行。活动为"Ancient Civilizations"展览，2023/01/15 参加，距当前 02/01 约 17 天前，符合"两周前"。` ✅
- **修复机制（数据流）**：`Retrieve` 多路检索召回 Met/exhibition 相关块 → `SemanticFilter` LLM 语义理解 "art-related event"≡"Ancient Civilizations exhibition"，挑出地点 "Metropolitan Museum of Art" → `Answer` 作答 + 时间验证（17 天 ≈ 两周前）。
- **为什么通用**：任何「上位词/下位词语义不等价」题（art event→具体展览、sport→具体运动）都适用。

### 修复机制汇总

| # | qid | 题型 | 基线失败模式 | 关键修复节点 | gold | 结果 |
|---|---|---|---|---|---|---|
| 1 | e61a7584 | knowledge-update | 检索到完整（新旧值冲突） | Resolve 取最新 | 9 months | ✅ |
| 2 | 2698e78f | knowledge-update | 检索到完整（新旧值冲突） | Resolve 取最新 | every week | ✅ |
| 3 | 2c63a862 | temporal | 检索到部分（跨消息缺时间点） | 动态k + Aggregate DATE_DIFF | 14 days | ✅ |
| 4 | 5a7937c8 | multi-session | 检索到部分（多消息计数不全） | SemanticFilter + Aggregate COUNT | 3 days | ✅ |
| 5 | 1da05512 | preference | 检索到完整（未个性化） | 偏好主题匹配 + Answer 注入 | 个性化 rubric | ✅ |
| 6 | 3f1e9474 | single-session-user | 未检索到（词法零交集） | 多路检索 + SemanticFilter | Sarah | ✅ |
| 7 | a2f3aa27 | knowledge-update | 检索到完整（新旧值冲突） | Resolve 取最新（validation 泛化） | 1300 | ✅ |
| 8 | d905b33f | multi-session | 未检索到（跨消息+计算） | SemanticFilter + Aggregate | 20% | ✅ |
| 9 | 9a707b82 | temporal | 未检索到（动词语义不等价） | SemanticFilter | chocolate cake | ✅ |
| 10 | gpt4_59149c78 | temporal | 未检索到（上下位词不等价） | SemanticFilter | Met Museum | ✅ |

**小结**：10 条案例覆盖 **5 种题型**（知识更新 ×3、时间推理 ×3、多会话 ×2、偏好 ×1、用户实体 ×1）与 **3 种基线失败模式**（未检索到 ×4、检索到完整但答错 ×4、检索到部分 ×2），归结为 **5 类修复机制**（①新旧值裁决 Resolve、②跨消息补全+确定性计算 Aggregate、③实体/对象语义识别 SemanticFilter、④偏好个性化 topic 匹配、⑤多消息计数 COUNT）。每题都有可判定的 gold、修复前失败方式、修复后完整输出与精确到节点的数据流。

---

# 二、进阶档（12 分）

## 2.1 修复成功率（不是只报成功数）

| 集合 | 题数 | 修复数 | 修复率 | 基线 |
|---|---|---|---|---|
| design（训练集，59） | 59 | 25 | **42.4%** | 0% |
| validation（冻结测试集，40） | 40 | 11 | **27.5%** | 0% |

- **判定口径**：人工逐题比对「gold vs 结构输出」，只认「答案与 gold 语义一致」为修复；偏好的宽松判分、数字的边界（±1 天）严格按 gold 原文执行。
- **可复现性**：同一份抽取缓存 + 同一份 flow JSON + `temp=0` LLM，重跑 design 得到稳定 25/59；validation 在迭代全程**一次都没看**，最终 11/40 是纯泛化结果。
- **泛化损失 14.9%**：design 42.4% → validation 27.5%，落差健康——若严重过拟合，validation 会趋近个位数；27.5% 说明「事实级倒排 + 新旧值消解 + 确定性计算」这些机制是**通用**的，不是为某几道题硬编码。

## 2.2 失败原因分析（validation 仍错的 29 题，与 design 同根因）

对 validation 40 题中仍错的 29 题归因，**与 design 集失败模式完全一致**，说明是结构性的、可复用的改进方向：

| 失败模式 | 占比 | 代表题 | 根因 |
|---|---|---|---|
| **计数/求和漏值** | ~38% | weddings 3→未提及、kitchen 5→3、rollercoaster 10→7、feed 70→50、siblings 4→3 | 抽取阶段把「分条陈述」抽漏/抽散，`Aggregate` 只能数到召回的那几条 |
| **日期/顺序判断错** | ~24% | festival 3周→6周、Paris vs Hawaii 顺序 | 抽取的 time 字段留空或错位，导致 DATE_DIFF/排序用错锚点 |
| **抽取漏** | ~21% | suburbs、Emma、Transcriptionist、3 doctors | 关键实体/事实未被 LLM 抽成 fact（抽取基座残缺点） |
| **拒答破坏** | ~7% | gpt4_372c3eed_abs（应拒答却假设 Master's 2 年） | Answer 指令在「证据不足」时仍强行凑答案 |
| **偏好主题错位** | ~10% | AI healthcare→答成 edtech、Miami hotel→答成东京 | 偏好 topic 匹配按词交集召回，词面不一致时命中错误主题 |

**结论**：瓶颈已从「结构编排」转移到「LLM 各环节的语义质量」——即抽取完整性、时间字段规范化、拒答判断。这是单 LLM 人工结构的天花板，也是下一阶段（挑战档）自动化要主攻的方向。

## 2.3 方法为什么能复用到同一数据集的新问题

我们刻意用一条**铁律**约束迭代，保证方法可复用而非过拟合：

> **只针对「出错方式（机制）」优化，绝不针对「答案（内容）」设计。**（`docs/OPTIMIZATION_GUARDRAILS.md`）

每次改代码/调 prompt 前自检三问：
1. 换一批题，这个改法还成立吗？
2. 改的是「机制」还是「内容」？
3. 有没有从某道题的答案里提炼出的硬编码？

**历史上被铁律拦下的过拟合改动**：只抽 user 消息（≈把助手内容当噪声）、固定 attribute 词表、按单题答案调筛选阈值（IDF 加权一度引入、因副作用回滚）。

**为什么能泛化的机制证据**（每个机制都在多道未见题上生效）：
- **事实级倒排 + 结构化抽取**：把「稀疏关键事实」从长上下文中结构化召回，是「未检索到」类错误的通用解药（validation 里 Instagram 1300、ethnicity、Page Turners 顺序等多题同机制修复）。
- **新旧值冲突消解（Resolve 取最新）**：对一切「知识更新」类题通用（therapist weekly、cat 9 months、followers 1300 同机制）。
- **确定性计算下沉**：对一切「时间差/求和/计数」类题通用（29 天、14 天、2 辆、90 分钟等同机制）。
- **偏好 topic 匹配 + 个性化注入**：对一切「偏好个性化」类题通用。

---

# 三、挑战档（8 分）

## 3.1 可自动化的部分提炼成明确结构

当前整个闭环中，**人（黄仁豪/我）手动参与了**：①设计节点结构 ②写 Java 代码/flow JSON ③写抽取/筛选/作答 prompt ④诊断失败归因 ⑤决定下一轮改哪 ⑥调参数（top-k、prompt 措辞、重试次数）。

把「诊断 → 决策 → 迭代 → 调参」这四步从人手中抽出来，就是**可自动化的结构**：

```
自动优化闭环（本可提炼为独立结构）：
  给定目标(修复率) ─► 跑评测(eval_memory.py) ─► 生成失败归因(按机制分类)
        ▲                                              │
        └── 决策改哪一步(机制级) ◄── 归因结果(计数漏值/日期错/抽取漏/拒答)
                              └──► 调参(prompt 措辞 / top-k / 温度 / 重试)
                              └──► 再评测 ─► 若修复率提升则保留，否则回滚
```

对应到我们的引擎里，这四步**已经以工具的形式存在**（`eval_memory.py` 评测、`diagnose_*.py` 诊断、`extract_*.py` 抽取、git tag 做版本回滚），只是「决策」和「发起下一轮」仍由人触发。把它们串成一个**带目标函数 + 回滚机制的自动循环脚本**，即可把人在回路从「每轮全程手动」降到「只设目标 + 验收」。

## 3.2 「减少人在回路次数」的可测方案

| 维度 | 当前（人工编排，全程手动） | 目标（半自动闭环） | 验证方式 |
|---|---|---|---|
| 每轮迭代人工介入次数 | **5–8 次**（诊断 1 + 决策 1 + 改码/prompt 1–3 + 跑评 1 + 看结果 1–2） | **1–2 次**（设目标 1 + 最终验收 1） | 记录一次完整「失败→修复→复评」循环中，人实际触发了几次动作 |
| 迭代轮数 | 4 轮（v1→v4，42.4%） | ≤3 轮达到同等修复率 | 自动闭环在 design 集上跑，对比达到 42.4% 所用的轮数 |
| 修复率 | design 42.4% / validation 27.5% | 不低于人工（±2pp 内） | 同一 design/validation 切分下复评 |
| 可复现性 | 依赖人全程在场 | 一条命令 `python auto_opt.py --target 0.42` 复现 | 从零环境跑通并得到同量级结果 |

**具体可测的验证脚本**（挑战档的「可测」落点）：`auto_opt.py` 自动循环，内部每轮：
1. `eval_memory.py 8 design_qids.json` 出答案；
2. `diagnose.py` 按机制归因（复用本报告 2.2 的五类模式，纯规则匹配，不需人看）；
3. 按归因选一个「机制级」改动动作（候选：动态 top-k / DATE_DIFF 锚点修正 / 抽取 prompt 补一条规范 / Answer 拒答阈值）；
4. 复评，修复率上升则保留、下降则回滚（git tag 回退）；
5. 达到目标或轮次用尽则停，输出最终报告。

人只在一头一尾出现：**设目标**（`--target`）与**看最终报告**。当前人工全程 = 5–8 次/轮，目标是 1–2 次/轮，验证就是数 `auto_opt.py` 日志里 `[human_required]` 的触发次数。

---

# 四、复现说明（附录）

- **后端**：`rsi-flow-spring-boot`，启动类 `AppTestStarter`（core-test，内嵌 MariaDB，JDBC host 已改 127.0.0.1），VM options 加 `-Dllm.base.url=https://uniapi.thingo.com.cn/v1 -Dllm.api.key=... -Dllm.model=qwen3.5-plus`，端口 39910。
- **记忆代码**：`core-flow/.../flow/Memory/{store,client,code}/`（MemoryStore 静态单例、LlmClient、8 个 FlowCode 节点）。
- **flow JSON**：`core-flow/.../resources/flow/Orchestration/flow-memory-write.json`、`flow-memory-query.json`。
- **评测**：`tools/eval_memory.py 8 <qid文件>`（write 命中缓存秒回，query 并发 8）。
- **数据**：`data/memory_eval/`（chunks_ctx0~4.json、questions.json、design_qids.json、validation_qids.json、final_qids.json）。
- **版本固化**：git tag `memory-v4-design-25of59`（c16e6ca）。
- **铁律**：`docs/OPTIMIZATION_GUARDRAILS.md`。
