# 1.5 错误处理

> 目标：写出健壮、可观测、可恢复的代码。

---

## 一、两大流派

### 异常（Exception）
代表：Java、Python、C#、JS、Kotlin

```ts
try {
  const data = JSON.parse(input);
} catch (e) {
  if (e instanceof SyntaxError) ...
  else throw e;  // 不认识的异常不要吞
}
```

### 错误值（Error as Value）
代表：Go、Rust

```go
data, err := json.Unmarshal(input)
if err != nil {
  return fmt.Errorf("parse input: %w", err)
}
```

```rust
let data = serde_json::from_str(input).map_err(|e| MyErr::Parse(e))?;
```

## 二、通用原则

### 1. 早失败（Fail Fast）
输入非法立刻报错，不要带着错误数据继续走。

### 2. 精确捕获
```py
# 不好
try: do()
except Exception: pass  # 吞了所有异常

# 好
try: do()
except FileNotFoundError: ...
except json.JSONDecodeError: ...
```

### 3. 不要吞异常
捕获后必须：
- 处理（含降级/重试）
- 记录日志
- 或重新抛出（可带上下文）

### 4. 错误链（Error Chaining）
保留原始 cause：
- Go：`fmt.Errorf("parse: %w", err)` + `errors.Is / errors.As`
- Python：`raise MyErr("...") from e`
- Java：`new MyException("...", cause)`
- Rust：`anyhow` / `thiserror`
- JS：`new Error("...", { cause: e })`

### 5. 区分"预期错误"与"异常情况"
- 预期错误（用户输入无效、网络超时）→ 返回错误结果，业务层处理
- 异常情况（代码 Bug、断言失败）→ 抛异常或 panic

### 6. 边界转换
外部错误（DB、HTTP）→ 领域错误（BusinessError）
- 上层不关心底层细节
- 防止实现泄露

## 三、分类与错误码体系

```
BaseError
├─ ValidationError   (400)
├─ UnauthorizedError (401)
├─ ForbiddenError    (403)
├─ NotFoundError     (404)
├─ ConflictError     (409)
├─ BusinessError     (422)
├─ RateLimitError    (429)
└─ ServerError       (500)
```

**业务错误码**：数字 / 字符串枚举，语义稳定，文档化。
```ts
enum ErrorCode {
  USER_NOT_FOUND = 'USER_NOT_FOUND',
  BALANCE_INSUFFICIENT = 'BALANCE_INSUFFICIENT',
  ...
}
```

## 四、重试策略

### 何时可重试
- 网络超时
- 5xx 错误（非 500 业务错）
- 数据库死锁

### 何时不能重试
- 4xx 客户端错
- 非幂等操作未加幂等键

### 指数退避
```ts
async function retry<T>(fn: () => Promise<T>, times = 3) {
  for (let i = 0; i < times; i++) {
    try { return await fn(); }
    catch (e) {
      if (i === times - 1) throw e;
      await sleep(2 ** i * 1000 + Math.random() * 500);
    }
  }
}
```

带 **jitter**（随机抖动）避免雪崩。

## 五、熔断与降级

- 熔断（Circuit Breaker）：下游故障时快速失败，避免拖垮自己
  - 库：resilience4j（Java）、opossum（Node）
- 降级：非核心功能故障时返回兜底数据

## 六、日志与可观测

**错误要带上下文**：
```
[ERROR] requestId=abc123 userId=42
  op=create_order productId=99 err=payment timeout
```

- 异常堆栈完整保留
- 不要把整个 req/res 打印（可能含敏感信息）
- 用 level 区分严重性：WARN（可处理）vs ERROR（需关注）

## 七、常见坑

1. **裸 `catch` / `except`**：看起来代码"干净"，实际把 bug 藏深了
2. **丢失堆栈**：`throw new Error(e.message)` 反模式；要保留 cause
3. **错误信息泄露敏感数据**：返给前端前统一过滤
4. **日志与响应信息一致**：用户看到 `"password hash mismatch"` = 信息泄露
5. **业务异常用 HTTP 5xx**：应该用 4xx + 业务 code

## 八、练习

1. 用主力语言实现一个 `withRetry` 装饰器 / 函数
2. 设计一套业务错误码 + 统一错误响应
3. 改造一段代码，让每一层错误都带有上下文
4. 写一个熔断器（状态机：Closed → Open → HalfOpen）

---

← 返回 [阶段 1 README](./README.md)
