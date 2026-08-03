---
title: "git回退到某个版本并提交到远程仓库_git回退到指定版本并提交-CSDN博客"
source: "https://blog.csdn.net/young_Emily/article/details/78299398"
created: 2026-01-20
description: "当发现最新提交的代码不如预期时，可以通过git回退到先前版本。首先备份，然后使用git回退命令返回上一版本。接着，由于直接提交会被拒绝，需要创建新的分支temp，将回退后的代码提交到temp分支。删除master分支，新建并切换到新的master分支，最后将temp分支的代码合并到master并推送到远程仓库。"
tags:
  - "#git"
---
#### 1\. 前言

　　　有些时候我们提交的远程代码（最新的代码）也许还不如上次写的好，于是我们就想回退到以前的版本。那么怎么回退呢  
　　　对了，回退之前还是先备份下。。

#### 2\. 版本回退

```
git log //查看提交的历史
git log --pretty=oneline　//如果嫌上面的输出信息过多可以使用这条（只输出版本号）
git reset --hard HEAD^ //回到上个版本，git reset --hard HEAD^^是上上个版本
```

好了现在你已经回到上个版本了

#### 3\. 提交到远程仓库

　　接下来如果你直接提交会发现提交不了, 说远端做了更改需要先pull一下, 如果pull那就又回到最新版本了，相当于没回退。  
　　思路：我们可以新建一个分支temp，然后把回退后的代码提交到temp分支上暂存，然后删除master主分支，新建一个master分支，提交现有代码到master上。

```
/*1.新建分支*/
git checkout -b temp              //新建分支并切换到temp分支
git push origin temp:temp         //将代码push到temp分支
/*2.删除主分支*/
git push origin --delete master   //删除远端主分支
git branch -d master              //删除本地主分支
/*3.新建主分支*/
git checkout -b master            //新建主分支并切换到主分支
git push origin master            //提交主分支
/*4.删除暂存分支*/
git branch -d temp
git push origin --delete temp
```

注意：在github下，操作（删除或重建分支）需要在github网页上切换当前分支，如你要删除master，就要将分支切换到建的temp分支上。（可以理解为自己不能删除自己）  
(项目主页->Settings即可看到)  
![](./_resources/git回退到某个版本并提交到远程仓库_git回退到指定版本并提交-CSDN博客/0c0fc10b6165ef366b353e5272733c6c_MD5.png)

#### 参考链接：

[廖雪峰的官方网站-git版本回退](https://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000/0013744142037508cf42e51debf49668810645e02887691000)  
[解决git提交敏感信息(回退git版本库到某一个commit)](http://blog.csdn.net/jackyechina/article/details/52538614)
