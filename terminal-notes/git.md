# Git 常用操作手册

## 1. Git 基础配置

### 1.1 查看 Git 版本

```bash
git --version
```

### 1.2 配置用户名和邮箱

```bash
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"
```

### 1.3 查看配置信息

```bash
# 查看所有配置
git config --list

# 查看用户名
git config user.name

# 查看邮箱
git config user.email
```

### 1.4 设置默认分支名称

```bash
git config --global init.defaultBranch main
```

---

## 2. 仓库创建与克隆

### 2.1 初始化本地仓库

```bash
# 进入项目目录
cd project

# 初始化 Git 仓库
git init
```

### 2.2 克隆远程仓库

```bash
# 克隆仓库
git clone <仓库地址>

# 克隆到指定目录
git clone <仓库地址> <目录名>

# 克隆指定分支
git clone -b <分支名> <仓库地址>
```

### 2.3 克隆包含子模块的仓库

首次克隆时，使用 `--recurse-submodules` 一并下载子模块及其嵌套子模块。`--recursive` 是它的别名。

```bash
# 克隆主仓库并递归初始化子模块
git clone --recurse-submodules <仓库地址>

# 克隆主仓库的指定分支并递归初始化子模块
git clone -b <分支名> --recurse-submodules <仓库地址>
```

如果已经用普通的 `git clone` 克隆了仓库，但子模块目录为空，进入主仓库根目录执行以下命令，无需重新克隆。

```bash
# 初始化并递归更新子模块
git submodule update --init --recursive

# 查看各级子模块的提交和路径
git submodule status --recursive
```

主仓库记录了每个子模块要使用的具体提交。执行 `git pull` 或切换分支后，可再次运行 `git submodule update --init --recursive`，让子模块与主仓库记录的版本一致。这个版本可能早于子模块远端分支的最新提交。

### 2.4 查看仓库状态

```bash
git status
```

---

## 3. 文件管理与提交

Git 的文件状态主要包括：

- Untracked：未跟踪文件
- Unmodified：未修改文件
- Modified：已修改文件
- Staged：已暂存文件

### 3.1 查看文件修改情况

```bash
# 查看工作区和暂存区状态
git status

# 查看工作区修改内容
git diff

# 查看暂存区修改内容
git diff --staged
```

### 3.2 添加文件到暂存区

```bash
# 添加指定文件
git add README.md

# 添加指定目录
git add src/

# 添加所有修改
git add .

# 添加所有变更，包括删除文件
git add -A
```

### 3.3 提交代码

```bash
# 提交暂存区内容
git commit -m "提交说明"

# 添加并提交已跟踪文件的修改
git commit -am "提交说明"
```

注意：`git commit -am` 不会自动添加新建的未跟踪文件。

### 3.4 修改最近一次提交

```bash
# 修改最近一次提交说明
git commit --amend -m "新的提交说明"

# 将当前暂存区内容合并到最近一次提交
git commit --amend --no-edit
```

注意：不要随意修改已经推送到公共远程分支的提交。

---

## 4. 查看提交历史

```bash
# 查看提交记录
git log

# 简洁显示
git log --oneline

# 显示分支合并关系
git log --oneline --graph --all

# 查看最近 N 次提交
git log -n 5

# 查看某个文件的提交历史
git log -- README.md

# 查看某次提交的具体修改
git show <commit_id>
```

---

## 5. 分支管理

分支用于并行开发不同功能，避免直接修改主分支。

### 5.1 查看分支

```bash
# 查看本地分支
git branch

# 查看所有分支（包括远程）
git branch -a

# 查看远程分支
git branch -r
```

### 5.2 创建分支

```bash
# 创建新分支
git branch dev

# 创建并切换到新分支
git switch -c dev
```

### 5.3 切换分支

```bash
# 切换到指定分支
git switch main

# 旧版本 Git 的写法
git checkout main
```

### 5.4 合并分支

```bash
# 切换到目标分支
git switch main

# 将 dev 分支合并到 main
git merge dev
```

### 5.5 删除分支

```bash
# 删除本地分支
git branch -d dev

# 强制删除本地分支
git branch -D dev

# 删除远程分支
git push origin --delete dev
```

---

## 6. 远程仓库操作

