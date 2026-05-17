---
title: Chain of Thought (CoT)
type: concept
tags: [agent, reasoning, chain-of-thought, llm, prompt-engineering]
created: 2026-05-17
updated: 2026-05-17
sources: [runoob/reasoning-planning]
---

# Chain of Thought (CoT)

> 通过逐步推导，将复杂问题拆解为中间推理步骤，从而提升 LLM 的推理能力。

---

## What it is

**Chain of Thought（思维链）** 是一种 Prompt 工程技术，通过引导 LLM 显式输出推理过程，将复杂问题分解为多个简单的中间步骤。CoT 假设：如果 LLM 能展示思考过程，最终答案的准确性会显著提升。

核心机制：

```
问题：张三有 5 个苹果，丢了 2 个，又买了 3 个，现在几个？
Reasoning Step 1: 张三开始有 5 个苹果
Reasoning Step 2: 丢了 2 个，5 - 2 = 3
Reasoning Step 3: 买了 3 个，3 + 3 = 6
Answer: 6 个
```

CoT 的关键不是让 LLM「想一想」，而是**结构化地输出推理步骤**，让每个推理步骤都可以被验证。

---

## Key Properties

### 常见 CoT 变体

| 变体 | 描述 | 适用场景 |
|------|------|----------|
| **基础 CoT** | 简单的 `所以`、`因为`、`因此` 连接 | 数学、逻辑推理 |
| **Zero-shot CoT** | 添加 "Let's think step by step" | 快速生效、无需示例 |
| **Few-shot CoT** | 提供 3-5 个推理示例 | 复杂领域、需要专业格式 |
| **Tree of Thought (ToT)** | 多路径并行推理 + 回溯 | 创意写作、战略规划 |

### 什么时候有效

CoT 在以下场景效果显著：

1. **数学应用题**：多步骤计算
2. **逻辑推理**：前提 → 结论链条
3. **代码调试**：定位问题根源
4. **复杂决策**：利弊分析、风险评估

### 什么时候无效

1. **简单事实问答**：如「法国的首都是什么」
2. **纯文本生成**：如写一首诗
3. **模糊问题**：无法拆解步骤的开放式问题

---

## Relationship to Other Concepts

- [[agent-architecture]] — CoT 是 Planner 生成计划时的常用技术
- [[reAct-pattern]] — ReAct = CoT + Action，在推理基础上增加执行
- [[testing-agent]] — 测试 Agent 在生成测试用例时可用 CoT 分解测试场景
- [[agent-frameworks]] — 主流框架（LangChain、LangGraph）都支持 CoT 调用

---

## Open Questions

- CoT 步数是否越多越好？有没有最优步数阈值？
- 如何自动评估 CoT 推理路径的正确性？
- 在 Agent 系统中，CoT 和 ReAct 如何选择？

---

## Sources

- [[summaries/runoob-ai-agent]] — (2026-05-17) 菜鸟教程 AI Agent 教程中关于推理规划的说明