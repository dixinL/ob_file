---
title: "OpenClaw 到底怎么装？一篇纯小白也能成功部署的超详细教程"
source: "https://zhuanlan.zhihu.com/p/2002027676941190204"
published:
created: 2026-03-03
description: "一、写在最前面：为什么这篇教程是你的“最后一站”？1.1 大多数安装教程，问题出在哪？很多小伙伴在安装 OpenClaw 时，搜到的教程往往第一句就是“直接运行命令”。 结果一敲回车，满屏红字报错。比如这样： 或者…"
tags:
  - "clippings"
---
# OpenClaw 到底怎么装？一篇纯小白也能成功部署的超详细教程

[阿咕噜](https://www.zhihu.com/people/ailot)

航空运输行业 从业人员

8 人赞同了该文章

## 一、写在最前面：为什么这篇教程是你的“最后一站”？

### 1.1 大多数安装教程，问题出在哪？

很多小伙伴在安装 OpenClaw 时，搜到的教程往往第一句就是“直接运行命令”。  
结果一敲回车，满屏红字报错。

比如这样：

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/7240007289c6f7e279a697269a8c5176_MD5.png)

  

或者这样：

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/9df80c5b0d68c0b7b33c0fda180da6a0_MD5.jpg)

  

**真正的问题只有一个：你的电脑还没准备好。**

### 1.2 这篇教程和别人的根本区别

本教程会从**安装第一个软件**开始讲起，全程无尿点。  
你不需要理解原理，只需要照着做。

所以我写这篇教程的目标只有一个：  
**把所有被默认、省略、一句话带过的前置条件，一次性讲清楚。**

为此我甚至把电脑重装了一遍系统，从零开始实操。  
你只需要一件事：会复制粘贴。

以下是我电脑的配置，比这差点也行！

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/7067af7500842990dec95fd43d57515d_MD5.jpg)

  

### 1.3 不想本地折腾？也有现成方案

如果你只是想先体验 OpenClaw，而不想折腾环境，可以直接领养一个已经部署好的：

[https://teamoteam.com/t?a=clawdbot&e=c&i=2ba33f6d](https://link.zhihu.com/?target=https%3A//teamoteam.com/t%3Fa%3Dclawdbot%26e%3Dc%26i%3D2ba33f6d)

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/c86d859cb0fd8721d518d8d7f65a82e7_MD5.jpg)

  

### 二、前置环境配置

这一部分**非常重要**，不要跳。

所需软件我都已经打包好了，可以直接从这里下载：[https://pan.quark.cn/s/59a02a8324a4](https://link.zhihu.com/?target=https%3A//pan.quark.cn/s/59a02a8324a4)，避免网络问题而无法下载。

### 2.1 安装 [Node.js](https://zhida.zhihu.com/search?content_id=269926675&content_type=Article&match_order=1&q=Node.js&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3NzI2ODA4MjMsInEiOiJOb2RlLmpzIiwiemhpZGFfc291cmNlIjoiZW50aXR5IiwiY29udGVudF9pZCI6MjY5OTI2Njc1LCJjb250ZW50X3R5cGUiOiJBcnRpY2xlIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.P6nQl3hwvF-JXpCMOq7kCNqDh8YCE1wNpgbddzjuW-8&zhida_source=entity)（必需）

### 2.1.1 下载 Node.js 安装包

Node.js 官网地址：  
[https://nodejs.org/zh-cn/download/current](https://link.zhihu.com/?target=https%3A//nodejs.org/zh-cn/download/current)

下载 **Windows 安装程序**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/e181e9b4df1228cba65f6e77fcaea25a_MD5.jpg)

  

### 2.1.2 安装 Node.js

双击安装程序，一路**Next**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/dd5e56509e20b03dcedec2c00186ada1_MD5.jpg)

  

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/3593c4f4c6180a10420ca4aca37b9a0b_MD5.jpg)

  

