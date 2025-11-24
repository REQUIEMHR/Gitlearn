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