远程仓库通常使用 GitHub、GitLab 等平台。

### 6.1 查看远程仓库

```bash
git remote -v
```

### 6.2 添加远程仓库

```bash
git remote add origin <仓库地址>
```

### 6.3 修改远程仓库地址

```bash
git remote set-url origin <新仓库地址>
```

### 6.4 推送代码

```bash
# 推送当前分支到远程仓库
git push origin main

# 首次推送并建立上游分支关联
git push -u origin main

# 后续直接推送
git push
```

### 6.5 拉取远程代码

```bash
# 获取远程更新并合并到当前分支
git pull

# 获取指定远程分支并合并
git pull origin main

# 仅获取远程更新，不自动合并
git fetch

# 获取指定远程仓库更新
git fetch origin
```

### 6.6 查看远程分支信息

```bash
git remote show origin
```

---

## 7. 版本回退与撤销操作

这部分需要特别注意：不同命令对工作区、暂存区和提交历史的影响不同。

### 7.1 撤销工作区修改

```bash
# 撤销指定文件的修改
git restore README.md

# 撤销所有工作区修改
git restore .
```

注意：上述操作会丢弃尚未暂存的修改。

### 7.2 撤销暂存区操作

```bash
# 将指定文件移出暂存区
git restore --staged README.md

# 将所有文件移出暂存区
git restore --staged .
```

注意：文件内容不会被删除，只是取消暂存。

### 7.3 回退提交

```bash
# 查看提交历史
git log --oneline

# 撤销最近一次提交，但保留修改在暂存区
git reset --soft HEAD~1

# 撤销最近一次提交，保留修改在工作区
git reset --mixed HEAD~1

# 撤销最近一次提交，同时丢弃修改
git reset --hard HEAD~1
```

其中：

- `--soft`：保留工作区和暂存区修改。
- `--mixed`：保留工作区修改，清空暂存区（默认模式）。
- `--hard`：同时重置工作区和暂存区，可能造成数据丢失。

### 7.4 撤销已经提交的修改

```bash
# 生成一个新的提交，用于反向撤销指定提交
git revert <commit_id>
```

与 `reset` 不同，`revert` 不会删除原来的提交历史，更适合已经推送到远程仓库的提交。

---

## 8. 暂存工作区修改

当需要临时切换分支，但又不想提交当前修改时，可以使用 stash。

### 8.1 保存当前修改

```bash
# 暂存当前修改
git stash

# 暂存修改并附带说明
git stash push -m "暂存说明"

# 包含未跟踪文件
git stash -u
```

### 8.2 查看暂存记录

```bash
git stash list
```

### 8.3 恢复暂存内容

```bash
# 恢复最近一次暂存，保留 stash 记录
git stash apply

# 恢复最近一次暂存，并删除 stash 记录
git stash pop

# 恢复指定暂存记录
git stash apply stash@{0}
```

### 8.4 删除暂存记录

```bash
# 删除指定记录
git stash drop stash@{0}

# 清空所有暂存记录
git stash clear
```

---

## 9. Git 冲突处理

多人协作或合并分支时，可能出现代码冲突。

### 9.1 查看冲突文件

```bash
git status
```

### 9.2 冲突文件示例

```text
<<<<<<< HEAD
当前分支的代码
=======
合并进来的代码
>>>>>>> dev
```

含义：

- `<<<<<<< HEAD`：当前分支的内容。
- `=======`：冲突分隔符。
- `>>>>>>> dev`：待合并分支的内容。

### 9.3 解决冲突

1. 打开冲突文件。
2. 根据实际需求保留正确代码。
3. 删除冲突标记。
4. 将解决后的文件添加到暂存区。
5. 完成合并提交。

```bash
git add <冲突文件>
git commit
```

如果冲突发生在 `git pull` 的合并过程中，完成提交即可。

如果需要放弃本次合并：

```bash
git merge --abort
```

---

## 10. 标签管理

标签通常用于标记软件版本。

### 10.1 创建标签

```bash
# 创建轻量标签
git tag v1.0

# 创建附注标签
git tag -a v1.0 -m "版本 1.0"
```

### 10.2 查看标签

```bash
git tag
```

### 10.3 推送标签

```bash
# 推送指定标签
git push origin v1.0

# 推送所有标签
git push origin --tags
```

