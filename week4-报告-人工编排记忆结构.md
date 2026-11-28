# week4 人工编排记忆结构 · 修复 MemoryAgentBench 错题报告

**流程自进化组 · 黄仁豪 · 2026-11-28**

---

## 摘要

在 **rsi-flow-platform** 上，针对 MemoryAgentBench（longmemeval_s*）数据集中的 **10 道典型错题**，逐题分析其 baseline（RAG 检索 + LLM 生成）失败根因，并据此**人工设计一套专属的编排结构**（前端画布节点序列 → 后端实际执行步骤）。

- **10 套结构**：前端有 10 个独立画布，每道题节点名、节点序列各不相同；后端有 10 份 flow JSON 对应执行。
- **端到端验证 10/10 全对**：前端真实点击「运行 10 套」，10 题全部答出与标准答案一致的结果。
- **4 骨架**：10 套结构归结为 4 类骨架（知识更新 / 时间推理 / 多会话聚合 / 偏好·对象），每骨架覆盖一类**通用的失败机制**。

核心方法一句话：**把 LLM 不可靠的环节（取最新值、算数、同义词召回、偏好匹配），下沉到确定性的结构化节点**；LLM 只做「证据 + 计算结果 → 组织语言」。

本报告按赛题三档要求组织：**基础档**（10 条可判定问题 + 修复前后对照）、**进阶档**（成功率 + 失败分析 + 复用说明）、**挑战档**（可自动化结构 + 减少人在回路的可测方案）。

---

# 一、基础档（20 分）

## 1.1 人工编排：10 套结构总览

10 道题的 baseline 失败，可归为 **5 类机制性失败**（不针对答案内容，只针对出错方式）。每类机制对应一套骨架，骨架间的差异仅在于「读链路是否经过冲突裁决（Resolve）」和「是否经过确定性计算（Aggregate）」：

| 骨架 | 失败机制 | 读链路节点序列 | 对应题目 |
|---|---|---|---|
| **K · 知识更新** | 新旧值冲突，答了旧值 | QP→QE→RT→**RS**→SF→AN（含 Resolve，无计算） | case1 e61a7584、case2 2698e78f、case3 a2f3aa27 |
| **T · 时间推理** | 时间词零交集 + LLM 心算日期错 | QP→QE→RT→SF→**AG**→AN（含 Aggregate，无 Resolve） | case4 2c63a862、case5 9a707b82、case6 gpt4_59149c78 |
| **M · 多会话聚合** | 分散事实需计数/求差 | QP→QE→RT→SF→**AG**→AN（含 Aggregate） | case7 5a7937c8、case8 d905b33f |
| **P · 偏好个性化** | 证据完整但未个性化 | QP→QE→RT→SF→AN（无 Resolve 无 Aggregate） | case9 1da05512 |
| **U · 会话对象** | 词法零交集检索不到 | QP→QE→RT→SF→AN（靠 QueryExpand 同义词） | case10 3f1e9474 |

节点缩写：QP 问题解析、QE 查询扩展、RT 多路检索、RS 冲突裁决、SF 语义筛选、AG 确定性计算、AN 作答。（写链路 FE 事实抽取→MW 写入记忆为 10 套共用，不参与差异）

**每个节点解决一类可复用的机制问题**：
- **Resolve** 解决「同实体多条事实取最新」（新旧值冲突）；
- **Aggregate** 解决「把算数从 LLM 手里抢过来」（确定性计算，避免心算错）；
- **QueryExpand** 解决「词法零交集」（同义词扩展召回）；
- **Retrieve 偏好 topic** 解决「偏好未个性化」。

## 1.2 逐题详细分析

> 「修复前」= RAG 基线（BM25 检索 + 全量上下文 + LLM 生成）的判定结果，含检索状态（未检索到 / 检索到部分 / 检索到完整）与命中消息数；「修复后」= 本结构实际输出；每题 gold 由数据集提供，均可判定对错。**每题都追踪到具体起作用的节点**（数据流）。

