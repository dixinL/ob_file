---
title: "微信开发者工具自动修改project.config.json文件的解决方案_微信开发者工具切换分支-CSDN博客"
source: "https://blog.csdn.net/yours1998/article/details/129797547"
created: 2026-02-26
description: "文章讲述了在使用微信开发者工具时遇到的一个问题，即工具会无故修改project.config.json文件，导致无法正常切换Git分支。作者提出了一个解决方案，即使用gitadd命令将文件提交到暂存区，从而消除改动并允许顺利切换分支，同时对腾讯的开发者工具提出了批评。"
tags:
---
## [微信开发者工具](https://so.csdn.net/so/search?q=%E5%BE%AE%E4%BF%A1%E5%BC%80%E5%8F%91%E8%80%85%E5%B7%A5%E5%85%B7&spm=1001.2101.3001.7020)自动修改project.config.json文件的解决方案

> 每次打开微信开发者工具，都会自动修改project.config.json,实际上这个文件是没有任何修改的，这就是开发者工具自己抽风。

![](./_resources/微信开发者工具自动修改project.config.json文件的解决方案_微信开发者工具切换分支-CSDN博客/774daedec11256948d4c7f6d3e41f669_MD5.png)

> **当你想切换分支的时候，终端会告诉你工作区有改动，不让你切换分支。**

![](./_resources/微信开发者工具自动修改project.config.json文件的解决方案_微信开发者工具切换分支-CSDN博客/d47dd293ea229bc9a8ff467e6a7a00cf_MD5.png)  
你首先想到的肯定是撤回这个文件的改动。

但是你会高兴的发现：如果不关掉[开发者工具](https://so.csdn.net/so/search?q=%E5%BC%80%E5%8F%91%E8%80%85%E5%B7%A5%E5%85%B7&spm=1001.2101.3001.7020)，你无法撤回这个文件的改动（实际上没有改动），撤回后立即又会出现。这个单纯就是开发者工具抽风。  
![](./_resources/微信开发者工具自动修改project.config.json文件的解决方案_微信开发者工具切换分支-CSDN博客/a68fce8d116eb49ad97c9f128921bb18_MD5.png)

用git stash命令储藏起来也是不行，还是会重新出现。

以前的解决方案就是**把开发者工具关掉，把它撤回**。然后再[切换分支](https://so.csdn.net/so/search?q=%E5%88%87%E6%8D%A2%E5%88%86%E6%94%AF&spm=1001.2101.3001.7020)。这种太麻烦了。

**其实我们可以利用git的特性，用git add命令把这个文件提交到暂存区，git会检测到这个文件没有变化。就会消除掉。这时候工作区就是干净的了，不会重新出现。**

> 用git status 查看暂存区也是空的。没有这个文件的改动信息。

![](./_resources/微信开发者工具自动修改project.config.json文件的解决方案_微信开发者工具切换分支-CSDN博客/ee54f760a03749a4c056c1dd73284e87_MD5.png)

> 所以你要做的就是：**发现这个文件的改动，直接在终端执行git add . 或git add project.config.json**  
> ,然后它就被消灭了。 无需关掉开发者工具。

这时候你就可以自由切换分支了！

最后吐槽下腾讯：这么大公司出的工具这么难用！
