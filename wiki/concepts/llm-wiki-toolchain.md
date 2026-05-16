---
title: LLM Wiki 工具生态
type: concept
tags: [llm-wiki, tools, obsidian, search, lint]
created: 2026-05-16
updated: 2026-05-16
sources: [awesome-llm-knowledge-bases, lewislulu/llm-wiki-skill]
---

# LLM Wiki 工具生态

> 基于 awesome-llm-knowledge-bases 整理，按工作流阶段分类。

---

## 一、数据摄入（Ingestion）

将网页、PDF、论文等来源转为干净 Markdown。

| 工具 | 说明 |
|------|------|
| [Obsidian Web Clipper](https://obsidian.md/clipper) | 浏览器扩展，一键将网页剪藏为 Markdown |
| [Jina Reader](https://github.com/jina-ai/reader) | 通过 `r.jina.ai` 将任意 URL 转为 LLM 友好格式 |
| [Docling](https://github.com/DS4SD/docling) | IBM 文档解析，PDF/DOCX/PPTX/HTML 转 Markdown，保留表格和图片 |
| [Marker](https://github.com/VikParuchuri/marker) | PDF/EPUB/MOBI 转 Markdown，处理复杂布局、表格、公式 |
| [Firecrawl](https://github.com/mendableai/firecrawl) | 爬取网站并转为干净 Markdown，专为 LLM 设计 |
| [Crawl4AI](https://github.com/unclecode/crawl4ai) | 开源 LLM 友好爬虫，输出结构化 Markdown |
| [Pandoc](https://github.com/jgm/pandoc) | 通用文档格式转换器 |

---

## 二、Wiki 编译（Compilation）

LLM 驱动的工具将原始资料组织为结构化 Wiki。

| 工具 | 说明 |
|------|------|
| [wiki-compiler](https://github.com/SingggggYee/wiki-compiler) | LLM 驱动的 Wiki 编译器，将 Markdown 片段编译成交叉链接的 Wiki |
| [Fabric](https://github.com/danielmiessler/fabric) | AI 增强框架，含提取和组织知识的 Pattern |
| [Khoj](https://github.com/khoj-inc/khoj) | 个人 AI 助手，索引 Markdown 笔记进行自然语言交互 |
| [Quivr](https://github.com/QuivrHQ/quivr) | 个人生产力助手，摄入文档构建可搜索知识库 |

---

## 三、知识库检查（Linting）

检查一致性、发现问题、维持质量。

| 工具 | 说明 |
|------|------|
| [kb-lint](https://github.com/SingggggYee/kb-lint) | Markdown 知识库检查器，检测断链、孤儿页面、不一致术语 |
| [markdown-link-check](https://github.com/tcort/markdown-link-check) | 检查 Markdown 中断链 |
| [Obsidian Linter](https://github.com/platers/obsidian-linter) | Obsidian 插件，强制一致的 Markdown 格式 |

---

## 四、Wiki 前端与编辑

| 工具 | 说明 |
|------|------|
| [Obsidian](https://obsidian.md) | **黄金标准**，图谱视图、双向链接、插件生态 |
| [Logseq](https://github.com/logseq/logseq) | 开源大纲风格知识库，双向链接 + 图谱 |
| [Foam](https://github.com/foambubble/foam) | 基于 VS Code + Markdown 的个人知识管理 |
| [SiYuan](https://github.com/siyuan-note/siyuan) | 隐私优先，块级引用 + 同步 |

### Obsidian 插件推荐

| 插件 | 用途 |
|------|------|
| [Dataview](https://github.com/blacksmithgu/obsidian-dataview) | 查询引擎，把笔记当数据库 |
| [Marp Slides](https://github.com/samuele-cozzi/obsidian-marp-slides) | 用 Marp 从 Markdown 生成幻灯片 |
| [Templater](https://github.com/SilentVoid13/Templater) | 高级模板引擎，支持 JavaScript |
| [Obsidian Git](https://github.com/Vinzent03/obsidian-git) | Git 自动备份 |

---

## 五、搜索与 RAG

| 工具 | 说明 |
|------|------|
| [qmd](https://github.com/tobi/qmd) | 本地 Markdown 搜索引擎，支持 BM25/向量混合搜索 |
| [Haystack](https://github.com/deepset-ai/haystack) | 端到端 NLP 框架，构建 RAG 管道 |
| [RAGFlow](https://github.com/infiniflow/ragflow) | 开源 RAG 引擎，深度文档理解 |
| [Chroma](https://github.com/chroma-core/chroma) | 开源向量数据库 |

---

## 六、相关页面

- [[llm-wiki-pattern]] — LLM Wiki 设计模式详解
- [[coding-standards]] — 企业级编码规范