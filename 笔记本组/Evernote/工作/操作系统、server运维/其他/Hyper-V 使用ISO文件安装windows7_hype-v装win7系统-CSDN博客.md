---
title: "Hyper-V 使用ISO文件安装windows7_hype-v装win7系统-CSDN博客"
source: "https://blog.csdn.net/u011099735/article/details/89259260"
created: 2026-01-20
description: "本文详细介绍了在Windows 10的Hyper-V环境下安装Windows 7的过程，包括解决下载速度慢的问题，选择合适的ISO镜像，以及在安装过程中遇到的如‘快速创建’占用SSD空间和关闭安全启动等常见问题的解决方案。"
tags:
  - "#Hyper-V"
  - "#虚拟机"
---
##### 背景

以前一直用的都是VMware的虚拟机，因为现在docker很热门，装了windows for docker之后发现不能再用VMware了，转而加入win10自带的Hyper-V。  
本来想装自带的win10，结果下载实在是太慢了。顺便考虑到要装一个考试的环境，为了稳定性决定用win7，iso镜像如下:cn\_windows\_7\_ultimate\_with\_sp1\_x64\_dvd\_u\_677408.iso，可直接下载或者复制链接百度网盘离线。

```
ed2k://|file|cn_windows_7_ultimate_with_sp1_x64_dvd_u_677408.iso|3420557312|B58548681854236C7939003B583A8078|/
```

##### 注意事项

- “快速创建”会自动给你创建到C盘疯狂吞噬你宝贵的SSD空间，并且删了之后虚拟硬盘不自动删除，所以还是别用了吧
- 手动安装win7必须要用1代虚拟机，2代的不行
- 因为选择自定义镜像（ISO文件），镜像是没有微软签名的（自家镜像都不签名真抠），会报错：**the unsigned image’s hash is not allowed**，遇到的话只需要**在管理器里右键虚拟机点击设置**，然后把**安全启动**关掉就OK了（如果选项不能改，记得关掉虚拟机先）
