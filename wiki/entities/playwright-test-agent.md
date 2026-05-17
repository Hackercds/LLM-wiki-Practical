---
title: AI Agent Testing Framework
type: entity
entity_type: project
created: 2026-05-17
updated: 2026-05-17
sources: [playwright-test-agent-project]
tags: [playwright, testing-agent, ai-agent, python]
---

# AI Agent Testing Framework

> 自然语言驱动的 UI 自动化测试 Agent。

---

## 项目概述

**目标**：让测试工程师用自然语言描述需求，AI Agent 自动完成测试。

```
用户输入："访问 Google，搜索 AI，验证标题包含 Artificial Intelligence"
        ↓
Planner Agent → 结构化步骤（goto/click/type/assert_*）
        ↓
Executor Agent → Playwright 浏览器执行
        ↓
Verifier Agent → 断言验证
        ↓
Report → JSON 报告 + 截图
```

---

## 架构

### 三阶段设计

1. **Explore（探索）** — 访问目标页面，分析 DOM 结构
2. **Plan（规划）** — LLM 生成测试步骤
3. **Execute + Verify（执行 + 验证）** — 浏览器操作 + 断言

### 核心模块

| 文件 | 职责 |
|------|------|
| `agent/planner.py` | 自然语言 → 结构化测试计划 |
| `agent/executor.py` | Playwright 浏览器操作 |
| `agent/verifier.py` | 断言验证 |
| `cli.py` | CLI 入口，两阶段流水线 |

---

## 关键特性

- **动态选择器解析**：target 描述不清时，自动分析 DOM 找元素
- **智能重试**：标准点击 → JS 点击 → scrollIntoView
- **软失败**：单步失败不中断，截图保留证据
- **反检测**：navigator.webdriver 标记

---

## 相关页面

- [[testing-agent]] — 测试 Agent 开发
- [[ai-agent]] — AI Agent 设计模式
- [[agent-frameworks]] — 主流 Agent 框架