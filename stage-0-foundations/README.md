# 阶段 0 — 计算机基础与工具

> 周期：2 ～ 4 周
> 前置：无
> 目标：建立工程师的基础工作环境与底层认知，为后续所有阶段打底。

---

## 一、学习目标

完成本阶段后，你应当能够：

- 在 Linux / macOS 终端下熟练操作文件、进程、权限
- 独立使用 Git 管理代码，理解分支模型与协作流程
- 理解 HTTP 请求从浏览器到服务器的完整生命周期
- 配置并高效使用一款主力编辑器（VS Code 或 JetBrains）
- 阅读英文技术文档不再吃力

---

## 细分文档

| # | 主题 | 文档 |
|---|------|------|
| 0.1 | Linux 与 Shell | [01-linux-shell.md](./01-linux-shell.md) |
| 0.2 | Git 与版本控制 | [02-git.md](./02-git.md) |
| 0.3 | 网络基础 | [03-network.md](./03-network.md) |
| 0.4 | 开发环境与编辑器 | [04-editor-env.md](./04-editor-env.md) |
| 0.5 | 英文阅读与检索 | [05-english-search.md](./05-english-search.md) |
| 0.6 | 正则表达式 | [06-regex.md](./06-regex.md) |

以下为本阶段总览，细节请进入对应子文档。

---

## 二、知识模块

### 2.1 操作系统与命令行（5 ～ 7 天）

**核心命令**
- 文件操作：`ls cd pwd cp mv rm mkdir touch ln`
- 查看内容：`cat less head tail grep find`
- 权限：`chmod chown umask`，理解 `rwx` 与数字权限（755 / 644）
- 进程：`ps top htop kill jobs bg fg nohup`
- 网络：`curl wget ping dig netstat ss lsof`
- 打包压缩：`tar gzip zip unzip`
- 管道与重定向：`|  >  >>  <  2>&1`

**Shell 脚本基础**
- 变量、条件、循环、函数
- 常用组合：`xargs | awk | sed`
- 环境变量与 `PATH`
- `.bashrc` / `.zshrc` 配置

**推荐资源**
- 《鸟哥的 Linux 私房菜》选读前 15 章
- [MIT Missing Semester](https://missing.csail.mit.edu/)

### 2.2 Git 与版本控制（4 ～ 6 天）

**必会命令**
- 基础：`init clone add commit status log diff`
- 分支：`branch checkout switch merge rebase`
- 远程：`remote fetch pull push`
- 修复：`reset revert restore stash cherry-pick`
- 高级：`rebase -i`（交互式合并提交）、`reflog`（恢复误操作）

**概念**
- 工作区 / 暂存区 / 本地仓库 / 远程仓库
- 合并冲突解决
- `merge` vs `rebase` 使用场景
- `.gitignore` 规则
- 语义化提交信息（Conventional Commits）
- Pull Request / Merge Request 工作流

**动手练习**
- 创建远程仓库，完成一次 fork → clone → 分支 → PR 流程
- 故意制造冲突并解决
- 使用 `rebase -i` 合并多个提交

### 2.3 网络基础（3 ～ 5 天）

**HTTP/HTTPS**
- 请求方法：GET / POST / PUT / DELETE / PATCH 语义
- 状态码分类：1xx/2xx/3xx/4xx/5xx
- 请求头与响应头：`Content-Type` / `Authorization` / `Cookie` / `Cache-Control` / `CORS`
- HTTPS：TLS 握手、证书、HTTP/2、HTTP/3 概念

**底层**
- TCP 三次握手、四次挥手
- UDP 适用场景
- DNS 解析流程（递归/迭代、A/CNAME/MX 记录）
- CDN 工作原理

**浏览器请求生命周期**
- URL 输入 → DNS → TCP → TLS → HTTP 请求 → 服务端处理 → 响应 → 渲染

**工具**
- 浏览器 DevTools 的 Network 面板
- `curl -v` 观察请求细节
- Postman / Insomnia

### 2.4 开发环境与编辑器（2 ～ 3 天）

**编辑器**（二选一精通）
- VS Code：必装插件 GitLens、ESLint、Prettier、EditorConfig、Error Lens
- JetBrains 全家桶（WebStorm / IntelliJ IDEA / GoLand / PyCharm）

**终端**
- iTerm2 / Windows Terminal / Warp
- Oh My Zsh / Starship 美化
- tmux（可选但推荐）

**包管理**
- macOS：Homebrew
- Linux：apt / yum / pacman
- Windows：Scoop / Chocolatey / WSL2

**调试**
- 编辑器内断点调试
- Chrome DevTools 调试 JS
- `console.log` 的替代方案（断点 / Logpoint）

### 2.5 英文阅读与检索（贯穿始终）

- 学会读 MDN、官方 docs、GitHub Issue / Discussion
- 高质量检索：Google 关键词组合、Stack Overflow、ChatGPT / Claude 辅助
- 订阅几份英文周刊（JavaScript Weekly、Node Weekly 等）

---

## 三、每周计划建议

| 周 | 主题 | 重点 |
|----|------|------|
| 1 | Linux + Shell | 命令肌肉记忆，写 3 个小脚本 |
| 2 | Git 深入 | 完整走通 PR 流程，解决冲突 |
| 3 | 网络基础 | 抓包观察一次完整 HTTPS 请求 |
| 4 | 环境与工具 | 配置好个人开发工作流 |

---

## 四、产出清单

完成本阶段时，你应产出：

- [ ] 个人 GitHub 笔记仓库（含命令速查、踩坑记录）
- [ ] 至少 3 个 Shell 脚本（如：批量重命名、日志清理、自动备份）
- [ ] 一份个人环境配置文档（dotfiles 仓库加分）
- [ ] 能用 `curl` 手写一次完整的 RESTful 调用链（GET/POST/带 Token）
- [ ] 完成一次开源项目的 PR（哪怕只是改错别字）

---

## 五、自测清单

- [ ] 不查资料能说出 `chmod 755` 含义
- [ ] 能解释 `git rebase` 与 `git merge` 区别与适用场景
- [ ] 能画出 HTTPS 握手流程图
- [ ] 看到 `502 / 504` 能立即判断问题方向
- [ ] 能用 3 种方式查看某端口被谁占用

---

## 六、常见坑

1. **跳过 Linux 直接学前端**：后期部署调试寸步难行。
2. **Git 只会 add/commit/push**：协作中必出事故，务必掌握 rebase 与冲突解决。
3. **不理解 HTTP 状态码语义**：后端 API 设计会乱。
4. **坚持用 Windows 原生而非 WSL2**：工具链体验差很多，建议切 macOS / Linux / WSL2。

---

下一阶段 → [阶段 1 编程语言与数据结构](./stage-1-language-ds.md)
