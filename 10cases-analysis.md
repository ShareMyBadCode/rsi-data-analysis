# 10 套人工编排结构分析

> 针对 MemoryAgentBench 中选定的 10 道错题，逐题分析其 baseline 失败根因，并据此**人工设计一套专属的编排结构**（前端画布节点序列 → 后端实际执行步骤），修复前后对照。

## 一、总览：10 题 → 5 类失败机制 → 4 套骨架

10 道题的 baseline（RAG 检索 + LLM 生成）失败，可归为 5 类**机制性失败**（不针对答案内容，只针对出错方式）。每类机制对应一套骨架，骨架间的差异仅在于"读链路是否经过冲突裁决（Resolve）"和"是否经过确定性计算（Aggregate）"。

| 骨架 | 失败机制 | 读链路节点序列 | 对应题目 |
|---|---|---|---|
| **K · 知识更新** | 新旧值冲突，答了旧值 | QP→QE→RT→**RS**→SF→AN（含 Resolve，无计算） | e61a7584、2698e78f、a2f3aa27 |
| **T · 时间推理** | 日期差需计算，LLM 心算错 | QP→QE→RT→SF→**AG**→AN（含 Aggregate，无 Resolve） | 2c63a862、9a707b82、gpt4_59149c78 |
| **M · 多会话聚合** | 分散事实需计数/求差 | QP→QE→RT→SF→**AG**→AN（含 Aggregate） | 5a7937c8、d905b33f |
| **P · 偏好个性化** | 证据完整但未个性化 | QP→QE→RT→SF→AN（无 Resolve 无 Aggregate） | 1da05512 |
| **U · 会话对象** | 词法零交集检索不到 | QP→QE→RT→SF→AN（靠 QueryExpand 同义词） | 3f1e9474 |

节点缩写：QP 问题解析、QE 查询扩展、RT 多路检索、RS 冲突裁决、SF 语义筛选、AG 确定性计算、AN 作答。（写链路 FE 事实抽取→MW 写入记忆为 10 套共用，不参与差异）

**设计原则**：每个节点解决一类可复用的机制问题——
- **Resolve** 解决"同实体多条事实取最新"（新旧值冲突）；
- **Aggregate** 解决"把算数从 LLM 手里抢过来"（确定性计算，避免心算错）；
- **QueryExpand** 解决"词法零交集"（同义词扩展召回）；
- **Retrieve 偏好 topic** 解决"偏好未个性化"。

---

## 二、逐题详细分析

### 案例 1 · e61a7584（骨架 K · 知识更新）

- **问题**：`How long have I had my cat, Luna?`
- **标准答案**：`9 months`
- **Baseline 失败**：检索到(完整)，但**新旧值冲突**——早期记录"养了几个月"与最新记录"9 months"并存，baseline 未按时间取最新，答了旧值。
- **编排结构**：`QP → QE → RT → RS → SF → AN`（6 节点）

| 节点 | 在这题中的作用 |
|---|---|
| QP 问题解析 | 判别 PLAIN 操作，提取关键词 cat/Luna/long |
| QE 查询扩展 | cat→kitten/pet 等同义词，扩大召回 |
| RT 多路检索 | 检索 Luna 相关的全部"养猫时长"事实（含新旧多条） |
| **RS 冲突裁决** | **核心**：按 entity=Luna、attribute=age 分组，取 time 最新的那条 → 得到"9 months" |
| SF 语义筛选 | 从裁决后的事实挑出与问题直接相关的 value |
| AN 作答 | 注入证据作答 → `9 months` |

- **为什么这样设计**：失败根因是"新旧值冲突未取最新"，这是知识更新类问题的通用机制。加一个 Resolve 节点（按时间戳取最新）即可修复，无需计算（本题不涉及算术）。

---

### 案例 2 · 2698e78f（骨架 K · 知识更新）

- **问题**：`How often do I see my therapist, Dr. Smith?`
- **标准答案**：`every week`
- **Baseline 失败**：检索到(完整)，但答了旧值 `every two weeks`——4 月的旧记录未被 11 月的新记录覆盖。
- **编排结构**：`QP → QE → RT → RS → SF → AN`
- **核心机制**：与案例 1 同构（新旧值冲突）。Resolve 把 therapist 频率的新旧两条事实按 time 取最新 → `every week`。
- **复用性**：同一套骨架可覆盖所有"记录被更新"的题（这正是知识更新类型的设计意图）。

