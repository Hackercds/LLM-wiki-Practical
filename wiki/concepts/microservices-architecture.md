---
title: 微服务架构设计
type: concept
tags: [microservice, ddd, architecture,分层]
created: 2026-05-16
updated: 2026-05-16
sources: [MICRO_SERVICE_SPEC.md]
---

# 微服务架构设计

## DDD 分层架构

```
handler → service → repository → model
```

### 各层职责

| 层 | 职责 | 注意事项 |
|----|------|---------|
| `handler/` | 接收请求、参数校验 | 禁止业务逻辑 |
| `service/` | 核心业务规则 | 不涉及数据操作 |
| `repository/` | 数据库操作 | 只做 CRUD |
| `model/` | 数据模型 | 含 entity/dto/vo |

### 依赖规则

- `pkg/` 可被任意层依赖
- `internal/` 禁止横向依赖，只能单向调用
- 模型层禁止反向依赖服务层

---

## 项目目录结构

```
project-name/
├── SPEC.md                  # 本规范（必须）
├── CHANGELOG.md             # 变更记录
├── Makefile                 # 一键构建部署
├── .env.example             # 环境变量示例
├── docker/                  # Docker 配置
├── config/                  # 配置目录（仅限 config.yaml）
├── bin/                     # 部署脚本
├── internal/                # 业务代码
└── pkg/                     # 公共库
```

**原则**：根目录禁止放业务代码、临时文件、构建产物。

---

## 配置规范

### 唯一配置文件

所有配置通过 `config.yaml` 注入，禁止硬编码。敏感信息通过环境变量。

```yaml
app:
  name: "user-service"
  host: "0.0.0.0"
  port: 8080

database:
  dsn: "root:${DB_PASSWORD}@tcp(localhost:3306)/db?charset=utf8mb4"

redis:
  addr: "localhost:6379"
```

### 灵活决策原则

| 场景 | 处理方式 |
|------|---------|
| 规范不适用当前场景 | 跳过该规范，说明理由 |
| 架构与规范冲突 | 主动调整并说明原因 |
| 边界情况无法判断 | 向用户说明并请求决策 |

**重大调整必须通知用户**：
- 数据库结构变更
- API 路由重组
- 认证授权机制变更

---

## 空包处理

每个目录必须有存在的意义，禁止空目录。

```
internal/
├── service/
│   ├── README.md        # 必须：说明规划功能
│   └── user_service.go  # 已有功能
└── cache/               # 暂无可用代码
    └── README.md        # 必须：说明缓存层规划
```

---

## 相关页面

- [[coding-standards]] — 编码规范
- [[resume-rag-service]] — RAG 微服务项目实例
- [[docker-best-practices]] — Docker 最佳实践