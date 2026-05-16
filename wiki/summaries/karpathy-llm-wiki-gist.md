---
title: karpathy-llm-wiki-gist
type: summary
source_url: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
source_type: gist
date: 2026-04-04
ingested: 2026-05-16
tags: [llm-wiki, knowledge-base, karpathy]
---

# LLM Wiki — Andrej Karpathy (2026)

**Source**: [Andrej Karpathy - LLM Wiki Gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) · Apr 4, 2026

## Key Takeaways

- **核心理念**：用 LLM 而非 RAG 来管理知识库。RAG 每次从零推导，LLM Wiki 让知识持续积累
- **三层架构**：`raw/`（只读原始资料）→ `wiki/`（LLM 维护的知识）→ `CLAUDE.md`（Schema 操作手册）
- **五个操作**：ingest（摄入）、query（问答）、lint（健康检查）、audit（审核）、compile（编译）
- **知识复利**：每次 query 的好答案归档回 Wiki，探索结果像资料一样积累
- **中等规模不需要向量数据库**：~100 篇来源时 index.md 足够导航

## Core Claims

Karpathy 认为传统 RAG 模式（上传文件 → 查询检索 → 生成）在每次提问时都在从零重新发现知识，没有积累。LLM Wiki 的思路是让 LLM 逐步构建并维护一个持续存在的 Wiki，作为原始资料和用户之间的中间层。

## Notable Quotes

> "You rarely ever write or edit the wiki manually, it's the domain of the LLM."

> "knowledge is only compiled once, and then continuously updated"

## Impact

- Gist 发布后 5000+ Stars，1629 Forks
- 引发全网讨论，被认为是 RAG 的替代方案
- 社区迅速出现多个开源实现和 Agent Skill

## Concepts Introduced

- [[llm-wiki-pattern]] — LLM Wiki 设计模式
- [[llm-wiki-toolchain]] — 工具生态

## Related Implementations

- [lewislulu/llm-wiki-skill](https://github.com/lewislulu/llm-wiki-skill) — OpenClaw/Codex Agent SKILL
- [owenliang/llm-wiki](https://github.com/owenliang/llm-wiki) — Go 语言实现
- [taffy123d/Karpathy-LLM-Wiki](https://github.com/taffy123d/Karpathy-LLM-Wiki) — langchain 实现
- [SingggggYee/awesome-llm-knowledge-bases](https://github.com/SingggggYee/awesome-llm-knowledge-bases) — 工具生态列表