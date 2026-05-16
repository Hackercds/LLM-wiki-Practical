# 企业级微服务代码规范 LLM Wiki

> 本 Wiki 由 LLM 自主维护，持续编译 Code Rules 知识库。
> 基于 Andrej Karpathy 的 LLM Wiki 理念构建。
> 最后更新：2026-05-16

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

### 2.1 多层架构设计
微服务采用 DDD 分层：`handler → service → repository → model`，单向依赖，禁止横向循环。

### 2.2 配置中心化
所有配置通过 `config.yaml` 注入，禁止硬编码。敏感信息通过环境变量。

### 2.3 Docker 可靠构建
Python 多行代码必须抽取为独立脚本，禁止写在 `RUN python -c` 中。依赖分层策略是缓存优化的关键。

### 2.4 代理与网络
Docker 代理配置走 `daemon.json`，DNS 永远用 `1.1.1.1`，禁止用 `8.8.8.8`。

---

## 三、目录

### 概念 (Concepts)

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

### 摘要 (Summaries)

- [[summaries/karpathy-llm-wiki-gist]] — Karpathy LLM Wiki 原版 Gist（2026-04-04）

---

## 四、快速导航

| 文档 | 说明 |
|------|------|
| `raw/MICRO_SERVICE_SPEC.md` | 微服务规范主体（含 DDD 分层、配置、日志、API 设计） |
| `raw/DEPLOY_TROUBLESHOOTING.md` | 部署踩坑记录（Dockerfile、依赖分层、代理、镜像） |
| `raw/docker-proxy-notes.md` | Docker 代理配置笔记（DNS、daemon.json、buildkit） |

---

## 五、Query 指南

向 LLM 提问时，推荐使用以下模式：

```
我正在开发一个 Python 微服务，需要：
1. 设计 DDD 分层目录结构
2. 配置 Docker 多阶段构建
3. 处理代理网络问题

请基于 ~/data/Coding-Rules/ 的规范给出建议。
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