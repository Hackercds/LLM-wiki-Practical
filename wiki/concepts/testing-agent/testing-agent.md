---
title: 测试 Agent 开发
type: concept
tags: [testing-agent, playwright, automation, ui-testing, e2e]
created: 2026-05-17
updated: 2026-05-17
sources: [playwright-test-agent-project, runoob/ai-agent]
---

# 测试 Agent 开发

> 用 AI Agent 驱动自动化测试——自然语言输入，结构化测试执行。

---

## 一、测试 Agent 架构

```
┌─────────────────────────────────────────────────────────┐
│                     CLI / User Input                    │
│              "访问 Google，搜索 AI，验证标题"              │
└─────────────────────────┬───────────────────────────────┘
                          │
          ┌───────────────┴───────────────┐
          ▼                               ▼
   ┌─────────────┐               ┌─────────────┐
   │   Explore   │               │    Plan      │
   │  (可选)     │               │  (规划步骤)  │
   └─────────────┘               └─────────────┘
          │                               │
          │    ┌─────────────────────────┘
          ▼    ▼
   ┌─────────────────────────────────────┐
   │              Executor               │
   │  ┌─────┐  ┌─────┐  ┌─────┐         │
   │  │goto │  │type │  │click│  ...     │
   │  └─────┘  └─────┘  └─────┘         │
   └─────────────────┬───────────────────┘
                     │
                     ▼
   ┌─────────────────────────────────────┐
   │             Verifier                 │
   │  assert_text / assert_url / assert_  │
   └─────────────────┬───────────────────┘
                     │
                     ▼
              ┌─────────────┐
              │   Report    │
              └─────────────┘
```

---

## 二、核心组件

### 2.1 Planner Agent

**输入**：自然语言需求
**输出**：结构化测试计划（JSON）

```json
{
  "title": "Google搜索AI测试",
  "priority": "P1",
  "steps": [
    {"phase": "navigate", "action": "goto", "target": "https://www.google.com"},
    {"phase": "verify", "action": "assert_visible", "target": "[name='q']"},
    {"phase": "input", "action": "type", "target": "[name='q']", "value": "AI"},
    {"phase": "action", "action": "click", "target": "[name='btnK']"},
    {"phase": "verify", "action": "assert_url", "target": "搜索结果页"}
  ]
}
```

**关键设计**：
- target 必须是 URL 或 CSS 选择器，不能是描述性文字
- 至少 2 个验证步骤（assert_*）
- 超时时间合理设置（goto 15s, type 10s）

### 2.2 Executor Agent

**职责**：驱动 Playwright 执行每个步骤

关键能力：
- **动态选择器解析**：target 描述不清时，自动分析 DOM 找元素
- **智能等待**：wait_for_selector + 多种重试策略
- **反检测**：navigator.webdriver=false，Chrome launch args

```python
async def _smart_click(selector):
    # 策略 1: 标准点击
    await page.locator(selector).click()
    # 策略 2: JS 点击
    await page.evaluate(f"document.querySelector('{selector}').click()")
    # 策略 3: scrollIntoView + click
    await page.evaluate(f"document.querySelector('{selector}').scrollIntoViewIfNeeded()")
```

### 2.3 Verifier Agent

**职责**：断言验证

| 验证类型 | 说明 | 示例 |
|---------|------|------|
| assert_text | 文本包含 | 验证搜索结果包含"AI" |
| assert_visible | 元素可见 | 验证搜索框可见 |
| assert_url | URL 匹配 | 验证 URL 包含 `/s?wd=` |
| assert_count | 数量匹配 | 验证结果数量 > 0 |

---

## 三、选择器策略

### 3.1 优先级

| 优先级 | 选择器类型 | 示例 |
|--------|-----------|------|
| 1 | ID | `#kw` |
| 2 | data-testid | `[data-testid='search']` |
| 3 | name 属性 | `[name='q']` |
| 4 | placeholder | `[placeholder='搜索']` |
| 5 | 文本匹配 | `text=搜索`、`:has-text("AI")` |
| 6 | CSS class | `.search-button` |
| 7 | XPath（兜底） | `//input[@id='kw']` |

### 3.2 动态发现

当 Planner 输出的 target 是描述性文字（如"搜索框"），Executor 自动：

1. 分析页面 DOM，找到所有 input/button
2. 根据 placeholder、name、type 属性推断
3. 用 LLM 分析 HTML，输出最优选择器

---

## 四、失败处理

### 4.1 单步失败不中断

```python
for step in steps:
    result = await executor.execute_step(step)
    if not result.success:
        print(f"⚠️ 步骤失败: {result.error}")
        # 截图 + 继续下一步
```

### 4.2 自动截图

失败时自动截图保存到 `screenshots/error_step_{no}_{timestamp}.png`

### 4.3 备选选择器

失败后记录 alternatives，生成报告供人工排查

---

## 五、常见反爬策略与应对

| 网站 | 反爬机制 | 应对策略 |
|------|---------|---------|
| 百度 | 人机验证（captcha） | 使用 Google/必应替代测试 |
| 知乎 | 检测自动化标记 | 反检测 + 低频操作 |
| 淘宝 | IP 限流 | 降低操作频率 |
| 多数官网 | 无防护 | 直接访问 |

---

## 六、企业级测试场景

### 6.1 Web UI 测试

- 登录 → 搜索 → 验证结果
- 表单填写 → 提交 → 验证反馈
- 导航菜单 → 子页面 → 截图对比

### 6.2 API 测试

- Planner 生成 API 测试计划（curl 步骤）
- Executor 调用 HTTP 请求
- Verifier 验证响应状态码 + body

### 6.3 端到端（E2E）测试

- 多页面、长周期测试
- 跨系统数据一致性验证
- 会话保持（Cookie/JWT）

---

## 七、相关页面

- [[ai-agent]] — AI Agent 设计模式
- [[agent-architecture]] — Agent 架构
- [[agent-frameworks]] — 主流 Agent 框架

---

## Sources

- [[summaries/playwright-test-agent]] — Playwright Test Agent 项目实践（2026-05-17）