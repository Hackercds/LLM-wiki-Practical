---
title: 多 Agent 系统质量保证方法论摘要
type: summary
tags: [multi-agent, QA, LLM-evaluation, testing-agent]
created: 2026-05-17
updated: 2026-05-17
sources: [semantic-scholar/580e974e]
---

# 多 Agent 系统质量保证方法论摘要

> 来源：Shamim & Singhal, "Methodology for Quality Assurance Testing of LLM-based Multi-Agent Systems", 2024

---

## 核心问题

LLM 的不可预测性和幻觉特性，使得多 Agent 系统（MAS）难以投入生产。

**现有问题**：
- 没有工具能评估和测试 MAS 的整体性能
- LLM 的不确定性导致输出质量波动
- 缺乏系统级的监控和评估方法

---

## 提出的 QA 方法论

### 系统性能监控

| 维度 | 指标 |
|------|------|
| 成本（Cost） | LLM 调用次数、Token 消耗 |
| 延迟（Duration） | 每个 Agent 和整体任务耗时 |
| LLM 调用次数 | Agent 与 LLM 交互频率 |

### LLM 质量评估

**Agent 级评估**：
- 相关性（Relevance）
-  groundedness（基于输入）
- 正确性（Correctness）

**系统级评估**：
- 整体输出质量
- Agent 间协作效率
- 端到端任务完成率

---

## 适用场景

该方法论应用于测试 LLM-based MAS，在各种场景下验证了：
- 应用层（Application Performance）
- 系统层（System Performance）

---

## 关键结论

> 该方法论可以创建框架，帮助企业优化 MAS 的生产部署，确保：
> - 有效性（Effectiveness）
> - 资源效率（Resource Efficiency）
> - 可扩展性（Scalability）

---

## 来源

- Semantic Scholar ID: `580e974ec27348dc0da7ef4ac4f544bf954d2b86`
- DOI: 10.1145/3703412.3703439
- 发表于 2024 年