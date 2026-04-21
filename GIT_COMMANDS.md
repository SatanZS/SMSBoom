# 常用 Git 命令整理

本文档整理了日常开发中常用的 Git 命令，按使用场景分类，方便查阅。

---

## 目录

- [一、配置与初始化](#一配置与初始化)
- [二、仓库创建与克隆](#二仓库创建与克隆)
- [三、基础工作流（增删改查）](#三基础工作流增删改查)
- [四、分支管理](#四分支管理)
- [五、远程仓库](#五远程仓库)
- [六、合并与变基](#六合并与变基)
- [七、查看历史与差异](#七查看历史与差异)
- [八、撤销与回滚](#八撤销与回滚)
- [九、储藏（Stash）](#九储藏stash)
- [十、标签（Tag）](#十标签tag)
- [十一、子模块（Submodule）](#十一子模块submodule)
- [十二、实用技巧与高级命令](#十二实用技巧与高级命令)
- [十三、常见问题速查](#十三常见问题速查)

---

## 一、配置与初始化

```bash
# 查看所有配置
git config --list

# 配置用户名与邮箱（全局）
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# 仅对当前仓库配置
git config user.name "Your Name"
git config user.email "you@example.com"

# 设置默认编辑器
git config --global core.editor "vim"

# 彩色输出
git config --global color.ui auto

# 设置命令别名，比如 git st == git status
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.lg "log --oneline --graph --decorate --all"

# 配置换行符（Windows 建议 true，Linux/Mac 建议 input）
git config --global core.autocrlf input
```

---

## 二、仓库创建与克隆

```bash
# 在当前目录初始化新仓库
git init

# 初始化为裸仓库（常用于服务端）
git init --bare

# 克隆远程仓库
git clone <url>

# 克隆并指定本地目录名
git clone <url> my-project

# 只克隆指定分支
git clone -b <branch> --single-branch <url>

# 浅克隆（仅最近 N 次提交，加快速度）
git clone --depth=1 <url>
```

---

## 三、基础工作流（增删改查）

```bash
# 查看当前状态
git status
git status -s          # 简短输出

# 添加文件到暂存区
git add <file>
git add .              # 添加所有改动（含新文件）
git add -u             # 仅添加已追踪文件的改动
git add -p             # 交互式选择要添加的块

# 从暂存区移除（保留工作区改动）
git restore --staged <file>
git reset HEAD <file>  # 旧写法

# 删除文件
git rm <file>          # 从工作区和暂存区删除
git rm --cached <file> # 仅从 Git 管理中移除，保留本地文件

# 移动/重命名
git mv old.txt new.txt

# 提交
git commit -m "提交信息"
git commit -am "信息"              # 跳过 add，仅对已追踪文件有效
git commit --amend                 # 修改最近一次提交（信息或内容）
git commit --amend --no-edit       # 修改内容但保留原提交信息
```

---

## 四、分支管理

```bash
# 查看分支
git branch             # 本地分支
git branch -r          # 远程分支
git branch -a          # 所有分支
git branch -vv         # 查看分支与上游的关系

# 创建分支
git branch <name>
git checkout -b <name>            # 创建并切换
git switch -c <name>              # 新命令，推荐

# 切换分支
git checkout <name>
git switch <name>                 # 新命令，推荐

# 基于某次提交/远程分支创建
git checkout -b feature origin/feature
git switch -c feature origin/feature

# 删除分支
git branch -d <name>              # 安全删除（已合并）
git branch -D <name>              # 强制删除
git push origin --delete <name>   # 删除远程分支

# 重命名分支
git branch -m old new             # 重命名本地
git branch -m new                 # 重命名当前分支

# 设置上游分支
git branch --set-upstream-to=origin/main main
git push -u origin <branch>       # 推送并关联上游
```

---

## 五、远程仓库

```bash
# 查看远程
git remote -v
git remote show origin

# 添加/删除/修改远程
git remote add origin <url>
git remote remove origin
git remote set-url origin <new-url>
git remote rename old new

# 拉取 / 推送
git fetch origin                  # 只拉取，不合并
git fetch --all --prune           # 拉取所有，清理已删除的远程分支
git pull                          # = fetch + merge
git pull --rebase                 # = fetch + rebase，推荐
git push                          # 推送当前分支
git push -u origin <branch>       # 首次推送并关联
git push origin <branch>
git push --tags                   # 推送标签
git push --force-with-lease       # 安全的强制推送（推荐代替 --force）
```

---

## 六、合并与变基

```bash
# 合并分支（将 feature 合并到当前分支）
git merge feature
git merge --no-ff feature         # 保留合并提交
git merge --squash feature        # 压缩为一个提交

# 变基（使历史线性）
git rebase main                   # 把当前分支基于 main 重新应用
git rebase -i HEAD~3              # 交互式变基，整理最近 3 次提交
git rebase --continue             # 解决冲突后继续
git rebase --abort                # 取消变基

# 摘取提交
git cherry-pick <commit>          # 将某个提交应用到当前分支
git cherry-pick A..B              # 应用 A（不含）到 B 区间的提交

# 解决冲突后
git add <conflicted-file>
git commit                        # 合并时
git rebase --continue             # 变基时
```

---

## 七、查看历史与差异

```bash
# 查看提交历史
git log
git log --oneline                            # 每条一行
git log --graph --oneline --decorate --all   # 图形化分支历史
git log -p <file>                            # 显示每次提交的改动
git log --author="name"
git log --since="2 weeks ago" --until="yesterday"
git log --grep="关键字"
git log -S"代码片段"                         # 搜索引入/删除某段代码的提交

# 查看改动
git diff                    # 工作区 vs 暂存区
git diff --staged           # 暂存区 vs 最近提交
git diff HEAD               # 工作区 vs 最近提交
git diff branch1 branch2    # 两分支差异
git diff <commit1> <commit2>

# 查看某文件的每一行是谁改的
git blame <file>

# 查看某次提交
git show <commit>
git show <commit> -- <file>

# 查看某文件的历史
git log --follow -p -- <file>
```

---

## 八、撤销与回滚

```bash
# 撤销工作区的改动（还原到最近提交）
git restore <file>
git checkout -- <file>            # 旧写法

# 取消暂存（保留工作区改动）
git restore --staged <file>
git reset HEAD <file>

# 回退提交
git reset --soft HEAD~1           # 撤销提交，改动保留在暂存区
git reset --mixed HEAD~1          # 默认，撤销提交与暂存，改动保留在工作区
git reset --hard HEAD~1           # 彻底回退，丢弃改动（危险）

# 回到远程分支的状态
git fetch origin
git reset --hard origin/main

# 反向提交（推荐用于已推送的提交）
git revert <commit>

# 找回"丢失"的提交
git reflog                        # 查看所有 HEAD 变动
git reset --hard HEAD@{2}         # 回到 reflog 中的某个状态
```

---

## 九、储藏（Stash）

```bash
git stash                         # 暂存当前改动
git stash push -m "说明"          # 带说明的 stash
git stash -u                      # 包括未追踪文件
git stash list                    # 查看 stash 列表
git stash show -p stash@{0}       # 查看 stash 的详细 diff
git stash pop                     # 应用最新 stash 并删除
git stash apply stash@{0}         # 应用但不删除
git stash drop stash@{0}          # 删除指定 stash
git stash clear                   # 清空所有 stash
```

---

## 十、标签（Tag）

```bash
git tag                           # 列出所有标签
git tag v1.0                      # 创建轻量标签
git tag -a v1.0 -m "发布 v1.0"     # 创建带注释的标签
git tag -a v1.0 <commit>          # 给指定提交打标签
git show v1.0                     # 查看标签信息

git push origin v1.0              # 推送单个标签
git push origin --tags            # 推送所有标签
git tag -d v1.0                   # 删除本地标签
git push origin :refs/tags/v1.0   # 删除远程标签
git push origin --delete v1.0     # 等价写法
```

---

## 十一、子模块（Submodule）

```bash
# 添加子模块
git submodule add <url> path/to/module

# 克隆含子模块的仓库
git clone --recurse-submodules <url>

# 对已克隆的仓库初始化/更新子模块
git submodule update --init --recursive

# 拉取子模块最新内容
git submodule update --remote --merge

# 删除子模块
git submodule deinit -f path/to/module
git rm -f path/to/module
rm -rf .git/modules/path/to/module
```

---

## 十二、实用技巧与高级命令

```bash
# 二分查找引入 bug 的提交
git bisect start
git bisect bad                    # 当前有问题
git bisect good <commit>          # 已知正常的版本
# Git 会自动切换，测试后标记 good 或 bad，直到找到首个出问题的提交
git bisect reset

# 清理未追踪文件
git clean -n                      # 预览将被删除的文件
git clean -f                      # 删除未追踪文件
git clean -fd                     # 删除未追踪的文件和目录
git clean -fx                     # 同时删除 .gitignore 中的文件

# 归档
git archive --format=zip --output=latest.zip HEAD

# 仓库瘦身 / GC
git gc
git gc --aggressive --prune=now

# 查看仓库体积
git count-objects -vH

# 只导出改动的文件列表
git diff --name-only <commit1> <commit2>

# 格式化补丁
git format-patch -1 <commit>      # 生成最近 1 次提交的 patch
git am < patch.patch              # 应用 patch
```

---

## 十三、常见问题速查

### 1. 写错提交信息想修改

```bash
git commit --amend -m "新的提交信息"
# 若已推送，需要强制推送（谨慎）
git push --force-with-lease
```

### 2. 提交到了错误的分支

```bash
git reset --soft HEAD~1           # 撤销提交，保留改动
git stash                         # 暂存改动
git switch <正确分支>
git stash pop
git commit -m "..."
```

### 3. 误删了本地分支

```bash
git reflog                        # 找到分支最后指向的 commit
git checkout -b <branch> <commit>
```

### 4. 想把最近几次提交合并成一个

```bash
git rebase -i HEAD~3
# 将除第一个外的 pick 改为 squash 或 s
```

### 5. 拉取时出现冲突

```bash
git pull --rebase
# 解决冲突后
git add <file>
git rebase --continue
```

### 6. 撤销已经推送到远程的提交

```bash
# 推荐：反向提交，不改变历史
git revert <commit>
git push

# 不推荐：重写历史（协作分支慎用）
git reset --hard <commit>
git push --force-with-lease
```

### 7. 忽略已被追踪的文件

```bash
# 在 .gitignore 中添加规则后执行
git rm -r --cached <file-or-dir>
git commit -m "停止追踪 <file>"
```

---

## 附：推荐别名配置

把以下内容加入 `~/.gitconfig` 的 `[alias]` 段，可显著提升效率：

```ini
[alias]
    st = status -sb
    co = checkout
    sw = switch
    br = branch
    ci = commit
    cm = commit -m
    ca = commit --amend
    cane = commit --amend --no-edit
    unstage = restore --staged
    last = log -1 HEAD
    lg = log --graph --oneline --decorate --all
    ll = log --pretty=format:'%C(yellow)%h%Creset %C(cyan)%an%Creset %s %C(green)(%cr)%Creset' --graph
    d = diff
    ds = diff --staged
    pf = push --force-with-lease
    undo = reset --soft HEAD~1
```

---

> 提示：`git help <command>` 或 `git <command> --help` 可查看官方详尽说明。