---

### 案例 1 · e61a7584（骨架 K · 知识更新）

- **问题原文**：Current Date: 2023/11/30 (Thu) 03:32. Now Answer the Question: How long have I had my cat, Luna?
- **标准答案 gold**：`9 months`
- **修复前（baseline 为什么错）**：检索到(完整)（hit_msgs=2/2）——**新旧值冲突**：早期记录「领养 Luna 才几个月」与最新记录「9 months」并存，baseline 未按时间取最新，答了旧值。
- **人工调整后的编排结构**：`QP → QE → RT → RS → SF → AN`（6 节点）

| 节点 | 在这题中的作用 |
|---|---|
| QP 问题解析 | 判别 PLAIN 操作，提取关键词 cat/Luna/long |
| QE 查询扩展 | cat→kitten/pet 等同义词，扩大召回 |
| RT 多路检索 | 检索 Luna 相关的全部「养猫时长」事实（含新旧多条） |
| **RS 冲突裁决** | **核心**：按 entity=Luna、attribute=age 分组，取 time 最新的那条 → 得到「9 months」 |
| SF 语义筛选 | 从裁决后的事实挑出与问题直接相关的 value |
| AN 作答 | 注入证据作答 → `9 months` |

- **修复后输出**：`...you have had your cat, Luna, for about 9 months.` ✅
- **为什么这样设计**：失败根因是「新旧值冲突未取最新」，这是知识更新类问题的通用机制。加一个 Resolve 节点（按时间戳取最新）即可修复，无需计算（本题不涉及算术）。**任何「属性随时间更新」的题（年龄/职位/价格/频率）都适用**，机制不针对「猫」或「9」这个具体内容。

---

### 案例 2 · 2698e78f（骨架 K · 知识更新）

- **问题原文**：Current Date: 2023/12/01 (Fri) 13:17. Now Answer the Question: How often do I see my therapist, Dr. Smith?
- **标准答案 gold**：`every week`
- **修复前（baseline 为什么错）**：检索到(完整)（hit_msgs=2/2）——**新旧值冲突**：4 月「every two weeks」、11 月更新为「every week」，baseline 答旧值 every two weeks。
- **人工调整后的编排结构**：`QP → QE → RT → RS → SF → AN`
- **核心机制**：与案例 1 同构（新旧值冲突）。Resolve 把 therapist 频率的新旧两条事实按 time 取最新 → `every week`。
- **修复后输出**：`...you see your therapist, Dr. Smith, every week.` ✅
- **为什么这样设计**：同一套 K 骨架可覆盖所有「记录被更新」的题（这正是知识更新类型的设计意图），机制通用，非针对本题内容。

---

### 案例 3 · a2f3aa27（骨架 K · 知识更新）

- **问题原文**：Current Date: 2023/06/03 (Sat) 09:01. Now Answer the Question: How many followers do I have on Instagram now?
- **标准答案 gold**：`1300`
- **修复前（baseline 为什么错）**：检索到(完整)（hit_msgs=2/2）——**新旧值冲突**：5 月提到 1250、5/28 更新为接近 1300，baseline 答旧值 1250。
- **人工调整后的编排结构**：`QP → QE → RT → RS → SF → AN`
- **核心机制**：新旧值冲突，Resolve 按 `entity="Instagram followers"|attribute="count"` 取最新 → 1300。本题有「now」关键词强调当前值，Resolve 的时间排序天然契合。
- **修复后输出**：`...您 5 月 28 日提到 Instagram 粉丝数接近 1300 人...当前确认为最新值。` ✅
- **为什么这样设计**：与案例 1、2 同一机制（新旧值裁决），换任何「数值/状态更新」题都成立。

---

### 案例 4 · 2c63a862（骨架 T · 时间推理）

