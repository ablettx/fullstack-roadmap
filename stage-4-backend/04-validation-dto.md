# 4.4 参数校验与 DTO

> 目标：所有外部输入都经过强校验，错误早在边界处拦截。

---

## 一、原则

1. **边界处强校验**：所有进入系统的数据（HTTP、MQ、外部 API 回调）都要校验
2. **校验与类型绑定**：校验通过后得到已验证的类型
3. **明确边界**：长度、范围、枚举、正则、日期都要写
4. **友好错误**：返回字段级错误，前端能直接对应展示

## 二、TypeScript：Zod（推荐）

```ts
import { z } from 'zod';

const CreateUserSchema = z.object({
  email: z.string().email().max(200),
  password: z.string()
    .min(8)
    .regex(/[A-Z]/, '至少一个大写')
    .regex(/\d/, '至少一个数字'),
  age: z.number().int().min(0).max(150).optional(),
  role: z.enum(['admin', 'user']).default('user'),
  tags: z.array(z.string()).max(10),
});

type CreateUser = z.infer<typeof CreateUserSchema>;

// 使用
const parsed = CreateUserSchema.safeParse(body);
if (!parsed.success) throw new BadRequestError(parsed.error.flatten());
```

### NestJS Zod Pipe
```ts
@Injectable()
export class ZodValidationPipe implements PipeTransform {
  constructor(private schema: ZodSchema) {}
  transform(value: unknown) {
    const result = this.schema.safeParse(value);
    if (!result.success) throw new BadRequestException(result.error.issues);
    return result.data;
  }
}

@Post()
@UsePipes(new ZodValidationPipe(CreateUserSchema))
create(@Body() dto: CreateUser) { ... }
```

## 三、TypeScript：class-validator（NestJS 官方）

```ts
export class CreateUserDto {
  @IsEmail()
  @MaxLength(200)
  email: string;

  @MinLength(8)
  @Matches(/[A-Z]/, { message: '至少一个大写' })
  password: string;

  @IsOptional()
  @IsInt()
  @Min(0) @Max(150)
  age?: number;

  @IsEnum(['admin', 'user'])
  role: 'admin' | 'user';
}
```

**对比 Zod**：
- Zod 类型推导更自然、运行时校验强
- class-validator 装饰器多，依赖 reflect-metadata

## 四、Python：Pydantic v2

```python
from pydantic import BaseModel, EmailStr, Field, field_validator

class CreateUser(BaseModel):
    email: EmailStr
    password: str = Field(min_length=8)
    age: int | None = Field(default=None, ge=0, le=150)

    @field_validator('password')
    @classmethod
    def validate_password(cls, v: str) -> str:
        if not any(c.isupper() for c in v):
            raise ValueError('至少一个大写')
        return v

# FastAPI 自动使用
@app.post("/users")
async def create(dto: CreateUser): ...
```

## 五、Go：validator/v10

```go
type CreateUserRequest struct {
    Email    string `json:"email" binding:"required,email,max=200"`
    Password string `json:"password" binding:"required,min=8"`
    Age      int    `json:"age" binding:"gte=0,lte=150"`
    Role     string `json:"role" binding:"oneof=admin user"`
}

func createUser(c *gin.Context) {
    var req CreateUserRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(400, errResp(err))
        return
    }
    ...
}
```

## 六、Java：Jakarta Validation

```java
public class CreateUserRequest {
  @NotBlank @Email @Size(max = 200)
  private String email;

  @NotBlank @Size(min = 8)
  @Pattern(regexp = "(?=.*[A-Z])(?=.*\\d).{8,}")
  private String password;

  @Min(0) @Max(150)
  private Integer age;
}

@PostMapping
public UserVO create(@Valid @RequestBody CreateUserRequest req) { ... }
```

## 七、校验场景清单

### 字符串
- 必填 / 可选
- 长度范围
- 格式：email、URL、UUID、手机号、身份证
- 正则
- 白名单（enum）

### 数字
- 整数 / 小数
- 范围
- 精度（金额用 Decimal）

### 日期
- 格式（ISO 8601）
- 范围（未来 / 过去 / 区间）
- 时区处理

### 数组 / 嵌套对象
- 元素数量上限
- 元素校验递归

### 业务级
- 唯一性（邮箱已注册）
- 存在性（外键）
- 权限（当前用户能改这个资源？）
- 状态机（订单状态转移合法？）

**前三项是 DTO 级；业务级在 Service 层做**。

## 八、错误响应

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "参数校验失败",
    "details": [
      { "field": "email", "message": "格式不正确" },
      { "field": "password", "message": "长度不足 8 位" }
    ]
  }
}
```

前端据此做字段级错误展示。

## 九、安全相关

- **禁止信任客户端**：所有限制后端必须再校验
- **防 Mass Assignment**：DTO 白名单字段，不要直接 `Object.assign(entity, body)`
- **反序列化攻击**：警惕反射型（Java Jackson）
- **上限**：请求 body 大小、数组长度、字符串长度全部有上限

## 十、动手

1. 为一个业务接口写完整 DTO 校验（覆盖所有边界）
2. 实现全局校验错误 → 统一错误响应
3. 前端展示字段级错误信息
4. 写一条业务级校验（唯一邮箱）放在 Service 层

---

← 返回 [阶段 4 README](./README.md)