我这里选择把 Node.js 安装到 **D 盘**，然后点击 **Next**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/49a0ea1c13b7094887930ed6cf6620bf_MD5.jpg)

  

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/0d25b58c4966ea3c56037cda708d2e2e_MD5.jpg)

  

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/6661b63171d03563ffa70695b9204025_MD5.jpg)

  

遇到提示时，选择 **是**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/a45955d147ce8deab56db06fb0b3211d_MD5.jpg)

  

点击 **Finish** 完成安装

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/587bc3154c99b8508c4e2fd142149bb1_MD5.jpg)

  

### 2.1.3 验证 Node.js 是否安装成功

在 Windows 搜索框输入 **终端**  
选择 **以管理员身份运行**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/a85381694e45999f04c874277782064e_MD5.jpg)

  

点击 **是**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/5f163f1f01abaf5d6fe9b3f6003ee146_MD5.jpg)

  

确认窗口标题为  
**管理员：Windows PowerShell**

==注意：后面所有需要用到终端的地方，都按照以上步骤来打开==

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/d9ffdd135716dd8e7f56e4200f741e13_MD5.jpg)

  

在光标闪烁处依次输入：

```text
node -v
npm -v
```

能正常输出版本号，即表示安装成功。

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/7202a7d01691523554676e6d309d987c_MD5.jpg)

  

### 2.1.4 配置 npm 国内镜像源

在当前终端中执行：

> 终端里面粘贴命令可以直接按 **Ctrl + V**，或者在光标处点击鼠标 **右键**

```text
npm config set registry https://registry.npmmirror.com
```

然后执行：

```text
npm config list
```

看到跟红框的一样，说明配置成功。

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/32ed30996885bfa70094673fae65b8bc_MD5.jpg)

  

### 2.1.5 安装 pnpm

继续在当前终端执行：

```text
npm install -g pnpm
```

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/c6b872fb3aaf1795eac9d7392ea1b5e6_MD5.jpg)

  

### 2.2 安装 [Git](https://zhida.zhihu.com/search?content_id=269926675&content_type=Article&match_order=1&q=Git&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3NzI2ODA4MjMsInEiOiJHaXQiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjk5MjY2NzUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.cMYUnRFZ5DF-dtLxm1OCTuViQaC70f1RMm5MV0CTa10&zhida_source=entity)（必需）

### 2.2.1 下载 Git

Git 下载地址：  
[https://git-scm.com/install/windows](https://link.zhihu.com/?target=https%3A//git-scm.com/install/windows)

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/bf01c9ac7250dfd84505a9389fa00d6e_MD5.jpg)

  

注意：  
我的 CPU 是 **Intel**，所以下载 **x64** 版本。  
如果你是 ARM 设备，请选择 **ARM64**。

### 2.2.2 安装 Git

双击安装程序，选择 **是**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/22d6d69b12a1d3f66a61e2dd50d84f49_MD5.jpg)

  

后续步骤**全部保持默认**，一路点击 **Next**。

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/6e3022ef2193d8eacd3e33a94e207531_MD5.jpg)

  

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/07c416aeabd38f89f5f954f0df27edd4_MD5.jpg)

  

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/aeae3d7ddd2957b970f452c6b4ff778b_MD5.jpg)

  

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/c83fecf220613fd942ef496075ef2b21_MD5.jpg)

  

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/17099fc6a72f756634b08c23c2810191_MD5.jpg)

  

后面的我就不截图了，什么都不用改，全部点击**Next**就好了！

看到下面界面，表示 Git 安装完成。

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/c76230538c1eecf0e7759f10d8dfcc75_MD5.jpg)

  

### 2.3 获取 OpenClaw 源码

### 2.3.1 尝试官方仓库（大概率失败）

在当前终端中执行：

```text
cd d:
git clone https://github.com/openclaw/openclaw.git
```

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/4227c04fdea463adfa237f048a57c4cd_MD5.jpg)

  

这一步通常会失败，因为需要科学上网。

### 2.3.2 使用已打包好的源码（推荐）

