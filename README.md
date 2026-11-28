# rsi-data-analysis · 人工编排记忆结构（10 案例分析）

week4 流程自进化组任务交付：在 rsi-flow 平台上用**人工编排的记忆结构**修复 MemoryAgentBench 错题，本仓库集中存放 10 条典型案例的**前端编排、后端编排、运行结果、机制分析**。

## 10 条案例一览

| case | qid | 题目 | 标准答案 | 骨架 | baseline 失败 |
|------|-----|------|---------|------|--------------|
| 1 | e61a7584 | 养猫 Luna 多久 | 9 months | K 知识更新 | 新旧值冲突 |
| 2 | 2698e78f | 看治疗师频率 | every week | K 知识更新 | 旧值覆盖 |
| 3 | a2f3aa27 | Instagram 粉丝数 | 1300 | K 知识更新 | 旧值覆盖 |
| 4 | 2c63a862 | 找房耗时 | 14 days | T 时间推理 | 跨月日期未计算 |
| 5 | 9a707b82 | 给朋友做了什么 | chocolate cake | T 时间推理 | 时间词零交集 |
| 6 | gpt4_59149c78 | 艺术活动地点 | Met Museum | T 时间推理 | 时间词零交集 |
| 7 | 5a7937c8 | 12 月信仰活动天数 | 3 days | M 多会话聚合 | 分散未聚合 |
| 8 | d905b33f | 购书折扣 | 20% | M 多会话聚合 | 金额散落未计算 |
| 9 | 1da05512 | NAS 购买决策 | 偏好个性化 | P 偏好 | 未个性化 |
| 10 | 3f1e9474 | 与谁谈命运 | Sarah | U 会话对象 | 词法零交集 |

**端到端验证：10/10 全对**（前端真实点击运行，非脚本）。

## 文件结构

```
rsi-data-analysis/
├── README.md                         本文档
├── week4-报告-人工编排记忆结构.md        三档报告（基础/进阶/挑战），含 10 案例详细前后对照
├── 10套人工编排结构分析.md               每题的编排设计 + 为什么这样设计 + 机制归纳
├── 10cases-analysis.md                  为什么会这样 1-10（失败根因 → 编排 → 为什么有效）
├── frontend/case1-10.json               人参与调整后的前端编排（画布 structure，节点名是每题专属）
├── backend/case1-10.json                人参与调整后的后端编排（flow JSON，节点 reference + routes）
└── results.json                         运行结果 1-10（qid/标准答案/实际答案/耗时）
```

## 核心成果

- **修复成功率**：design 25/59 = 42.4%、validation 11/40 = 27.5%（baseline RAG 全错 0%），10 套针对性结构端到端 10/10。
- **5 类失败机制 → 4 骨架**：K 知识更新（取最新值）、T 时间推理（日期差）、M 多会话聚合（计数/求差）、P·U 偏好与对象（topic/同义词检索）。
- **核心思想**：把 LLM 不可靠的环节下沉到确定性节点——Resolve 取最新、Aggregate 纯 Java 算数、QueryExpand 同义词、Retrieve 偏好 topic 匹配，Answer 只做「证据 + 计算结果 → 组织语言」。

## 对应代码仓库

- 后端项目：[rsi-data-spring-boot](https://github.com/ShareMyBadCode/rsi-data-spring-boot)
- 前端项目：[rsi-data-platform](https://github.com/ShareMyBadCode/rsi-data-platform)
