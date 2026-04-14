# 1.3 面向对象与函数式

> 目标：掌握 OOP 与 FP 两大范式，能按场景选择合适手段。

---

## 一、面向对象（OOP）

### 四大特性
- **封装**：隐藏实现，暴露契约
- **继承**：子类复用父类（慎用，易耦合）
- **多态**：同一接口多种实现
- **抽象**：接口/抽象类定义契约

### 类与实例
```ts
class User {
  constructor(public id: string, private password: string) {}
  verify(input: string): boolean { return this.password === input; }
}
```

### 继承 vs 组合
**组合优于继承**（《设计模式》核心原则之一）

反例（继承滥用）：
```ts
class Bird extends Animal {}
class Penguin extends Bird {}  // 企鹅不会飞，继承 fly() 就出事
```

正例（组合）：
```ts
class Bird { constructor(public locomotion: Locomotion) {} }
const penguin = new Bird(new Swim());
const sparrow = new Bird(new Fly());
```

### 接口设计原则（SOLID）
- **S**ingle Responsibility — 单一职责
- **O**pen/Closed — 开放扩展、关闭修改
- **L**iskov Substitution — 子类可替换父类
- **I**nterface Segregation — 接口隔离（小而美）
- **D**ependency Inversion — 依赖抽象

### 常见设计模式（高频）
- **创建型**：工厂、单例、建造者
- **结构型**：适配器、装饰器、代理、门面、组合
- **行为型**：策略、观察者、迭代器、命令、责任链、模板方法

**建议**：不要硬套，但要认识；在代码中"发现"模式比"强行用"模式好。

## 二、函数式（FP）

### 核心概念
- **纯函数**：同输入同输出，无副作用
- **不可变数据**：修改返回新对象
- **高阶函数**：函数作为参数或返回值
- **函数组合**：`f(g(x))` 组合出复杂逻辑
- **惰性求值**：按需计算（流 / 迭代器 / 生成器）

### 必会武器
```ts
[1,2,3].map(x => x * 2)              // [2,4,6]
[1,2,3].filter(x => x > 1)           // [2,3]
[1,2,3].reduce((s, x) => s + x, 0)   // 6
[[1],[2,3]].flatMap(x => x)          // [1,2,3]
```

### Pipe / Compose
```ts
const pipe = <T>(...fns: Function[]) => (x: T) =>
  fns.reduce((acc, fn) => fn(acc), x);

const process = pipe(trim, toLowerCase, slugify);
```

### 柯里化
```ts
const curry = (fn) => (a) => (b) => fn(a, b);
const add = curry((a, b) => a + b);
add(1)(2);  // 3
```

### 不可变工具
- TS/JS：Immer、immutable.js
- Java：Guava Immutable collections
- Python：`frozen=True` dataclass、tuple、frozenset

## 三、何时选哪种

| 场景 | 推荐 |
|------|------|
| 复杂业务领域（DDD） | OOP |
| 数据转换流水线 | FP |
| UI 组件 | 倾向 FP（React 函数组件） |
| 状态机、游戏实体 | OOP |
| 算法、计算密集 | FP 更清晰 |

现代工程通常是**混合范式**：OOP 组织模块边界，FP 组织数据处理。

## 四、练习

1. 用 OOP 实现一个简单的形状库（Shape / Circle / Rectangle）
2. 用 FP 实现同样需求，对比两种写法
3. 实现一个通用的 `compose` / `pipe`
4. 用**策略模式**重构一段冗长的 `if/else`
5. 用 reduce 实现 map、filter

## 五、常见坑

1. **继承过深**：三层以上几乎必有坑
2. **上帝对象**：一个类包打天下，违反 SRP
3. **假的纯函数**：读全局、改参数、发请求就不纯了
4. **过度抽象**：为未来的需求提前加抽象，结果需求没来
5. **模式崇拜**：23 种设计模式硬塞简单代码里

---

← 返回 [阶段 1 README](./README.md)
