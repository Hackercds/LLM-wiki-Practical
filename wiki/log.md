# Coding-Rules Wiki 日志

记录 Wiki 的变更历史，按时间倒序排列。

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