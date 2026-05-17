---
title: AI Agent 设计模式
type: concept
tags: [ai-agent, agent-design, planning, reasoning, tool-use]
created: 2026-05-17
updated: 2026-05-17
sources: [runoob/ai-agent-tutorial, semantic-scholar-research]
---

# AI Agent 设计模式

> 让模型不只回答问题，而是按步骤完成动作的智能执行者。

---

## 一、Agent = LLM + Planning + Tool Use + Memory

AI Agent（智能体）的本质是**自动执行任务的程序**，核心公式：

```
Agent = LLM (大脑) + Planning (规划) + Tool Use (执行) + Memory (记忆)
```

| 组件 | 作用 | 说明 |
|------|------|------|
| LLM | 推理与决策 | 理解任务、生成计划、调用工具 |
| Planning | 任务分解 | 将复杂任务拆解为可执行步骤 |
| Tool Use | 具身行动 | 操作外部世界（浏览器、API、文件系统） |
| Memory | 上下文保持 | 短期记忆（会话）+ 长期记忆（知识库） |

---

## 二、Agent 核心组件

### 2.1 感知（Perception）

Agent 通过**工具（Tools）**感知外部世界：

- **浏览器工具**：页面导航、元素交互、截图
- **代码执行工具**：运行脚本、执行命令
- **检索工具**：向量搜索、网页搜索
- **文件工具**：读写文件、操作数据库

### 2.2 规划（Planning）

将复杂任务分解为**行动计划（Plan）**：

```
用户需求 → Planner Agent → 结构化步骤列表 → Executor 执行 → Verifier 验证
```

**关键模式**：ReAct（Reasoning + Acting）、CoT（Chain of Thought）、GoT（Graph of Thoughts）

### 2.3 执行（Action）

通过**工具调用（Tool Calling）**执行每个步骤：

- 调用外部 API
- 操作浏览器（Playwright/Selenium）
- 执行代码片段
- 读写文件

### 2.4 验证（Verification）

验证执行结果是否符合预期：

- **硬断言**：立即失败（如元素不存在）
- **软断言**：记录但继续（如文本不匹配）
- 失败时截图保留证据

---

## 三、Agent 工作流程

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Planner   │────▶│  Executor    │────▶│   Verifier  │────▶│   Report    │
│  任务分解    │     │  执行操作    │     │  断言验证    │     │  结果汇总    │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
```

1. **Planner**：分析自然语言需求，生成可执行的结构化步骤
2. **Executor**：按顺序执行每个步骤，操作浏览器/工具
3. **Verifier**：对执行结果进行断言验证
4. **Report**：汇总结果，输出报告

---

## 四、关键设计原则

### 4.1 职责分离

每个 Agent 职责单一：
- **Planner** 只负责规划，不执行
- **Executor** 只负责执行，不做决策
- **Verifier** 只负责验证，不操作

### 4.2 失败处理

- 单步失败**不中断**整个计划
- 失败时自动截图保留证据
- 支持**自动重试**（重试 3 次）

### 4.3 动态适配

- 选择器失效时**自动发现**替代方案
- 页面加载慢时**智能等待**
- 反检测绕过（navigator.webdriver 标记等）

---

## 五、相关页面

- [[agent-architecture]] — Agent 架构详解
- [[agent-frameworks]] — 主流 Agent 框架（LangChain/LangGraph/CrewAI）
- [[testing-agent]] — 测试 Agent 开发
- [[agent-evaluation]] — Agent 评估方法与基准

---

## Sources

- [[summaries/runoob-ai-agent]] — 菜鸟教程 AI Agent 教程（2026-05-17）