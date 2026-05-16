---
title: resume-rag-service
type: entity
tags: [microservice, rag, python, fastapi]
created: 2026-05-16
updated: 2026-05-16
sources: [MICRO_SERVICE_SPEC.md, DEPLOY_TROUBLESHOOTING.md]
---

# resume-rag-service

## 项目概述

基于 FastAPI 的 RAG（检索增强生成）微服务，用于简历分析和智能问答。

## 技术栈

- **语言**：Python 3.10+
- **框架**：FastAPI
- **向量库**：Elasticsearch / sentence-transformers
- **文档处理**：PyMuPDF、httpx
- **认证**：JWT

## 关键配置

```yaml
app:
  name: "resume-rag-service"
  port: 8080

database:
  dsn: "root:${DB_PASSWORD}@tcp(localhost:3306)/db?charset=utf8mb4"

redis:
  addr: "localhost:6379"

elasticsearch:
  host: "localhost:9200"
```

## 已知坑点

### Dockerfile 多行 Python 问题

**问题**：`RUN python -c "` 后跟多行代码会导致解析错误。

**解决**：将多行 Python 代码抽取为独立脚本：
```dockerfile
COPY docker/download_model.py /tmp/download_model.py
RUN python /tmp/download_model.py
```

### 依赖分层策略

**问题**：代码改动时 pip install 缓存失效，重新拉取 2GB 依赖。

**解决**：依赖分三层：
1. `requirements-base.txt` — 轻量依赖（FastAPI 等）
2. `requirements-ml.txt` — ML 重依赖（torch ~2GB）
3. 源码层 — 经常变，高缓存命中

### 代理配置

**问题**：buildkit 构建不走 daemon.json 代理。

**解决**：
- 方案 A：禁用 buildkit（`"features": {"buildkit": false}`）
- 方案 B：在 Dockerfile 中写 `ENV http_proxy=...`

---

## 相关概念

- [[docker-best-practices]] — Docker 最佳实践
- [[microservices-architecture]] — 微服务架构
- [[coding-standards]] — 编码规范