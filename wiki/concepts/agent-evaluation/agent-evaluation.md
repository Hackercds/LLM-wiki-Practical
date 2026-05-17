---
title: Agent 评估方法
type: concept
tags: [agent-evaluation, benchmark, swe-bench, testing-benchmark]
created: 2026-05-17
updated: 2026-05-17
sources: [semantic-scholar-research/580e974e, semantic-scholar-research/2506.14683]
---

# Agent 评估方法

> 如何评估 AI Agent 的能力？基准测试 + 任务完成率 + 质量评估。

---

## 一、为什么需要评估

AI Agent 的评估比纯 LLM 评估更复杂：
- **多步骤任务**：不是看单次回答对错，而是看完整任务完成率
- **工具使用**：Agent 调用工具的方式是否合理
- **适应性**：遇到错误时是否自动修复
- **效率**：任务完成时间和 Token 消耗

---

## 二、主流基准测试

### 2.1 SWE-bench

**Software Engineering Agent 基准**，测试 Agent 能否解决真实 GitHub Issue：

- 包含 12 个流行开源仓库的 Issue（如 Django、Flask、sklearn）
- Agent 需要：理解 Issue → 定位代码 → 编写修复 → 提交 PR
- **评估指标**：是否通过测试用例

```
SWE-bench Lite: ~300 题
SWE-bench Full: ~1200 题
```

### 2.2 USEbench

**Unified Software Engineering benchmark**（2025）：

- 涵盖编码、测试、修复三大类任务
- 共 1271 个仓库级别任务
- 测试 Agent 是否能作为"完整 AI 软件工程师"

### 2.3 SWE-bench Verified

对原始 SWE-bench 过滤后的更高质量子集，去除了：
- 依赖特定环境的问题
- 评估标准不明确的问题

---

## 三、质量评估维度

### 3.1 系统级指标

| 指标 | 说明 | 测量方式 |
|------|------|---------|
| 任务完成率 | 成功完成的任务比例 | 人工标注 |
| 步骤正确率 | 每个子步骤是否正确 | 日志分析 |
| 工具调用准确率 | 是否调了正确的工具 | 工具调用记录 |
| 自主修复率 | 失败后能否自动修复 | 失败 + 重试日志 |
| Token 效率 | 单位任务的 Token 消耗 | Token 计数器 |

### 3.2 输出质量指标

| 指标 | 说明 | 测量方式 |
|------|------|---------|
| 正确性（Correctness） | 输出是否符合预期 | 断言验证 |
| 相关性（Relevance） | 输出是否针对问题 | LLM 评估 |
|  groundedness | 输出是否基于输入 | RAG 评估 |
| 完整性（Completeness） | 是否完整回答 | 人工检查 |

---

## 四、多 Agent 系统评估

### 4.1 系统性能监控

- **成本（Cost）**：LLM 调用次数和 Token 消耗
- **延迟（Duration）**：每个 Agent 和整体任务耗时
- **错误率（Error Rate）**：失败步骤比例

### 4.2 Agent 级评估

对每个 Agent 单独评估：
- Planner：步骤拆分是否合理、全面
- Executor：操作是否正确执行
- Verifier：断言是否准确

### 4.3 端到端评估

在真实场景中测试：
- 成功率
- 平均完成时间
- 用户满意度

---

## 五、实践建议

### 5.1 对测试 Agent 的评估

```
目标：评估测试 Agent 的能力

测试任务集：
1. 登录 → 搜索 → 验证结果（简单）
2. 多页面表单填写 → 提交 → 验证（中等）
3. 跨域 E2E 测试（复杂）

指标：
- 执行步骤成功率
- 断言通过率
- 失败后自动修复率
- 截图质量
```

### 5.2 构建自己的基准

1. 收集典型测试场景（5-10 个）
2. 定义成功标准（每个场景的预期结果）
3. 定期运行，对比不同版本 Agent

---

## 六、相关页面

- [[ai-agent]] — AI Agent 设计模式
- [[agent-architecture]] — Agent 架构
- [[testing-agent]] — 测试 Agent 开发
- [[agent-frameworks]] — 主流 Agent 框架

---

## Sources

- USEagent 论文（2025）— Unified Software Engineering Agent 评估
- 多 Agent 系统质量保证方法论（Shamim & Singhal, 2024）