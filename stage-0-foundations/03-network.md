# 0.3 网络基础

> 周期：3 ～ 5 天
> 目标：理解一次完整的 HTTPS 请求从浏览器到服务器的链路，掌握调试工具。

---

## 学习目标

- 画出一次请求的完整时序图
- 熟练使用 HTTP 方法、状态码、常用头部
- 理解 TCP/TLS 握手过程
- 能用 DevTools / curl 排查网络问题

---

## 一、HTTP 基础

### 请求方法（语义）
| 方法 | 幂等 | 安全 | 用途 |
|------|------|------|------|
| GET | ✅ | ✅ | 读取资源 |
| POST | ❌ | ❌ | 新建资源 / 非幂等操作 |
| PUT | ✅ | ❌ | 整体替换 |
| PATCH | ❌ | ❌ | 部分更新 |
| DELETE | ✅ | ❌ | 删除资源 |
| HEAD | ✅ | ✅ | 只取头 |
| OPTIONS | ✅ | ✅ | CORS 预检 |

### 状态码速查

| 区间 | 类别 | 常见码 |
|------|------|--------|
| 1xx | 信息 | 101（Switching Protocols，WS 升级） |
| 2xx | 成功 | 200 / 201 / 204 |
| 3xx | 重定向 | 301（永久）/ 302（临时）/ 304（未修改） |
| 4xx | 客户端错 | 400 / 401（未认证）/ 403（无权限）/ 404 / 409（冲突）/ 422（校验失败）/ 429（限流） |
| 5xx | 服务端错 | 500 / 502（网关）/ 503（不可用）/ 504（网关超时） |

**辨析**：
- 401：没登录
- 403：登录了但没权限
- 404：资源不存在
- 422：语义错误（业务校验失败）

### 关键请求头
- `Host` — 虚拟主机路由依据
- `User-Agent` — 客户端标识
- `Accept` / `Accept-Language` / `Accept-Encoding` — 内容协商
- `Content-Type` — 请求体类型（`application/json` / `multipart/form-data`）
- `Authorization` — 鉴权（`Bearer <token>`）
- `Cookie` — 会话
- `Referer` — 来源页
- `Origin` — CORS 来源判断
- `X-Forwarded-For` / `X-Real-IP` — 代理链路

### 关键响应头
- `Content-Type` / `Content-Length` / `Content-Encoding`
- `Cache-Control` / `Expires` / `ETag` / `Last-Modified` — 缓存
- `Set-Cookie` — 种 Cookie
- `Access-Control-Allow-*` — CORS
- `Strict-Transport-Security` — HSTS
- `Content-Security-Policy` — CSP

## 二、HTTP 版本

| 版本 | 特点 |
|------|------|
| HTTP/1.1 | 长连接、管道化（受阻塞）、文本协议 |
| HTTP/2 | 二进制、多路复用、头部压缩（HPACK）、服务端推送 |
| HTTP/3 | 基于 QUIC（UDP），解决队头阻塞 |

## 三、TCP / UDP

### 三次握手
```
Client  →  SYN             →  Server
Client  ←  SYN + ACK       ←  Server
Client  →  ACK             →  Server
```
建立连接，确认双方收发能力。

### 四次挥手
```
Client  →  FIN             →  Server
Client  ←  ACK             ←  Server
Client  ←  FIN             ←  Server
Client  →  ACK             →  Server
```
为什么四次：服务端可能还有数据要发，FIN 和 ACK 分开。

### UDP
无连接、不可靠、低延迟。适用：DNS、视频/语音、游戏、QUIC。

## 四、HTTPS 与 TLS

### 握手过程（TLS 1.3 简化）
1. ClientHello：支持的加密套件 + 随机数
2. ServerHello：选定加密套件 + 随机数 + **证书**
3. 客户端验证证书（CA 链）
4. 密钥交换（ECDHE）→ 生成会话密钥
5. 开始对称加密通信

### 证书
- 由 CA 签发
- Let's Encrypt 免费
- 常见类型：DV（域名验证）/ OV（组织验证）/ EV（扩展验证）

