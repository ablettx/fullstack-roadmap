# 2.1 HTML5

> 周期：3 ～ 5 天
> 目标：写出语义化、无障碍、SEO 友好的 HTML。

---

## 一、文档结构

```html
<!DOCTYPE html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="页面描述" />
    <title>页面标题</title>
    <link rel="icon" href="/favicon.ico" />
    <link rel="stylesheet" href="/style.css" />
  </head>
  <body>
    <header>...</header>
    <main>...</main>
    <footer>...</footer>
    <script src="/app.js" defer></script>
  </body>
</html>
```

### script 加载时机
- 默认：阻塞 HTML 解析
- `async`：下载不阻塞，下载完立即执行（可能在 DOMContentLoaded 前）
- `defer`：下载不阻塞，等 HTML 解析完再按顺序执行（推荐）
- `type="module"`：自动 defer，支持 import

## 二、语义化标签

| 标签 | 用途 |
|------|------|
| `<header>` | 页眉（全局或区块） |
| `<nav>` | 导航 |
| `<main>` | 页面主内容（唯一） |
| `<section>` | 主题分组 |
| `<article>` | 独立完整内容（博文、评论） |
| `<aside>` | 侧边栏、相关内容 |
| `<footer>` | 页脚 |
| `<figure>` / `<figcaption>` | 图文组合 |
| `<time datetime="2024-01-01">` | 日期 |
| `<mark>` | 高亮 |
| `<details>` / `<summary>` | 折叠面板（原生） |
| `<dialog>` | 原生模态框 |

**为何语义化**：SEO + 无障碍 + 代码可读性。

## 三、表单

```html
<form action="/api/submit" method="post">
  <label for="email">邮箱</label>
  <input
    type="email"
    id="email"
    name="email"
    required
    autocomplete="email"
    placeholder="you@example.com"
  />

  <label for="pwd">密码</label>
  <input type="password" id="pwd" name="password"
    minlength="8" pattern="^(?=.*[A-Z])(?=.*\d).{8,}$" required />

  <select name="country">
    <option value="cn">中国</option>
    <option value="us">美国</option>
  </select>

  <button type="submit">提交</button>
</form>
```

### input 类型速查
- 常用：`text / email / password / number / tel / url / date / time / color / file`
- 进阶：`search / range / datetime-local / month / week`
- 多选：`radio / checkbox`

### 关键属性
- `required`、`disabled`、`readonly`
- `autocomplete`（值如 `email` / `current-password` / `one-time-code`）
- `inputmode`（移动端键盘：`numeric` / `email` / `tel`）
- `pattern` 正则校验

## 四、多媒体

```html
<picture>
  <source media="(min-width: 768px)" srcset="hero-desktop.webp">
  <img src="hero-mobile.webp" alt="首屏主图" loading="lazy" decoding="async" />
</picture>

<video controls preload="metadata" poster="cover.jpg">
  <source src="video.mp4" type="video/mp4">
  <source src="video.webm" type="video/webm">
</video>
```

### 图片优化要点
- 格式：WebP / AVIF > JPEG / PNG
- 懒加载：`loading="lazy"`
- 响应式：`srcset` + `sizes`
- `alt` 必写（空 alt 写 `alt=""` 表示装饰）

## 五、无障碍（a11y）

### 原则
- 语义化 > ARIA
- 所有交互元素可键盘操作
- 图片有 alt、视频有字幕
- 颜色对比度 ≥ 4.5:1

### 常用 ARIA
- `aria-label` / `aria-labelledby` / `aria-describedby`
- `role="button" / "dialog" / "alert" / "tab"`
- `aria-hidden="true"`（装饰性元素）
- `aria-expanded` / `aria-selected` / `aria-current`

### 焦点管理
- `tabindex="0"`：加入 Tab 顺序
- `tabindex="-1"`：可编程聚焦，不在 Tab 顺序
- 弹窗打开时焦点移入，关闭时还原

### 检查工具
- axe DevTools
- Lighthouse Accessibility
- 屏幕阅读器（NVDA / VoiceOver）

## 六、SEO 基础

- `<title>`：50 字以内，含核心关键词
- `<meta name="description">`：150 字以内
- Open Graph / Twitter Card（社交分享）：
  ```html
  <meta property="og:title" content="..." />
  <meta property="og:image" content="..." />
  <meta property="og:url" content="..." />
  ```
- 结构化数据（Schema.org，JSON-LD）
- 语义化标签 + 正确的 Heading 层级（h1 → h6 不跳级）
- `sitemap.xml` + `robots.txt`

## 七、现代特性

### Web Components
```html
<template id="card">
  <style>:host { ... }</style>
  <div><slot></slot></div>
</template>

<script>
class MyCard extends HTMLElement {
  connectedCallback() {
    this.attachShadow({mode:'open'})
      .appendChild(document.getElementById('card').content.cloneNode(true));
  }
}
customElements.define('my-card', MyCard);
</script>
```

### 新元素
- `<dialog>` — 原生模态框
- `<details>` / `<summary>` — 折叠
- `<template>` / `<slot>` — 插槽
- `<search>` — 搜索区域（新）

## 八、验证工具

- [W3C Validator](https://validator.w3.org/)
- Lighthouse（SEO / a11y / Best Practices）
- axe DevTools

## 九、动手

1. 不用任何框架，写一个语义化的博客首页
2. 做到 Lighthouse a11y 100 分
3. 实现一个无障碍友好的自定义下拉菜单（纯 HTML + CSS + JS）
4. 加 Open Graph 预览（在微信 / Slack 能正确预览）

---

← 返回 [阶段 2 README](./README.md)