---

### 案例 3 · a2f3aa27（骨架 K · 知识更新）

- **问题**：`How many followers do I have on Instagram now?`
- **标准答案**：`1300`
- **Baseline 失败**：检索到(完整)，答了旧值 `1250`（粉丝数从 1250 涨到 1300，未取最新）。
- **编排结构**：`QP → QE → RT → RS → SF → AN`
- **核心机制**：新旧值冲突，Resolve 取最新 → `1300`。注意本题有"now"关键词，强调当前值，Resolve 的时间排序天然契合。

---

### 案例 4 · 2c63a862（骨架 T · 时间推理）

- **问题**：`How many days did it take for me to find a house I loved after starting to work with Rachel?`
- **标准答案**：`14 days`
- **Baseline 失败**：检索到(部分)，起始(2/15)与结束(3/1)**跨月**，两条事实分散；且 baseline 让 LLM 心算日期差，易错。
- **编排结构**：`QP → QE → RT → SF → AG → AN`（6 节点，含 Aggregate 无 Resolve）

| 节点 | 作用 |
|---|---|
| QP | 判别 DATE_DIFF 操作（"how many days"） |
| QE | house→home、Rachel→agent 同义词 |
| RT | 检索找房起始/结束两条事实 |
| SF | 挑出 2/15 和 3/1 两个日期 |
| **AG 确定性计算** | **核心**：纯 Java `ChronoUnit.DAYS` 算 2/15→3/1 = 14 天，不靠 LLM 心算 |
| AN | 作答 → `14 days` |

- **为什么这样设计**：失败根因是"日期差计算依赖 LLM 心算，跨月必错"。把计算下沉到确定性 Java 节点（Aggregate），杜绝心算误差。这是时间推理类题的通用机制。

---

### 案例 5 · 9a707b82（骨架 T · 时间推理）

- **问题**：`I mentioned cooking something for my friend a couple of days ago. What was it?`
- **标准答案**：`a chocolate cake`
- **Baseline 失败**：**未检索到**——"a couple of days ago"是时间词而非实体词，与答案"chocolate cake"无词法交集，倒排索引检索不到。
- **编排结构**：`QP → QE → RT → SF → AG → AN`
- **核心机制**：时间词导致检索失败。QE 扩展时间同义词 + AG 算"几天前"的日期 → 用日期定位到那条"给朋友做蛋糕"的事实。
- **复用性**：所有"XX 时间前发生了啥"的题都适用（时间词检索是 temporal-reasoning 的通用难点）。

---

### 案例 6 · gpt4_59149c78（骨架 T · 时间推理）

- **问题**：`I mentioned that I participated in an art-related event two weeks ago. Where was that event held at?`
- **标准答案**：`The Metropolitan Museum of Art`
- **Baseline 失败**：**未检索到**——"two weeks ago"是时间词，与"art-related event"无词法交集。
- **编排结构**：`QP → QE → RT → SF → AG → AN`
- **核心机制**：AG 算"两周前"= 1/15，用日期定位那次艺术活动，取地点事实 → Met Museum。

---

### 案例 7 · 5a7937c8（骨架 M · 多会话聚合）

- **问题**：`How many days did I spend participating in faith-related activities in December?`
- **标准答案**：`3 days`
- **Baseline 失败**：检索到(部分)——3 次活动分散在 3 个 session（12/10、12/17、12/24），未聚合计数。
- **编排结构**：`QP → QE → RT → SF → AG → AN`

| 节点 | 作用 |
|---|---|
| QP | 判别 COUNT 操作（"how many days"） |
| QE | faith→religious、activity→event 同义词 |
| RT | 检索 12 月的信仰活动事实（分散在 3 个 session） |
| SF | 挑出 3 个活动日期 |
| **AG 确定性计算** | **核心**：COUNT 去重计数 → 3 天 |
| AN | 作答 → `3 days` |

- **为什么这样设计**：失败根因是"分散事实未聚合计数"。Aggregate 的 COUNT 把跨 session 的事实聚合去重，确定性计数。

---

### 案例 8 · d905b33f（骨架 M · 多会话聚合）

- **问题**：`What percentage discount did I get on the book from my favorite author?`
- **标准答案**：`20%`
- **Baseline 失败**：**未检索到**——原价 $30 与实付 $24 散落在不同消息，未聚合算百分比。
- **编排结构**：`QP → QE → RT → SF → AG → AN`
- **核心机制**：AG 的 DIFF 确定性算 `($30-$24)/$30 = 20%`，避免 LLM 心算百分比出错。