我已经帮大家打包好了：

OpenClaw 源码下载地址：  
[https://pan.quark.cn/s/59a02a8324a4](https://link.zhihu.com/?target=https%3A//pan.quark.cn/s/59a02a8324a4)

将源码解压到 **D 盘**，目录结构如下：

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/cb22f0ac2eeca0c492b5679843e4fee4_MD5.jpg)

  

### 三、安装 OpenClaw 本体

### 3.1 执行依赖安装

在当前终端中执行：

```text
cd D:\openclaw\
```

然后执行：

```text
pnpm install
```

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/f0672f4e9e89a47aab0a0620fe6a38fc_MD5.jpg)

  

如果不是程序员的电脑，这一步**几乎必报错**，是正常现象。

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/2f6e919a409dd640aad16ece74739b9f_MD5.jpg)

  

### 3.2 安装 C++ 编译环境（关键）

下载地址：  
[https://aka.ms/vs/stable/vs_BuildTools.exe](https://link.zhihu.com/?target=https%3A//aka.ms/vs/stable/vs_BuildTools.exe)

双击安装，选择 **是**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/4f9ccfac553af5a90ef824a5adef96c8_MD5.jpg)

  

点击**继续**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/7eb6625645e17ee06550b657820c634f_MD5.jpg)

  

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/301da5e56add3a12dbe58aab56d6bf69_MD5.jpg)

  

选择 **使用 C++ 的桌面开发**  
点击 **安装**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/f7e60222dbcbe075940b344138c787aa_MD5.jpg)

  

等待下载安装完成即可

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/5b80b11dafc82628b34c774fe63767fb_MD5.jpg)

  

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/544be01bba76d6d103700781cb1ce179_MD5.jpg)

  

### 3.3 重新执行 pnpm install

==注意：这里我们换工具了！！！==

搜索 **Git Bash**  
选择 **以管理员身份运行**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/554ef8b97099489ae0130f0179db5f3c_MD5.jpg)

  

选择**是**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/8e7020bd5e1a3eb65bfb3326f4bdab56_MD5.jpg)

  

然后在GitBash里面执行：

```text
cd /d/openclaw
pnpm install
```

这次一般会成功。

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/c080b71dd930a1f916b2ff17dcd57818_MD5.jpg)

  

### 3.4 构建并初始化 OpenClaw

依次执行以下命令：

```text
pnpm ui:build
```

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/2e514d27f8f629b7b0ddbcdc317d911d_MD5.jpg)

  

```text
pnpm build
```

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/f041c55b7e5de7b2c593f26f494c790d_MD5.jpg)

  

```text
pnpm openclaw onboard --install-daemon
```

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/07f70423f5078f5b0e6c4192ac627b8b_MD5.jpg)

  

看到初始化界面后：

- 使用方向键选择 **Yes**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/c472e614c36b72d8bb03f7a1b60f7c6f_MD5.jpg)

  

- 选择 **QuickStart**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/bb1ba78f6f3f30af32e4555c189a82e8_MD5.jpg)

  

如果之前安装过OpenClaw，会有这一步，如果是新安装，可以不用看

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/cc12f7e96bf6116298a80dbca51d1745_MD5.jpg)

  

### 四、配置大模型 API

### 4.1 获取[智谱 AI](https://zhida.zhihu.com/search?content_id=269926675&content_type=Article&match_order=1&q=%E6%99%BA%E8%B0%B1+AI&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3NzI2ODA4MjMsInEiOiLmmbrosLEgQUkiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjk5MjY2NzUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.yvbX4B6bjE26Hrbp8TGTwOdg2h_hH85jS07OO5dtv7E&zhida_source=entity) API Key

注册网址：  
[https://www.bigmodel.cn/invite?icode=lvWuXk74%2B%2FfN9iYkbKVZ92czbXFgPRGIalpycrEwJ28%3D](https://link.zhihu.com/?target=https%3A//www.bigmodel.cn/invite%3Ficode%3DlvWuXk74%252B%252FfN9iYkbKVZ92czbXFgPRGIalpycrEwJ28%253D)

新用户赠送 **2000 万 tokens**。

注册好后，创建API key

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/2963701b9d7d84b0714e1b2c206c5b9a_MD5.jpg)

  