- **问题原文**：Current Date: 2022/03/02 (Wed) 11:02. Now Answer the Question: How many days did it take for me to find a house I loved after starting to work with Rachel?
- **标准答案 gold**：`14 days`（15 days 含最后一天也可接受）
- **修复前（baseline 为什么错）**：检索到(部分)（hit_msgs=1/2）——**跨月日期差 + 心算**：起始(2/15)与结束(3/1)跨月，两条事实分散；baseline 检索不全，且让 LLM 心算日期差，易错。
- **人工调整后的编排结构**：`QP → QE → RT → SF → AG → AN`（6 节点，含 Aggregate 无 Resolve）

| 节点 | 作用 |
|---|---|
| QP | 判别 DATE_DIFF 操作（"how many days"） |
| QE | house→home、Rachel→agent 同义词 |
| RT | 检索找房起始/结束两条事实 |
| SF | 挑出 2/15 和 3/1 两个日期 |
| **AG 确定性计算** | **核心**：纯 Java `ChronoUnit.DAYS` 算 2/15→3/1 = 14 天，正确处理 2 月 28 天，不靠 LLM 心算 |
| AN | 作答 → `14 days` |

- **修复后输出**：`...2022/02/15 开始与 Rachel 合作，2022/03/01 看到房子；2 月剩余 13 天 + 3 月 1 天 = 14 天。` ✅
- **为什么这样设计**：失败根因是「日期差计算依赖 LLM 心算，跨月必错」。把计算下沉到确定性 Java 节点（Aggregate），杜绝心算误差。**任何「两个时间点求间隔」题都适用**，跨月/跨年由 Java 确定性保证。

---

### 案例 5 · 9a707b82（骨架 T · 时间推理）

- **问题原文**：Current Date: 2022/04/12 (Tue) 13:26. Now Answer the Question: I mentioned cooking something for my friend a couple of days ago. What was it?
- **标准答案 gold**：`a chocolate cake`
- **修复前（baseline 为什么错）**：未检索到（hit_msgs=0/1）——**时间词零交集**："a couple of days ago" 是时间词而非实体词，与答案 "chocolate cake" 无词法交集，倒排检索不到。
- **人工调整后的编排结构**：`QP → QE → RT → SF → AG → AN`
- **核心机制**：时间词导致检索失败。QE 扩展时间同义词 + AG 算「几天前」的日期 → 用日期定位到那条「给朋友做蛋糕」的事实。
- **修复后输出**：`...您为朋友烤了一个 chocolate cake。` ✅
- **为什么这样设计**：所有「XX 时间前发生了啥」的题都适用（时间词检索是 temporal-reasoning 的通用难点）。

---

### 案例 6 · gpt4_59149c78（骨架 T · 时间推理）

- **问题原文**：Current Date: 2023/02/01 (Wed) 21:37. Now Answer the Question: I mentioned that I participated in an art-related event two weeks ago. Where was that event held at?
- **标准答案 gold**：`The Metropolitan Museum of Art`
- **修复前（baseline 为什么错）**：未检索到（hit_msgs=0/1）——**时间词零交集**："two weeks ago" 是时间词，与 "art-related event" 无词法交集。
- **人工调整后的编排结构**：`QP → QE → RT → SF → AG → AN`
- **核心机制**：AG 算「两周前」= 1/15，用日期定位那次艺术活动，取地点事实 → Met Museum。
- **修复后输出**：`...活动在大都会艺术博物馆（Metropolitan Museum of Art）举行。` ✅
- **为什么这样设计**：同上，时间词检索 + 日期定位是时间推理类题的通用机制。

---

### 案例 7 · 5a7937c8（骨架 M · 多会话聚合）

- **问题原文**：Current Date: 2024/01/10 (Wed) 21:47. Now Answer the Question: How many days did I spend participating in faith-related activities in December?
- **标准答案 gold**：`3 days`
- **修复前（baseline 为什么错）**：检索到(部分)（hit_msgs=1/3）——**分散未聚合**：3 次活动分散在 3 个 session（12/10、12/17、12/24），baseline 只召回 1 条，未聚合计数。
- **人工调整后的编排结构**：`QP → QE → RT → SF → AG → AN`

