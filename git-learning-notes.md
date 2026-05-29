# Git 学习笔记

> 日期：2026年5月29日

---

## 一、Git 初始配置

```bash
git init                                    # 初始化仓库
git config --global user.name "dss"         # 设置用户名
git config --global user.email "xxx@qq.com" # 设置邮箱
```

---

## 二、基本工作流

```bash
git status          # 查看当前状态（改了哪些文件、是否已暂存）
git add <文件>      # 将文件添加到暂存区
git add .           # 添加所有改动的文件（慎用，配合 .gitignore）
git commit -m "xxx" # 提交暂存区的内容，并附上说明
git log             # 查看提交历史
```

> **工作流：** 改代码 → `git add` → `git commit` → 重复

---

## 三、分支操作

```bash
git branch              # 查看所有分支
git checkout -b <分支名> # 创建新分支并切换过去
git checkout <分支名>    # 切换到已有分支
git merge <分支名>       # 将指定分支合并到当前分支
```

> **经典场景：** 开新分支修 bug → 改完 commit → 切回 master → merge 合并

### Feature Branch（功能分支）工作流

这是日常开发中最常用的协作模式：

```
master ──●──●──●────────●──────────●
              \        /          /
   张三分支 ───●──●──●─           /
                         \      /
   李四分支 ───────────────●──●──●
```

#### 核心原则

| 做法 | 说明 |
|------|------|
| 一人一个功能分支 | 互不干扰，各写各的 |
| 改完合并到 master | 通过 merge 或 PR/MR 合入 |
| master 永远是稳定版 | 不直接在 master 上改代码 |
| 分支用完就删 | 合完就清理，保持干净 |

### 个人开发中分支的使用场景

个人项目不一定需要分支，但以下场景非常有用：

| 场景 | 举例 |
|------|------|
| **实验性功能** | 想试一个新方案，不确定能不能行，开分支随便折腾，不行就删 |
| **修复紧急 bug** | 开发新功能写到一半突然要修 bug，开分支修完合入，回来继续写 |
| **多方案对比** | 同一个功能有 A、B 两种实现，各开一个分支，跑通了选一个合并 |
| **大重构** | 不确定重构会不会搞崩，分支上改，稳定了再合 |
| **版本发布** | `v1.0`、`v2.0` 各自维护，用户报 bug 还能回老版本修 |

> **总结：** 团队开发分支是必须的；个人开发分支是可选但好用的，主要用来**隔离风险、保护 master 稳定**。

---

## 四、版本回退

```bash
git reset --hard HEAD~1   # 回退到上一个版本（推荐写法）
git reset --hard HEAD^^   # 回退两个版本
git reset --hard HEAD~3   # 回退三个版本
```

> ⚠️ **踩坑记录：** `HEAD^` 在 bash 中 `^` 是特殊字符，会被 shell 吃掉！  
> 解决方案：
> - 用 `HEAD~1` 代替 `HEAD^`（推荐）
> - 或加引号：`'HEAD^'`
> - 或转义：`HEAD\^`

### 回退后如何恢复（后悔药）

#### 方法一：回退前先"买保险"（推荐）

```bash
# 1. 先建备份分支，保存当前位置
git branch backup-master

# 2. 放心回退
git reset --hard HEAD~1

# 3. 如果后悔了，恢复
git checkout master
git merge backup-master            # Fast-forward 合并回来
# 或者直接：git reset --hard backup-master

# 4. 确认没问题后删掉备份
git branch -d backup-master
```

#### 方法二：用 reflog 找回（已经回退了再后悔）

```bash
# 1. 查看 HEAD 移动记录，找到回退前的 commit hash
git reflog

# 2. 基于那个 hash 创建恢复分支
git checkout -b recover-branch <hash>

# 3. 把 master 指回来
git checkout master
git merge recover-branch

# 4. 清理
git branch -d recover-branch
```

> 💡 **核心思想：** 不确定的操作，先在分支上做，没问题再合入 master。
> 安全、可逆、不后悔。

#### reset 的本质

- `git reset` 不删除数据，只是把分支指针往回挪
- 旧 commit 变成"孤儿"，但仍在 Git 数据库中
- 默认保留 90 天，超时后被垃圾回收（`git gc`）删除
- `git reflog` 就是你的后悔药，记录所有 HEAD 移动历史

---

## 五、忽略文件 .gitignore

**作用：** 防止编译产物、临时文件等被误提交到仓库。

```gitignore
# 示例：忽略编译出的可执行文件
helloword

# C++ 通用忽略规则（可选）
*.o
*.out
```

> ⚠️ **教训：** 编译后的可执行文件（二进制）不要提交到 Git！  
> - 每次编译都会变，会让仓库体积膨胀
> - 跨平台不通用（Linux 编译的 Windows 跑不了）
> - 无法 diff，看不出改了什么

---

## 六、核心概念理解

### 工作区、暂存区、仓库

```
工作区          暂存区          仓库
(写代码)  ──add──▶  (待提交)  ──commit──▶  (版本历史)
```

### 分支的本质

- 每个分支都有**独立的提交历史**
- 切换分支时，Git 会将工作区文件**更新**为目标分支的快照——实际上就是替换
- 但如果两边文件内容相同，Git 不会做无意义的替换
- **只有 commit 了的修改才属于某个分支**，没 commit 的修改是"悬空"的，跟着工作区走
- 未 commit 的修改在切分支时：
  - 如果目标分支该文件内容相同 → 修改会跟着带过去
  - 如果目标分支该文件内容不同 → Git 会拒绝切换，提示先 commit 或 stash

### Fast-forward 合并

当目标分支没有新提交时，合并只是把指针往前移，不会产生额外的 merge commit。

---

## 七、C++ 编译运行（Ubuntu）

```bash
sudo apt install g++              # 安装编译器（仅首次）
g++ helloword.cpp -o helloword    # 编译
./helloword                       # 运行
```

---

## 八、常用命令速查表

| 操作 | 命令 |
|------|------|
| 初始化仓库 | `git init` |
| 查看状态 | `git status` |
| 添加到暂存区 | `git add <文件>` |
| 提交 | `git commit -m "消息"` |
| 查看历史 | `git log` |
| 简洁历史图 | `git log --oneline --graph --all` |
| 查看 HEAD 移动记录 | `git reflog` |
| 列出所有分支 | `git branch` |
| 创建+切换分支 | `git checkout -b <分支名>` |
| 切换分支 | `git checkout <分支名>` |
| 合并分支 | `git merge <分支名>` |
| 强制挪分支指针 | `git branch -f <分支名> <目标>` |
| 删除分支 | `git branch -d <分支名>` |
| 回退版本 | `git reset --hard HEAD~1` |

---

## 九、已踩过的坑

1. `head^` → shell 解析问题 → 改用 `HEAD~1`，且必须大写
2. `head~1`（小写）→ Git 大小写敏感！必须写 `HEAD~1`
3. 误提交可执行文件 → 创建 `.gitignore` 忽略
4. `git commit -` 漏了 `m` → 正确写法 `git commit -m "消息"`
5. 没 commit 就切分支 → 修改可能冲突或被带走
6. `git branch -f` 只挪指针不更新工作区 → 还要 `git checkout` 切过去

---

## 十、下一步学习方向

- [ ] `git stash` — 暂存临时修改
- [ ] `git rebase` — 整理提交历史
- [ ] `git push / pull` — 与远程仓库（GitHub）协作
- [ ] `git diff` — 查看具体改动内容
- [ ] `git restore` — 撤销工作区修改
