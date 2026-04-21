# 常用 Git 命令整理

## 目录

- [配置](#配置)
- [仓库操作](#仓库操作)
- [文件操作](#文件操作)
- [分支管理](#分支管理)
- [远程仓库](#远程仓库)
- [查看信息](#查看信息)
- [标签管理](#标签管理)
- [撤销与回退](#撤销与回退)
- [暂存操作](#暂存操作)
- [合并与变基](#合并与变基)
- [Cherry-pick](#cherry-pick)
- [子模块](#子模块)
- [其他实用命令](#其他实用命令)

---

## 配置

```bash
# 设置全局用户名
git config --global user.name "你的名字"

# 设置全局邮箱
git config --global user.email "you@example.com"

# 设置当前仓库的用户名和邮箱
git config user.name "你的名字"
git config user.email "you@example.com"

# 查看所有配置
git config --list

# 设置默认编辑器
git config --global core.editor vim

# 设置命令别名
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status
git config --global alias.lg "log --oneline --graph --all"

# 开启颜色显示
git config --global color.ui true

# 设置默认分支名称
git config --global init.defaultBranch main
```

## 仓库操作

```bash
# 初始化新仓库
git init

# 克隆远程仓库
git clone <仓库地址>

# 克隆指定分支
git clone -b <分支名> <仓库地址>

# 浅克隆（只获取最近一次提交，节省时间和空间）
git clone --depth 1 <仓库地址>
```

## 文件操作

```bash
# 添加指定文件到暂存区
git add <文件名>

# 添加所有修改文件到暂存区
git add .

# 添加所有被跟踪文件的修改到暂存区
git add -u

# 交互式选择要暂存的内容
git add -p

# 提交暂存区到仓库
git commit -m "提交说明"

# 追加到上一次提交（不修改提交信息）
git commit --amend --no-edit

# 修改上一次提交的信息
git commit --amend -m "新的提交说明"

# 删除文件并记录到暂存区
git rm <文件名>

# 从暂存区移除但保留工作区文件
git rm --cached <文件名>

# 重命名/移动文件
git mv <原文件名> <新文件名>
```

## 分支管理

```bash
# 查看本地分支
git branch

# 查看所有分支（含远程）
git branch -a

# 查看远程分支
git branch -r

# 创建新分支
git branch <分支名>

# 切换分支
git checkout <分支名>
git switch <分支名>          # Git 2.23+ 推荐

# 创建并切换到新分支
git checkout -b <分支名>
git switch -c <分支名>       # Git 2.23+ 推荐

# 基于远程分支创建本地分支
git checkout -b <本地分支名> origin/<远程分支名>

# 删除本地分支
git branch -d <分支名>

# 强制删除本地分支
git branch -D <分支名>

# 删除远程分支
git push origin --delete <分支名>

# 重命名当前分支
git branch -m <新分支名>

# 查看各分支最后一次提交
git branch -v

# 查看已合并到当前分支的分支
git branch --merged

# 查看未合并到当前分支的分支
git branch --no-merged
```

## 远程仓库

```bash
# 查看远程仓库
git remote -v

# 添加远程仓库
git remote add <名称> <仓库地址>

# 修改远程仓库地址
git remote set-url <名称> <新地址>

# 删除远程仓库
git remote remove <名称>

# 重命名远程仓库
git remote rename <旧名称> <新名称>

# 拉取远程更新（不合并）
git fetch origin

# 拉取指定远程分支
git fetch origin <分支名>

# 拉取远程更新并合并
git pull origin <分支名>

# 拉取时使用变基而非合并
git pull --rebase origin <分支名>

# 推送到远程
git push origin <分支名>

# 推送并设置上游分支
git push -u origin <分支名>

# 强制推送（谨慎使用）
git push -f origin <分支名>

# 推送所有分支
git push origin --all

# 推送所有标签
git push origin --tags
```

## 查看信息

```bash
# 查看工作区状态
git status

# 查看简洁状态
git status -s

# 查看提交历史
git log

# 查看简洁提交历史
git log --oneline

# 图形化查看分支历史
git log --oneline --graph --all

# 查看指定文件的提交历史
git log -- <文件名>

# 查看指定文件每一行的修改历史
git blame <文件名>

# 查看工作区与暂存区差异
git diff

# 查看暂存区与最新提交差异
git diff --cached
git diff --staged

# 查看两个分支的差异
git diff <分支A> <分支B>

# 查看某次提交的内容
git show <commit_id>

# 查看某次提交的指定文件内容
git show <commit_id>:<文件名>

# 搜索提交信息
git log --grep="关键字"

# 搜索代码变更
git log -S "代码内容"

# 查看引用日志
git reflog
```

## 标签管理

```bash
# 查看所有标签
git tag

# 查看符合模式的标签
git tag -l "v1.*"

# 创建轻量标签
git tag <标签名>

# 创建附注标签
git tag -a <标签名> -m "标签说明"

# 给指定提交打标签
git tag -a <标签名> <commit_id> -m "标签说明"

# 查看标签信息
git show <标签名>

# 推送标签到远程
git push origin <标签名>

# 推送所有标签
git push origin --tags

# 删除本地标签
git tag -d <标签名>

# 删除远程标签
git push origin :refs/tags/<标签名>
```

## 撤销与回退

```bash
# 丢弃工作区的修改（恢复到暂存区或最近一次提交）
git checkout -- <文件名>
git restore <文件名>          # Git 2.23+ 推荐

# 取消暂存
git reset HEAD <文件名>
git restore --staged <文件名> # Git 2.23+ 推荐

# 回退到指定提交（保留工作区修改）
git reset --soft <commit_id>

# 回退到指定提交（保留工作区，清除暂存区）
git reset --mixed <commit_id>

# 回退到指定提交（丢弃所有修改，谨慎使用）
git reset --hard <commit_id>

# 回退到上一个提交
git reset --hard HEAD~1

# 撤销某次提交（生成新的提交来撤销）
git revert <commit_id>

# 撤销多个连续提交
git revert <older_commit_id>..<newer_commit_id>

# 清除未跟踪的文件
git clean -fd

# 清除前先预览
git clean -fd --dry-run
```

## 暂存操作

```bash
# 暂存当前修改
git stash

# 暂存并添加说明
git stash save "说明信息"
git stash push -m "说明信息"  # 推荐用法

# 查看暂存列表
git stash list

# 恢复最近的暂存并删除记录
git stash pop

# 恢复指定暂存并删除记录
git stash pop stash@{n}

# 恢复最近的暂存但保留记录
git stash apply

# 恢复指定的暂存
git stash apply stash@{n}

# 删除最近的暂存记录
git stash drop

# 删除指定的暂存记录
git stash drop stash@{n}

# 清除所有暂存记录
git stash clear

# 将暂存内容创建为新分支
git stash branch <分支名>
```

## 合并与变基

```bash
# 合并指定分支到当前分支
git merge <分支名>

# 合并时不使用 fast-forward（保留合并记录）
git merge --no-ff <分支名>

# 合并时压缩为一个提交
git merge --squash <分支名>

# 中止合并
git merge --abort

# 变基到指定分支
git rebase <分支名>

# 交互式变基（整理最近 n 次提交）
git rebase -i HEAD~n

# 中止变基
git rebase --abort

# 解决冲突后继续变基
git rebase --continue

# 跳过当前补丁
git rebase --skip
```

## Cherry-pick

```bash
# 将指定提交应用到当前分支
git cherry-pick <commit_id>

# 将多个提交应用到当前分支
git cherry-pick <commit_id_1> <commit_id_2>

# 应用一个范围内的提交
git cherry-pick <start_commit_id>..<end_commit_id>

# Cherry-pick 后不自动提交
git cherry-pick <commit_id> --no-commit

# 中止 cherry-pick
git cherry-pick --abort
```

## 子模块

```bash
# 添加子模块
git submodule add <仓库地址> <路径>

# 初始化子模块
git submodule init

# 更新子模块
git submodule update

# 初始化并更新子模块
git submodule update --init --recursive

# 克隆时同时拉取子模块
git clone --recurse-submodules <仓库地址>

# 查看子模块状态
git submodule status
```

## 其他实用命令

```bash
# 使用二分查找定位引入 bug 的提交
git bisect start
git bisect bad              # 标记当前为有问题的版本
git bisect good <commit_id> # 标记某个正常的版本
git bisect reset            # 结束查找

# 生成可发布的压缩包
git archive --format=zip --output=output.zip HEAD

# 统计代码行数变化
git diff --stat <commit_id_1> <commit_id_2>

# 统计每个贡献者的提交次数
git shortlog -sn

# 查看某个文件的所有历史版本
git log --follow -p <文件名>

# 将工作区打补丁
git diff > patch.diff
git apply patch.diff

# 格式化补丁
git format-patch -n <commit_id>
git am <patch_file>

# 垃圾回收（优化仓库）
git gc

# 检查仓库完整性
git fsck
```
