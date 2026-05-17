---
title: ReAct 模式
type: concept
tags: [agent, react, reasoning, acting, llm]
created: 2026-05-17
updated: 2026-05-17
sources: [runoob/reasoning-planning]
---

# ReAct 模式

> 让大语言模型边推理边执行，通过「思考→行动→观察」的循环解决复杂任务。

---

## What it is

**ReAct = Reasoning + Acting**，是一种让 LLM 同时进行推理和行动的 Prompt 模式。与纯 CoT（只推理不执行）或纯 Action（只执行不推理）不同，ReAct 在每一步推理后都会执行具体行动，并根据观察结果调整后续推理。

核心思想来自人类的问题解决过程：**先思考要做什么，再动手做，然后根据结果调整方案**。

典型循环：

```
Thought: 我需要先访问 Google 首页
Action: goto(https://google.com)
Observation: 页面加载成功，URL 已变化
Thought: 页面已加载，我需要找到搜索框
Action: wait_for_selector([name='q'])
Observation: 搜索框元素可见
Thought: 现在可以输入搜索词了
Action: type([name='q'], "AI agent")
...
```

---

## Key Properties

### 三大核心组件

| 组件 | 作用 | 示例 |
|------|------|------|
| **Thought（思考）** | 分析当前状态，决定下一步 | "搜索框已可见，可以输入" |
| **Action（行动）** | 执行具体操作 | `click`, `type`, `goto` |
| **Observation（观察）** | 记录行动结果，供下一步参考 | "元素不可见"，"URL 已变化" |

### 与其他模式的区别

| 模式 | 特点 | 适用场景 |
|------|------|----------|
| **ReAct** | 推理 + 行动交替 | 复杂多步骤任务、动态调整 |
| **CoT** | 只推理不执行 | 数学推导、逻辑分析 |
| **Action** | 只执行不推理 | 简单自动化、脚本执行 |
| **ReAct + CoT** | 先 CoT 规划，再 ReAct 执行 | 复杂长周期任务 |

### 优势

1. **可解释性强**：每一步都有 Thought 记录，便于调试和审计
2. **自适应能力强**：能根据上一步结果调整后续计划
3. **错误恢复**：发现错误后可以回溯重新尝试
4. **适合长任务**：不会在长序列中迷失方向

---

## Relationship to Other Concepts

- [[agent-architecture]] — ReAct 是 Executor 执行器的核心推理模式
- [[chain-of-thought]] — CoT 是纯推理版本，ReAct 在其基础上增加 Action
- [[testing-agent]] — 测试 Agent 通常采用 ReAct 循环执行测试步骤
- [[agent-frameworks]] — LangChain、LangGraph 等框架内置支持 ReAct

---

## Open Questions

- ReAct 循环的最大安全迭代次数是多少？如何避免无限循环？
- Thought 的详细程度如何控制？（太粗略可能遗漏关键信息，太详细会消耗过多 token）
- 多 Agent 场景下，ReAct 循环如何协调？

---

## Sources

- [[summaries/runoob-ai-agent]] — (2026-05-17) 菜鸟教程 AI Agent 教程中关于 ReAct 的说明