# 2.3 JavaScript ES6+

> 周期：2 ～ 3 周
> 目标：吃透现代 JS 语言核心、异步模型、浏览器 API。

---

## 一、语言核心

### 变量声明
- `var`：函数作用域、变量提升、可重复声明 —— **不要用**
- `let`：块级作用域、暂时性死区
- `const`：块级作用域、常量引用（对象内部仍可变）

### 类型
- 原始：`string / number / boolean / null / undefined / symbol / bigint`
- 引用：`object`（含 `array / function / date / regexp / map / set` 等）
- `typeof null === 'object'`（历史遗留）
- `NaN !== NaN`；判 NaN 用 `Number.isNaN(x)`

### 相等判断
- `==` 隐式转换（避免）
- `===` 严格相等
- `Object.is()` —— 更严格（区分 `+0 / -0` 和 `NaN`）

### 解构
```js
const { a, b: renamed = 1, ...rest } = obj;
const [first, , third, ...tail] = arr;
```

### 扩展运算符
```js
const merged = { ...a, ...b };
const copy = [...arr];
fn(...args);
```

### 模板字符串 & 标签模板
```js
const s = `Hello ${name}`;
html`<div>${user}</div>`;  // 标签模板（如 lit-html、styled-components）
```

## 二、函数

### 声明形式
```js
function foo() {}              // 函数声明（有提升）
const foo = function() {};     // 表达式
const foo = () => {};          // 箭头函数（无 this / arguments / prototype）
```

### this 规则
- 普通函数：调用者决定（`obj.foo()` → obj；`foo()` → undefined 严格模式 / global）
- 箭头函数：定义时词法作用域
- `call / apply / bind`：显式绑定

### 闭包
函数记住了创建时的词法作用域。经典用途：模块私有、柯里化、防抖节流。

### 高阶函数
```js
const compose = (...fns) => x => fns.reduceRight((acc, fn) => fn(acc), x);
```

## 三、异步编程

### 事件循环
```
Call Stack
  ↓
Microtask Queue: Promise.then, queueMicrotask, MutationObserver
Macrotask Queue: setTimeout, setInterval, I/O, UI render
```

**每轮**：栈清空 → 清空所有微任务 → 取一个宏任务 → 再清微任务。

### Promise
```js
new Promise((resolve, reject) => { ... })
  .then(value => ...)
  .catch(err => ...)
  .finally(() => ...);

Promise.all([p1, p2])       // 全部成功或任一失败
Promise.allSettled([p1,p2]) // 全部完成（不论成功失败）
Promise.race([p1, p2])      // 最先完成（成功或失败）
Promise.any([p1, p2])       // 最先成功
```

### async / await
```js
async function main() {
  try {
    const user = await fetchUser();
    const posts = await fetchPosts(user.id);
    return posts;
  } catch (e) { ... }
}
```

### 并发技巧
```js
// 并行（好）
const [a, b] = await Promise.all([fetchA(), fetchB()]);

// 串行（差，除非 B 依赖 A）
const a = await fetchA();
const b = await fetchB();
```

### 取消
```js
const ctrl = new AbortController();
fetch(url, { signal: ctrl.signal });
setTimeout(() => ctrl.abort(), 5000);
```

## 四、集合

### Array 必会方法
```js
arr.map / filter / reduce / find / findIndex / some / every / flat / flatMap
arr.includes / indexOf
arr.at(-1)  // 负索引
arr.sort((a, b) => a - b)   // 原地
arr.toSorted()  // 返回新数组（新 API）
Array.from(set)
Array.of(1, 2, 3)
```

### Object
```js
Object.keys / values / entries / fromEntries
Object.assign(target, ...sources)
Object.freeze(obj)   // 浅冻结
structuredClone(obj) // 深拷贝（新 API，支持循环引用）
```

### 可选链 & 空值合并
```js
user?.profile?.avatar ?? '/default.png'
```

### Set / Map
```js
const s = new Set([1, 2, 2]);   // {1,2}
const m = new Map([['k', 1]]);
m.get('k'); m.has('k'); m.delete('k');
```

### WeakMap / WeakSet
键为对象且弱引用，适合给 DOM 节点挂元数据。

## 五、模块化

### ES Modules
```js
// math.js
export const add = (a, b) => a + b;
export default class Calc { ... }

// app.js
import Calc, { add } from './math.js';
import * as Math from './math.js';
```

### 动态导入
```js
const mod = await import('./heavy.js');
```

### CommonJS（Node 传统）
```js
const x = require('x');
module.exports = { ... };
```

## 六、DOM 与事件

### 选择与操作
```js
document.querySelector('.btn');
document.querySelectorAll('li');
el.classList.add/remove/toggle('active');
el.dataset.userId;       // data-user-id
el.textContent = '...';
el.innerHTML = '...';    // 注意 XSS
```

### 事件
```js
el.addEventListener('click', handler, { once: true, passive: true });
el.removeEventListener('click', handler);

// 事件委托
list.addEventListener('click', e => {
  const item = e.target.closest('li');
  if (!item) return;
  ...
});
```

### 自定义事件
```js
el.dispatchEvent(new CustomEvent('my-event', { detail: { x: 1 }, bubbles: true }));
```

## 七、浏览器 API

### Fetch
```js
const res = await fetch('/api', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(data),
  credentials: 'include',
});
const json = await res.json();
```

### Storage
```js
localStorage.setItem('k', JSON.stringify(v));
JSON.parse(localStorage.getItem('k'));
sessionStorage.clear();
```
**禁止**存 Token 等敏感信息。

### IntersectionObserver（懒加载 / 曝光）
```js
const io = new IntersectionObserver(entries => {
  entries.forEach(e => { if (e.isIntersecting) ... });
}, { threshold: 0.5 });
io.observe(el);
```

### ResizeObserver / MutationObserver

### History API
```js
history.pushState({ page: 2 }, '', '/page/2');
window.addEventListener('popstate', e => ...);
```

### 其他
- `URL` / `URLSearchParams`
- `navigator.clipboard`
- `FormData`
- `Blob` / `File` / `FileReader`

## 八、必手写

- [ ] `debounce` / `throttle`
- [ ] `deepClone`（注意循环引用，或用 `structuredClone`）
- [ ] `Promise.all` / `Promise.race`
- [ ] 简易 `EventEmitter`
- [ ] 函数 `curry` / `compose`
- [ ] 发布订阅
- [ ] 手写 `new` / `bind` / `instanceof`

## 九、常见坑

1. **`this` 指向**：setTimeout 回调、事件处理要注意
2. **引用比较**：`[1] === [1]` → `false`
3. **浮点精度**：`0.1 + 0.2 !== 0.3`，用 `toFixed` 或 Decimal 库
4. **async 循环**：`forEach` 中 `await` 无效，改用 `for...of` 或 `Promise.all(map(...))`
5. **闭包引用**：for 循环中 setTimeout 打印 i —— 用 `let` 或 IIFE

## 十、推荐资源

- [MDN JavaScript](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript)
- 《你不知道的 JavaScript》（上、中、下）
- 《JavaScript 高级程序设计》（红宝书）
- [JavaScript.info](https://zh.javascript.info/)

---

← 返回 [阶段 2 README](./README.md)
