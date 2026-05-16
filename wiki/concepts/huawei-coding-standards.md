---
title: 华为代码规范
type: concept
tags: [huawei, coding-standards, c, embedded]
created: 2026-05-16
updated: 2026-05-16
sources: [华为软件编程规范, CSDN]
---

# 华为代码规范

> 基于华为内部软件编程规范整理，适用于 C/C++ 及嵌入式开发，强调清晰、简洁、可维护。

---

## 一、总体原则

1. **清晰第一** — 代码是给人读的，其次才是给机器跑的
2. **简洁为美** — 避免过度设计，简单的实现往往更可靠
3. **风格一致** — 与代码原有风格保持统一，降低理解成本

---

## 二、头文件规范

### 核心原则

| 原则 | 说明 |
|------|------|
| 职责单一 | 一个头文件只负责一个模块的对外接口 |
| 自包含 | 任意头文件均可独立编译 |
| 稳定依赖 | 不稳定的模块依赖稳定的模块 |

### 规则

- 每个 `.c` 文件应有同名 `.h` 文件
- **禁止头文件循环依赖**（A→B→C→A）
- 禁止包含用不到的头文件
- 禁止在头文件中定义变量（会导致重复定义）
- 必须编写 `#include` 保护符

### 头文件格式

```c
/*
 * Copyright (c) Company Name. ALL RIGHTS RESERVED
 *
 * FileName: module_filename.h
 * Author: 
 * Version: 
 * Date: 
 * Description: // 模块功能描述
 */
#ifndef MODULE_FILENAME_H
#define MODULE_FILENAME_H

/* 头文件内容 */

#endif
```

---

## 三、函数规范

### 单功能原则

一个函数只完成一件功能。函数过长、职责过多是维护成本的主要来源。

### 新增函数规则

| 规则 | 限制 |
|------|------|
| 代码行数 | ≤50 行（非空非注释） |
| 嵌套深度 | ≤4 层 |
| 参数个数 | ≤5 个 |

### 函数命名

- 动词或动词+名词结构
- 与代码原有风格保持一致

```c
// 好
void init_context();
int calculate_checksum();
void destroy_connection();

// 坏
void handle();  // 太模糊
```

### 其他要求

- 可重入函数避免使用共享变量（全局/static）
- 对参数合法性检查，调用者和接口函数统一规定
- 对错误返回码要全面处理
- 废弃代码及时清除

### 函数建议

- 函数不变参数使用 `const`
- 避免使用全局变量、静态局部变量
- 检查所有非参数输入（文件、公共变量）
- 除打印类函数外，不使用可变长参
- 内部函数加 `static` 关键字

---

## 四、标识符命名

### 两大风格

| 风格 | 规则 | 适用平台 |
|------|------|----------|
| Unix like | 全小写+下划线分割 | Linux |
| Windows | 驼峰命名 | Windows |

### 全局/静态变量前缀

```c
int g_connection_count;  // 全局变量加 g_ 前缀
static int s_active_flag; // 静态变量加 s_ 前缀
```

**原因**：使全局变量更醒目，促使开发人员少用；丑陋的名字会促使减少使用。

### 其他规则

- 禁止单字节命名变量（i/j/k 作为局部循环变量除外）
- 常量全大写+下划线：`MAX_BUFFER_SIZE`
- 禁止下划线开头/结尾的宏（保留给内部使用）
- 不使用匈牙利命名法（变量名应说明含义而非类型）

### 命名建议

- 用完整单词，不使用缩写（除非是公认的缩写）
- 避免数字编号（除非逻辑上需要）
- 不在标识符前加模块名做前缀

---

## 五、变量规范

### 单一用途

一个变量只表示一个特定功能，不能作多种用途。

### 初始化

**严禁使用未经初始化的变量作为右值**。

```c
// 坏
int sum;
sum = get_value() + sum;  // sum 未初始化

// 好
int sum = 0;
sum = get_value() + sum;
```

### 结构体设计

- 结构功能单一，不做面面俱到的设计
- 相关一组信息才构成结构体

### 通讯场景

结构体在报文交互中使用，必须注意**字节序**（大小端）。

---

## 六、代码格式

### 缩进

- 缩进 4 空格
- **只使用空格，不使用 Tab**
- 相对独立程序块之间、变量说明后加空行

### 长语句

超过 80 字符换行，操作符放新行之首：
```c
if ((taskno < max_act_task_number) &&
    (n7stat_stat_item_valid(stat_item))) {
    // ...
}
```

### 分界符

程序块分界符 `{` `}` 各独占一行，位于同一列：
```c
void example_fun(void) {
    // ...
}

if (condition) {
    // ...
}
```

### 对齐

只使用空格键对齐，不使用 Tab。

---

## 七、注释规范

### 有效注释量

注释量不低于 20%。

### 文件头注释

```c
/*
 * Copyright (c) Company Name. ALL RIGHTS RESERVED
 *
 * FileName: test.cpp
 * Author: 
 * Version: 
 * Date: 
 * Description: // 详细说明此程序文件完成的主要功能
 */
```

### 函数头注释

```c
/*
 * Function: 
 * Description:   // 函数功能描述
 * Input:         // 输入参数说明
 * Output:        // 输出参数说明
 * Return:        // 返回值说明
 */
```

### 注释与代码一致

代码修改时，注释必须同步更新。

### 注释位置

- 注释放在上方或行末
- 注释与代码之间空一行

---

## 八、可测性

### 测试开关

```c
#ifdef DEBUG
    printf("debug info...\n");
#endif
```

### 断言使用

```c
assert(ptr != NULL);
assert(index >= 0 && index < size);
```

### 打印信息

测试打印信息需包含：时间戳、模块名、函数名、trace_id。

---

## 相关页面

- [[coding-standards]] — 通用编码规范
- [[alibaba-coding-standards]] — 阿里巴巴代码规范
- [[google-engineering-practices]] — Google 工程实践