选择 **Z.AI（GLM 4.7）**，回车

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/a355dbac75dc4f0940a95e5a833ab3e8_MD5.jpg)

  

继续回车

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/0a21629ba6877aebaa7552764e1ebfe0_MD5.jpg)

  

复制刚刚创建的API key，在光标闪烁处点击鼠标右键，选择`Paste`，填入API key，然后回车

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/1ec1d9e2993f036ee4ae1da02b274e37_MD5.jpg)

  

后面的配置保持默认即可。

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/f81efb9c0efc408c8ca257d558bb25b3_MD5.jpg)

  

这里选择聊天工具，由于没有飞书，我们暂时跳过，后面手动配置

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/43e903530d10cf1661044ceae26f63eb_MD5.jpg)

  

下面是配置skills，我们选择**No**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/7c29601a4f2f9f650b3d88202aa931ff_MD5.jpg)

  

Hooks我们选择**Skip for now**，先按**空格键**，然后回车

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/e2efef6acbdd6d1f41cab602d924dd10_MD5.jpg)

  

选择**允许**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/801621ea1cfeefd56532d274aee67f65_MD5.jpg)

  

最终**选择**「**Open the Web UI**」

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/9d27e309d8c23cf1931423c13314c3f7_MD5.jpg)

  

按下回车键后会自动打开浏览器，界面如下

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/70c15e235ee6e51a4e0bc2dfa4a6bd8a_MD5.jpg)

  

看到这个界面，说明 OpenClaw 已成功运行。

最后，完成安装

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/13545b22e339918b98b5894b5c53b5b3_MD5.jpg)

  

测试一下

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/f82298d6d000e84508d0bfffa5a92b3f_MD5.jpg)

  

### 五、创建并配置飞书机器人

### 5.1 创建飞书应用

打开[飞书开放平台](https://zhida.zhihu.com/search?content_id=269926675&content_type=Article&match_order=1&q=%E9%A3%9E%E4%B9%A6%E5%BC%80%E6%94%BE%E5%B9%B3%E5%8F%B0&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3NzI2ODA4MjMsInEiOiLpo57kuablvIDmlL7lubPlj7AiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjk5MjY2NzUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.18PqbM_TjDtwu6sAhIB1AM5vlTIJX0l2-KyPHeTh_0A&zhida_source=entity)：  
[https://open.feishu.cn/](https://link.zhihu.com/?target=https%3A//open.feishu.cn/)

点击 **开发者后台** → **创建企业自建应用**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/c241fa69d3c709186a4b83f82b480fb7_MD5.jpg)

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/80052d00178dc0ae59a5dc1291acc1cf_MD5.jpg)

  

填写信息后点击 **创建**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/3b5a13c6d689b3d816b930ed46a85164_MD5.jpg)

  

### 5.2 配置机器人权限

接下来**添加应用能力**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/e06065884a47171599aae115790657ac_MD5.jpg)

  

点击**添加**，就可以到机器人管理页面

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/79a87fdf6bdfcb2882d97d5ee221c258_MD5.jpg)

  

点击**权限管理**，然后点击**开通权限**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/2978c73a28f15a2ade764fa81bad0dbc_MD5.jpg)

  

在搜索框输入`im:message`，然后**确认开通权限**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/8ba3c6f6e631470b84906df96530406f_MD5.jpg)

  

如果觉得麻烦的话可以选择**批量导入/导出权限**，将以下配置复制粘贴到导入框

