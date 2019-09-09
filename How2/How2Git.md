

## What is Git

I know you get in touch with Git from Github, before it, you should know Git first. 

- **A document management tool**

Solve document version problems. You needn't contorl version by named your document, or make a list of it. Git helps you do that, every time you change the doc and save it, git will git this version of doc a special serial number. This number will help you find any version.

- A folder with git named local repository

`$ cd folder_name`

When you do that, means you use Command Line to tell you computer, come in to a folder, you want to do something in this folder, like add or delete documents. 

`$ git init`

When you do that in you command line, you use git to control this folder, a folder with git has a special name-- repository.

`$ git add .`

After any change you do in ~~repository~~ workspace, you should do that to tell git you made change. 

`$ git commit -m 'note of what you have changed'`

Tell git what you have changed, it's a note, git will connect your note to the special version number. 

`$ git log`

Ask git to give you version list. You can see all version number with notes(you just add it.)

![git流程图](http://www.ruanyifeng.com/blogimg/asset/2015/bg2015120901.png)

## Cloud backup your doc and version by Github

Local repository is easy be damaged by physical problems. Put all doc and version is a safe way.More important, you can cooperate with fellows for work on line.

The basic function of Github is a cloud backup space based by Git. It's quiet easy to use. 

- build a remote repository
	- click button on you Github: you Github profile - repository - new repository 
	- named this repository as you local folder(local repository)
- connect remote repository to local repository
	+ after you build a remote repository in Github, it will give you command, like: git remote add http://github .........git
	+ copy that command and paste it to your terminal
		* notice: you are still in this folder (cd folder\_name)
		* `$ git remote add http://github......git`
	+ check weather you have connect the local to remote
	`$ git remote -v`
	+ push you local version to remote at first time
	`$ git push origin master`
		* master is main branch, we will talk about branch later. 
- if terminal don't say fatal or wrong, you are good. 
	  
## Keep good communication with remote repository

`$ cd floder`

go in to you repository

`$ git status`

check your repository status, have you told all the changes to git? if not, git will tell you to git add . and git commit.

`$ git pl`

get version and data from remote repository, don't worry it will cover your local data, they will be merged. 

do this first, be sure you have the news with other fellows. They may push sth in to the same repository, which you should know.

`$ git add .`

`$ git commit -m ''` 

`$ git push`

push you local data to remote.

`$ git status`

check it again.

## Relevance
- [Git](https://git-scm.com/video/what-is-version-control)
- [Git教程 - 廖雪峰的官方网站](https://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000)
- [Git 学习总结 | linfeng365](http://linfeng365.com/notes/About-Git.html)  
- [Zoom.Quiet: GitQ: GitHub 入味儿](http://gitbook.cn/gitchat/column/59c1e37c987dbf24338e7df3)
- [42h [TASK]版本仓库中应该放什么文件? · Issue #9 · DebugUself/du4proto](https://github.com/DebugUself/du4proto/issues/9#issuecomment-393955325)  

  

## Addition way
- [开始 Git 教程初稿, 请大家指正](https://github.com/DebugUself/du4proto/issues/172)  

## Changelog
linfeng365 2018-06-04 添加 [Zoom.Quiet: GitQ: GitHub 入味儿](http://gitbook.cn/gitchat/column/59c1e37c987dbf24338e7df3)  
linfeng365 2018-06-02 添加 [issue #9](https://github.com/DebugUself/du4proto/issues/9#issuecomment-393955325)   
linfeng365 2018-05-24 添加`流程图`. 增加个人 Git 学习总结. 修改"repository" 为 " ~~repository~~ workspace"  
liguanghe 2017-07-30 二稿及上传 wiki 25 min  
liguanghe 2017-07-30 初稿 80 min  

