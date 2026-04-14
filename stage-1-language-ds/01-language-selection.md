# 1.1 主力语言选型与学习策略

> 目标：做出有依据的语言选择，并制定 4 ～ 8 周的学习计划。

---

## 一、选型矩阵

| 语言 | 强项 | 弱项 | 典型场景 | 国内就业 |
|------|------|------|----------|----------|
| **TypeScript** | 前后端通吃、生态繁荣、类型安全 | 运行时性能中等 | 全栈、Node 服务、工具链 | ★★★★★ |
| **Go** | 简洁、并发强、编译快、部署轻 | 泛型较晚、生态偏后端 | 云原生、微服务、CLI | ★★★★ |
| **Python** | 生态广、语法友好、数据/AI 首选 | GIL、运行慢、打包麻烦 | 后端、数据、AI、脚本 | ★★★★ |
| **Java** | 企业生态、稳定、性能好 | 样板多、启动慢 | 大型企业后端、Android | ★★★★★ |
| **Kotlin** | Java 互操作、简洁、协程好用 | 社区较 Java 小 | Android、Spring | ★★★ |
| **Rust** | 内存安全、性能顶级、无 GC | 学习曲线陡 | 系统编程、WebAssembly、边缘计算 | ★★ |
| **C#** | 企业、游戏（Unity） | 非 .NET 生态外稍冷 | 企业内网、Unity | ★★ |

## 二、选择建议

### 想走全栈 / 前端
**TypeScript 一把梭**
- 前端必会
- 后端用 NestJS / Fastify
- 工具链用 TS 写

### 想走纯后端 / 云原生
**Go** 或 **Java**
- Go：中小团队、新业务、云原生技术栈（K8s、Docker、etcd 都是 Go）
- Java：大型企业、金融、国企背景，岗位数量第一

### 想走 AI / 数据
**Python 必备** + 一门工程语言
- AI 侧全是 Python
- 工程落地常搭配 Go / Java / Rust

### 预算只有 4 周
先 TypeScript，最泛用，学了不吃亏。

## 三、怎样才算"学会一门语言"

不是看完语法书，而是：
- [ ] 能独立用它搭项目（含依赖、测试、构建）
- [ ] 熟悉它的**并发/异步模型**
- [ ] 会它的**错误处理**惯用法
- [ ] 能读懂标准库核心源码
- [ ] 写过 **3 个以上**非玩具项目

## 四、4 ～ 8 周学习框架

不论选哪门，按以下模块推进（后续子文档对应展开）：

| 周 | 主题 | 产出 |
|----|------|------|
| 1 | [语法与类型系统](./02-syntax-type-system.md) | Hello World + 类型练习 |
| 2 | [面向对象与函数式](./03-oop-fp.md) | 重构练习 |
| 3 | [并发与异步](./04-concurrency.md) | 并发下载器 |
| 4 | [错误处理](./05-error-handling.md) | 健壮 CLI |
| 5 | [工程化与测试](./06-engineering-testing.md) | 可发布小包 |
| 6 | [数据结构](./07-data-structures.md) | 手写 5 种结构 |
| 7 | [算法](./08-algorithms.md) | 50 题 |
| 8 | 综合项目 | 端到端小应用 |

## 五、避免的错误

1. **语法书抄完就当会了**：必须写真实代码。
2. **一次学两门**：容易混淆。
3. **只学语法不学生态**：包管理、测试、构建、调试一个都不能少。
4. **忽视社区惯用法**：别用 Go 写 Java 风格，别用 Python 写 C 风格。

## 六、推荐入门路径（按语言）

### TypeScript
- 官方 Handbook 通读
- [Total TypeScript](https://www.totaltypescript.com/)
- 练习：类型体操 [type-challenges](https://github.com/type-challenges/type-challenges)

### Go
- 官方 Tour of Go
- [Go by Example](https://gobyexample.com/)
- 《Go 程序设计语言》（The Go Programming Language）

### Python
- 官方教程
- 《流畅的 Python》第 2 版
- Real Python 博客

### Java
- 《Java 核心技术》卷 I / II
- [Baeldung](https://www.baeldung.com/) 教程
- Spring 官方 Guides

---

← 返回 [阶段 1 README](./README.md)