{  
“scopes”: {  
“tenant”: [

```text
  "contact:contact.base:readonly",
```

“im:message”,  
“im:message.group_at_msg:readonly”,  
“im:message.p2p_msg:readonly”,  
“im:message.reactions:read”,  
“im:message:recall”,  
“im:message:send_as_bot”,  
“im:message:send_multi_depts”,  
“im:message:send_multi_users”,  
“im:message:send_sys_msg”,  
“im:message:update”  
],  
“user”: [  
“contact:user.base:readonly”  
]  
}  
}

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/37d2653e4e2f60456e1cec022ae261b2_MD5.jpg)

  

然后点击**创建版本**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/a4c225c183c0ed984954bec991a65ccf_MD5.jpg)

  

填写相关信息后保存

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/d8d2b06fd3fdda9d562a9d7030be13f6_MD5.jpg)

  

确认发布

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/bf2b2675c9d823b6ffbdf7b6d01f4039_MD5.jpg)

  

然后你会在飞书里面收到审核通过的消息，如果没有那就自己手动审核一下

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/9e2497124092a5ff0732177ac9438ef3_MD5.jpg)

  

### 六、安装[飞书插件](https://zhida.zhihu.com/search?content_id=269926675&content_type=Article&match_order=1&q=%E9%A3%9E%E4%B9%A6%E6%8F%92%E4%BB%B6&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3NzI2ODA4MjMsInEiOiLpo57kuabmj5Lku7YiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyNjk5MjY2NzUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.yqPFCfp8XCSukMf7CkOl9lHAWIPYSE8BZJYFIWzuqyA&zhida_source=entity)并接入 OpenClaw

飞书机器人创建完成后，需要安装飞书插件，才能让 OpenClaw 和飞书机器人联动。

### 6.1 下载并安装飞书插件

1. 插件下载地址：[https://codeload.github.com/m1heng/clawdbot-feishu/zip/refs/tags/v0.1.6](https://link.zhihu.com/?target=https%3A//codeload.github.com/m1heng/clawdbot-feishu/zip/refs/tags/v0.1.6)
2. 解压插件：将下载的插件压缩包，放到 `D:\openclaw` 目录下
3. 安装插件：回到之前的 Git Bash ，执行以下命令：

```text
pnpm openclaw plugins install ./feishu-0.1.6.tgz
```

安装成功后，会看到如下界面（重点记住红框内的插件路径，每个人的可能不一样）：

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/94e563bf74715ca0b7031e54f2b8abfd_MD5.jpg)

  

> 示例路径：`C:\Users\agent\.openclaw\extensions\feishu`（替换成你自己的路径）

### 6.2 配置飞书插件依赖

1. 新建终端：以管理员身份打开一个新的终端（和之前的 Git Bash 分开）
2. 进入插件目录：输入以下命令（替换成你自己的插件路径），按回车键：

`cd C:\Users\agent\.openclaw\extensions\feishu`

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/7df5688855cc830ea9a44a3800526d2a_MD5.png)

  

1. 安装依赖：执行 `pnpm install`，出现如下界面说明依赖安装成功

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/bc0e6055527cbe9bc217be1abb145c44_MD5.jpg)

  

### 6.3 关联飞书机器人和 OpenClaw

回到之前的 Git Bash 终端，按照以下步骤操作：

1. 打开 OpenClaw 配置：输入 `pnpm openclaw config`，选择 **Local(this machine)**，按回车键

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/85af95852dbd208b211c0f242d670e03_MD5.jpg)

  

1. 选择 **Channels**，按回车键

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/c93f2ef1e9ceecd6d44f138c51b1900c_MD5.jpg)

  

1. 选择 **Configure/link**，按回车键

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/733f262eb668a189cf43ebd225c6f0cc_MD5.jpg)

  

1. 选择飞书插件：可以看到飞书插件已安装，选择 **Feishu/Lark（飞书）**，按回车键

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/85a5e80806fad6e097579b4604979819_MD5.jpg)

  

### 填入飞书机器人的 App ID 和 App Secret

1. 获取 App ID 和 App Secret：登录飞书开放平台，进入你创建的机器人的 **基础信息** 页面，找到这两个值

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/87fe1baac3208f8b3ca6d44efef32975_MD5.jpg)

  

