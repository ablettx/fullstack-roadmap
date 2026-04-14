# 0.5 英文阅读与高效检索

> 贯穿始终
> 目标：能独立阅读英文技术文档，快速定位高质量答案。

---

## 一、为什么必须练

- 主流技术生态的一手资料多为英文（MDN、官方 docs、GitHub Issue、论文）
- 中文翻译往往滞后、节选、带偏理解
- 工作中 Google 英文关键词 > 中文，一手信息质量差距大
- 面试到更好岗位后，英文沟通能力直接决定天花板

## 二、技术英语特点

- 词汇量有限（3000 ～ 5000 核心）
- 语法简单（陈述句为主）
- 固定套路（文档结构、错误信息表达）
- 读懂比说写重要得多

## 三、训练路径

### 初级：读文档不查词典
- 先读自己熟悉领域的英文文档（已知中文版）
- 建立"技术术语 → 中文概念"映射
- 遇生词先猜再查

### 中级：直接英文搜索 + 订阅英文周刊
- Google 关键词组合：`error message site:stackoverflow.com`
- 订阅 1 ～ 2 份周刊
- GitHub Issue 用英文提问

### 高级：读规范 / 论文 / 源码注释
- RFC（HTTP、TCP、OAuth）
- W3C / ECMAScript 规范
- 经典论文（MapReduce、Raft、DDIA 引用论文）

## 四、常见高频词汇表

| 英文 | 含义 |
|------|------|
| deprecated | 已废弃 |
| legacy | 遗留 |
| polyfill / shim | 兼容补丁 |
| idempotent | 幂等 |
| throttle / debounce | 节流 / 防抖 |
| concurrency vs parallelism | 并发 vs 并行 |
| tenant | 租户 |
| payload | 载荷（请求/响应体） |
| throughput / latency | 吞吐 / 延迟 |
| cache invalidation | 缓存失效 |
| graceful shutdown | 优雅关闭 |
| race condition | 竞态 |
| flaky test | 偶发失败的测试 |
| yak shaving | 周边杂事拖延主线 |
| bikeshedding | 琐碎细节争论 |

## 五、高效检索

### Google 高级语法
```
site:docs.example.com "TypeError"
"exact phrase"
-exclude_word
intitle:  inurl:  filetype:pdf
before:2024 after:2023
```

### 优先级
1. 官方文档（`site:<official>`）
2. GitHub Issue / Discussion（最新、贴真实场景）
3. Stack Overflow（经典问题）
4. 英文博客（Dev.to、Medium，注意发布时间）
5. 中文博客（仅作参考，警惕过时 / 抄来抄去）

### 时效性
技术文章看发布日期：3 年前的框架用法很可能失效。

## 六、AI 辅助

- 让 ChatGPT / Claude 翻译难句 + 解释概念
- 让 AI 用英文换种说法检索
- 让 AI 对比两份文档差异（比如 v17 vs v18 文档）

**警惕**：AI 会幻觉编 API，重要决策必须回到官方文档验证。

## 七、推荐信息源

### 官方必读
- [MDN Web Docs](https://developer.mozilla.org/en-US/)
- 各框架官方文档

### 周刊
- [TLDR Newsletter](https://tldr.tech/) — 每日摘要
- [JavaScript Weekly](https://javascriptweekly.com/)
- [Node Weekly](https://nodeweekly.com/)
- [Frontend Focus](https://frontendfoc.us/)
- [Go Weekly](https://golangweekly.com/)
- [DB Weekly](https://dbweekly.com/)
- [DevOps Weekly](https://www.devopsweekly.com/)

### 社区
- [Hacker News](https://news.ycombinator.com/)
- [Lobsters](https://lobste.rs/)
- [Reddit r/programming / r/webdev / r/node]

### 博客 / 公司工程博客
- [Netflix Tech Blog](https://netflixtechblog.com/)
- [Uber Engineering](https://www.uber.com/blog/engineering/)
- [GitHub Blog](https://github.blog/)
- [Cloudflare Blog](https://blog.cloudflare.com/)
- [Stripe Blog](https://stripe.com/blog/engineering)

## 八、动手练习

1. 订阅 2 份周刊，每期至少读 3 篇
2. 用英文提一个 GitHub Issue（哪怕是文档错字）
3. 用英文写一份项目 README
4. 把最近 5 次搜索改成英文关键词

## 九、心态

- 不要等英文好了再学技术；**边学边练**
- 读得多自然就会写、会说
- 接受"只能看懂 70%"，先推进再回填

---

← 返回 [阶段 0 README](./README.md)
