---
title: 阿里巴巴代码规范
type: concept
tags: [alibaba, coding-standards, java, naming]
created: 2026-05-16
updated: 2026-05-16
sources: [阿里云开发者社区, CSDN]
---

# 阿里巴巴代码规范

> 基于《阿里巴巴开发规约》整理，适用于 Java/企业级微服务开发。

---

## 一、命名规约

### 强制规则

| 类型 | 规则 | 正例 | 反例 |
|------|------|------|------|
| 类名 | 大驼峰，DO/BO/DTO/VO/AO/PO 除外 | `UserDO`, `OrderDTO` | `user`, `order` |
| 方法/参数/变量 | 小驼峰 | `getUserInfo()` | `GetUserInfo()` |
| 常量 | 全大写+下划线 | `MAX_COUNT_TIME` | `maxCount` |
| 包名 | 全小写，单数 | `com.example.service` | `com.example.services` |
| 数组 | 类型与中括号紧挨 | `String[] args` | `String args[]` |

### 禁止规则

- ❌ 拼音+英文混合
- ❌ 中文命名
- ❌ 以下划线或美元符号开头/结尾
- ❌ 拼音缩写（如 `Cont` 代替 `Contribution`）
- ❌ 布尔类型变量加 `is` 前缀（框架序列化会出问题）

### 设计模式命名

类名体现设计模式：
```java
public class OrderFactory {}    // 工厂模式
public class LoginProxy {}     // 代理模式
public class ResourceObserver {} // 观察者模式
```

---

## 二、常量定义

### 禁止魔法值

```java
// 坏
String key = "Id#taobao_" + tradeId;

// 好
static final String KEY_PREFIX = "Id#taobao_";
String key = KEY_PREFIX + tradeId;
```

### 常量分类维护

不要用一个类维护所有常量，按功能分类：
```java
class CacheConsts {}  // 缓存相关
class ConfigConsts {} // 系统配置相关
```

### 常量复用层次

| 层次 | 位置 |
|------|------|
| 跨应用 | 二方库 `constant/` |
| 应用内 | 一方库 `modules/constant/` |
| 子工程内 | 当前子工程 `constant/` |
| 包内 | 当前包下 `constant/` |
| 类内 | 直接 `private static final` |

### Long 类型赋值

```java
// 必须用大写 L
long timeout = 3000L;  // 不是 3000l
```

---

## 三、代码格式

### 大括号规则

```java
// 空块：简洁写法
void empty() {}

// 非空块：左大括号前不换行，左大括号后换行
void notEmpty() {
    // ...
}

// 右大括号前换行，右大括号后有 else 等不换行
if (condition) {
    // ...
} else {
    // ...
}

// 终止的右大括号后必须换行
}
```

### 缩进与行长

- 缩进 4 空格
- 单行不超过 120 字符
- 长表达式换行，操作符放新行之首

```java
if ((taskno < max_act_task_number) &&
    (n7stat_stat_item_valid(stat_item))) {
    // ...
}
```

---

## 四、集合处理

### POJO 设计

- 属性禁止 bool 类型加 `is` 前缀
- 序列化时会产生问题

```java
// 坏
private boolean isSure;

// 好
private boolean sure;
```

### 集合遍历

```java
// 遍历删除用 Iterator
Iterator<T> it = list.iterator();
while (it.hasNext()) {
    T t = it.next();
    if (condition) {
        it.remove();
    }
}
```

---

## 五、异常处理

### 异常规范

| 类型 | 说明 |
|------|------|
| 异常只用于异常 | 不要用异常做正常流程控制 |
| 异常要捕获处理 | 不要捕获什么都不做 |
| 优先使用特定异常 | 不要总是 catch Exception |
|finally 块禁止 return | 会覆盖 try 中的 return |

### 日志规范

- 错误日志必须记录堆栈信息
- 不要在日志中输出敏感信息
- 不要用 System.out 代替日志

---

## 六、并发处理

### 线程安全

- 共享变量必须线程安全
- 优先使用局部变量而非全局变量
- 锁的粒度要尽量小

### 资源管理

- 连接、Stream 等必须 close
- 推荐 try-with-resources 写法

```java
try (InputStream is = new FileInputStream("")) {
    // ...
} // 自动关闭
```

---

## 七、接口规范

### Service/Dao 层命名

| 操作 | 前缀 |
|------|------|
| 获取单个 | `get` |
| 获取多个 | `list` |
| 获取统计 | `count` |
| 插入 | `insert` |
| 删除 | `delete` |
| 修改 | `update` |

### 接口设计原则

- 接口方法属性不要加修饰符（保持简洁）
- 尽量不要在接口中定义变量
- 重要接口必须写 JavaDoc

---

## 相关页面

- [[coding-standards]] — 通用编码规范
- [[microservices-architecture]] — 微服务架构
- [[huawei-coding-standards]] — 华为代码规范
- [[google-engineering-practices]] — Google 工程实践