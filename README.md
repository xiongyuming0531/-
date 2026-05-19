# Git 与 GitHub 从零到一练习

这份练习按“本地 Git 仓库 -> GitHub 远端仓库 -> 多人协作 -> 开源贡献”的顺序走一遍核心概念。

## 1. 本地 Git 核心概念

Git 是本地版本控制工具。它主要关注三层区域：

- 工作区：你正在编辑的文件。
- 暂存区：准备进入下一次提交的文件快照。
- 本地仓库：已经提交保存的历史记录。

常用命令：

```powershell
git status
git add README.md
git commit -m "Add Git and GitHub learning notes"
git log --oneline
```

## 2. 提交

一次提交就是一次清晰的历史快照。好的提交应该尽量小、完整、可解释。

推荐流程：

```powershell
git status
git add .
git commit -m "Describe what changed"
```

## 3. 分支

分支用于隔离不同任务。主分支保存稳定版本，新功能或修复在单独分支完成。

```powershell
git branch
git switch -c feature/demo
git switch main
git merge feature/demo
```

## 4. GitHub 远端仓库

GitHub 是托管 Git 仓库的平台。常见远端名是 `origin`。

把本地仓库连接到 GitHub：

```powershell
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git branch -M main
git push -u origin main
```

之后日常同步：

```powershell
git pull
git push
```

## 5. 多人协作

常见协作流程：

1. 从主分支拉取最新代码。
2. 创建自己的任务分支。
3. 修改代码并提交。
4. 推送分支到 GitHub。
5. 创建 Pull Request。
6. 代码评审通过后合并。

```powershell
git pull origin main
git switch -c feature/my-work
git add .
git commit -m "Implement my work"
git push -u origin feature/my-work
```

## 6. 开源贡献

给别人的开源项目贡献代码，一般使用 Fork 工作流：

1. Fork 原项目到自己的 GitHub 账号。
2. Clone 自己 Fork 后的仓库。
3. 创建分支并完成修改。
4. Push 到自己的 Fork。
5. 向原项目提交 Pull Request。

```powershell
git clone https://github.com/<你的用户名>/<fork仓库名>.git
cd <fork仓库名>
git switch -c fix/small-bug
git add .
git commit -m "Fix small bug"
git push -u origin fix/small-bug
```

## 7. 建议掌握的最小命令集

```powershell
git init
git status
git add .
git commit -m "message"
git log --oneline
git branch
git switch -c branch-name
git remote -v
git push
git pull
```
