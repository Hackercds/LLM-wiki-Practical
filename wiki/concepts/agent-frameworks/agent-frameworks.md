---
title: 主流 Agent 框架
type: concept
tags: [agent-frameworks, langchain, langgraph, crewai, dify, autogen]
created: 2026-05-17
updated: 2026-05-17
sources: [runoob/langchain-agent, runoob/crewai-agent, runoob/langgraph-quick-start]
---

# 主流 Agent 框架

> LangChain / LangGraph / CrewAI / Dify / AutoGen — 各有适用场景。

---

## 一、LangChain

### 核心概念

```
LLM → Chains → Tools → Agents
```

- **Chains**：将多个 LLM 调用串联（如 RAG 检索 + 生成）
- **Tools**：可执行的动作（搜索、计算、代码运行）
- **Agents**：基于 LLM 动态决策调用哪些工具

### 适用场景

- 复杂 RAG 流水线
- 多工具协作的 Chatbot
- 需要灵活组合的 AI 应用

### 示例

```python
from langchain.agents import initialize_agent, Tool
from langchain.llms import OpenAI

llm = OpenAI(temperature=0)
tools = [
    Tool(name="Search", func=search_api, description="搜索互联网"),
    Tool(name="Calculator", func=calc, description="数学计算"),
]

agent = initialize_agent(tools, llm, agent="zero-shot-react-description")
agent.run("查找最新 AI Agent 论文并总结要点")
```

---

## 二、LangGraph

### 核心概念

**有状态、多步骤的工作流编排**，基于图（Graph）结构：

```
Graph = Nodes + Edges + State

Nodes: Agent 节点（如 Planner、Executor、Verifier）
Edges: 条件边（if success → next, if failed → retry）
State: 跨步骤共享的上下文
```

### 适用场景

- **多 Agent 协作**：Agent 间需要共享状态
- **复杂条件分支**：根据执行结果动态选择下一步
- **有状态任务**：需要记忆（如测试场景的历史操作）

### 示例

```python
from langgraph.graph import StateGraph, END

workflow = StateGraph(State)
workflow.add_node("planner", planner_agent)
workflow.add_node("executor", executor_agent)
workflow.add_node("verifier", verifier_agent)

workflow.add_edge("planner", "executor")
workflow.add_conditional_edges("executor", lambda r: "verifier" if r.success else "retry")
workflow.add_edge("verifier", END)

app = workflow.compile()
```

---

## 三、CrewAI

### 核心概念

**多 Agent 协作框架**，强调角色分工：

```
Crew = Agents + Tasks + Process

Agents: 专家角色（Planner、Developer、Reviewer）
Tasks: 具体任务（规划任务、执行任务、审查任务）
Process: 协作流程（Sequential、Hierarchical）
```

### 适用场景

- 多角色协作（"团队" Agent）
- 需要明确角色分工的工作流
- Hierarchical 模式（Manager → Workers）

### 示例

```python
from crewai import Agent, Task, Crew

planner = Agent(role="测试工程师", goal="生成测试计划", backstory="资深 QA")
developer = Agent(role="测试执行者", goal="执行测试步骤", backstory="自动化专家")

task1 = Task(description="分析需求，生成测试计划", agent=planner)
task2 = Task(description="执行 Playwright 测试", agent=developer)

crew = Crew(agents=[planner, developer], tasks=[task1, task2], process="sequential")
crew.kickoff()
```

---

## 四、Dify / Flowise

### Dify

**低代码 AI 应用平台**，支持：
- 可视化编排 RAG 流程
- Agent 模式（LLM + Tools）
- 无需编程，快速上线

### Flowise

**开源低代码 LangChain 工具**，拖拽式构建 Chain：
- Chatflow（聊天流）
- RAG Flow（检索增强生成）

### 适用场景

- 快速原型（不需要写代码）
- 非技术团队构建 AI 应用
- 简单 RAG + Agent 组合

---

## 五、AutoGen（微软）

### 核心概念

**多 Agent 对话框架**，Agent 间通过消息协作：

```python
from autogen import ConversableAgent

assistant = ConversableAgent(name="assistant", llm_config=...)
critic = ConversableAgent(name="critic", system_message="你是代码审查员")

chat_result = assistant.initiate_chat(critic, message="帮我写一个快排算法")
```

### 适用场景

- 多 Agent 讨论场景
- 代码生成 + 审查协作
- 群聊式 Agent 协作

---

## 六、框架对比

| 框架 | 适用场景 | 上手难度 | 编排能力 | 生态 |
|------|---------|---------|---------|------|
| LangChain | 复杂 RAG / 多工具 | 中 | ★★★★ | 丰富 |
| LangGraph | 多 Agent / 有状态 | 中高 | ★★★★★ | 丰富 |
| CrewAI | 多角色协作 | 低 | ★★★ | 一般 |
| Dify | 快速原型 / 低代码 | 低 | ★★ | 丰富 |
| AutoGen | 多 Agent 对话 | 中 | ★★★ | 一般 |

---

## 七、选择建议

- **测试开发**：LangChain（灵活）+ Playwright（浏览器操作）
- **复杂多 Agent**：LangGraph（有状态编排）
- **快速原型**：Dify / Flowise
- **团队角色协作**：CrewAI

---

## 八、相关页面

- [[ai-agent]] — AI Agent 设计模式
- [[agent-architecture]] — Agent 架构
- [[testing-agent]] — 测试 Agent 开发