### 10.4 删除标签

```bash
# 删除本地标签
git tag -d v1.0

# 删除远程标签
git push origin --delete v1.0
```

---

## 11. .gitignore 文件

`.gitignore` 用于指定不需要 Git 跟踪的文件。

在项目根目录创建：

```bash
touch .gitignore
```

常用配置示例：

```gitignore
# 编译文件
*.o
*.a
*.so

# 可执行文件
*.exe

# 日志文件
*.log

# 临时文件
*.tmp
*.swp

# Python 缓存
__pycache__/
*.pyc

# VS Code 配置（根据项目需求决定是否忽略）
.vscode/

# 系统文件
.DS_Store
Thumbs.db

# 编译输出目录
build/
dist/

# 本地环境配置
.env
```

注意：

- `.gitignore` 只对尚未被 Git 跟踪的文件生效。
- 如果文件已经被跟踪，需要先执行：

```bash
git rm --cached <文件名>
```

---

## 12. 常用操作工作流

### 12.1 日常开发工作流

```bash
# 1. 查看当前状态
git status

# 2. 拉取远程最新代码
git pull

# 3. 修改代码

# 4. 添加修改文件
git add .

# 5. 提交代码
git commit -m "Update feature"

# 6. 推送到远程仓库
git push
```

### 12.2 新功能开发工作流

```bash
# 1. 更新主分支
git switch main
git pull origin main

# 2. 创建新分支
git switch -c feature/new-feature

# 3. 修改代码并提交
git add .
git commit -m "Add new feature"

# 4. 推送新分支
git push -u origin feature/new-feature

# 5. 在 GitHub/GitLab 上创建 Pull Request 或 Merge Request

# 6. 审核通过后合并到主分支
```

### 12.3 多台机器同步工作流

例如：Windows 本地电脑和 Linux 服务器共同维护一个 GitHub 仓库。

**Windows 本地：**

```bash
# 拉取最新代码
git pull

# 修改文件
# ...

# 提交并推送
git add .
git commit -m "Update notes"
git push
```

**Linux 服务器：**

```bash
# 获取本地推送的最新代码
git pull

# 修改文件
# ...

# 提交并推送
git add .
git commit -m "Update notes from server"
git push
```

建议：每次开始工作前先 `git pull`，结束工作后执行 `git push`，避免多台机器之间的版本不一致。

---

## 13. 高频命令速查表

| 命令 | 作用 |
|---|---|
| `git init` | 初始化仓库 |
| `git clone` | 克隆仓库 |
| `git clone --recurse-submodules` | 克隆仓库及所有嵌套子模块 |
| `git submodule update --init --recursive` | 初始化并递归更新子模块到主仓库记录的版本 |
| `git submodule status --recursive` | 查看各级子模块的提交和路径 |
| `git status` | 查看仓库状态 |
| `git add .` | 添加修改到暂存区 |
| `git commit -m` | 提交修改 |
| `git log --oneline` | 查看提交历史 |
| `git diff` | 查看工作区修改 |
| `git branch` | 查看本地分支 |
| `git switch` | 切换分支 |
| `git switch -c` | 创建并切换分支 |
| `git merge` | 合并分支 |
| `git branch -d` | 删除本地分支 |
| `git remote -v` | 查看远程仓库 |
| `git push` | 推送代码 |
| `git pull` | 拉取并合并代码 |
| `git fetch` | 获取远程更新 |
| `git restore` | 撤销工作区修改 |
| `git reset` | 重置提交或暂存状态 |
| `git revert` | 反向撤销提交 |
| `git stash` | 暂存当前修改 |
| `git stash pop` | 恢复暂存修改 |
| `git tag` | 管理版本标签 |

---

## 14. 学习建议

对于日常开发和科研代码管理，建议优先熟练掌握以下命令：

**第一阶段：基础操作**

- `git init`
- `git clone`
- `git status`
- `git add`
- `git commit`
- `git log`

**第二阶段：远程仓库**

- `git remote`
- `git push`
- `git pull`
- `git fetch`

**第三阶段：分支管理**

- `git branch`
- `git switch`
- `git merge`

**第四阶段：进阶操作**

- `git restore`
- `git reset`
- `git revert`
- `git stash`
- `.gitignore`

