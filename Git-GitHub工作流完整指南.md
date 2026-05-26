# Git & GitHub 工作流完整指南

## 概述

本文档详细说明了如何在本地使用 VS Code 进行开发，通过 Git 管理版本，最后将代码同步到 GitHub 云端的完整工作流。

---

## 1. 核心概念理解

### 1.1 三层存储架构

```
┌─────────────────────────────────────────────────────────────┐
│                    你的电脑（本地）                          │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌────────────────────────┐      ┌──────────────────────┐   │
│  │   VS Code 编辑器       │      │   项目文件夹         │   │
│  │  (编辑代码的地方)      │  →   │  (保存代码文件)      │   │
│  └────────────────────────┘      └──────────────────────┘   │
│                                            ↓                  │
│                                   ┌──────────────────────┐   │
│                                   │   .git 隐藏文件夹    │   │
│                                   │  (记录修改历史)      │   │
│                                   └──────────────────────┘   │
│                                                               │
└─────────────────────────────────────────────────────────────┘
                              ↓
                    git push 命令上传
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                    GitHub 云端                               │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│         • 文件副本（所有提交过的文件）                        │
│         • 完整的 Git 历史记录                                 │
│         • 分支信息                                            │
│         • 协作和备份的中心                                    │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 三个关键层面

| 层面 | 位置 | 内容 | 用途 |
|------|------|------|------|
| **工作目录** | 你的电脑 | 实际项目文件 | 日常编辑、修改代码 |
| **本地 Git** | 你的电脑 `.git` 文件夹 | 版本历史、提交记录 | 记录每次修改，管理版本 |
| **GitHub 云端** | 互联网上 | 文件副本 + Git 历史 | 云端备份、团队协作、分享 |

---

## 2. 完整工作流程

### 2.1 初始化新项目的流程

#### 第一阶段：本地初始化

```
第 1 步：创建或进入项目目录
  命令：cd your-project-folder
  目的：确保所有 git 操作都在这个目录里进行

第 2 步：初始化本地 Git 仓库
  命令：git init
  目的：创建 .git 文件夹，让 Git 开始记录这个项目
  结果：项目变成一个本地 Git 仓库

第 3 步：查看当前文件状态
  命令：git status
  目的：看哪些文件是新的、哪些被修改了
  输出：显示所有 "未跟踪" 的文件（绿色问号 ??）

第 4 步：将所有文件加入暂存区
  命令：git add .
  目的：告诉 Git "这些文件我要一起提交"
  注意：仅仅是"准备"，还没真正提交

第 5 步：创建第一次提交
  命令：git commit -m "初始化项目"
  目的：把暂存区的文件打包成一次"提交"
  结果：本地 Git 记录了项目的第一个版本快照

第 6 步：重命名默认分支为 main（可选但推荐）
  命令：git branch -M main
  目的：让本地分支名与 GitHub 默认分支保持一致
  结果：避免以后推送时出现分支不匹配问题
```

#### 第二阶段：连接到 GitHub

```
第 7 步：在 GitHub 上创建新仓库
  位置：https://github.com/new
  操作：
    • Repository name: 输入仓库名（建议与本地项目名同名）
    • Description: 项目描述（可选）
    • Public/Private: 选择公开或私密
    • ❌ 不要勾选 "Initialize with README"
    目的：避免远程和本地文件冲突
  结果：获得仓库地址，格式为 https://github.com/用户名/仓库名.git

第 8 步：关联本地仓库与 GitHub 远程仓库
  命令：git remote add origin https://github.com/你的用户名/仓库名.git
  参数说明：
    • remote add：添加一个远程仓库配置
    • origin：远程仓库的别名（以后用 origin 代替整个 URL）
    • URL：你在 GitHub 上创建的仓库地址
  目的：建立本地仓库和 GitHub 仓库的"桥梁"
  结果：本地 Git 现在知道远程在哪里

第 9 步：验证关联
  命令：git remote -v
  目的：确认远程仓库配置正确
  输出应该显示两行，都指向你的仓库地址
    origin  https://github.com/... (fetch)
    origin  https://github.com/... (push)

