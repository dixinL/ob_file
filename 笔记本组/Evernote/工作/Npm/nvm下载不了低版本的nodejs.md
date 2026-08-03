---
title: "nvm下载不了低版本的nodejs?"
source: "https://www.cnblogs.com/hmy-666/p/18782603"
published: 2025-03-20
created: 2026-03-05
description: "一、问题背景 最近需要开发老项目，安装老项目依赖，发现nvm安装旧版本的nodejs，老是会出错，出错截图如下： 二、解决方法： 我看到了掘金上面的一篇文章：https://juejin.cn/post/7435637774853193754 步骤1.打开官方网站：https://nodejs.or"
tags:
  - "clippings"
---
2025-03-20 10:51 阅读: 1116 评论: 1 推荐: 1

一、问题背景

最近需要开发老项目，安装老项目依赖，发现nvm安装旧版本的nodejs，老是会出错，出错截图如下：

![Clippings/_resources/nvm下载不了低版本的nodejs/167afacef2ac52d2077d8356246cc47f_MD5.png](./_resources/nvm下载不了低版本的nodejs/167afacef2ac52d2077d8356246cc47f_MD5.png)

二、解决方法：

我看到了掘金上面的一篇文章：https://juejin.cn/post/7435637774853193754

**步骤1.打开官方网站：https://nodejs.org/en/about/previous-releases，下载对应的release版本。**

![Clippings/_resources/nvm下载不了低版本的nodejs/20be4034d6c2f38b72c4faf3d07919d2_MD5.png](./_resources/nvm下载不了低版本的nodejs/20be4034d6c2f38b72c4faf3d07919d2_MD5.png)

找到自己电脑的版本：我的64位windows

![Clippings/_resources/nvm下载不了低版本的nodejs/703f8fc26046225b03e36b2e7e47ebdd_MD5.png](./_resources/nvm下载不了低版本的nodejs/703f8fc26046225b03e36b2e7e47ebdd_MD5.png)

**步骤2：把解压的文件直接放到nvm安装目录下面。查看nvm安装目录：nvm root**

![Clippings/_resources/nvm下载不了低版本的nodejs/33303adcac004e54124220c7091de1c4_MD5.png](./_resources/nvm下载不了低版本的nodejs/33303adcac004e54124220c7091de1c4_MD5.png)

![Clippings/_resources/nvm下载不了低版本的nodejs/d718ed79904cb096cbe986aa93eb620f_MD5.png](./_resources/nvm下载不了低版本的nodejs/d718ed79904cb096cbe986aa93eb620f_MD5.png)

**步骤3：nvm list查看已安装的版本**

![Clippings/_resources/nvm下载不了低版本的nodejs/9e387b853cdebc559839fbca5d94e506_MD5.png](./_resources/nvm下载不了低版本的nodejs/9e387b853cdebc559839fbca5d94e506_MD5.png)


本文作者：兜里还剩五块出头

本文链接：https://www.cnblogs.com/hmy-666/p/18782603

