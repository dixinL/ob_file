---
title: "win10 WSL2问题解决WslRegisterDistribution failed with error: 0x800701bc-CSDN博客"
source: "https://blog.csdn.net/qq_18625805/article/details/109732122"
created: 2026-01-26
description: "本文指导如何解决Win10 2004中升级WSL2后安装Ubuntu 20.04遇到的0x800701bc错误，涉及内核更新和下载链接。"
tags:
  - "#linux"
  - "#windows10"
---
#### win10 WSL2问题解决WslRegisterDistribution failed with error: 0x800701bc

在win10 2004系统中，WSL1安装Mongodb永远无法启动，于是按照网上的教程，升级到了WSL2。在升级了WSL2以后重新安装Ubuntu20.04 时遇到问题，安装完成后无法正常启动，报错信息如下：

![](./_resources/win10_WSL2问题解决WslRegisterDistribution_failed_with_error_0x800701bc-CSDN博客/602a20026c62a78731577f332f3a0978_MD5.png) 
造成该问题的原因是WSL版本由原来的WSL1升级到WSL2后，内核没有升级，前往[微软WSL官网](https://docs.microsoft.com/zh-cn/windows/wsl/wsl2-kernel)下载安装适用于 x64 计算机的最新 WSL2 Linux 内核更新包即可。

下载链接：https://wslstorestorage.blob.core.windows.net/wslblob/wsl\_update\_x64.msi
