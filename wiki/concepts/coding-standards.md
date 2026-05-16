---
title: 企业级编码规范
type: concept
tags: [coding-standards, best-practices, 微服务]
created: 2026-05-16
updated: 2026-05-16
sources: [MICRO_SERVICE_SPEC.md]
---

# 企业级编码规范

## 通用原则

1. **清晰优先于技巧** — 代码是给人读的，其次才是给机器跑的
2. **不复制重复** — 重复代码是维护噩梦
3. **单一职责** — 每个函数/模块只做一件事
4. **面向接口** — 依赖抽象而非具体实现

---

## API 设计规范

### RESTful 路由

```
GET    /users          # 列表
GET    /users/:id      # 详情
POST   /users          # 创建
PUT    /users/:id      # 全量更新
PATCH  /users/:id      # 部分更新
DELETE /users/:id      # 删除
```

### 响应格式

```json
{
  "code": 0,
  "message": "success",
  "data": {}
}
```

| code | 含义 |
|------|------|
| 0 | 成功 |
| 400 | 参数错误 |
| 401 | 未认证 |
| 403 | 无权限 |
| 404 | 资源不存在 |
| 500 | 服务器错误 |

---

## 日志规范

### 分级

| 级别 | 使用场景 |
|------|---------|
| DEBUG | 开发调试 |
| INFO | 正常流程 |
| WARN | 潜在问题 |
| ERROR | 错误需关注 |

### 格式

```
[时间] [级别] [模块] 消息 | trace_id=xxx | user_id=xxx
```

---

## 错误处理

### 错误定义原则

- 使用枚举或常量，避免魔法数字
- 错误信息对用户友好，不暴露内部细节
- 关键操作记录 ERROR 日志

### 常见错误模式

```python
# 不好：抛出字符串
raise "用户不存在"

# 好：定义错误类型
class UserNotFoundError(Exception):
    pass
```

---

## 代码组织

### 模块划分

- `internal/` — 非公开业务代码
- `pkg/` — 可被外部引用的公共库
- 禁止在 `internal` 中放置可被外部直接引用的业务代码

### 注释规范

| 场景 | 要求 |
|------|------|
| 公开 API | 必须写 docstring |
| 复杂逻辑 | 必须注释说明思路 |
| TODO | 使用 `TODO: 说明` 标注 |

---

## 相关页面

- [[microservices-architecture]] — 微服务架构
- [[docker-best-practices]] — Docker 最佳实践