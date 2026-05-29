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
- 切换分支时，Git 会**真正替换**工作区的文件内容
- **只有 commit 了的修改才属于某个分支**，没 commit 的修改是"悬空"的，跟着工作区走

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
| 创建+切换分支 | `git checkout -b <分支名>` |
| 切换分支 | `git checkout <分支名>` |
| 合并分支 | `git merge <分支名>` |
| 回退版本 | `git reset --hard HEAD~1` |

---

## 九、已踩过的坑

1. `head^` → shell 解析问题 → 改用 `HEAD~1`
2. 误提交可执行文件 → 创建 `.gitignore` 忽略
3. `git commit -` 漏了 `m` → 正确写法 `git commit -m "消息"`
4. 没 commit 就切分支 → 修改可能冲突或被带走

---

## 十、下一步学习方向

- [ ] `git stash` — 暂存临时修改
- [ ] `git rebase` — 整理提交历史
- [ ] `git push / pull` — 与远程仓库（GitHub）协作
- [ ] `git diff` — 查看具体改动内容
- [ ] `git restore` — 撤销工作区修改