第 10 步：推送本地代码到 GitHub
  命令：git push -u origin main
  参数说明：
    • push：上传本地提交到远程
    • -u：建立本地 main 分支与远程 origin/main 的关联
    • origin main：把本地 main 分支推送到名为 origin 的远程仓库的 main 分支
  目的：第一次推送时必须用 -u，以后可以直接 git push
  结果：你的本地代码和 Git 历史同步到 GitHub 云端
  成功标志：
    • 看到 "Everything up-to-date" 或上传进度
    • 看到 "[new branch] main -> main"
```

---

### 2.2 日常开发的重复流程

项目已经同步到 GitHub 后，你的日常开发是这样的：

```
┌─────────────────────────────────────────────────────────────┐
│                    日常开发循环                              │
└─────────────────────────────────────────────────────────────┘

第 1 步：在 VS Code 里修改代码
  • 编辑文件
  • 保存文件（Ctrl+S 或自动保存）
  • 修改保存在你的电脑本地
  ❌ 此时 GitHub 还看不到这些改动

第 2 步：查看修改状态
  命令：git status
  目的：查看哪些文件被修改、哪些没有跟踪
  输出示例：
    Modified:   file1.py
    Modified:   file2.txt
    Untracked:  new_file.md

第 3 步：将修改加入暂存区
  命令：git add .
  说明：
    • git add .     → 暂存所有修改（推荐）
    • git add file.py  → 只暂存指定文件（精细控制）
  目的：告诉 Git 这些修改要一起提交
  ⚠️  此时只是"准备"，还没记录到历史

第 4 步：提交到本地 Git 历史
  命令：git commit -m "本次修改的清晰说明"
  说明说明建议（非常重要）：
    ✓ "修复登录页面的 bug"
    ✓ "添加用户验证功能"
    ✓ "更新依赖版本"
    ❌ "修改"
    ❌ "update"
  目的：把修改保存到本地 Git 历史，生成一次快照
  结果：这些改动现在在本地是安全的，不怕文件丢失

第 5 步：推送到 GitHub
  命令：git push
  说明：
    • 第一次用 git push -u origin main
    • 以后直接 git push 即可
  目的：把本地的提交上传到 GitHub 云端
  结果：
    • GitHub 上更新了你的代码
    • 其他人可以看到你的最新代码
    • 云端备份了你的修改

          ↓ 重复步骤 1-5 ↓

第 6 步：继续开发
  • 修改更多文件
  • 完成新功能后 commit
  • 定期 push 到 GitHub
```

---

## 3. 详细命令参考

### 3.1 初始化和配置（首次使用）

```bash
# 配置你的 Git 用户名和邮箱（全局，只需一次）
git config --global user.name "你的名字"
git config --global user.email "你的邮箱@example.com"

# 验证配置
git config --global user.name
git config --global user.email

# 初始化本地仓库
git init

# 查看仓库状态
git status

# 显示更简洁的状态
git status --short
```

### 3.2 暂存和提交

```bash
# 暂存所有修改
git add .

# 只暂存指定文件
git add filename.txt

# 查看已暂存的修改
git diff --cached

# 取消暂存指定文件
git restore --staged filename.txt

# 提交到本地历史
git commit -m "清晰的提交说明"

# 修改最后一次提交（还没 push 的情况下）
git commit --amend -m "新的提交说明"
```

### 3.3 远程仓库管理

```bash
# 添加远程仓库
git remote add origin https://github.com/username/repo.git

# 查看所有远程仓库
git remote -v

# 移除远程仓库
git remote remove origin

# 修改远程仓库地址
git remote set-url origin https://新地址
```

### 3.4 推送和拉取

```bash
# 第一次推送（建立分支关联）
git push -u origin main

# 常规推送（之后直接用这个）
git push

# 拉取远程最新代码
git pull

# 拉取并 rebase（避免 merge 提交）
git pull --rebase

# 查看本地和远程分支
git branch -v          # 本地分支
git branch -r          # 远程分支
```

### 3.5 查看历史

```bash
# 查看最近 5 次提交
git log --oneline -n 5

# 查看所有提交历史
git log

# 查看某个文件的修改历史
git log -- filename.txt

# 查看提交详细信息
git show 提交ID
```

### 3.6 撤销和恢复

```bash
# 撤销工作目录的修改（文件还没 add）
git restore filename.txt
git restore .           # 撤销所有

