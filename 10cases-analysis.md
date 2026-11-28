# 10 条案例：为什么会这样（机制分析）

每题的编排都是「针对该题 baseline 失败根因」人工设计的：先把 LLM 不可靠的环节下沉到确定性节点（Resolve 取最新 / Aggregate 算数 / QueryExpand 同义词 / Retrieve 偏好），再让 Answer 只做「证据 + 计算结果 → 组织语言」。

## 4 骨架 → 10 案例映射
| 骨架 | 失败机制 | 关键节点 | 案例 |
|------|---------|---------|------|
| K 知识更新 | 新旧值冲突（答旧值） | Resolve 取最新 | case1/2/3 |
| T 时间推理 | 时间词零交集 + LLM 算日期错 | QueryExpand + Aggregate DATE_DIFF | case4/5/6 |
| M 多会话聚合 | 事实分散未聚合 | Aggregate COUNT/DIFF | case7/8 |
| P 偏好 / U 对象 | 未个性化 / 词法零交集 | Retrieve 偏好 + QueryExpand 同义词 | case9/10 |

## case1 · 养猫多久（9 months）（e61a7584）

- **问题**： Now Answer the Question: How long have I had my cat, Luna?
- **标准答案**：9 months
- **baseline 为什么错**：检索到(完整) · 新旧值冲突 —— 证据完整但新旧值冲突：早期记录"几个月"与最新记录"9 months"并存，baseline 未取最新时间戳，答了旧值。
- **人参与调整后的编排**（骨架 K · 知识更新（取最新值））：N3 → N4 → N5 → N6 → N65 → N8
- **为什么这样设计**：读链路加 Resolve（冲突裁决）：按 entity|attribute 分组、取 time 最新事实，消解新旧冲突后再作答；不需要 Aggregate。

## case2 · 看治疗师频率（every week）（2698e78f）

- **问题**： Now Answer the Question: How often do I see my therapist, Dr. Smith?
- **标准答案**：every week
- **baseline 为什么错**：检索到(完整) · 旧值覆盖 —— 证据完整但答了旧值"every two weeks"：4 月的旧记录未被 11 月的"every week"新记录覆盖。
- **人参与调整后的编排**（骨架 K · 知识更新（取最新值））：N3 → N4 → N5 → N6 → N65 → N8
- **为什么这样设计**：读链路加 Resolve：新旧两条 therapist 频率事实按 time 取最新，作答用"every week"。

## case3 · Instagram 粉丝数（1300）（a2f3aa27）

- **问题**： Now Answer the Question: How many followers do I have on Instagram now?
- **标准答案**：1300
- **baseline 为什么错**：检索到(完整) · 旧值覆盖 —— 证据完整但答了旧值"1250"：粉丝数从 1250 涨到 1300，baseline 未取最新。
- **人参与调整后的编排**（骨架 K · 知识更新（取最新值））：N3 → N4 → N5 → N6 → N65 → N8
- **为什么这样设计**：读链路加 Resolve：粉丝数新旧两条事实按 time 取最新，作答"1300"。

## case4 · 找房耗时（14 days）（2c63a862）

- **问题**： Now Answer the Question: How many days did it take for me to find a house I loved after starting to work with Rachel?
- **标准答案**：14 days
- **baseline 为什么错**：检索到(部分) · 跨月日期未计算 —— 起始(2/15)与结束(3/1)跨月，两条事实分散；baseline 检索不全且未算日期差（LLM 心算易错）。
- **人参与调整后的编排**（骨架 T · 时间推理（日期差））：N3 → N4 → N5 → N65 → N7 → N8
- **为什么这样设计**：读链路加 Aggregate：DATE_DIFF 用纯 Java ChronoUnit.DAYS 确定性算天数，把算数从 LLM 手中抢过来。

## case5 · 给朋友做了什么（chocolate cake）（9a707b82）

- **问题**： Now Answer the Question: I mentioned cooking something for my friend a couple of days ago. What was it?
- **标准答案**：a chocolate cake
- **baseline 为什么错**：未检索到 · 时间词零交集 —— "a couple of days ago"是时间词而非实体词，与"chocolate cake"无词法交集，baseline 未检索到。
- **人参与调整后的编排**（骨架 T · 时间推理（日期差））：N3 → N4 → N5 → N65 → N7 → N8
- **为什么这样设计**：QueryExpand 扩展时间同义词 + Aggregate DATE_DIFF 定位"几天前"的事件日期，再按日期取事实。

