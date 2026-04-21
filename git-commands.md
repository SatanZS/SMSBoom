# 常用 Git 命令整理

## 一、仓库初始化与克隆

```bash
# 在当前目录初始化新仓库
git init

# 克隆远程仓库
git clone <url>

# 克隆并指定本地目录名
git clone <url> <dir>

# 浅克隆（只拉取最近 N 次提交记录）
git clone --depth=<N> <url>
```

---

## 二、配置

```bash
# 查看所有配置
git config --list

# 设置全局用户名和邮箱
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# 设置仅当前仓库的用户名和邮箱
git config user.name "Your Name"
git config user.email "you@example.com"

# 设置默认编辑器
git config --global core.editor vim

# 设置命令别名（例如 git st → git status）
git config --global alias.st status
```

---

## 三、文件状态与暂存区

```bash
# 查看工作区状态
git status

# 查看简洁状态
git status -s

# 将指定文件添加到暂存区
git add <file>

# 添加所有改动到暂存区
git add .

# 交互式选择添加
git add -p

# 从暂存区撤回文件（保留工作区修改）
git restore --staged <file>

# 丢弃工作区对文件的修改
git restore <file>

# 移除文件（同时从工作区删除）
git rm <file>

# 只从版本控制中移除，保留本地文件
git rm --cached <file>

# 重命名文件
git mv <old> <new>
```

---

## 四、提交

```bash
# 提交暂存区内容
git commit -m "提交说明"

# 跳过 add，直接提交所有已跟踪文件的修改
git commit -am "提交说明"

# 修改最后一次提交（不生成新提交，慎用于已推送的提交）
git commit --amend -m "新的提交说明"

# 提交时不触发 hooks
git commit --no-verify -m "提交说明"
```

---

## 五、分支管理

```bash
# 查看本地分支
git branch

# 查看所有分支（含远程）
git branch -a

# 创建新分支
git branch <branch>

# 切换分支
git checkout <branch>
git switch <branch>          # 推荐（Git 2.23+）

# 创建并切换到新分支
git checkout -b <branch>
git switch -c <branch>       # 推荐

# 基于远程分支创建本地分支并跟踪
git checkout -b <branch> origin/<branch>

# 重命名当前分支
git branch -m <new-name>

# 删除本地分支（已合并）
git branch -d <branch>

# 强制删除本地分支
git branch -D <branch>

# 删除远程分支
git push origin --delete <branch>
```

---

## 六、合并与变基

```bash
# 合并指定分支到当前分支
git merge <branch>

# 合并时禁用快进（保留合并记录）
git merge --no-ff <branch>

# 中止合并
git merge --abort

# 将当前分支变基到目标分支
git rebase <branch>

# 交互式变基（整理最近 N 次提交）
git rebase -i HEAD~<N>

# 中止变基
git rebase --abort

# 继续变基（解决冲突后）
git rebase --continue
```

---

## 七、远程仓库

```bash
# 查看远程仓库列表
git remote -v

# 添加远程仓库
git remote add origin <url>

# 修改远程仓库地址
git remote set-url origin <new-url>

# 删除远程仓库关联
git remote remove origin

# 拉取并合并远程分支
git pull origin <branch>

# 仅拉取不合并（fetch）
git fetch origin <branch>
git fetch --all              # 拉取所有远程

# 推送本地分支到远程
git push origin <branch>

# 设置上游并推送
git push -u origin <branch>

# 强制推送（慎用）
git push --force
git push --force-with-lease  # 更安全的强制推送
```

---

## 八、查看历史与差异

```bash
# 查看提交历史
git log

# 单行简洁格式
git log --oneline

# 图形化显示分支历史
git log --oneline --graph --all

# 查看某文件的修改历史
git log --follow <file>

# 查看工作区与暂存区的差异
git diff

# 查看暂存区与最新提交的差异
git diff --staged

# 比较两个分支或提交的差异
git diff <branch1> <branch2>
git diff <commit1> <commit2>

# 查看某次提交的改动内容
git show <commit>
```

