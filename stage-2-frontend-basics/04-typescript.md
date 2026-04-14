# 2.4 TypeScript

> 周期：1 ～ 2 周
> 目标：精通 TS 类型系统，能写出类型安全的前后端代码。

---

## 一、为什么用 TS

- 编译期捕获大量 Bug
- IDE 智能提示、重构安全
- 自文档化
- 多人协作必备

**开始前**：`tsconfig.json` 必开 `"strict": true`。

## 二、基础类型

```ts
let n: number = 1;
let s: string = 'hi';
let b: boolean = true;
let arr: number[] = [1, 2, 3];
let tup: [string, number] = ['a', 1];
let u: string | number;
let un: unknown;     // 比 any 更安全
let nv: never;       // 永不返回
let v: void;         // 无返回
```

**`any` 禁用 / 限用；需要宽泛用 `unknown` + 类型守卫**。

## 3、对象与接口

```ts
interface User {
  id: string;
  name: string;
  age?: number;           // 可选
  readonly email: string; // 只读
  [key: string]: unknown; // 索引签名
}

type User2 = {
  id: string;
  name: string;
};
```

### `interface` vs `type`
- `interface` 可合并声明，继承用 `extends`
- `type` 可用联合/交叉/条件，更灵活

**规则**：对象形状优先 `interface`；其他用 `type`。

## 四、函数

```ts
function add(a: number, b: number): number { return a + b; }
const add: (a: number, b: number) => number = (a, b) => a + b;

// 重载
function fmt(x: string): string;
function fmt(x: number): string;
function fmt(x: any): string { return String(x); }
```

## 五、泛型

```ts
function identity<T>(x: T): T { return x; }

interface Result<T, E = Error> {
  data?: T;
  error?: E;
}

function pluck<T, K extends keyof T>(items: T[], key: K): T[K][] {
  return items.map(i => i[key]);
}
```

## 六、联合 & 字面量

```ts
type Status = 'idle' | 'loading' | 'success' | 'error';
type Code = 200 | 400 | 500;

// 判别联合（Discriminated Union）—— 关键模式
type Action =
  | { type: 'login'; payload: { user: string } }
  | { type: 'logout' }
  | { type: 'error'; error: string };

function reduce(action: Action) {
  switch (action.type) {
    case 'login': action.payload; break; // 自动收窄
    case 'error': action.error; break;
  }
}
```

## 七、工具类型（内置）

| 工具 | 作用 |
|------|------|
| `Partial<T>` | 全部可选 |
| `Required<T>` | 全部必填 |
| `Readonly<T>` | 全部只读 |
| `Pick<T, K>` | 挑出若干 key |
| `Omit<T, K>` | 排除若干 key |
| `Record<K, V>` | 键值对类型 |
| `Exclude<T, U>` | 差集 |
| `Extract<T, U>` | 交集 |
| `NonNullable<T>` | 排除 null/undefined |
| `ReturnType<T>` | 函数返回类型 |
| `Parameters<T>` | 函数参数类型元组 |
| `Awaited<T>` | 解包 Promise |

## 八、类型操作（进阶）

### 条件类型
```ts
type IsString<T> = T extends string ? true : false;
type A = IsString<'x'>;  // true
```

### 映射类型
```ts
type Nullable<T> = { [K in keyof T]: T[K] | null };
```

### 模板字面量
```ts
type Lang = 'zh' | 'en';
type Key = `lang_${Lang}`;  // 'lang_zh' | 'lang_en'
```

### infer
```ts
type ArrItem<T> = T extends (infer U)[] ? U : never;
type X = ArrItem<string[]>; // string
```

## 九、类型守卫

```ts
function isString(x: unknown): x is string {
  return typeof x === 'string';
}

if (x instanceof Error) ...
if ('foo' in obj) ...
if (typeof x === 'number') ...
```

`as` 类型断言谨慎用（编译器不验证）。

### `satisfies` 运算符
```ts
const config = {
  port: 3000,
  host: 'localhost',
} satisfies ServerConfig;   // 校验形状同时保留字面量类型
```

## 十、类

```ts
class User {
  constructor(
    public id: string,
    private password: string,
    readonly email: string,
  ) {}

  verify(pwd: string): boolean { return pwd === this.password; }
}

abstract class Shape {
  abstract area(): number;
}
```

访问修饰符：`public`（默认）/ `private`（真私有推荐用 `#name`）/ `protected`。

## 十一、装饰器（实验性）

```ts
class Foo {
  @log
  bar() {}
}

function log(value: any, context: ClassMethodDecoratorContext) { ... }
```

## 十二、模块与声明文件

### 声明文件 `.d.ts`
```ts
declare module 'my-lib' {
  export function foo(): void;
}

declare global {
  interface Window { myVar: string; }
}
```

### `tsconfig.json` 关键
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "jsx": "react-jsx",
    "paths": { "@/*": ["./src/*"] },
    "skipLibCheck": true
  }
}
```

## 十三、常见坑

1. **`any` 传染**：一个 any 污染整条调用链。用 `unknown`。
2. **`as` 硬转**：骗编译器不是类型安全。
3. **数组索引返回 T**：默认不检查越界（开 `noUncheckedIndexedAccess`）。
4. **enum 运行时开销**：用字面量联合 + `as const` 代替。
5. **类型与运行时不一致**：`JSON.parse` 后要校验（用 Zod / Valibot）。

## 十四、与运行时校验结合

```ts
import { z } from 'zod';

const UserSchema = z.object({
  id: z.string(),
  age: z.number().min(0),
});
type User = z.infer<typeof UserSchema>;

const user = UserSchema.parse(await res.json());
```

## 十五、动手

1. 完成 [type-challenges](https://github.com/type-challenges/type-challenges) Easy 全部 + Medium 10 题
2. 实现 `DeepPartial<T>`、`DeepReadonly<T>`
3. 把阶段 2 的 JS 练习全部迁移到 TS（严格模式）
4. 写一个类型安全的事件总线：`emit('login', {user})` 自动推断 payload

## 十六、推荐资源

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [Total TypeScript](https://www.totaltypescript.com/)（Matt Pocock）
- [Type Challenges](https://github.com/type-challenges/type-challenges)

---

← 返回 [阶段 2 README](./README.md)
