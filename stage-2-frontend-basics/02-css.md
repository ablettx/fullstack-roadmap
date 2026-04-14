# 2.2 CSS3

> 周期：7 ～ 10 天
> 目标：能独立实现任何视觉稿的响应式布局与动效。

---

## 一、选择器与优先级

### 选择器
- 基础：`tag / .class / #id / *`
- 组合：`A B`（后代）/ `A > B`（子）/ `A + B`（相邻）/ `A ~ B`（兄弟）
- 属性：`[type="email"]` / `[href^="https"]` / `[class*="btn"]`
- 伪类：`:hover :focus :focus-visible :active :nth-child(2n) :not() :has()`
- 伪元素：`::before ::after ::placeholder ::selection`

### 优先级
```
行内样式 > ID > 类 / 属性 / 伪类 > 元素 / 伪元素
(1000)    (100)          (10)                   (1)
```

`!important` 不得已才用。

### `:has()` 父选择器（新）
```css
/* 有勾选子元素的 label 变色 */
label:has(input:checked) { color: blue; }
```

### `:is()` / `:where()`
简化重复选择器，`:where()` 优先级为 0。

## 二、盒模型

```css
* { box-sizing: border-box; } /* 全局推荐 */
```

- `content-box`（默认）：`width` 仅内容
- `border-box`：`width` 包含 padding + border（推荐）

### 外边距折叠（Margin Collapse）
相邻块级元素的上下 margin 会合并，取较大值。

## 三、定位

| 值 | 行为 |
|----|------|
| `static`（默认） | 文档流 |
| `relative` | 相对自身原位置 |
| `absolute` | 相对最近的**非 static 祖先** |
| `fixed` | 相对视口 |
| `sticky` | 滚动到阈值前 relative，之后 fixed |

### 层叠上下文（stacking context）
触发条件：
- `position: fixed / sticky`
- `position` + `z-index ≠ auto`
- `opacity < 1`
- `transform / filter / perspective / will-change`

## 四、布局

### Flexbox（一维）
```css
.container {
  display: flex;
  flex-direction: row | column;
  justify-content: center | space-between | space-around | space-evenly;
  align-items: stretch | center | flex-start | flex-end;
  flex-wrap: wrap;
  gap: 16px;
}
.item { flex: 1; /* grow shrink basis */ }
```

### Grid（二维）
```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: 80px auto;
  gap: 16px;
}
.hero { grid-column: 1 / -1; }

/* 响应式自适应列数 */
.grid {
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
}
```

### Flex vs Grid
- 一维布局（单行/单列） → Flex
- 二维精确定位 → Grid
- 可以组合使用

## 五、响应式

### 媒体查询
```css
@media (max-width: 768px) { ... }
@media (min-width: 1024px) and (orientation: landscape) { ... }
@media (prefers-color-scheme: dark) { ... }
@media (prefers-reduced-motion: reduce) { ... }
```

### 相对单位
- `rem` — 相对根元素（首选）
- `em` — 相对父元素
- `vw / vh / vmin / vmax` — 视口
- `%`
- `clamp(min, preferred, max)` — 区间限制
  ```css
  font-size: clamp(16px, 2vw, 22px);
  ```

### 容器查询（现代）
```css
@container (min-width: 400px) {
  .card { display: flex; }
}
.wrapper { container-type: inline-size; }
```

### 移动端适配
- `<meta name="viewport" content="width=device-width, initial-scale=1">`
- 1px 边框（Retina 屏）：`transform: scale(0.5)` 伪元素
- 安全区：`env(safe-area-inset-bottom)`（刘海屏）

## 六、排版与字体

```css
body {
  font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Microsoft YaHei", sans-serif;
  font-size: 16px;
  line-height: 1.6;
  letter-spacing: 0.02em;
  color: #333;
}

@font-face {
  font-family: 'Inter';
  src: url('/fonts/Inter.woff2') format('woff2');
  font-display: swap;   /* 避免字体加载时空白 */
}
```

## 七、颜色与主题

### CSS 变量（Custom Properties）
```css
:root {
  --primary: #3b82f6;
  --text: #111;
  --bg: #fff;
}

[data-theme="dark"] {
  --text: #eee;
  --bg: #121212;
}

.btn { background: var(--primary); color: var(--text); }
```

### 新颜色空间
`oklch()` / `color-mix()` — 更符合人眼感知，现代浏览器支持。

## 八、动画与过渡

### Transition
```css
.btn {
  transition: transform 0.2s ease, background 0.3s;
}
.btn:hover { transform: translateY(-2px); }
```

### Animation
```css
@keyframes slide-in {
  from { transform: translateX(-100%); opacity: 0; }
  to   { transform: translateX(0); opacity: 1; }
}
.panel { animation: slide-in 0.4s ease-out forwards; }
```

### 性能优化
- 动画属性首选：`transform` / `opacity`（GPU 加速）
- 避免：`top / left / width / height`（触发重排）
- `will-change: transform`（慎用）

## 九、现代 CSS 技巧

### 主题切换
```css
html { color-scheme: light dark; }
```

### 逻辑属性（国际化）
```css
margin-inline: 16px;  /* 左右 */
padding-block: 8px;   /* 上下 */
```

### 范围性条件
```css
@media (400px <= width <= 1200px) { ... }
```

### 嵌套（原生）
```css
.card {
  padding: 16px;
  & .title { font-weight: bold; }
  &:hover { background: #eee; }
}
```

## 十、预处理与方案

- **Tailwind CSS**（推荐）：原子类，极快
- **CSS Modules**：组件作用域
- **Sass/Less**：变量、嵌套、mixin（现代 CSS 已可替代大部分需求）
- **CSS-in-JS**（Emotion、styled-components）：不推荐新项目用
- **UnoCSS**：Tailwind 兼容的原子引擎

## 十一、常见布局速查

### 水平垂直居中
```css
.parent { display: flex; justify-content: center; align-items: center; }
/* 或 */
.parent { display: grid; place-items: center; }
```

### 圣杯 / 双飞翼
Grid 一行搞定：
```css
.layout {
  display: grid;
  grid-template-columns: 200px 1fr 200px;
}
```

### 等高布局
Flex 自动等高。

### 粘性页脚
```css
body { min-height: 100dvh; display: flex; flex-direction: column; }
main { flex: 1; }
```

## 十二、动手

1. 复刻 3 个经典页面：Apple / Stripe / Linear
2. 实现响应式导航（移动抽屉 + 桌面下拉）
3. 做一个纯 CSS 开关、Tab、Accordion
4. 实现深色模式（CSS 变量 + `prefers-color-scheme`）

## 十三、推荐资源

- [MDN CSS](https://developer.mozilla.org/zh-CN/docs/Web/CSS)
- [CSS-Tricks](https://css-tricks.com/)
- [Modern CSS Solutions](https://moderncss.dev/)
- [smol.css](https://smolcss.dev/)
- 《CSS 揭秘》Lea Verou

---

← 返回 [阶段 2 README](./README.md)
