# 0.1 Linux 与 Shell

> 周期：5 ～ 7 天
> 目标：在终端下流畅工作，能写基础脚本自动化日常任务。

---

## 学习目标

- 理解 Linux 文件系统结构与权限模型
- 熟练掌握 60+ 常用命令
- 会用管道、重定向组合命令
- 能写简单的 Shell 脚本

---

## 一、文件系统基础

- 目录结构：`/`、`/home`、`/etc`、`/var`、`/usr`、`/opt`、`/tmp`
- 绝对路径 vs 相对路径
- 隐藏文件（`.` 开头）
- 符号链接 `ln -s` vs 硬链接

## 二、必会命令（按主题）

### 导航与查看
```bash
pwd ls cd
ls -la  # 长列表 + 隐藏
tree -L 2  # 树形展示
```

### 文件操作
```bash
cp -r src dst       # 递归复制
mv old new          # 移动/重命名
rm -rf dir          # 递归删除（危险）
mkdir -p a/b/c      # 递归创建
touch file.txt      # 创建空文件
```

### 内容查看
```bash
cat file            # 全文
less file           # 分页（q 退出）
head -n 20 file     # 前 20 行
tail -f app.log     # 实时追踪
```

### 查找
```bash
find . -name "*.log" -mtime -7     # 7 天内修改的 log
grep -rn "TODO" src/               # 递归搜索
grep -i "error" app.log | wc -l    # 统计错误数
```

### 权限
```bash
chmod 755 script.sh       # rwx r-x r-x
chmod +x script.sh        # 加执行权限
chown user:group file     # 改所有者
umask 022                 # 默认权限掩码
```

数字权限：r=4, w=2, x=1；常见 `755`（目录/脚本）、`644`（普通文件）。

### 进程
```bash
ps aux | grep node
top / htop
kill -9 12345
jobs ; bg %1 ; fg %1
nohup cmd > out.log 2>&1 &
```

### 网络
```bash
curl -v https://api.example.com
curl -X POST -H "Content-Type: application/json" -d '{"a":1}' url
ping example.com
dig example.com
ss -tlnp           # 监听端口（替代 netstat）
lsof -i :3000      # 谁占用 3000 端口
```

### 打包压缩
```bash
tar czf archive.tar.gz dir/      # 压缩
tar xzf archive.tar.gz           # 解压
zip -r out.zip dir/
unzip out.zip
```

## 三、管道与重定向

```bash
command1 | command2             # 管道
command > file                  # 覆盖写
command >> file                 # 追加
command 2> err.log              # 错误流
command > out.log 2>&1          # 合并输出
command < input.txt             # 输入重定向
```

## 四、Shell 脚本基础

```bash
#!/usr/bin/env bash
set -euo pipefail

# 变量
NAME="world"
echo "Hello, ${NAME}"

# 条件
if [[ -f "$1" ]]; then
  echo "file exists"
elif [[ -d "$1" ]]; then
  echo "dir exists"
else
  echo "not found"
  exit 1
fi

# 循环
for f in *.log; do
  echo "$f"
done

# 函数
log() {
  echo "[$(date +%F' '%T)] $*"
}
log "started"
```

关键点：
- `set -euo pipefail`：出错即退出 + 未定义变量报错 + 管道任一环出错即失败
- 双引号包裹变量避免空格问题
- `[[ ]]` 比 `[ ]` 更现代更安全

## 五、环境变量与配置

```bash
echo $PATH
export EDITOR=vim
```

常改的配置文件：
- Bash：`~/.bashrc`、`~/.bash_profile`
- Zsh：`~/.zshrc`
- 通用：`~/.profile`

## 六、动手练习

1. 批量重命名：把目录下所有 `.jpeg` 改为 `.jpg`
2. 日志清理：删除 `/var/log` 下 30 天前的 `.log` 文件
3. 目录体积 Top 10：`du -sh ./* | sort -h | tail -10`
4. 监控脚本：每 5 秒打印 CPU/内存使用率
5. 一键备份：打包指定目录并带时间戳上传到远程

## 七、推荐资源

- [MIT Missing Semester](https://missing.csail.mit.edu/)
- [ExplainShell](https://explainshell.com/)（命令解析器）
- 《鸟哥的 Linux 私房菜》前 15 章
- `man` / `tldr` 命令

## 八、自测

- [ ] 不查资料能说出 `chmod 754` 含义
- [ ] 能用一行命令找出占用 8080 端口的进程并杀掉
- [ ] 能写一个带参数的 Shell 脚本
- [ ] 知道 `&&` `||` `;` 三者的区别

---

← 返回 [阶段 0 README](./README.md)