## case6 · 艺术活动地点（Met Museum）（gpt4_59149c78）

- **问题**： Now Answer the Question: I mentioned that I participated in an art-related event two weeks ago. Where was that event held at?
- **标准答案**：The Metropolitan Museum of Art
- **baseline 为什么错**：未检索到 · 时间词零交集 —— "two weeks ago"是时间词，与"art-related event"无词法交集，baseline 未检索到活动地点。
- **人参与调整后的编排**（骨架 T · 时间推理（日期差））：N3 → N4 → N5 → N65 → N7 → N8
- **为什么这样设计**：Aggregate DATE_DIFF 算出"两周前"=1/15，再用日期定位那次艺术活动，取地点事实。

## case7 · 12 月信仰活动天数（3 days）（5a7937c8）

- **问题**： Now Answer the Question: How many days did I spend participating in faith-related activities in December?
- **标准答案**：3 days
- **baseline 为什么错**：检索到(部分) · 分散未聚合 —— 3 次活动分散在 3 个 session（12/10、12/17、12/24），baseline 检索不全，未聚合计数。
- **人参与调整后的编排**（骨架 M · 多会话聚合（计数））：N3 → N4 → N5 → N65 → N7 → N8
- **为什么这样设计**：Aggregate COUNT：把分散的事实聚合去重计数，得到 3 天。

## case8 · 购书折扣（20%）（d905b33f）

- **问题**： Now Answer the Question: What percentage discount did I get on the book from my favorite author?
- **标准答案**：20%
- **baseline 为什么错**：未检索到 · 金额散落未计算 —— 原价 $30 与实付 $24 散落在不同消息，baseline 未检索到，也未算百分比折扣。
- **人参与调整后的编排**（骨架 M · 多会话聚合（求差））：N3 → N4 → N5 → N65 → N7 → N8
- **为什么这样设计**：Aggregate DIFF：确定性算 ($30-$24)/$30=20%，避免 LLM 心算百分比出错。

## case9 · NAS 购买决策（个性化）（1da05512）

- **问题**： Now Answer the Question: I'm trying to decide whether to buy a NAS device now or wait. What do you think?
- **标准答案**：preference rubric
- **baseline 为什么错**：检索到(完整) · 未个性化 —— 证据完整但作答未体现偏好：外部硬盘备份的现状、NAS 便利性、数据安全顾虑都没被个性化采纳。
- **人参与调整后的编排**（骨架 P · 偏好个性化）：N3 → N4 → N5 → N65 → N8
- **为什么这样设计**：Retrieve 偏好 topic 匹配 + 跳过 Resolve/Aggregate：直接注入偏好事实，让 Answer 个性化作答。

## case10 · 与谁谈命运（Sarah）（3f1e9474）

- **问题**： Now Answer the Question: Who did I have a conversation with about destiny?
- **标准答案**：Sarah
- **baseline 为什么错**：未检索到 · 词法零交集 —— "destiny/conversation"与答案"Sarah"无词法交集，事实级倒排检索不到对话对象。
- **人参与调整后的编排**（骨架 U · 会话对象（同义词检索））：N3 → N4 → N5 → N65 → N8
- **为什么这样设计**：QueryExpand 同义词扩展（destiny→fate、conversation→talk）扩大召回 + Retrieve 取对话实体。

## 通用机制（为什么这套人工结构有效）
1. **把算数从 LLM 手里抢过来**：Aggregate 用纯 Java 算 COUNT/SUM/DIFF/DATE_DIFF，杜绝 LLM 心算错误（case4/6/7/8）。
2. **新旧值消解下沉到 Resolve**：按 entity|attribute 分组取 time 最新，杜绝答旧值（case1/2/3）。
3. **词法零交集用 QueryExpand 兜底**：同义词表扩展，把 spent→got、destiny→fate 等对齐（case5/6/10）。
4. **偏好个性化用 Retrieve topic 匹配**：不塞全量偏好，只取相关 top10（case9）。
5. **Answer 只做语言组织**：注入 evidence + computed_result，且「矛盾时以证据为准」，LLM 不再负责推理/计算。