---

### 案例 9 · 1da05512（骨架 P · 偏好个性化）

- **问题**：`I'm trying to decide whether to buy a NAS device now or wait. What do you think?`
- **标准答案**：个性化建议（需提及外部硬盘备份现状 + NAS 便利性）
- **Baseline 失败**：检索到(完整)，但**未个性化**——外部硬盘备份、NAS 便利、数据安全顾虑等偏好没被采纳。
- **编排结构**：`QP → QE → RT → SF → AN`（5 节点，无 Resolve 无 Aggregate）

| 节点 | 作用 |
|---|---|
| QP | 判别 PLAIN（决策建议类） |
| QE | NAS→network storage 同义词 |
| **RT 偏好 topic 匹配** | **核心**：按 topic+statement 检索偏好（备份习惯、NAS 偏好），而非只查事实 |
| SF | 挑出相关偏好 value |
| AN | 注入偏好个性化作答 → 提到外部硬盘 + NAS 便利 |

- **为什么这样设计**：失败根因是"偏好未个性化"。偏好是主观倾向（非客观事实），不需要 Resolve（无新旧冲突）也不需要 Aggregate（无计算），关键是 Retrieve 要按 topic 命中偏好、Answer 要注入偏好作答。

---

### 案例 10 · 3f1e9474（骨架 U · 会话对象）

- **问题**：`Who did I have a conversation with about destiny?`
- **标准答案**：`Sarah`
- **Baseline 失败**：**未检索到**——"destiny/conversation"与答案"Sarah"无词法交集，事实级倒排检索不到对话对象。
- **编排结构**：`QP → QE → RT → SF → AN`（5 节点）

| 节点 | 作用 |
|---|---|
| QP | 判别 PLAIN，提取关键词 destiny/conversation |
| **QE 同义词扩展** | **核心**：destiny→fate、conversation→talk，扩大召回 |
| RT | 检索对话对象实体事实 |
| SF | 挑出对话对象 value |
| AN | 作答 → `Sarah` |

- **为什么这样设计**：失败根因是"词法零交集"。QueryExpand 的同义词表把题目用词映射到记忆里的实际用词，消除零交集。这是会话对象类（user 相关）题的通用机制。

---

## 三、为什么"人工编排结构"有效（机制归纳）

10 套结构虽然各不相同，但都遵循同一条原则：**把 LLM 不可靠的环节，下沉到确定性的结构化节点**。

| 不可靠环节 | 结构化方案 | 节点 |
|---|---|---|
| 新旧值冲突（答旧值） | 按时间戳取最新 | Resolve |
| 算术/日期计算（心算错） | 纯 Java 确定性计算 | Aggregate |
| 词法零交集（检索不到） | 同义词扩展召回 | QueryExpand |
| 偏好未个性化 | 偏好 topic 匹配 + 注入作答 | Retrieve + Answer |
| 分散事实未聚合 | 确定性计数/求差 | Aggregate |

**为什么前端编排结构能影响后端执行**：前端画布的节点序列（elements 顺序 + links 方向）被序列化为 `structure` JSON 传给后端 `FLOW_RUN`；后端 `FlowCodeRun` 解析 structure → 拓扑排序 → 按序执行每个节点的 Java 方法 → 数据沿链路流动（query_plan → evidence → filtered_result → computed_result → answer）。因此，前端"选择哪些节点、按什么顺序连"直接决定了后端"执行哪些处理步骤、按什么顺序"——这就是人工编排（而非 LLM 自由生成）的价值：**每一步都可解释、可复用、可针对失败机制裁剪**。

## 四、复现

- 后端：`core-test` 模块 `AppTestStarter`（内嵌 MariaDB + Tomcat 39910），VM 参数 `-Dllm.base.url/-Dllm.api.key/-Dllm.model`。
- 前端：`rsi-flow-platform` 目录 `pnpm dev` → http://localhost:3000，点击「运行 10 套」自动循环 10 套（`memory_demos.tsx` 定义 10 套 structure）。
- 后端流程：`FlowCodeRun.java`（structure 驱动解释器）解析画布 JSON，直接驱动 9 个 `FLOW_CODE_XXX` 节点。
