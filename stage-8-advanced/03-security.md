# 8.3 安全工程

> 方向：把"默认安全"刻进设计与代码。

---

## 一、OWASP Top 10（2021）

1. Broken Access Control（越权）
2. Cryptographic Failures（加密失效）
3. Injection（注入）
4. Insecure Design（设计不安全）
5. Security Misconfiguration（配置错误）
6. Vulnerable Components（有漏洞依赖）
7. Authentication Failures（认证失效）
8. Software & Data Integrity Failures（完整性）
9. Logging & Monitoring Failures（监控缺失）
10. SSRF（服务端请求伪造）

**背下来**。每条对应检查清单。

## 二、常见漏洞与防御

### SQL 注入
**必须**参数化查询 / ORM，**禁止**拼字符串。
动态字段（排序、过滤）必须白名单。

### XSS
- 输出时转义（框架默认做了）
- 禁用 `v-html` / `dangerouslySetInnerHTML`（必须用时要清洗）
- CSP 头：`Content-Security-Policy: default-src 'self'`

### CSRF
- SameSite Cookie（`Strict` / `Lax`）
- CSRF Token（双提交 Cookie）
- 校验 Origin / Referer

### SSRF
- URL 白名单
- 禁止内网 IP（127.0.0.1、10.*、169.254.*）
- 禁用重定向跟随

### 越权（IDOR）
- **资源级权限在 Service 层校验**：`post.authorId === user.id`
- 不要只靠"前端不给看"

### 反序列化
- 避免反序列化不可信数据
- Java Jackson / PHP unserialize 都有历史漏洞
- 能用 JSON + Schema 就别用二进制反射

### 文件上传
- 类型白名单（MIME + 扩展名 + magic number）
- 大小限制
- 文件名重命名（UUID）
- 存对象存储，不存 Web 根目录
- 下载鉴权

## 三、认证 & 授权

回顾阶段 4.5：
- 密码：argon2 / bcrypt
- JWT + Refresh Token 轮转
- OAuth 2.1 / OIDC 标准流程（PKCE 必做）
- 2FA（TOTP）
- 登录限流 + 异常登录通知

## 四、密码学基础

| 场景 | 算法 |
|------|------|
| 密码哈希 | argon2id / bcrypt |
| 文件指纹 | SHA-256 |
| 对称加密 | AES-256-GCM |
| 非对称 | RSA-2048 / Ed25519 |
| 消息认证 | HMAC-SHA256 |
| 随机数 | `crypto.randomBytes` / `secrets` |

**原则**：
- 永远别自己发明加密算法
- 用标准库（libsodium / Web Crypto）
- 密钥长度足够（AES-256、RSA ≥ 2048）
- **禁用** MD5 / SHA1 / ECB / 自写加密

## 五、传输安全

- **HTTPS 强制**：生产不允许 HTTP
- **HSTS**：`Strict-Transport-Security: max-age=63072000; includeSubDomains`
- **TLS 1.2+**：禁用旧协议
- **证书自动化**：Let's Encrypt + cert-manager

## 六、Cookie 安全

```
Set-Cookie: session=xxx;
  HttpOnly;
  Secure;
  SameSite=Strict;
  Path=/;
  Max-Age=604800
```

## 七、响应头加固

```
Content-Security-Policy: default-src 'self'; ...
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=()
Strict-Transport-Security: max-age=...
```

Node：用 **Helmet** 一把梭。

## 八、CORS

- 白名单 origin（不是 `*` + credentials）
- 明确允许方法 / 头
- preflight 缓存：`Access-Control-Max-Age`

## 九、密钥管理

回顾 6.7：
- 不硬编码、不进 git、不进镜像、不打日志
- Vault / KMS / Secrets Manager
- 定期轮换
- 最小权限

## 十、供应链安全

- 依赖锁（lockfile 必须提交）
- 扫描：`npm audit` / dependabot / Snyk / Trivy
- 固定版本（避免 `^` 在生产）
- SBOM（软件物料清单）
- 审计关键依赖（star 少、维护差、作者更替的慎用）

## 十一、代码安全扫描

- **SAST**：SonarQube、CodeQL、Semgrep
- **DAST**：OWASP ZAP、Burp
- **Secret Scan**：gitleaks、TruffleHog
- CI 集成，阻断高危

## 十二、安全开发生命周期（SDL）

```
需求：威胁建模（STRIDE）
设计：安全评审
编码：安全规范 + SAST
测试：DAST + 渗透
上线：WAF + 加固
运维：监控 + 应急响应
```

## 十三、应急响应

1. **发现**：监控 / 外部举报 / 漏洞披露
2. **评估**：影响范围、数据泄露
3. **止血**：下线 / 回滚 / 吊销密钥
4. **修复**：补丁 + 验证
5. **通知**：用户 / 监管（合规要求）
6. **复盘**：postmortem + 改进项

## 十四、学习路径

- OWASP Cheat Sheets（最全面）
- PortSwigger Web Security Academy（免费实战）
- HackTheBox / TryHackMe
- CTF：XCTF、picoCTF（防御视角理解攻击）

## 十五、动手

1. 为项目接入 Helmet + CSP
2. 用 OWASP ZAP 扫描一次，修全部高危
3. 接入 gitleaks 做 pre-commit 扫描
4. 写一份《安全 Checklist》内部文档

---

← 返回 [阶段 8 README](./README.md)
