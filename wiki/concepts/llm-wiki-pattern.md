---
title: LLM Wiki 设计模式
type: concept
tags: [llm-wiki, knowledge-base, karpathy, rag, compound-knowledge]
created: 2026-05-16
updated: 2026-05-16
sources: [karpathy/llm-wiki gist, lewislulu/llm-wiki-skill, awesome-llm-knowledge-bases]
---

# LLM Wiki 设计模式

> 一种由 LLM 自主维护、持续更新的结构化知识库。让知识以复利方式积累，而非在每次查询时从零推导。

---

## 一、为什么需要 LLM Wiki

### 传统 RAG 的根本问题

大多数 LLM 知识管理工具（ChatGPT 文件上传、NotebookLM、RAG 系统）都遵循同一模式：

```
上传文件 → 查询时检索片段 → 生成回答
```

问题在于：**每次提问都在从零重新发现知识，没有积累**。问一个需要综合五篇文档的问题，模型每次都要重新拼凑碎片。

### LLM Wiki 的核心洞察

> 知识只编译一次，之后持续保持更新。交叉引用已经在那里了，矛盾已经被标记了，综合结论已经反映了你读过的一切。

LLM Wiki 的本质是：**让 LLM 扮演 Wiki 维护者的角色，而不是每次查询时从原始文档检索的工具。**

---

## 二、三层架构

```
my-wiki/
├── raw/           ← 原始资料层（只读，LLM 不修改）
│   ├── articles/  # 文章、论文
│   ├── papers/    # 学术论文
│   └── notes/     # 笔记、网页剪藏
├── wiki/          ← Wiki 层（LLM 全权写作和维护）
│   ├── index.md   # 目录：每页一行摘要
│   ├── concepts/  # 概念页
│   ├── entities/  # 实体页（人物/工具/组织）
│   └── summaries/ # 每篇来源的摘要页
└── CLAUDE.md      ← Schema：LLM 的操作手册
```

### 各层职责

| 层级 | 职责 | 规则 |
|------|------|------|
| `raw/` | 事实来源 | **只读**，LLM 只读取不修改 |
| `wiki/` | 知识积累 | **LLM 全权维护**，生成/更新/关联 |
| `CLAUDE.md` | 操作规范 | 定义结构、命名、流程 |

---

## 三、五个核心操作

| 操作 | 何时触发 | 做什么 |
|------|----------|--------|
| `ingest` | 新资料加入 raw/ | 读取 → 讨论要点 → 更新 10-15 个 wiki 页面 → 记录日志 |
| `query` | 用户提问 | 读 index → 读相关页 → 综合回答 → 归档有价值输出 |
| `lint` | 定期（每季度） | 检查矛盾、过时、孤儿页面、缺失链接 |
| `audit` | 收到人工反馈 | 处理反馈 → 修正页面 → 归档到 resolved/ |
| `compile` | 结构性调整 | 拆分/合并/重建索引页 |

---

## 四、为什么有效

### 知识复利

每次 query 的好答案都会被归档回 Wiki：
- 一次对比分析 → 新建 `wiki/concepts/comparison-xxx.md`
- 发现的新连接 → 更新相关概念页

探索的结果像导入的资料一样在知识库中积累。

### 维护自动化

传统 Wiki 死于维护成本——更新交叉引用、保持摘要一致、标记矛盾。人类会厌倦、忘记。**LLM 不会。**

LLM 一次可以改 15 个文件，保持一致性。

### 中等规模不需要向量数据库

当 Wiki 规模在 ~100 篇来源、几百页时：
- `index.md` 足以导航
- LLM 能够维护好索引和摘要
- 不需要向量检索

---

## 五、页面格式规范

### 长度目标

| 页面类型 | 目标字数 | 硬上限 |
|----------|----------|--------|
| 概念页 | 400–1200 字 | 1200 字 |
| 实体页 | 200–500 字 | 500 字 |
| 摘要页 | 150–400 字 | 400 字 |

### 拆分原则

当概念页超过 1200 字时，必须拆分：
```
wiki/concepts/llm-wiki/
├── index.md          # 150-400 字：定义 + 子页面列表
├── pattern.md        # 400-1200 字
├── toolchain.md      # 400-1200 字
└── implementations.md # 400-1200 字
```

### Wikilink 规则

1. 首次提及概念/实体时加链接
2. 同一页面最多链接两次
3. 使用 `[[Page Title]]` 格式

---

## 六、相关工具链

| 工具 | 用途 |
|------|------|
| [Obsidian](https://obsidian.md) | Wiki 前端，图谱视图、Dataview |
| [lewislulu/llm-wiki-skill](https://github.com/lewislulu/llm-wiki-skill) | OpenClaw/Codex Agent 的 LLM Wiki SKILL |
| [qmd](https://github.com/tobi/qmd) | 本地 Markdown 搜索（>100 页时接入） |
| [kb-lint](https://github.com/SingggggYee/kb-lint) | Wiki 健康检查工具 |
| [wiki-compiler](https://github.com/SingggggYee/wiki-compiler) | LLM 驱动的 Wiki 编译器 |

---

## 七、相关页面

- [[coding-standards]] — 企业级编码规范
- [[llm-wiki-toolchain]] — LLM Wiki 工具生态