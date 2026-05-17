---
title: arXiv 测试 Agent 论文摘要
type: summary
tags: [arxiv, testing-agent, agent-evaluation, benchmark, fuzzing]
created: 2026-05-17
updated: 2026-05-17
sources: [arxiv-search-2026-05-17]
---

# arXiv 测试 Agent 论文摘要

> 整理自 2026-05-17 arXiv 搜索结果，关键词：AI agent testing、LLM software testing、autonomous testing agent、SWE-bench

---

## 一、Agent 评估相关

### AgentEval — DAG 结构化步骤级评估
- **arXiv**: 2604.23581
- **核心贡献**：提出 DAG 结构化步骤级评估框架，与人类专家 0.89 Cohen's kappa 一致性，72% 根因定位准确率
- **意义**：解决了传统 binary pass/fail 评估忽略过程质量的问题

### AgentLens — SWE-Agent 评估的"幸运通过"问题
- **arXiv**: 2605.12925
- **核心贡献**：揭示 SWE-bench 等基准中 binary test-pass 信号掩盖了方案是原则性推理还是混沌试错的问题
- **意义**：推动评估从"结果导向"向"过程导向"演进

### AgentPulse — 真实部署评估框架
- **arXiv**: 2604.24038
- **核心贡献**：连续多信号框架，揭示 benchmark 分数与生产就绪之间的脱节
- **意义**：50 个 Agent 横跨 10 类工作负载的实证研究

### Agentic Harness Engineering — 自动演进评估 Harness
- **arXiv**: 2604.25850
- **核心贡献**：自动化 harness 演进，Terminal-Bench 2 从 69.7% 提升到 77.0%，超越人工设计的 Codex-CLI
- **意义**：证明观测驱动的自动化优化可显著提升评估质量

---

## 二、SWE-Bench 与代码编辑

### SWE-Edit — 专业子 Agent 分解代码编辑
- **arXiv**: 2604.26102
- **核心贡献**：将代码编辑分解为 Viewer + Editor 专业子 Agent
- **意义**：专业化分工提升复杂代码任务的完成质量

### ContextWeaver — 结构化记忆
- **arXiv**: 2604.23069
- **核心贡献**：通过依赖结构化记忆提升 SWE-Bench 表现
- **意义**：记忆系统的设计直接影响 Agent 任务完成率

### DAIRA — 动态分析增强
- **arXiv**: 2603.22048
- **核心贡献**：动态分析增强，79.4% resolution rate on SWE-bench Verified
- **意义**：结合动态分析可显著提升代码修复效果

---

## 三、多 Agent 与安全

### TACO-MAS — 测试时 Agent 拓扑协同进化
- **arXiv**: 2605.09539
- **核心贡献**：探索自进化 MAS，Agent 拓扑与能力在测试时协同优化
- **意义**：多 Agent 系统的动态编排是未来方向

### FuzzAgent — 多 Agent Fuzzing
- **arXiv**: 2605.14431
- **核心贡献**：多 Agent 系统解决 LLM 生成符合 API 规范的 fuzzing harness 和区分真实 bug 与 harness crash
- **意义**：测试生成 + 测试执行的多 Agent 协作范式

### Invisible Orchestrators — 隐藏编排器的安全风险
- **arXiv**: 2605.13851
- **核心贡献**：揭示多 Agent LLM 系统中隐藏协调者的安全风险
- **意义**：多 Agent 部署需关注安全边界

### Single-Agent LLMs Outperform Multi-Agent Systems
- **arXiv**: 2604.02460
- **核心贡献**：多 Agent 收益常被增加的测试时计算所混淆
- **意义**：提醒不应盲目追求多 Agent，需权衡计算成本与效果

---

## 四、关键发现速查

| 发现 | 论文 | 启示 |
|------|------|------|
| 二进制信号掩盖过程质量 | AgentLens | 评估需 DAG 结构化步骤级 |
| 多 Agent 不一定优于单 Agent | 2604.02460 | 避免盲目堆叠 Agent |
| Harness 自动演进有效 | Agentic Harness Eng. | 评估基础设施可自动化优化 |
| 结构化记忆提升效果 | ContextWeaver | 记忆系统设计至关重要 |
| Benchmark 与生产脱节 | AgentPulse | 真实部署评估不可忽视 |

---

## 来源

- arXiv 搜索（2026-05-17）：AI agent testing、LLM software testing、autonomous testing agent、SWE-bench