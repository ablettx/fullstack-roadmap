# 1.2 语法与类型系统

> 目标：掌握主力语言的语法基石与类型系统。

---

## 一、通用语法知识点

不论选哪门语言，都要吃透：

### 变量与作用域
- 声明方式（`let/const/var`、`var/:=`、无修饰、`val/var`）
- 块级作用域 vs 函数作用域
- 变量提升（JS/TS 特殊）
- 常量与不可变

### 基本类型
- 整型、浮点、布尔、字符串、nil/null/undefined
- 字符串不可变性（多数语言）
- 整型溢出行为（Go/Java wrap，JS/Python 自动转大数）

### 控制流
- `if / else if / else`
- `switch`（注意 Go 无 fallthrough、TS 用 switch 有坑）
- 三元运算符 / if 表达式
- `for` 三种写法、`while`、`for...of` / `range`
- 跳转：`break continue return`、标签跳转（Go/Java/Kotlin）

### 函数
- 参数传递：值传递 vs 引用传递 vs 共享传递
- 默认值、可变参数、可选参数
- 多返回值（Go / Python tuple）
- 高阶函数、匿名函数/箭头函数
- 闭包

## 二、类型系统

### 静态 vs 动态
- 静态：TS、Go、Java、Kotlin、Rust、C#
- 动态：Python（有类型标注）、JS

### 核心概念
- **类型推导**：编译器自动推断（`const x = 1`）
- **显式标注**：复杂类型必须写
- **强类型** vs **弱类型**：是否允许隐式转换

### 泛型（Generics）

**TypeScript**
```ts
function identity<T>(x: T): T { return x; }
interface Result<T, E = Error> { data?: T; error?: E }
```

**Go（1.18+）**
```go
func Map[T, U any](s []T, f func(T) U) []U {
  r := make([]U, len(s))
  for i, v := range s { r[i] = f(v) }
  return r
}
```

**Java**
```java
public <T> List<T> copy(List<T> src) { ... }
```

**Python（TypeVar）**
```python
T = TypeVar('T')
def first(items: list[T]) -> T: return items[0]
```

### 联合 / 交叉 / 字面量（TS 特有强项）
```ts
type Status = 'pending' | 'success' | 'error';
type Admin = User & { role: 'admin' };
type Pair<T> = [T, T];
```

### 接口与契约
- TS：`interface` / `type`
- Go：隐式实现接口（duck typing at compile time）
- Java / Kotlin：显式 `implements`
- Rust：`trait`
- Python：Protocol（PEP 544，结构化类型）

### 枚举
- TS：`enum`（有运行时对象）、`const enum`（擦除）、字面量联合（推荐）
- Go：`iota` 模式
- Java：功能丰富（可带方法）
- Rust：代数数据类型（ADT），极强大

## 三、语言特有要点

### TypeScript
- `strict: true`（必开）
- 工具类型：`Partial` / `Required` / `Pick` / `Omit` / `Record` / `Readonly` / `ReturnType` / `Parameters` / `Awaited`
- 条件类型：`T extends U ? X : Y`
- 映射类型、模板字面量类型
- 类型守卫：`typeof` / `instanceof` / `in` / 自定义守卫
- `as const` 与常量收窄
- 不要滥用 `any`，用 `unknown` + 类型守卫

### Go
- 无继承、组合优先
- 方法值 vs 方法表达式
- 接口的零值是 nil
- `defer` 语义与执行顺序

### Python
- type hints（PEP 484+），配合 mypy / pyright
- dataclass / pydantic 模型
- 协议类型 Protocol

### Java
- 包装类与自动装箱/拆箱
- `var` 类型推导（Java 10+）
- Records（Java 16+）
- Sealed classes（Java 17+）

## 四、练习

### 通用
1. 实现一个 `Maybe<T>` / `Option<T>` 类型，支持 `map`、`flatMap`
2. 写一个泛型 `Pipe(...fns)` 把一串函数串起来
3. 实现一个类型安全的事件总线

### TS 专项
- 完成 [type-challenges](https://github.com/type-challenges/type-challenges) 的 easy + medium

### Go 专项
- 用 interface + 组合重构一段面向对象代码

### Python 专项
- 给一个无类型的脚本加上完整类型标注，过 mypy --strict

## 五、常见坑

1. **JS/TS 的 `this`**：箭头函数 vs 普通函数行为差异
2. **Go 的 nil interface**：值为 nil 但类型不是 nil 时 `== nil` 为 false
3. **Python mutable default**：`def f(x=[])` 是经典坑
4. **Java 泛型擦除**：运行时拿不到 `T`
5. **TS `any` 传染**：一个 `any` 污染一大片

---

← 返回 [阶段 1 README](./README.md)
