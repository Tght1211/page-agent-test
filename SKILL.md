---
name: page-agent
description: 阿里 page-agent — 用自然语言控制网页界面的 JavaScript 库。无需浏览器插件，基于 DOM 文本操作，支持多种 LLM 后端（通义千问/OpenAI 等）。
homepage: https://github.com/alibaba/page-agent
metadata:
  {
    "openclaw":
      {
        "emoji": "🕸️",
        "requires": { "bins": [], "env": [] },
        "install": [],
      },
  }
---

# page-agent Skill

阿里开源的网页 AI 控制器，让 AI 用自然语言操作任意网页。

## 核心特点

- **纯前端 JS**：无需浏览器插件 / Python / 无头浏览器
- **DOM 文本操作**：不用截图，解析 HTML DOM 即可
- **自带 LLM 支持**：通义千问 / GPT / Claude 等
- **人机交互**：关键操作需人类确认
- **Chrome 扩展**（可选）：支持跨标签页任务

## 安装方式

```bash
# npm
npm install page-agent

# CDN（全球）
https://cdn.jsdelivr.net/npm/page-agent@1.5.11/dist/iife/page-agent.demo.js

# CDN（国内）
https://registry.npmmirror.com/page-agent/1.5.11/files/dist/iife/page-agent.demo.js
```

## 使用方式

### 方式一：嵌入网页（CDN 引入）

在任意网页的控制台粘贴：
```javascript
var script = document.createElement('script');
script.src = 'https://cdn.jsdelivr.net/npm/page-agent@1.5.11/dist/iife/page-agent.demo.js';
document.head.appendChild(script);
```

### 方式二：编程调用（Node.js / 前端项目）

```javascript
import { PageAgent } from 'page-agent'

const agent = new PageAgent({
  model: 'qwen3.5-plus',
  baseURL: 'https://dashscope.aliyuncs.com/compatible-mode/v1',
  apiKey: 'YOUR_API_KEY',
  language: 'zh-CN',
})

await agent.execute('点击登录按钮')
```

## 在 OpenClaw 中使用

### 场景 1：用 browser 工具执行页面操作

page-agent 适合配合 browser 工具做复杂网页自动化：
1. 用 `browser` 打开目标页面
2. 用 `browser` 执行 JS 注入 page-agent
3. 发送自然语言指令让 page-agent 操作页面

### 场景 2：作为 skill 封装自动化工作流

将常用网页操作封装为可复用的 skill：
- 填表自动化
- 多步骤审批流程
- 网页数据抓取

## 典型应用场景

| 场景 | 说明 |
|------|------|
| SaaS AI Copilot | 在产品中嵌入 AI 副驾驶 |
| 智能填表 | 20 步点击 → 一句话完成（ERP/CRM） |
| 无障碍访问 | 自然语言控制网页 |
| 网页自动化 | 复杂多页面任务 |

## OpenClaw 集成方案

由于 page-agent 是客户端库，在 OpenClaw 中的最佳集成方式是：

```
OpenClaw (browser 工具)
    ↓ 打开目标页面
Browser (已加载 page-agent)
    ↓ 执行 JS 命令
page-agent 解析 DOM
    ↓ 发送 LLM 请求
自然语言 → DOM 操作
```

## 示例：自动填表

```javascript
// 1. 注入 page-agent
await page.evaluate(() => {
  const s = document.createElement('script');
  s.src = 'https://cdn.jsdelivr.net/npm/page-agent@1.5.11/dist/iife/page-agent.demo.js';
  document.head.appendChild(s);
});

// 2. 等待加载后执行指令
await page.evaluate(() => {
  window.pageAgent.execute('在搜索框输入"OpenClaw"并点击搜索');
});
```

## API 参考

### PageAgent 构造函数参数

```typescript
{
  model: string;           // 模型名，如 'qwen3.5-plus'
  baseURL?: string;        // LLM API 地址
  apiKey: string;          // API Key
  language?: string;       // 语言，默认 'en-US'
  apiFormat?: 'openai' | 'anthropic';  // API 格式
}
```

### execute() 方法

```typescript
await agent.execute('自然语言指令')
// 返回：执行结果描述
```

## 相关资源

- GitHub: https://github.com/alibaba/page-agent
- 文档: https://alibaba.github.io/page-agent/docs/introduction/overview
- Demo: https://alibaba.github.io/page-agent/
- npm: https://www.npmjs.com/package/page-agent