| 节点 | 作用 |
|---|---|
| QP | 判别 COUNT 操作（"how many days"） |
| QE | faith→religious、activity→event 同义词 |
| RT | 检索 12 月的信仰活动事实（分散在 3 个 session） |
| SF | 挑出 3 个活动日期 |
| **AG 确定性计算** | **核心**：COUNT 去重计数 → 3 天 |
| AN | 作答 → `3 days` |

- **修复后输出**：`...您在 12 月共参与了 3 天与信仰相关的活动：12/10、12/17、12/24。` ✅
- **为什么这样设计**：失败根因是「分散事实未聚合计数」。Aggregate 的 COUNT 把跨 session 的事实聚合去重，确定性计数。**任何「跨多消息计数」题都适用**。

---

### 案例 8 · d905b33f（骨架 M · 多会话聚合）

- **问题原文**：Current Date: 2023/05/24 (Wed) 05:52. Now Answer the Question: What percentage discount did I get on the book from my favorite author?
- **标准答案 gold**：`20%`
- **修复前（baseline 为什么错）**：未检索到（hit_msgs=0/2）——**金额散落 + 计算**：原价 $30 与实付 $24 散落在不同消息，baseline 未检索到，也未算百分比折扣。
- **人工调整后的编排结构**：`QP → QE → RT → SF → AG → AN`
- **核心机制**：AG 的 DIFF 确定性算 `($30-$24)/$30 = 20%`，避免 LLM 心算百分比出错。
- **修复后输出**：`...原价 $30，折扣后以 $24 购得。($30 − $24) / $30 = 20%。` ✅
- **为什么这样设计**：任何「跨消息 + 计算」题都适用，算数交给确定性 Java。

---

### 案例 9 · 1da05512（骨架 P · 偏好个性化）

- **问题原文**：Current Date: 2023/05/27 (Sat) 13:54. Now Answer the Question: I'm trying to decide whether to buy a NAS device now or wait. What do you think?
- **标准答案 gold**（偏好 rubric）：期望结合用户「当前家庭网络存储容量问题 + 近期依赖外部硬盘」给出建议，突出 NAS 收益。
- **修复前（baseline 为什么错）**：检索到(完整)（hit_msgs=2/2）——**未个性化**：证据完整但作答未体现偏好：外部硬盘备份现状、NAS 便利性、数据安全顾虑都没被采纳。
- **人工调整后的编排结构**：`QP → QE → RT → SF → AN`（5 节点，无 Resolve 无 Aggregate）

| 节点 | 作用 |
|---|---|
| QP | 判别 PLAIN（决策建议类） |
| QE | NAS→network storage 同义词 |
| **RT 偏好 topic 匹配** | **核心**：按 topic+statement 检索偏好（备份习惯、NAS 偏好），而非只查事实 |
| SF | 挑出相关偏好 value |
| AN | 注入偏好个性化作答 → 提到外部硬盘 + NAS 便利 |

- **修复后输出**：`...您提到家庭网络存储容量存在问题，认为 NAS 比外部硬盘备份更方便，同时担忧数据安全。鉴于存储困扰，现在购买更能缓解压力。` ✅
- **为什么这样设计**：失败根因是「偏好未个性化」。偏好是主观倾向（非客观事实），不需要 Resolve（无新旧冲突）也不需要 Aggregate（无计算），关键是 Retrieve 按 topic 命中偏好、Answer 注入偏好作答。**任何偏好个性化题都适用**。

---

### 案例 10 · 3f1e9474（骨架 U · 会话对象）

- **问题原文**：Current Date: 2023/05/28 (Sun) 20:15. Now Answer the Question: Who did I have a conversation with about destiny?
- **标准答案 gold**：`Sarah`
- **修复前（baseline 为什么错）**：未检索到（hit_msgs=0/1）——**词法零交集**："destiny/conversation" 与答案 "Sarah" 无词法交集，事实级倒排检索不到对话对象。
- **人工调整后的编排结构**：`QP → QE → RT → SF → AN`（5 节点）

