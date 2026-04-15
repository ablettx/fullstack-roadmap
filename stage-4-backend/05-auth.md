# 4.5 认证与授权

> 目标：设计安全可扩展的用户鉴权与权限体系。

---

## 一、概念辨析

- **认证（Authentication，AuthN）**：你是谁？
- **授权（Authorization，AuthZ）**：你能做什么？

先认证，后授权。

## 二、密码存储

**必须**：哈希 + 加盐；**禁止**：明文 / MD5 / SHA1。

### 推荐算法
- **argon2**（首选）
- **bcrypt**（广泛使用）
- **scrypt**

```ts
import * as bcrypt from 'bcrypt';

const hash = await bcrypt.hash(password, 12);  // cost 12
const ok = await bcrypt.compare(input, hash);
```

### 成本参数
- bcrypt cost：10 ～ 12（2025+ 推 12）
- 机器越强越高，约 100 ～ 300ms 一次哈希为佳

## 三、会话方案

### Session（传统）
- 服务端存储会话状态（Redis / DB）
- Cookie 存 sessionId
- 优点：立即失效、易撤销
- 缺点：横向扩展要共享 session 存储

### JWT（无状态）
- Token 自包含 payload + 签名
- 服务端无状态
- 优点：分布式友好
- 缺点：撤销难（只能等过期或维护黑名单）

### 推荐组合
- Access Token：JWT，短 TTL（15min）
- Refresh Token：长 TTL（7d），存 DB，可撤销
- Access 过期 → Refresh 换新

## 四、JWT 实战

### 结构
```
header.payload.signature
```

```ts
import jwt from 'jsonwebtoken';

const token = jwt.sign(
  { sub: userId, role: 'admin' },
  process.env.JWT_SECRET,
  { expiresIn: '15m', issuer: 'myapp' }
);

const payload = jwt.verify(token, process.env.JWT_SECRET) as { sub: string };
```

### 安全要点
- **强密钥**：至少 256 bit 随机
- **算法**：`HS256`（对称）或 `RS256`（非对称，推荐多服务）
- **禁止** `alg: none`
- **校验** `iss / aud / exp / nbf`
- **不要**存敏感信息（JWT 可被解码，只是不能篡改）

### Refresh Token 流程

```
POST /auth/login
→ { accessToken, refreshToken }

请求带 Authorization: Bearer <access>

401 (access 过期)
→ POST /auth/refresh with refreshToken
→ { accessToken, refreshToken' }   // 轮转
```

### Refresh 轮转（Rotation）
每次 refresh 下发新 refresh，旧的立即失效。若检测到"旧 token 再用" → 疑似泄露，撤销整条链。

## 五、第三方登录（OAuth 2.0 / OIDC）

### 典型流程（Authorization Code + PKCE）
1. 用户点"用 GitHub 登录"
2. 跳转到 GitHub 授权页
3. 用户授权 → GitHub 回调你的 `redirect_uri?code=xxx`
4. 后端用 code + client_secret 换 access_token
5. 用 access_token 调 GitHub API 获取用户信息
6. 建立你自己的 session / JWT

### 库
- Node：Passport、Auth.js（前身 NextAuth）
- Java：Spring Security OAuth2
- Python：Authlib

## 六、授权模型

### RBAC（Role-Based）
```
User → Roles → Permissions
```
- 简单、主流
- 例：admin / editor / viewer

### 权限表示
```ts
// 字符串权限码
'user:read' / 'user:write' / 'user:*' / '*'
```

### ABAC（Attribute-Based）
按属性动态判断：
- 资源 owner 是你 → 能改
- 部门相同 → 能看

更灵活但复杂，策略引擎：OPA / Casbin。

### 资源级权限
```ts
async function canEdit(userId: string, postId: string) {
  const post = await postRepo.findById(postId);
  return post.authorId === userId || user.hasRole('admin');
}
```

## 七、实现层次

### 路由守卫（粗粒度）
```ts
@Get('/admin/users')
@UseGuards(JwtGuard, RolesGuard)
@Roles('admin')
getUsers() { ... }
```

### Service 层（细粒度）
```ts
async function updatePost(user: User, postId: string, dto: UpdateDto) {
  const post = await postRepo.findById(postId);
  if (post.authorId !== user.id && !user.hasRole('admin'))
    throw new ForbiddenException();
  ...
}
```

**权限必须在 Service 做**（Controller 的 Guard 只做粗粒度）。

## 八、中间件：解析用户

```ts
@Injectable()
class JwtMiddleware {
  use(req: Request, _res, next) {
    const token = req.headers.authorization?.split(' ')[1];
    if (token) {
      try {
        req.user = jwt.verify(token, process.env.JWT_SECRET);
      } catch {}
    }
    next();
  }
}
```

## 九、安全加固

### 限流
- 登录：IP + 账号双维度（防爆破）
- 短信/邮箱验证码：发送频率限制
- 通用：令牌桶 / 滑动窗口

### 防爆破
- N 次失败后要求图形验证码
- 锁定账号（带自动解锁）

### Cookie 安全
```
Set-Cookie: token=xxx;
  HttpOnly; Secure; SameSite=Strict; Path=/; Max-Age=604800
```

### CSRF 防御
- SameSite Cookie（首选）
- CSRF Token（双提交 Cookie / Synchronizer Token）
- 校验 Origin / Referer

### 密码策略
- 最小长度 8+（NIST 推荐 10+）
- **不强制**复杂字符混用（NIST 新指南）
- 禁用常见密码（HaveIBeenPwned 库）
- 支持 2FA（TOTP）

### 其他账户安全
- 登录邮件通知（异常地点）
- 敏感操作二次验证
- 登录历史 / 设备列表
- 支持账号注销 / 数据导出（GDPR）

## 十、API Key / M2M

服务间调用：
- 静态 API Key（最简单）
- mTLS（双向 TLS）
- OAuth 2.0 Client Credentials
- AWS IAM / GCP Service Account

## 十一、动手

1. 实现完整注册 / 登录 / 找回密码
2. JWT + Refresh Token 轮转
3. 接入 GitHub OAuth 登录
4. 实现 RBAC（路由守卫 + 资源级）
5. 登录接口加限流 + 登录异常通知

## 十二、推荐资源

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OAuth 2.0 Simplified](https://www.oauth.com/)
- [Auth0 Blog](https://auth0.com/blog/)

---

← 返回 [阶段 4 README](./README.md)
