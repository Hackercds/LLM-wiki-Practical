---
title: 菜鸟教程 AI Agent 教程摘要
type: summary
tags: [runoob, ai-agent, tutorial, chinese]
created: 2026-05-17
updated: 2026-05-17
sources: [runoob/ai-agent-tutorial]
---

# 菜鸟教程 AI Agent 教程摘要

> 本摘要整理自 https://www.runoob.com/ai-agent/ai-agent-tutorial.html

---

## 核心主题

### AI Agent 简介

AI Agent（智能体）是能够感知环境、进行决策并执行行动，以达成特定目标的智能软件实体。

**核心观点**：
- Agent 不仅仅是回答问题的聊天机器人
- Agent 是能够**动手做事**的智能执行者
- Agent = LLM + Planning + Tool Use + Memory

### Agent 工作原理

```
感知（Perception）→ 规划（Planning）→ 执行（Action）→ 验证（Verification）
```

1. **Perception**：通过工具感知外部世界（浏览器、API、文件系统）
2. **Planning**：将复杂任务分解为可执行步骤（ReAct/CoT）
3. **Action**：调用外部工具执行操作
4. **Verification**：验证执行结果是否符合预期

---

## 主要章节

### 基础概念

- AI Agent 简介
- Agent 核心组件
- Agent 工作原理
- AI 底层架构
- 大语言模型基础
- 提示词工程
- Token（词元）
- 推理与规划
- 向量数据库
- RAG 与知识检索

### 架构与框架

- **Agent 架构** — Planner/Executor/Verifier 三阶段
- **Harness Engineering** — Agent 训练与调优
- **Hermes Agent** — 特定 Agent 实现

### 工具与平台

- 第一个 AI Agent
- **LangChain** 制作智能体
- **LangGraph** 入门教程
- **CrewAI** 构建智能体
- **OpenClaw**（Clawdbot）教程
- **Dify** / QoderWork 等低代码平台
- Claude Code / Vibe Coding

### 接入与集成

- OpenClaw 接入飞书
- OpenClaw 接入微信
- OpenClaw Skills 系统

---

## 关键概念速查

| 概念 | 说明 |
|------|------|
| ReAct | Reasoning + Acting，边推理边执行 |
| CoT | Chain of Thought，链式推理 |
| Tool Use | Agent 调用外部工具的能力 |
| Memory | Agent 的短期/长期记忆 |
| RAG | Retrieval Augmented Generation，检索增强生成 |

---

## 来源

- https://www.runoob.com/ai-agent/ai-agent-tutorial.html（2026-05-17 访问）