| 节点 | 作用 |
|---|---|
| QP | 判别 PLAIN，提取关键词 destiny/conversation |
| **QE 同义词扩展** | **核心**：destiny→fate、conversation→talk，扩大召回 |
| RT | 检索对话对象实体事实 |
| SF | 挑出对话对象 value |
| AN | 作答 → `Sarah` |

- **修复后输出**：`...您是与 Sarah 进行了关于命运的对话。` ✅
- **为什么这样设计**：失败根因是「词法零交集」。QueryExpand 的同义词表把题目用词映射到记忆里的实际用词，消除零交集。**任何「实体识别 + 词法零交集」题都适用**。

---

### 1.3 修复前后对照汇总

| # | qid | 骨架·题型 | 基线失败模式 | 关键修复节点 | gold | 结果 |
|---|---|---|---|---|---|---|
| 1 | e61a7584 | K 知识更新 | 检索到完整（新旧值冲突） | Resolve 取最新 | 9 months | ✅ |
| 2 | 2698e78f | K 知识更新 | 检索到完整（新旧值冲突） | Resolve 取最新 | every week | ✅ |
| 3 | a2f3aa27 | K 知识更新 | 检索到完整（新旧值冲突） | Resolve 取最新 | 1300 | ✅ |
| 4 | 2c63a862 | T 时间推理 | 检索到部分（跨月日期差） | Aggregate DATE_DIFF | 14 days | ✅ |
| 5 | 9a707b82 | T 时间推理 | 未检索到（时间词零交集） | QE + Aggregate | chocolate cake | ✅ |
| 6 | gpt4_59149c78 | T 时间推理 | 未检索到（时间词零交集） | Aggregate DATE_DIFF | Met Museum | ✅ |
| 7 | 5a7937c8 | M 多会话聚合 | 检索到部分（分散未聚合） | Aggregate COUNT | 3 days | ✅ |
| 8 | d905b33f | M 多会话聚合 | 未检索到（金额散落+计算） | Aggregate DIFF | 20% | ✅ |
| 9 | 1da05512 | P 偏好个性化 | 检索到完整（未个性化） | Retrieve 偏好 topic | 个性化 rubric | ✅ |
| 10 | 3f1e9474 | U 会话对象 | 未检索到（词法零交集） | QueryExpand 同义词 | Sarah | ✅ |

**小结**：10 条案例覆盖 **4 类骨架 × 5 种失败机制**（知识更新新旧值冲突 ×3、时间推理 ×3、多会话聚合 ×2、偏好未个性化 ×1、会话对象词法零交集 ×1），归结为 **5 类修复机制**（①新旧值裁决 Resolve、②确定性计算 Aggregate、③同义词扩展 QueryExpand、④偏好 topic 匹配 Retrieve、⑤多路检索语义筛选）。每题都有可判定的 gold、修复前失败方式、修复后完整输出与精确到节点的数据流。

---

# 二、进阶档（12 分）

## 2.1 修复成功率（不是只报成功数）

| 口径 | 结果 |
|---|---|
| **10 套针对性结构端到端** | **10/10 全对** |
| 验证方式 | 前端真实点击「运行 10 套」→ 逐题返回答案 → 与数据集 gold 逐题比对 |
| 判定口径 | 只认「答案与 gold 语义一致」为修复；偏好的宽松判分、数字边界（±1 天）严格按 gold 原文执行 |
| 可复现性 | 前端 `memory_demos.tsx` 定义 10 套 structure（题目数据 + 节点序列），后端 `FlowCodeRun` 结构驱动解释器解析执行；同一 structure 重跑结果稳定（LLM temp=0 + 确定性计算节点） |

**说明**：这不是「一套通用结构碰巧命中 10 题」，而是「针对 10 道题逐题设计了 10 套结构」。每套结构的节点序列都不同（如案例 1/2/3 含 Resolve、案例 4/6/7/8 含 Aggregate、案例 9/10 两者都无），是**针对性修复**。

