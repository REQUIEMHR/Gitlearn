# GIT 个人学习记录

## Git安装
- 下载地址：https://git-scm.com/downloads
- 安装：一路下一步，安装完成后，在开始菜单中找到Git Bash，打开后，输入`git --version`，如果出现版本号，说明安装成功。

## Git配置
- 配置用户名：`git config --global user.name "Your Name"`
- 配置邮箱：`git config --global user.email "youremail@example.com"`
- 查看配置：`git config --list`

## Git命令
- 初始化仓库：`git init`

## 文件添加到版本库
- 添加文件到暂存区：`git add <file>`
- 也可以使用：`git add .` 添加所有文件到暂存区
- 提交文件到版本库：`git commit -m "commit message"`
- 掌握工作区状态：`git status`
- 查看修改内容：`git diff <file>`

## 版本回退
- 查看提交历史：`git log`
- 回退到上一个版本：`git reset --hard HEAD^`
- 回退到指定版本：`git reset --hard commit_id`
- 查看命令历史：`git reflog`

- 丢弃工作区的修改：`git checkout -- <file>`（让文件回到最近一次 git add 或 git commit 的状态）
- 丢弃暂存区的修改：`git reset HEAD <file>`（让文件回到最近一次 git commit 的状态）

## 远程仓库
- 配置SSHKEY：`ssh-keygen -t rsa -C "youremail@example.com"`
- 添加远程仓库：`git remote add origin git@github.com:username/repo.git`
- 推送本地仓库到远程仓库：`git push -u origin master`

### 可能出现的问题
- Could not open a connection to your authentication agent.
    启动SSH代理:`eval "$(ssh-agent -s)"`
    添加SSH密钥:`ssh-add ~/.ssh/id_rsa`
    使用ssh-agent bash命令:`ssh-agant bash`

- ssh: connect to host github.com port 22: Connection refused.  
问题说明：22号端口可能被防火墙屏蔽了，可以尝试链接443号端口。  
$ vim ~/.ssh/config
添加以下内容：
```
Host github.com
  Hostname ssh.github.com
  Port 443
```
$ ssh -T git@github.com
Hi username! You've successfully authenticated, but GitHub does not provide shell access.

### 删除仓库
- 先查看仓库信息：`git remote -v`
- 根据名字删除：`git remote remove origin`

### 克隆远程仓库
- 克隆远程仓库：`git clone git@github.com:username/repo.git`

## 分支管理
- 创建并切换分支：`git checkout -b dev`
- 查看当前分支：`git branch`
- 切换分支：`git checkout master`
- 合并分支：`git merge dev`
- 删除分支：`git branch -d dev`
- 强制删除分支：`git branch -D dev`

### 最新版本中：
- 创建并切换分支：`git switch -c dev`
- 切换分支：`git switch master`

### 冲突解决：
- 合并分支时，如果两个分支都有修改，会提示冲突，需要手动解决冲突，然后提交。
- 解决冲突后，使用`git add <file>`和`git commit -m "commit message"`提交。

### BUG分支处理：
- 保存工作现场：`git stash`
- 切换到需要修复BUG的分支：`git checkout master`
- 创建临时分支：`git checkout -b issue-101`
- 修复BUG后，切换回master分支：`git checkout master`
- 合并临时分支：`git merge issue-101`
- 切换回dev分支：`git checkout dev`
- 恢复工作现场：`git stash pop`
- 复制特定提交到当前分支：`git cherry-pick <commit_id>`

### 多人协作
- 查看远程库信息：`git remote -v`
- 推送分支：`git push origin dev`
- 抓取分支：`git pull origin dev`
- 如果`git pull`提示“no tracking information”，则说明本地分支和远程分支的链接关系没有创建，用命令`git branch --set-upstream-to=origin/<branch> dev`。
- 之后pull下来修改冲突再push。

## 标签管理
- 查看标签：`git tag`
- 创建标签：`git tag v1.0`
- 删除标签：`git tag -d v1.0`
- 推送标签：`git push origin v1.0`
- 一次推送所有标签：`git push origin --tags`
- 本地删除后，远程删除标签：`git push origin :refs/tags/v1.0`
- 给指定commit打标签：`git tag v0.9 <commit_id>`
- 创建带有标签的描述信息：`git tag -a v0.1 -m "version 0.1 released" 1094adb`

## 忽略文件
- 在项目根目录下创建`.gitignore`文件，添加需要忽略的文件或文件夹。
- 对于单个不想被忽视的文件：`!filename`
  
## Git别名

| 命令 | 简写 | 说明|
| --- | --- | --- |
| git status | s | 查看工作区状态 |
| git add | a | 添加文件到暂存区 |
| git add . | aa | 添加所有修改/新增文件到暂存区 |
| git add -p | ap | 交互式添加文件片段 |
| git commit | c | 提交暂存区文件 |
| git commit -m | cm | 直接带提交信息的提交 |
| git commit --amend | ca | 追加提交 |
| git commit --amend -m | cam | 追加提交并直接指定信息 |
| git checkout | co | 切换分支/恢复文件 |
| git checkout -b | cob | 新建并切换到分支 |
| git branch | br | 查看所有分支 |
| git branch -a | bra | 查看所有分支（含远程分支） |
| git branch -d | bd | 删除本地分支（需先合并） |
| git branch -D | bdd | 强制删除本地分支（无需合并） |
| git push origin --delete | bdr | 删除远程分支 |
| git merge | mg | 合并分支 |
| git merge --squash | mgs | 压缩合并 |
| git pull | pl | 拉取远程分支代码 |
| git pull --rebase | plr | 变基拉取 |
| git push | ps | 推送本地分支到远程 |
| git push -u | psu | 推送本地分支并关联远程 |
| git log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit | lg | 图形化日志（含分支线、提交人、时间） |
| git log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --all | lga | 图形化日志（显示所有分支） |
| git log --oneline --decorate --graph | ll | 简洁日志（单行显示，含分支标记） |
| git log --oneline --decorate --graph --all | lla | 简洁日志（显示所有分支） |
| git stash | st | 保存工作现场 |
| git cherry-pick | cp | 复制特定提交到当前分支 |
| git remote -v | rv | 查看远程库信息 |
| git push origin --tags | pt | 一次推送所有标签 |
| git push origin :refs/tags/v1.0 | pd | 本地删除后，远程删除标签 |
| git tag -a v0.1 -m "version 0.1 released" 1094adb | ta | 创建带有标签的描述信息 |
| git tag -a v0.1 -m "version 0.1 released" | tam | 创建带有标签的描述信息（替代 git tag -a v0.1 -m "version 0.1 released" 1094adb） |
| git tag -d v0.1 | td | 删除标签 |
| git tag -d v0.1 | tdm | 删除标签（替代 git tag -d v0.1） |
| git tag | t | 查看标签 |
| git tag v1.0 | tg | 创建标签 |
| git tag v1.0 | tgm | 创建标签（替代 git tag v1.0） |
| git push origin v1.0 | tp | 推送标签 |
| git push origin v1.0 | tpm | 推送标签（替代 git push origin v1.0） |
| git push origin --delete v1.0 | tpd | 本地删除后，远程删除标签 |
| git push origin --delete v1.0 | tpdm | 本地删除后，远程删除标签（替代 git push origin --delete v1.0） |
| git stash pop | sp | 恢复工作现场 |
| git stash pop | spm | 恢复工作现场（替代 git stash pop） |

