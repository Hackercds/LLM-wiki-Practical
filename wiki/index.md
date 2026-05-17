# 企业级微服务代码规范 LLM Wiki

> 本 Wiki 由 LLM 自主维护，持续编译 Code Rules 知识库。
> 基于 Andrej Karpathy 的 LLM Wiki 理念构建。
> 最后更新：2026-05-17

---

## 一、Wiki 架构

```
Coding-Rules/
├── CLAUDE.md              ← Schema（LLM 的操作手册）
├── README.md              ← 入口文件
├── raw/                   ← 原始资料层（只读）
│   ├── MICRO_SERVICE_SPEC.md
│   ├── DEPLOY_TROUBLESHOOTING.md
│   └── docker-proxy-notes.md
└── wiki/                  ← LLM 维护的知识层
    ├── index.md           ← 本目录
    ├── log.md             ← 变更日志
    ├── summaries/         ← 原始文档摘要
    ├── concepts/          ← 概念页（方法论/规范）
    └── entities/          ← 实体页（项目/工具/组件）
```

---

## 二、核心概念

### 2.1 微服务架构设计
微服务采用 DDD 分层：`handler → service → repository → model`，单向依赖，禁止横向循环。

### 2.2 AI Agent 设计模式
Agent = LLM（大脑）+ Planning（规划）+ Tool Use（执行）+ Memory（记忆）。核心三阶段：Planner → Executor → Verifier。

### 2.3 测试 Agent 开发
自然语言驱动 UI 自动化测试。动态选择器解析、智能重试、软失败处理。

### 2.4 主流 Agent 框架
LangChain / LangGraph / CrewAI / Dify / AutoGen — 各有适用场景。

### 2.5 配置中心化
所有配置通过 `config.yaml` 注入，禁止硬编码。敏感信息通过环境变量。

---

## 三、目录

### 概念 (Concepts)

#### AI Agent 系列
|- [[ai-agent/index]] — AI Agent 设计模式（核心入口）
|- [[ai-agent/agent-architecture]] — Agent 架构（Planner/Executor/Verifier、ReAct、CoT）
|- [[ai-agent/reAct-pattern]] — ReAct 模式（推理+行动循环）
|- [[ai-agent/chain-of-thought]] — Chain of Thought（逐步推理）
- [[testing-agent/testing-agent]] — 测试 Agent 开发（Playwright、自然语言驱动）
- [[testing-agent/enterprise-testing-agent]] — 企业级测试 Agent（API/移动端/CI-CD）
- [[agent-frameworks/agent-frameworks]] — 主流框架（LangChain/LangGraph/CrewAI/Dify）
- [[agent-evaluation/agent-evaluation]] — Agent 评估方法（SWE-bench、USEbench、质量维度）

#### 代码规范系列
- [[alibaba-coding-standards]] — 阿里巴巴代码规范（命名/常量/异常/并发）
- [[huawei-coding-standards]] — 华为代码规范（头文件/函数/变量/注释）
- [[google-engineering-practices]] — Google 工程实践（Code Review/C++风格）
- [[llm-wiki-pattern]] — LLM Wiki 设计模式（三层架构/五核心操作/复利原理）
- [[llm-wiki-toolchain]] — LLM Wiki 工具生态（摄入/编译/检查/前端）
- [[docker-best-practices]] — Docker 构建与代理最佳实践
- [[microservices-architecture]] — DDD 分层架构设计
- [[coding-standards]] — 企业级编码通用规范（API/日志/错误处理）

### 实体 (Entities)

- [[resume-rag-service]] — RAG 微服务项目
- [[docker-proxy]] — Docker 代理配置实体
- [[playwright-test-agent]] — AI Agent Testing Framework

### 摘要 (Summaries)

- [[summaries/karpathy-llm-wiki-gist]] — Karpathy LLM Wiki 原版 Gist（2026-04-04）
- [[summaries/runoob-ai-agent]] — 菜鸟教程 AI Agent 教程（2026-05-17）
- [[summaries/arxiv-testing-agents]] — arXiv 测试 Agent 论文摘要（2026-05-17）
- [[summaries/qa-multi-agent-systems]] — 多 Agent 系统 QA 方法论（2026-05-17）
- [[summaries/useagent-paper]] — USEagent 统一软件工程 Agent（2026-05-17）
- [[summaries/niodebugger-paper]] — NIODebugger flaky test 修复 Agent（2026-05-17）

---

## 四、快速导航

| 文档 | 说明 |
|------|------|
| `wiki/concepts/ai-agent/index.md` | AI Agent 核心概念入口 |
| `wiki/concepts/testing-agent/testing-agent.md` | 测试 Agent 开发详解 |
| `wiki/concepts/agent-frameworks/agent-frameworks.md` | 主流框架对比 |
| `wiki/concepts/agent-evaluation/agent-evaluation.md` | Agent 评估方法 |
| `raw/MICRO_SERVICE_SPEC.md` | 微服务规范主体 |

---

## 五、Query 指南

向 LLM 提问时，推荐使用以下模式：

```
我正在开发一个 AI 测试 Agent，需要：
1. 设计 Planner/Executor/Verifier 架构
2. 集成 Playwright 实现浏览器自动化
3. 评估 Agent 能力（使用 SWE-bench）

请基于 ~/data/LLM-wiki-Practical/ 的规范给出建议。
```

LLM 会：
1. 读取本目录定位相关页面
2. 深入阅读 `concepts/` 和 `entities/` 中的相关页面
3. 综合生成带引用的回答
4. 好的答案将归档回 Wiki

---

## 六、持续建设原则

- **知识不复利消失**：每次 Q&A 的有价值输出，都会归档回 Wiki
- **矛盾主动标注**：发现文档间不一致，主动标记并给出建议
- **定期 Lint**：每季度进行一次 Wiki 健康检查
- **Schema 迭代**：随着实践深入，持续优化 `CLAUDE.md`