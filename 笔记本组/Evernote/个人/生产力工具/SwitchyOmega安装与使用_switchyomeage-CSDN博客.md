---
title: "SwitchyOmega安装与使用_switchyomeage-CSDN博客"
source: "https://blog.csdn.net/weixin_42940480/article/details/107567262"
created: 2026-01-20
description: "本文介绍如何使用SwitchyOmega插件在Chrome浏览器中轻松切换代理。包括安装步骤及使用方法，如设置自动切换模式，确保浏览不同网站时自动应用正确的代理设置。"
tags:
  - "#其他"
---
SwitchyOmega是chrome的插件，通过它我们可以很方便的切换chrome的代理

### 安装

下载地址：https://github.com/FelisCatus/SwitchyOmega/releases，选择最新的发行版，下载SwitchyOmega\_Chromium.crx文件  
![](./_resources/SwitchyOmega安装与使用_switchyomeage-CSDN博客/382ceac9b413340699cf1bb4bcb91356_MD5.png)

若将SwitchyOmega\_Chromium.crx拖到chrome里无法安装，可把此文件后缀改为.zip，拖到chrome里即可。  
![](./_resources/SwitchyOmega安装与使用_switchyomeage-CSDN博客/0a709365ccb35d02d1ca9fa0a0dfa846_MD5.png)

---

### 使用

Chrome右上角有个圆形的图标，点击选项  
![](./_resources/SwitchyOmega安装与使用_switchyomeage-CSDN博客/497d1f3c3397e7b8584148d2f15f6ad8_MD5.png)  
添加情景模式，以charles为例，注意端口号要charles中proxy settings里的保持一致  
![](./_resources/SwitchyOmega安装与使用_switchyomeage-CSDN博客/5f19cc92b34e58190e48ae0841eceb62_MD5.png)  
自动切换模式（auto switch）：如果我们访问不同的网址，需要经常切换不同的代理，我们就可以选择使用自动切换模式，当我们访问某个域名时，会自动切换到相应的代理上，不用我们再手动切换了，是不是很方便![](./_resources/SwitchyOmega安装与使用_switchyomeage-CSDN博客/5e2d94839cbfd5e65a1162c26e9d3c57_MD5.png)
