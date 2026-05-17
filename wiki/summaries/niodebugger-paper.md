---
title: NIODebugger 论文摘要
type: summary
tags: [flaky-test, LLM-agent, debugging, testing, repair]
created: 2026-05-17
updated: 2026-05-17
sources: [semantic-scholar/niodebugger]
---

# NIODebugger — 非幂等测试修复 Agent

> 来源：Ke et al., "NIODebugger: A Novel Approach to Repair Non-Idempotent-Outcome Tests with LLM-Based Agent", ICSE 2025

---

## 核心问题

**非幂等结果（NIO） flaky 测试**：首次运行通过，后续运行失败（同环境）。

**现有方法局限**：
- LLM 上下文窗口有限，只看 test method，忽略相关源码
- 忽略状态污染（state pollution）—— NIO flakiness 的根本原因

---

## NIODebugger 三阶段设计

### Phase 1: Detection（检测）

- 动态分析：多次运行收集堆栈跟踪和自定义日志
- 理解累积状态污染

### Phase 2: Exploration（探索）

- LLM Agent 指导提取与测试 flaky 相关的源码

### Phase 3: Fixing（修复）

- 使用前两阶段的信息修复测试

---

## 实验结果

| 指标 | 结果 |
|------|------|
| 测试通过率 | 11.63% - 58.72%（不同 LLM） |
| NIODebugger-GPT-4 | 101/172 未知 NIO 测试成功修复 |
| PR 合并 | 58 merged, 1 rejected, 42 pending |

---

## 开源

Maven 插件：https://github.com/kaiyaok2/NIOInspector

---

## 启示

- **LLM Agent 在测试修复上有价值**
- **状态污染分析**对 flaky test 修复至关重要
- **多阶段设计**（检测→探索→修复）是有效模式

---

## 来源

- 发表于 ICSE 2025（软件工程顶会）
- 2025 年发表