## 五、DNS

### 解析流程
```
浏览器缓存 → 系统缓存 → hosts 文件 → 本地 DNS（运营商）
→ 根 DNS → TLD DNS（.com）→ 权威 DNS → 返回 IP
```

### 常见记录
- `A` — IPv4
- `AAAA` — IPv6
- `CNAME` — 别名
- `MX` — 邮件服务器
- `TXT` — 文本（SPF、DKIM、域名验证）
- `NS` — 名字服务器
- `PTR` — 反向解析

### 工具
```bash
dig example.com
dig +trace example.com
nslookup example.com
```

## 六、CDN

原理：把静态资源缓存到离用户近的边缘节点。
命中流程：用户 → DNS 返回 CDN 节点 IP → 边缘节点（命中直接返回 / 未命中回源）。

常见厂商：Cloudflare、Akamai、AWS CloudFront、阿里云 CDN、腾讯云 CDN。

## 七、浏览器请求完整链路

```
1. URL 输入
2. DNS 解析
3. 建立 TCP 连接（三次握手）
4. TLS 握手（HTTPS）
5. 发送 HTTP 请求
6. 服务端处理（可能经过：CDN / Nginx / 网关 / 应用 / DB）
7. 返回 HTTP 响应
8. 浏览器解析 HTML → 构建 DOM/CSSOM → 渲染
9. 下载子资源（CSS/JS/图片）
10. 执行 JS，触发事件
```

## 八、跨域与 CORS

### 同源策略
协议 + 域名 + 端口完全一致。

### CORS 流程
- **简单请求**：GET/POST + 特定头 + `Content-Type` 在白名单内 → 直接发，服务端用 `Access-Control-Allow-Origin` 决定是否允许
- **预检请求**：先发 OPTIONS，服务端返回允许的方法/头，再发真实请求

### 常见错误
- `Access-Control-Allow-Origin: *` + `credentials: true` → 浏览器拒绝（必须指定具体 origin）
- 预检未放行自定义头
- 未允许需要的 HTTP 方法

## 九、常见安全话题

- HSTS：强制 HTTPS
- CSP：内容安全策略，防 XSS
- SameSite Cookie：防 CSRF
- Mixed Content：HTTPS 页面不能加载 HTTP 资源

## 十、调试工具

### curl
```bash
curl -v https://api.example.com
curl -I url                        # 只看响应头
curl -X POST -H "Authorization: Bearer xxx" -d '{"k":"v"}' url
curl -o output.bin url             # 保存到文件
curl --resolve example.com:443:1.2.3.4 url  # 指定 IP
```

### 浏览器 DevTools Network 面板
- Waterfall 分析耗时各阶段
- Headers / Payload / Preview / Response / Timing
- Throttling 模拟弱网

### 抓包
- Wireshark（全协议）
- Charles / Fiddler / mitmproxy（HTTPS 代理抓包）

## 十一、动手练习

1. 用 `curl -v` 访问一个 HTTPS 站点，观察握手过程
2. 在 DevTools 中分析一次请求的各阶段耗时
3. 用 `dig +trace` 追踪一次 DNS 解析
4. 搭建一个本地 HTTPS 服务（mkcert + Node/Nginx）
5. 写一个 HTML 页面触发 CORS 预检请求，观察两次请求

## 十二、推荐资源

- [MDN HTTP 教程](https://developer.mozilla.org/zh-CN/docs/Web/HTTP)
- 《图解 HTTP》
- 《HTTP 权威指南》
- [High Performance Browser Networking](https://hpbn.co/)（免费在线）

## 十三、自测

- [ ] 画出 HTTPS 握手流程
- [ ] 解释 `301` 和 `302` 的区别以及对 SEO 影响
- [ ] 看到 `ERR_CONNECTION_REFUSED` vs `ERR_CONNECTION_TIMEOUT` 判断方向
- [ ] 为什么 `OPTIONS` 预检会出现？如何避免？

---

← 返回 [阶段 0 README](./README.md)
