# 1.9 内存模型与性能直觉

> 目标：建立"这段代码为什么慢 / 为什么占内存"的底层直觉。

---

## 一、为什么要学这个

- 写得出能跑的代码 ≠ 写得出**快**的代码
- 线上 OOM、CPU 飙高大都来自对内存 / 计算复杂度的直觉缺失
- 面试必问：大 O、值 vs 引用、GC

## 二、栈与堆

```
┌──────────┐   高地址
│   栈     │   函数调用帧、局部变量（固定大小、自动释放）
│    ↓     │
│          │
│    ↑     │
│   堆     │   动态分配对象（需 GC 或手动释放）
├──────────┤
│   全局   │
│   代码   │
└──────────┘   低地址
```

- **栈**：快（连续内存、LIFO）、小（通常 MB 级）、自动管理
- **堆**：慢、大、需要管理（GC / malloc+free）

### 语言差异
- **C / C++ / Rust**：显式控制（`new/delete` / 所有权）
- **Go**：逃逸分析决定栈或堆
- **Java / C# / Python / JS**：对象基本都在堆上，原始类型在栈上

## 三、值类型 vs 引用类型

### 值类型（复制）
```go
a := 10
b := a       // b 是 a 的副本
b = 20       // a 仍是 10
```

### 引用类型（共享）
```js
const a = { x: 1 };
const b = a;  // 同一对象
b.x = 2;      // a.x 也是 2
```

### 常见类型划分
| 语言 | 值类型 | 引用类型 |
|------|--------|----------|
| JS/TS | number、string、boolean、null、undefined、symbol、bigint | object、array、function |
| Go | int / float / bool / string / struct / array | slice、map、chan、指针、interface |
| Java | 8 原始类型 | 所有 class |
| Python | 不可变（int/str/tuple） | 可变（list/dict） |

**踩坑**：Java 里 `Integer a = 128; Integer b = 128; a == b` 是 false（缓存仅 -128 ～ 127）。

## 四、指针 / 引用传递

```go
func modify(u *User) { u.Name = "Bob" }   // 改原对象
func copy(u User)   { u.Name = "Bob" }    // 改副本，外部不变
```

```js
// JS 对象永远按引用，但"引用"本身按值传
function reassign(obj) { obj = { x: 999 }; }  // 外部不变
function mutate(obj) { obj.x = 999; }          // 外部变
```

## 五、GC（垃圾回收）

### 常见算法
- **引用计数**（Python、Swift）：及时但循环引用麻烦
- **标记清除**（JVM、V8、Go）：遍历可达对象
- **分代**（JVM、V8）：新生代 Minor GC 快，老年代 Major GC 慢

### GC 的性能影响
- **Stop-The-World**：暂停业务线程（现代 GC 如 ZGC 已近零）
- **分配压力**：频繁 `new` → 频繁 GC
- **内存泄漏**：对象被意外引用无法回收（全局 Map、未解绑事件、闭包持引用）

### 减少 GC 压力
- 复用对象（对象池）
- 避免大临时对象
- 预分配切片 / 数组容量
- 流式处理代替全加载

## 六、复杂度直觉（大 O）

```
O(1)       哈希查、数组下标
O(log n)   二分、平衡树
O(n)       遍历、线性查找
O(n log n) 排序（快排 / 归并）
O(n²)      双层循环、冒泡
O(2ⁿ)      暴力递归（斐波那契朴素）
```

### 数量级感受
| n | O(n) | O(n log n) | O(n²) |
|---|------|------------|-------|
| 10³ | 1 μs | 10 μs | 1 ms |
| 10⁶ | 1 ms | 20 ms | **20 分钟** |
| 10⁹ | 1 s | 30 s | **30 年** |

**规则**：数据量过万，警惕 O(n²)。

## 七、常见慢的原因

### 1. 循环内放重查询
```ts
// ❌ O(n)，n 次 DB 查
for (const id of ids) {
  const user = await db.user.find(id);
}

// ✅ 批量
const users = await db.user.findMany({ where: { id: { in: ids } } });
```

### 2. 循环内字符串拼接
```java
// ❌ O(n²)，每次新建字符串
String s = "";
for (String x : list) s += x;

// ✅ StringBuilder / join
String s = String.join("", list);
```

### 3. 错误数据结构
```ts
// ❌ O(n) 查找
const list = [...];
if (list.includes(id)) { ... }

// ✅ Set O(1)
const set = new Set(list);
if (set.has(id)) { ... }
```

### 4. N+1 查询
见阶段 4.7。

### 5. 在热路径反复算不变量
```ts
// ❌ 每次循环都 new RegExp
for (const s of list) if (/abc/.test(s)) ...

// ✅ 提到外面
const re = /abc/;
for (const s of list) if (re.test(s)) ...
```

## 八、缓存局部性

CPU 读内存很慢，用多级缓存（L1/L2/L3）。
**连续内存** 比 **指针跳跃** 快几倍到几十倍。

```
Array / Slice         ← 连续，缓存友好
LinkedList            ← 跳来跳去，缓存不友好
```

一般首选数组 / slice，除非频繁中间插入删除。

## 九、内存泄漏（各语言常见形式）

### JS / TS
- 全局变量未释放
- 未解绑的事件监听
- 闭包持引用大对象
- setInterval 没 clear
- DOM detach 但引用还在

### Java
- 静态 Map 缓存无上限
- ThreadLocal 没 remove
- 监听器 / 回调没注销

### Go
- goroutine 泄漏（channel 没关 / 阻塞等待）
- time.Ticker 没 Stop

### Python
- 循环引用 + 含 `__del__`
- 全局容器不清理

### 排查工具
- JVM：jmap、VisualVM、MAT
- Node：`--inspect` + Chrome Memory、clinic heap
- Go：`pprof` heap
- Python：`tracemalloc`、`objgraph`

## 十、分配与逃逸

### Go 逃逸分析
```go
func newUser() *User {
  u := User{}   // 取地址返回 → 逃逸到堆
  return &u
}

func local() int {
  x := 10       // 栈上
  return x
}
```

```bash
go build -gcflags '-m' .     # 查看逃逸分析
```

### Java 内联与 JIT
- 热方法被 C2 JIT 编译为机器码
- 方法内联让短函数接近零开销
- 多态 / 动态派发可能阻碍内联

## 十一、性能度量三步

1. **测量**：benchmark（`go test -bench`、`jmh`、`hyperfine`）
2. **分析**：profiler 看热点（CPU、heap、goroutine）
3. **对比**：改前 vs 改后数据化

**"别靠感觉优化"**——80% 的性能来自 20% 的代码。

## 十二、不该做的过度优化

- 循环展开、位运算骚操作代替可读代码
- 全局改用对象池（增加复杂度）
- 提前"面向性能写"但没瓶颈

**原则**：先写正确、可读的代码 → 测量 → 针对瓶颈优化。

## 十三、动手

1. 用 benchmark 对比 `list.includes` vs `Set.has` 在 100 万数据下的差异
2. 用 Chrome Memory / Go pprof 找出一次堆分配热点
3. 写一个会泄漏的 setInterval，再修复
4. Go：用 `-gcflags '-m'` 观察一段代码的逃逸情况

---

← 返回 [阶段 1 README](./README.md)
