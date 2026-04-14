# 0.2 Git 与版本控制

> 周期：4 ～ 6 天
> 目标：独立使用 Git 管理代码，熟练协作流程，能解决冲突与误操作。

---

## 学习目标

- 理解 Git 的三个区域与对象模型
- 熟练分支操作与远程协作
- 能用 rebase 整理提交历史
- 遇到冲突/误操作能从容处理

---

## 一、核心概念

### 四个区域
```
工作区 (Working Directory)
    ↓ git add
暂存区 (Staging / Index)
    ↓ git commit
本地仓库 (Local Repository)
    ↓ git push
远程仓库 (Remote Repository)
```

### 对象模型
- **Blob**：文件内容
- **Tree**：目录结构
- **Commit**：快照 + 元数据（作者、时间、父提交）
- **Tag**：指向 commit 的标签

## 二、常用命令

### 基础
```bash
git init
git clone <url>
git status
git add <file> / git add -p    # -p 交互式选择
git commit -m "feat: xxx"
git log --oneline --graph --all
git diff           # 工作区 vs 暂存
git diff --staged  # 暂存 vs HEAD
```

### 分支
```bash
git branch                  # 列出
git branch feat/login
git switch feat/login       # 推荐用 switch 替代 checkout
git switch -c feat/login    # 新建并切换
git merge feat/login        # 合并
git branch -d feat/login    # 删除（已合并）
git branch -D feat/login    # 强制删除
```

### 远程
```bash
git remote -v
git remote add origin <url>
git fetch origin
git pull origin main        # = fetch + merge
git pull --rebase origin main
git push -u origin main     # 首次推送
git push origin --delete feat/x  # 删远程分支
```

### 撤销与修复
```bash
git restore file.txt              # 撤销工作区修改
git restore --staged file.txt     # 取消暂存
git commit --amend                # 修改最近提交
git reset --soft HEAD~1           # 撤销 commit，保留修改到暂存
git reset --mixed HEAD~1          # 撤销 commit + 暂存
git reset --hard HEAD~1           # 全部丢弃（危险）
git revert <commit>               # 反向提交（安全，用于已推送）
git stash / git stash pop         # 临时保存
git reflog                        # 救命稻草：查看所有 HEAD 变化
```

## 三、Rebase 深入

### 线性化历史
```bash
git switch feat/x
git rebase main   # 把 feat/x 的提交"搬"到 main 最新之上
```

### 交互式整理
```bash
git rebase -i HEAD~3
# 操作：pick / reword / edit / squash / fixup / drop
```

典型用途：
- 合并多个小提交
- 修改提交信息
- 调整提交顺序
- 拆分提交

### rebase vs merge

| 场景 | 推荐 |
|------|------|
| 本地特性分支合入主干 | rebase（保持线性） |
| 多人协作的共享分支 | merge（保留上下文） |
| 已推送到远程的分支 | **慎用 rebase**，会改写历史 |

## 四、冲突解决

```bash
git merge feat/x
# 冲突后
git status                 # 查看冲突文件
# 打开文件，找 <<<<<<< / ======= / >>>>>>> 标记，手动合并
git add <file>
git commit                 # 完成合并
# 或放弃：git merge --abort
```

## 五、协作工作流

### GitHub Flow（推荐小团队）
```
main（始终可部署）
 ↑
 feat/xxx → PR → review → merge
```

### Git Flow（较重，适合发布周期严格）
- `main` / `develop` / `feature/*` / `release/*` / `hotfix/*`

### Trunk Based（适合 CI/CD 成熟）
- 所有改动快速合入 `main`，短生命周期分支

## 六、提交规范（Conventional Commits）

```
<type>(<scope>): <subject>

<body>

<footer>
```

常见 type：
- `feat` 新功能
- `fix` Bug 修复
- `docs` 文档
- `style` 格式（不影响逻辑）
- `refactor` 重构
- `test` 测试
- `chore` 构建/依赖
- `perf` 性能

工具：commitlint + husky + commitizen

## 七、.gitignore

```gitignore
node_modules/
dist/
.env
.env.local
*.log
.DS_Store
.idea/
.vscode/settings.json
```

模板：[github/gitignore](https://github.com/github/gitignore)

## 八、实用技巧

```bash
# 查看某行是谁改的
git blame file.ts

# 二分查找引入 bug 的提交
git bisect start
git bisect bad
git bisect good v1.0

# 只拉取最近 1 次提交（浅克隆）
git clone --depth 1 <url>

# 配置别名
git config --global alias.st status
git config --global alias.lg "log --oneline --graph --all"

# 全局忽略
git config --global core.excludesfile ~/.gitignore_global
```

## 九、动手练习

1. Fork 开源项目 → 新分支 → 改错别字 → 提 PR
2. 故意制造合并冲突并解决
3. 用 `rebase -i` 把 5 个提交合成 2 个
4. 模拟误删分支后用 `reflog` 恢复
5. 用 `bisect` 定位一个 bug 提交

## 十、推荐资源

- [Pro Git](https://git-scm.com/book/zh/v2)（免费中文版）
- [Learn Git Branching](https://learngitbranching.js.org/?locale=zh_CN)（可视化练习）
- [Oh Shit, Git!](https://ohshitgit.com/zh)

## 十一、自测

- [ ] 解释 `merge` 和 `rebase` 的差异与选择
- [ ] 在没网的情况下完成本地提交，网络恢复后推送
- [ ] 误 `git reset --hard` 后恢复
- [ ] 一行命令显示所有分支的图形化历史

---

← 返回 [阶段 0 README](./README.md)
