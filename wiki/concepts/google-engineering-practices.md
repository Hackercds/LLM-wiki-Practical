---
title: Google 工程实践
type: concept
tags: [google, engineering-practices, code-review, style-guide]
created: 2026-05-16
updated: 2026-05-16
sources: [Google Engineering Practices Documentation]
---

# Google 工程实践

> 基于 Google 官方 Engineering Practices 整理，涵盖代码审查规范、C++ 风格指南等。

---

## 一、Code Review 审查标准

### 七大黄金标准

| 标准 | 说明 |
|------|------|
| **设计** | 代码设计是否清晰、可扩展、符合项目长期目标 |
| **功能实现** | 是否实现预期功能，边界情况处理，用户体验 |
| **复杂度** | 代码是否简洁，避免过度设计和不必要的复杂性 |
| **测试覆盖** | 单元测试、集成测试是否完善 |
| **命名** | 变量、类、方法命名是否清晰准确 |
| **注释质量** | 注释是否清晰有用，说明设计思路 |
| **文档更新** | API 文档、使用说明是否同步更新 |

### 审查原则

1. **逻辑正确** — 代码行为是否正确
2. **可读可维护** — 其他开发者能否轻松理解
3. **无重复代码** — 是否符合 DRY 原则
4. **错误处理** — 异常情况是否考虑周全

---

## 二、Change Log 编写规范

### CL（Change List）描述结构

```
第一行：简短描述（50 字以内）
第二行：空行
剩余部分：详细说明

包括：
- 做了什么
- 为什么做
- 如何验证
```

### 好的 CL 描述示例

```
添加用户认证缓存机制

- 使用 Redis 缓存认证 Token，减少数据库查询
- 缓存过期时间设为 30 分钟
- 相关单元测试已更新
- 通过了现有的集成测试套件
```

### 禁止内容

- ❌ 只有 "bug fixes" 或 "as requested"
- ❌ 不解释改了什么
- ❌ 不说明测试结果

---

## 三、Google C++ 风格指南（核心要点）

### 头文件规则

| 规则 | 说明 |
|------|------|
| 自给自足 | 所有头文件要能独立编译 |
| `#ifndef` 保护 | 每个头文件必须有 |
| 前向声明 | 尽量使用前向声明，减少 `#include` |
| 内联函数 | 仅适用于短小、频繁调用的函数 |

### 命名规则

| 类型 | 规则 | 示例 |
|------|------|------|
| 类名 | 大驼峰 | `MyClass`, `UrlTable` |
| 函数名 | 大驼峰（成员同） | `getValue()`, `AddEntry()` |
| 变量名 | 小写+下划线 | `table_name`, `flag` |
| 常量 | k+大驼峰 | `kDefaultTimeout` |
| 成员变量 | 小写+下划线（后置_） | `flag_` |

### 格式规则

```cpp
// if 后永远加大括号
if (condition) {
    // ...
}

// else 紧跟在 if 结束括号后
if (condition) {
    // ...
} else {
    // ...
}

// 命名空间不缩进
namespace outer {
int value;  // 不缩进
}  // namespace outer
```

---

## 四、Google 工程实践文档结构

```
eng-practices/
├── review/
│   ├── reviewer/
│   │   └── getting-started.md      # 审查者入门
│   │   └── finding-patterns.md      # 发现常见问题模式
│   │   └── navigating-cl.md         # 浏览 CL 指南
│   │   └── speed.md                 # 审查速度
│   │   └── comments.md              # 评论技巧
│   │   └── small-cls.md             # 小 CL 原则
│   │   └── how-to-write-cl-descriptions.md  # 如何写 CL 描述
│   │   └── handling-comments.md     # 处理评论
│   ├── author/
│   │   └── getting-started.md       # 作者入门
│   │   └── writing-good-cl-descriptions.md
│   │   └── small-cls.md
│   │   └── important-cls.md
│   │   └── learning-from-mistakes.md
│   └── index.md
├── cpp/
│   ├── guide.md                    # C++ 风格指南
│   ├── limits.md                   # 规则例外
│   ├── naming.md                   # 命名
│   └── other.md                    # 其他话题
└── README.md
```

---

## 五、关键工程实践原则

### 小 CL 原则

> Change Lists should be small and focused.

- 一个 CL 最好不超过 400 行代码
- 如果超过，建议拆分成多个 CL
- 小 CL 优点：审查快、理解容易、合并风险低

### 审查速度

- **尽快响应**：理想情况下 <24 小时
- 延迟反馈会阻塞开发者
- 如果需要长时间审查，先回复说明需要更多时间

### 测试覆盖

| 测试类型 | 说明 |
|------|------|
| 单元测试 | 验证单个函数/类正确性 |
| 集成测试 | 验证模块间交互 |
| 回归测试 | 确保修改不破坏现有功能 |

---

## 相关页面

- [[coding-standards]] — 通用编码规范
- [[alibaba-coding-standards]] — 阿里巴巴代码规范
- [[huawei-coding-standards]] — 华为代码规范
- [[microservices-architecture]] — 微服务架构