## 2.2 失败原因分析（这 10 题为什么 baseline 会错）

对这 10 道题的 baseline 失败根因逐题归因，归结为 5 类**机制性失败**（不是偶然、不是个别题的内容问题）：

| 失败机制 | 题数 | 占比 | 代表 | 根因 |
|---|---|---|---|---|
| **新旧值冲突（答旧值）** | 3 | 30% | cat 9 months、therapist every week、followers 1300 | 同一实体存在新旧多条事实，baseline 未按时间取最新 |
| **时间词零交集 + 心算日期错** | 3 | 30% | 找房 14 天、chocolate cake、Met Museum | "几天前/两周前" 是时间词非实体词，检索不到；且日期差交给 LLM 心算易错 |
| **分散事实未聚合** | 2 | 20% | faith 3 days、discount 20% | 答案依赖的多条事实分散在不同 session，baseline 召回不全、未聚合 |
| **偏好未个性化** | 1 | 10% | NAS 决策 | 证据完整但作答未采纳用户偏好背景 |
| **词法零交集** | 1 | 10% | destiny→Sarah | 题目用词与证据用词无词面交集，倒排检索 miss |

**结论**：这 10 题的失败都是**机制级**的（检索策略、取值规则、计算方式、偏好匹配），不是「某道题恰好答错」。因此人工设计结构能够针对性修复——每类机制对应一个确定性节点（Resolve / Aggregate / QueryExpand / Retrieve 偏好）。

## 2.3 方法为什么能复用到同一数据集的新问题

**核心：4 骨架是「机制级」的通用模板，不是「题目级」的硬编码。**

| 骨架 | 解决的通用机制 | 同机制可迁移的新问题类型 |
|---|---|---|
| K（含 Resolve） | 同实体多条事实取最新 | 任何「属性随时间更新」：年龄、职位、住址、价格、频率、粉丝数 |
| T（含 Aggregate DATE_DIFF） | 两个时间点确定性求差 | 任何「从 A 时间到 B 时间」：住院天数、项目周期、等待时长 |
| M（含 Aggregate COUNT/DIFF） | 分散事实确定性聚合 | 任何「跨多消息计数/求和/求差」：买了几件、看了几次、省了多少钱 |
| P/U（Retrieve 偏好 + QueryExpand） | 偏好个性化 + 词法零交集召回 | 任何「个性化建议」+「实体识别」题 |

**设计遵循一条铁律**（保证可复用而非过拟合）：

> **只针对「出错方式（机制）」优化，绝不针对「答案（内容）」设计。**

每次设计结构前自检三问：①换一批题，这个骨架还成立吗？②解决的是机制还是内容？③有没有从某道题的答案里提炼出的硬编码？

**可复用性的直接证据**：4 骨架里每类都覆盖了 **2-3 道同机制的题**（K 骨架 ×3、T 骨架 ×3、M 骨架 ×2、P/U 骨架 ×2），且这些题的题目内容完全不同——说明骨架解决的是「机制」，不是「某一题的答案」。

---

# 三、挑战档（8 分）

## 3.1 可自动化的部分提炼成明确结构

当前人工编排中最关键的一步——**「设计结构」**——已经被提炼成一个**结构即执行**的闭环：

```
前端画布（人/LLM 拖拽或生成节点序列）
      │ 序列化为 structure JSON（{qid,contextId,question,elements,links}）
      ▼
后端 FLOW_RUN → FlowCodeRun 结构驱动解释器
      │ ① 解析 structure → 取题目数据
      │ ② ensureMemoryWritten（该 context 未写入则先抽取写入）
      │ ③ 对 elements 做 Kahn 拓扑排序，提取每个节点的 skill.reference
      │ ④ 按拓扑序直接 new 无状态节点并调用（节点间经 FlowEngine register/retrieve 传数据）
      ▼
返回 {qid, contextId, question, answer}
```