# 撤销已暂存的修改
git restore --staged filename.txt

# 撤销已提交的修改（需要谨慎）
git revert 提交ID      # 创建新提交来撤销
git reset --soft HEAD~1 # 撤销最后一次提交，保留修改
git reset --hard HEAD~1 # 完全撤销最后一次提交（危险）
```

---

## 4. 常见场景与解决方案

### 场景 1：推送被拒绝

**问题信息：**
```
error: failed to push some refs to 'https://github.com/...'
hint: Updates were rejected because the remote contains work that you do not have locally.
```

**原因：** GitHub 上有你本地没有的提交（比如用网页编辑了文件）

**解决方法：**
```bash
# 第 1 步：拉取远程最新代码
git pull --rebase origin main

# 第 2 步：然后重新推送
git push origin main
```

### 场景 2：忘记规范的提交说明

**问题：** 已经 commit 但还没 push，想修改提交说明

**解决方法：**
```bash
# 修改最后一次提交
git commit --amend -m "新的提交说明"

# 然后推送（首次 push 要带 -u）
git push origin main
```

### 场景 3：意外提交了不想要的文件

**问题：** 已经 commit，想要撤销

**解决方法：**
```bash
# 方法 1：如果还没 push，可以修改提交
git restore --staged unwanted_file.txt
git commit --amend

# 方法 2：如果已经 push，用 revert 创建新提交来撤销
git revert 提交ID
git push
```

### 场景 4：多台电脑同时开发

**流程：**
```bash
# 在另一台电脑上，先克隆仓库
git clone https://github.com/username/repo.git
cd repo

# 做出修改后
git add .
git commit -m "某功能"
git push

# 回到第一台电脑时
git pull      # 获取另一台电脑推送的代码
```

---

## 5. 最佳实践建议

### 5.1 提交说明规范

**好的提交说明：**
```
✓ "修复首页加载速度过慢的问题"
✓ "添加用户登录功能"
✓ "更新依赖包版本到 1.0.2"
✓ "重构数据库查询模块"
```

**不好的提交说明：**
```
✗ "修改"
✗ "update"
✗ "bug fix"
✗ "随便改改"
```

### 5.2 推送频率

- **建议：** 完成一个功能或修复后立即 commit 和 push
- **好处：** 
  - 及时备份到云端
  - 便于团队协作
  - 出问题时回滚粒度小
- **避免：** 长时间不 push，一次提交太多代码

### 5.3 分支管理（进阶）

对于复杂项目，建议使用分支：

```bash
# 创建新分支
git checkout -b feature/login-page

# 在分支上开发
git add .
git commit -m "实现登录页面"
git push -u origin feature/login-page

# 完成后合并回主分支（通常通过 GitHub 的 Pull Request）
git checkout main
git pull origin main
git merge feature/login-page
git push origin main
```

---

## 6. 工作流速查表

### 最常用的三行代码

```bash
git add .
git commit -m "修改说明"
git push
```

### 完整新项目流程

```bash
# 第一次（初始化）
git init
git add .
git commit -m "初始化项目"
git branch -M main
git remote add origin https://github.com/你的用户名/仓库名.git
git push -u origin main

# 以后每次（日常开发）
git add .
git commit -m "修改说明"
git push
```

### 多台电脑场景

```bash
# 新电脑上第一次
git clone https://github.com/你的用户名/仓库名.git
cd 仓库名

# 之后每次开发
git pull           # 获取最新
git add .
git commit -m "修改说明"
git push
```

---

## 7. 总结

```
┌────────────────────────────────────────────────────┐
│           VS Code → Git → GitHub                   │
├────────────────────────────────────────────────────┤
│                                                    │
│  编辑文件 → 保存 → add → commit → push            │
│   (本地)   (本地) (暂存)  (本地)  (云端)          │
│                                                    │
│  关键理解：                                        │
│  • 文件保存在本地                                  │
│  • Git 记录本地修改历史                           │
│  • push 后才会同步到 GitHub                       │
│                                                    │
└────────────────────────────────────────────────────┘
```

---

**文档版本：** 1.0  
**最后更新：** 2026年5月26日  
**适用环境：** Windows PowerShell + Git + GitHub
