---
title: Agent 架构
type: concept
tags: [agent-architecture, planner, executor, verifier, react, cot]
created: 2026-05-17
updated: 2026-05-17
sources: [runoob/agent-architecture, runoob/reasoning-planning]
---

# Agent 架构

> 三阶段架构：Planner → Executor → Verifier，支持 ReAct/CoT 等推理模式。

---

## 一、经典三阶段架构

### 1.1 Planner（规划器）

**职责**：将自然语言需求转换为结构化测试计划

```python
class PlannerAgent:
    async def plan(user_input: str) -> TestPlan:
        # 输入：用户需求（自然语言）
        # 输出：结构化步骤列表
        prompt = f"分析需求，生成测试步骤：{user_input}"
        response = llm.invoke(prompt)
        return parse_json(response)
```

**关键能力**：
- 任务分解（Task Decomposition）
- 选择器推断（从页面描述推断 CSS/XPath）
- 异常预判（提前标注可能失败的步骤）

### 1.2 Executor（执行器）

**职责**：驱动浏览器/工具执行每个步骤

```python
class ExecutorAgent:
    async def execute_step(step: dict):
        if step["action"] == "goto":
            await page.goto(step["target"])
        elif step["action"] == "click":
            await smart_click(step["target"])
        elif step["action"] == "type":
            await smart_type(step["target"], step["value"])
```

**关键能力**：
- 智能等待（元素可见再操作）
- 多策略重试（标准→JS→scrollIntoView）
- 反检测（navigator.webdriver 标记）

### 1.3 Verifier（验证器）

**职责**：对执行结果进行断言验证

```python
class VerifierAgent:
    async def verify(step: dict, result) -> AssertionResult:
        if step["action"] == "assert_text":
            actual = await page.inner_text(step["target"])
            return AssertionResult(passed=expected in actual, ...)
        elif step["action"] == "assert_url":
            return AssertionResult(passed=pattern in page.url, ...)
```

**关键能力**：
- 软断言（不中断）+ 硬断言（立即失败）
- 语义匹配（不只是精确匹配）
- 失败时截图 + 日志收集

---

## 二、ReAct 模式

ReAct = **Reasoning** + **Acting**：边推理边执行，适用于复杂任务。

```
用户需求
  ↓
Reasoning: 我需要先访问 Google，然后搜索 AI
  ↓
Action: goto(https://google.com)
  ↓
Observation: 页面加载成功，URL = about:blank
  ↓
Reasoning: 页面还在加载，我需要等待 DOM
  ↓
Action: wait_for_selector([name='q'])
  ↓
Observation: 搜索框可见
  ↓
...
```

**适用场景**：多步骤、长周期、需要根据执行结果动态调整的任务。

---

## 三、Chain of Thought（CoT）

通过**逐步推理**解决复杂问题：

```
问题：张三有 5 个苹果，丢了 2 个，又买了 3 个，现在几个？
Reasoning Step 1: 张三开始有 5 个苹果
Reasoning Step 2: 丢了 2 个，5 - 2 = 3
Reasoning Step 3: 买了 3 个，3 + 3 = 6
Answer: 6 个
```

**在 Agent 中的应用**：
- Planner 生成步骤时，输出推理过程
- 帮助定位失败原因（哪一步出了问题）

---

## 四、多 Agent 协作

### 4.1 串行编排

```
Planner → Executor → Verifier → Report
```

### 4.2 并行编排

```
        ┌─ Executor A (Step 1, 2)
Planner ├─ Executor B (Step 3, 4) → Verifier → Report
        └─ Executor C (Step 5, 6)
```

适用于**独立子任务**可并行执行。

### 4.3 层级编排

```
Orchestrator
  ├── Agent A (规划子任务 1)
  │     ├── Sub-Agent A1
  │     └── Sub-Agent A2
  └── Agent B (规划子任务 2)
```

适用于复杂、多层次的测试场景（如先测登录，再测下单，再测支付）。

---

## 五、Memory 设计

### 5.1 短期记忆（Session）

- 当前会话的步骤执行历史
- 最近操作的 DOM 状态
- 失败步骤的错误信息

### 5.2 长期记忆（Knowledge Base）

- 历史成功案例（相似任务如何执行）
- 常见选择器模式（[name='q'], #kw 等）
- 反爬策略库

---

## 六、相关页面

- [[ai-agent]] — AI Agent 设计模式
- [[testing-agent]] — 测试 Agent 开发
- [[agent-frameworks]] — 主流 Agent 框架
- [[agent-evaluation]] — Agent 评估方法

---

## Sources

- [[summaries/runoob-ai-agent]] — 菜鸟教程 AI Agent 教程（2026-05-17）