1. 填入 App ID，按回车键

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/5d972b2c99015fd28fd4ffacc9ecee9a_MD5.jpg)

  

1. 填入 App Secret，按回车键

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/337b0cf5d42c9db13d41c23a77a58aa8_MD5.jpg)

  

1. 配置完成：出现如下界面，说明飞书机器人和 OpenClaw 关联成功

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/1479a63cd5ec95dc4a9e59cee0b3af90_MD5.jpg)

  

### 6.4 后续配置及重启服务

1. 继续配置：按回车键，选择 **Open-respond in all groups**，再按回车键

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/0c61a79a45055940f1c2ba02825f37f5_MD5.jpg)

  

1. 选择 **Finished**，按回车键

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/1ae843d9bb5dc16f4c37f41965462496_MD5.jpg)

  

1. 选择 **Yes**，按回车键

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/c75aa33704ffa478ac811f6f82caa017_MD5.jpg)

  

1. 选择 **Open**，按回车键

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/7fab44ad3cb13756355a00300e14e658_MD5.jpg)

  

1. 选择 **Continue**，按回车键

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/f037cd06755264d6ec1a960c2ba23f22_MD5.jpg)

  

1. 重启服务：执行 `pnpm openclaw gateway`，看到如下界面，说明飞书插件配置成功

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/478bf180ca7935877a17382917405d70_MD5.jpg)

  

### 6.5 飞书机器人事件与回调配置

1. 进入配置页面：登录飞书开放平台，进入你创建的机器人，选择 **事件与回调**
2. 选择订阅方式：全部选择 **使用长链接接收事件**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/88fa23da71c72cadcbce569eb8d6ae6b_MD5.jpg)

  

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/55591934dec5b739548e496476fe572e_MD5.jpg)

  

### 添加必需事件

1. 点击 **添加事件**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/7c0f7a0a2fb1760b647ee8fe6456172d_MD5.jpg)

  

1. 添加以下 4 个事件：

|事件|说明|
|---|---|
|im.message.receive_v1|接收消息（必需）|
|im.message.message_read_v1|消息已读|
|im.chat.member.bot.added_v1|机器人进群|
|im.chat.member.bot.deleted_v1|机器人被移出群|

通过搜索框查询完成添加：

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/15a61a4e72c3bda177a40bad17e23786_MD5.jpg)

  

### 重新发布应用

1. 点击上方的 **创建版本**，填入相关信息，然后点击 **保存**

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/32b0a6668a76e3293ecbbc7f55fdb83b_MD5.jpg)

  

1. 点击 **确认发布**，完成事件配置

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/512d763ee9e20943363e87fe665aeff6_MD5.jpg)

  

### 七、开始使用你的机器人

打开飞书，找到你的机器人，直接对话测试。

  

![](./_resources/OpenClaw_到底怎么装？一篇纯小白也能成功部署的超详细教程/66655603a539cdd6bc5d5b618ff36787_MD5.jpg)

  

### 八、写在最后

说实话，OpenClaw 安装确实有不少坑，哪怕我把步骤拆解得再细，你实际操作时，也可能遇到和我不一样的报错或是复制命令后依然无法运行。

不用慌，也不用反复翻教程、在网上瞎搜浪费时间，可以给我留言或者私信，帮大家解决安装和配置中的所有问题！

最后再跟大家说一句：安装部署只是第一步，而不是终点。当 OpenClaw 跑起来之后，你可以进一步配置优化、尝试实际使用场景、探索更多高级玩法，把 AI 真正用起来。

后续我也会继续把这些高级用法拆开来写，保证每一篇都能看懂、能照做，加我微信，就能第一时间收到更新通知，再也不会错过实用技巧。

**现在至少有一件事你可以确定：你已经跨过了最难的那道门槛，剩下的所有小问题，我来帮你搞定！**

我是阿咕噜，一个 AI 科技博主，关注我，带你把 AI 真正用起来。