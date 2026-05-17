# Coding-Rules Wiki 日志

记录 Wiki 的变更历史，按时间倒序排列。

## [2026-05-17] ingest | 补充 arXiv 测试 Agent 论文 + 企业级测试 Agent 概念页

### 新增摘要页（1 个）

- `wiki/summaries/arxiv-testing-agents.md` — arXiv 测试 Agent 论文速查（10 篇核心论文）

### 新增概念页（1 个）

- `wiki/concepts/enterprise-testing-agent.md` — 企业级测试 Agent 开发（API 测试/Appium 移动端/CI-CD 集成/测试数据管理/多 Agent 协作架构）

### 变更说明

- index.md 新增 arxiv-testing-agents 和 enterprise-testing-agent 链接
- 本次更新完成企业级测试能力 AI-Agent 开发知识体系构建

---

## [2026-05-17] ingest | 补充 ReAct 与 Chain of Thought 概念页

### 新增概念页（2 个）

- `wiki/concepts/ai-agent/reAct-pattern.md` — ReAct 模式（Reasoning + Acting，边推理边执行）
- `wiki/concepts/ai-agent/chain-of-thought.md` — Chain of Thought（逐步推理，提升 LLM 推理能力）

### 新增原因

agent-architecture.md 中提到了 ReAct 和 CoT，但这两个概念值得独立成页：
- ReAct 是测试 Agent 执行器的核心推理模式
- CoT 是 Planner 生成计划的常用技术
- 两者都是 AI Agent 开发的基础概念

---

## [2026-05-17] ingest | 纳入 AI Agent 与测试开发知识

### 背景

用户要求基于 LLM-wiki-Practical 思想，从 arXiv/Semantic Scholar 搜集 AI Agent 测试相关论文，结合菜鸟教程 AI Agent 教程（runoob.com），升级 Wiki 为支持**企业级测试能力 AI-Agent 开发**的知识库。

### 新增概念页（5 个）

- `wiki/concepts/ai-agent/index.md` — AI Agent 设计模式（核心公式：Agent = LLM + Planning + Tool Use + Memory）
- `wiki/concepts/ai-agent/agent-architecture.md` — Agent 架构详解（Planner/Executor/Verifier、ReAct/CoT、多 Agent 协作）
- `wiki/concepts/testing-agent/testing-agent.md` — 测试 Agent 开发（Playwright 自然语言驱动、选择器策略、失败处理）
- `wiki/concepts/agent-frameworks/agent-frameworks.md` — 主流框架对比（LangChain/LangGraph/CrewAI/Dify/AutoGen）
- `wiki/concepts/agent-evaluation/agent-evaluation.md` — Agent 评估方法（SWE-bench/USEbench、质量维度）

### 新增摘要页（4 个）

- `wiki/summaries/runoob-ai-agent.md` — 菜鸟教程 AI Agent 教程核心内容
- `wiki/summaries/qa-multi-agent-systems.md` — Shamim & Singhal 多 Agent QA 方法论（2024）
- `wiki/summaries/useagent-paper.md` — USEagent 统一软件工程 Agent 论文（2025, 引用 13）
- `wiki/summaries/niodebugger-paper.md` — NIODebugger flaky test 修复 Agent（ICSE 2025）

### 新增实体页（1 个）

- `wiki/entities/playwright-test-agent.md` — AI Agent Testing Framework 项目

### 参考资料

- Semantic Scholar: 多 Agent 系统 QA（引用 4）、USEagent（引用 13）、NIODebugger（引用 6）
- 菜鸟教程 AI Agent 教程: https://www.runoob.com/ai-agent/ai-agent-tutorial.html

---

## [2026-05-16] init | 初始化 LLM Wiki

- 创建三层架构：raw/ → wiki/ → schema
- 将 `MICRO_SERVICE_SPEC.md`、`DEPLOY_TROUBLESHOOTING.md`、`docker-proxy-notes.md` 纳入 raw/
- 生成概念页：`docker-best-practices`、`microservices-architecture`、`coding-standards`
- 生成实体页：`resume-rag-service`、`docker-proxy`
- 制定 `CLAUDE.md` 作为 LLM 操作手册

## [2026-05-16] query | 询问 LLM Wiki 最佳实践

- 来源：用户请求升级 Coding-Rules 文档为 LLM Wiki 最佳实践方案
- 研究了 Andrej Karpathy 的 LLM Wiki 理念
- 关键洞察：Wiki 不是查询时从原始文档检索，而是让 LLM 逐步构建持续存在的结构化知识库

## [2026-05-16] ingest | 纳入阿里/华为/Google 编码规范

- 来源：用户要求搜集阿里巴巴、华为、Google 工程规范加入 Wiki
- 新增概念页：
  - `wiki/concepts/alibaba-coding-standards.md` — 阿里命名/常量/异常/并发规范
  - `wiki/concepts/huawei-coding-standards.md` — 华为头文件/函数/变量/注释规范
  - `wiki/concepts/google-engineering-practices.md` — Google Code Review/C++风格
- 新增 SKILL：`~/data/skills/coding-rules-wiki/SKILL.md` — 辅助 LLM 维护此 Wiki

## [2026-05-16] ingest | 纳入 LLM Wiki 原版设计模式及工具生态

- 来源：用户要求补充 Karpathy LLM Wiki GitHub 相关内容
- 研究了 Karpathy 原版 Gist 和社区实现（lewislulu/llm-wiki-skill）
- 新增概念页：
  - `wiki/concepts/llm-wiki-pattern.md` — LLM Wiki 设计模式（三层架构/五操作/复利原理）
  - `wiki/concepts/llm-wiki-toolchain.md` — 工具生态（摄入/编译/检查/前端/搜索）
- 新增摘要页：
  - `wiki/summaries/karpathy-llm-wiki-gist.md` — Karpathy 原版 Gist 要点
- 参考资料：
  - Karpathy Gist: `gist.github.com/karpathy/442a6bf555914893e9891c11519de94f`
  - lewislulu/llm-wiki-skill: OpenClaw/Codex Agent SKILL
  - awesome-llm-knowledge-bases: 完整工具生态列表