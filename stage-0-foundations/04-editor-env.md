# 0.4 开发环境与编辑器

> 周期：2 ～ 3 天
> 目标：配置一套高效的个人开发工作流。

---

## 一、编辑器选型

### VS Code（推荐日常主力）
- 免费、开源、轻量、插件生态强
- 远程开发（SSH / Container / WSL）

### JetBrains 全家桶
- WebStorm（Web）、IntelliJ IDEA（Java）、GoLand、PyCharm、Rider
- 智能重构强、内置数据库与 Git 工具
- 付费，学生可免费

### Cursor / Zed / Neovim
- Cursor：AI 能力原生集成
- Zed：高性能、协作友好
- Neovim：深度定制，键位党

**建议**：日常 VS Code + AI 工具，大型项目视语言生态选 JetBrains。

## 二、VS Code 必装插件

| 类别 | 插件 |
|------|------|
| 通用 | GitLens、Error Lens、Path Intellisense、Todo Tree |
| 格式化 | Prettier、ESLint、EditorConfig |
| 主题 | One Dark Pro、GitHub Theme |
| 图标 | Material Icon Theme |
| 语言 | Volar（Vue）、ES7+ React snippets、Python、Go、rust-analyzer |
| 工具 | Docker、Remote-SSH、Dev Containers、REST Client |
| AI | GitHub Copilot、Cline、Claude Code 扩展 |

## 三、关键配置（`settings.json` 片段）

```json
{
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit",
    "source.organizeImports": "explicit"
  },
  "editor.tabSize": 2,
  "editor.rulers": [100],
  "files.autoSave": "onFocusChange",
  "files.eol": "\n",
  "files.trimTrailingWhitespace": true,
  "files.insertFinalNewline": true,
  "git.autofetch": true,
  "terminal.integrated.defaultProfile.osx": "zsh"
}
```

## 四、终端增强

### 终端模拟器
- macOS：**iTerm2** / Warp / Ghostty
- Windows：**Windows Terminal** + WSL2
- Linux：自带足够，或用 Alacritty / Kitty

### Shell
- Zsh + **Oh My Zsh** 或 **Starship**（跨 Shell Prompt）
- 推荐插件：`zsh-autosuggestions`、`zsh-syntax-highlighting`、`z`（快速跳转）

### 复用与分屏
- **tmux** — 终端多路复用，SSH 下防断线
- 或直接用编辑器内置终端分屏

## 五、包管理（按操作系统）

### macOS
- [Homebrew](https://brew.sh/)
```bash
brew install git node pnpm
brew install --cask visual-studio-code iterm2
```

### Linux
- Ubuntu/Debian：`apt`
- Fedora/RHEL：`dnf`
- Arch：`pacman`

### Windows
- **WSL2**（强烈推荐）+ Ubuntu
- Scoop / Chocolatey 管理原生工具

## 六、多版本管理

| 工具 | 管理 |
|------|------|
| [nvm](https://github.com/nvm-sh/nvm) / [fnm](https://github.com/Schniz/fnm) | Node.js |
| [pyenv](https://github.com/pyenv/pyenv) | Python |
| [sdkman](https://sdkman.io/) | Java / Kotlin / Scala |
| [rustup](https://rustup.rs/) | Rust |
| [gvm](https://github.com/moovweb/gvm) | Go |
| [mise](https://mise.jdx.dev/) | 一把梭（推荐） |

## 七、调试

### 编辑器断点
- VS Code：`.vscode/launch.json` 配置 Node / Chrome / Python 等
- 条件断点、日志点（Logpoint，不用 print）

### Chrome DevTools
- Sources 面板：断点、Watch、Call Stack
- Console：`$0` 当前选中元素、`monitor(fn)` 监听调用

### 网络调试
- Postman / Insomnia / **Bruno**（开源）/ REST Client（VS Code 插件）
- HTTPS 抓包：mitmproxy / Charles

## 八、Dotfiles（进阶）

把个人配置（`.zshrc`、`.gitconfig`、`.vimrc` 等）放到 GitHub 仓库，新机一键克隆。

```bash
git clone git@github.com:you/dotfiles.git ~/.dotfiles
cd ~/.dotfiles && ./install.sh
```

管理工具：[chezmoi](https://www.chezmoi.io/) / [yadm](https://yadm.io/) / 自写符号链接脚本。

## 九、AI 编程助手

- **Claude Code** — 终端 AI（本环境）
- **GitHub Copilot** — 内联补全
- **Cursor** — AI 原生 IDE
- **Cline** / **Continue** — 开源 VS Code AI 助手

用法建议：
- 让 AI 写初版，人工审查调整
- 复杂任务拆小步给 AI
- 让 AI 解释陌生代码、写测试、改 commit message

## 十、推荐个人工作流

1. 项目进入：`code .`（VS Code）或 `idea .`（JetBrains）
2. 终端：iTerm2 + tmux 会话持久化
3. AI：Claude Code 做长任务，Copilot 做行内补全
4. API：Bruno / REST Client 管理集合
5. DB GUI：TablePlus / DBeaver / DataGrip
6. 笔记：Obsidian / Notion / Logseq

## 十一、动手

- 创建个人 dotfiles 仓库
- 配置 VS Code + 至少 10 个必装插件
- 配置 Zsh + Starship + 自动补全
- 装一个 AI 助手并完成一次真实任务

---

← 返回 [阶段 0 README](./README.md)