---

## 九、撤销与回退

```bash
# 撤销暂存（保留工作区修改）
git reset HEAD <file>
git restore --staged <file>  # Git 2.23+

# 回退到指定提交（保留工作区改动）
git reset --soft <commit>

# 回退到指定提交（保留工作区但清空暂存区）
git reset --mixed <commit>

# 彻底回退（工作区也重置，谨慎！）
git reset --hard <commit>

# 回退到上一次提交（保留工作区）
git reset --soft HEAD~1

# 生成一个"撤销某次提交"的新提交（推荐用于已推送的分支）
git revert <commit>

# 丢弃工作区所有未跟踪文件
git clean -fd
```

---

## 十、暂存工作区（stash）

```bash
# 将当前工作区改动暂存
git stash

# 暂存并附带说明
git stash push -m "说明信息"

# 查看所有 stash
git stash list

# 恢复最近一次 stash（不删除记录）
git stash apply

# 恢复最近一次 stash 并删除记录
git stash pop

# 恢复指定 stash
git stash apply stash@{<N>}

# 删除指定 stash
git stash drop stash@{<N>}

# 清空所有 stash
git stash clear
```

---

## 十一、标签

```bash
# 查看所有标签
git tag

# 创建轻量标签
git tag <tagname>

# 创建附注标签
git tag -a <tagname> -m "标签说明"

# 给指定提交打标签
git tag -a <tagname> <commit>

# 推送标签到远程
git push origin <tagname>

# 推送所有标签
git push origin --tags

# 删除本地标签
git tag -d <tagname>

# 删除远程标签
git push origin --delete <tagname>

# 查看标签详细信息
git show <tagname>
```

---

## 十二、子模块（submodule）

```bash
# 添加子模块
git submodule add <url> <path>

# 初始化并更新子模块
git submodule update --init --recursive

# 更新所有子模块到最新
git submodule update --remote

# 删除子模块（需手动清理 .gitmodules 和 .git/config）
git submodule deinit <path>
git rm <path>
```

---

## 十三、实用技巧

```bash
# 查看某行代码最后是谁修改的
git blame <file>

# 二分查找引入 bug 的提交
git bisect start
git bisect bad          # 当前是有问题的
git bisect good <commit>

# 将另一个分支的某次提交应用到当前分支
git cherry-pick <commit>

# 搜索提交记录中包含关键词的提交
git log --all --grep="关键词"

# 搜索代码内容变更（某字符串何时被加入/删除）
git log -S "关键字符串"

# 查看引用日志（误操作后可恢复）
git reflog

# 从 reflog 恢复误删的分支或提交
git checkout -b <branch> <reflog-hash>
```

---

## 十四、.gitignore 常用规则

```
# 忽略某个文件
secret.txt

# 忽略某类文件
*.log
*.pyc

# 忽略某个目录
node_modules/
__pycache__/

# 不忽略某文件（例外）
!important.log

# 忽略根目录下的特定文件
/config.local.yaml
```

---

## 快速参考速查表

| 场景 | 命令 |
|---|---|
| 初始化仓库 | `git init` |
| 克隆仓库 | `git clone <url>` |
| 查看状态 | `git status` |
| 添加文件 | `git add .` |
| 提交 | `git commit -m "msg"` |
| 推送 | `git push origin <branch>` |
| 拉取更新 | `git pull origin <branch>` |
| 切换分支 | `git switch <branch>` |
| 新建并切换分支 | `git switch -c <branch>` |
| 合并分支 | `git merge <branch>` |
| 查看提交历史 | `git log --oneline --graph` |
| 临时保存改动 | `git stash` |
| 恢复临时改动 | `git stash pop` |
| 撤销最后一次提交 | `git reset --soft HEAD~1` |
| 丢弃工作区修改 | `git restore <file>` |