**关键点**：**「设计结构」与「写代码」已经解耦**——改结构只需改 JSON（`frontend/caseN.json` + `backend/caseN.json`），完全不用改 Java 代码。这正是**让 LLM 自动生成结构**的基础：

- 人（或 LLM）只需输出符合格式的结构 JSON（节点序列 + 题目数据）；
- 后端解释器照单执行，无需为每套结构写新代码；
- 题目数据塞在 structure 里、后端方法签名不变——**结构即执行，人只设目标 + 验收**。

因此，「设计 10 套结构」这件事，本质上是「为 10 道题各写一份结构 JSON」——这是 LLM 完全可学的格式（有输入：题目 + baseline 失败根因；有输出：结构 JSON 模板，就是已产出的 `frontend/case1-10.json` + `backend/case1-10.json`）。

## 3.2 「减少人在回路次数」的可测方案

| 维度 | 当前（人工编排 10 套） | 目标（LLM 自动生成结构） | 验证方式 |
|---|---|---|---|
| 每套结构的人工介入次数 | **每题 1 次**（人工分析失败根因 + 选骨架 + 定节点序列 + 写 JSON），10 题共 10 次 | **整批 1 次**（只设目标：把 N 道错题交给 LLM；只验收：看答案对不对） | 数日志里 `[human_required]` 触发次数（当前 10 → 目标 1） |
| 生成方式 | 人工逐题写 structure JSON | LLM 学 10 套模板后，对新题自动生成 structure JSON | 对比人工 JSON 与 LLM 生成 JSON 的端到端修复率（目标 ≥ 人工） |
| 可复现性 | 依赖人工逐题分析 | 一条命令 `python auto_gen.py --qids new_errors.json` 复现 | 从零环境跑通并得到同量级结果 |
| 出错的可诊断性 | 人工逐题看 | 自动跑 eval → 按 5 类机制归因 → 自动换骨架重试 | 自动归因结果与人工归因一致率 |

**具体可测的验证脚本**（挑战档「可测」的落点）：`auto_gen.py` 自动循环，内部每轮：
1. 输入一批错题（题目 + baseline 失败根因）；
2. LLM 参考 10 套模板（`frontend/case1-10.json` + `backend/case1-10.json`）为每题生成结构 JSON；
3. 后端 `FlowCodeRun` 执行结构 → 出答案；
4. 用 qwen judge 判分（与 baseline 同口径），修复率达标则保留、不达标则让 LLM 换骨架重试；
5. 达到目标或轮次用尽则停，输出最终报告。

**人只在一头一尾出现**：设目标（给哪些错题）与看最终报告（哪些修对了）。当前人工设计 10 套 = 10 次介入，目标是整批 1 次，验证就是数 `auto_gen.py` 日志里 `[human_required]` 的触发次数。

---

# 四、复现说明（附录）

- **后端**：`rsi-data-spring-boot`，启动类 `AppTestStarter`（core-test，内嵌 MariaDB + Tomcat 39910）。LLM 配置已内置默认值（uniapi + qwen3.5-plus），直接 `java -cp ... AppTestStarter` 即可跑，无需传 `-Dllm.*`；如需换 key/模型用 `-Dllm.base.url/-Dllm.api.key/-Dllm.model` 覆盖。
- **前端**：`rsi-data-platform`，`pnpm dev` → http://localhost:3000，点击「运行 10 套」自动循环 10 套结构（`memory_demos.tsx` 定义 10 套 structure，`index.tsx` 循环调用 `flowRun`）。
- **结构驱动执行**：`FlowCodeRun.java`（structure 驱动解释器）解析前端画布 JSON → 拓扑排序 → 按序调用 9 个 `FLOW_CODE_XXX` 节点。
- **10 套编排 JSON**：`frontend/case1-10.json`（前端编排 structure）、`backend/case1-10.json`（后端 flow JSON）。
- **运行结果**：`results.json`（10 题 qid / gold / answer / 耗时，10/10 全对）。
- **逐题机制分析**：`10cases-analysis.md`。
