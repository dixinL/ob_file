---
title: "Docker修改国内镜像源，同时搭建本地私有镜像仓库，配置其他docker服务器从私有镜像仓库拉取镜像，实现删除私有镜像仓库镜像_自定义镜像库怎么从国内镜像源同步镜像-CSDN博客"
source: "https://blog.csdn.net/zhengzaifeidelushang/article/details/107145833"
created: 2026-01-20
description: "本文详述了如何修改Docker国内镜像源，搭建并管理本地私有镜像仓库，包括上传、下载、删除镜像，以及配置其他服务器从私有仓库拉取镜像的完整流程。"
tags:
  - "#Docker修改国内镜像源"
  - "#搭建本地私有镜像仓库"
  - "#从私有镜像仓库拉取镜像"
  - "#删除私有镜像仓库镜像"
---
#### Docker 仓库

- [一、Docker修改国内公共镜像源](https://blog.csdn.net/zhengzaifeidelushang/article/details/#Docker_5)
- - [1）配置国内镜像仓库](https://blog.csdn.net/zhengzaifeidelushang/article/details/#1_7)
	- [2）修改镜像仓库配置](https://blog.csdn.net/zhengzaifeidelushang/article/details/#2_16)
	- [3）重新启动docker](https://blog.csdn.net/zhengzaifeidelushang/article/details/#3docker_23)
	- [4）测试国内镜像仓库配置成功](https://blog.csdn.net/zhengzaifeidelushang/article/details/#4_29)
- [二、Docker搭建本地私有镜像仓库](https://blog.csdn.net/zhengzaifeidelushang/article/details/#Docker_35)
- - [1）使用registry镜像创建私有仓库](https://blog.csdn.net/zhengzaifeidelushang/article/details/#1registry_36)
	- [2）查看镜像仓库，目前私有镜像仓库没有镜像](https://blog.csdn.net/zhengzaifeidelushang/article/details/#2_44)
	- [3）修改镜像标签](https://blog.csdn.net/zhengzaifeidelushang/article/details/#3_47)
	- [4）上传镜像到私有镜像仓库](https://blog.csdn.net/zhengzaifeidelushang/article/details/#4_54)
	- [5）查看私有镜像仓库](https://blog.csdn.net/zhengzaifeidelushang/article/details/#5_59)
	- [6）删除镜像，再从私有镜像库下载镜像](https://blog.csdn.net/zhengzaifeidelushang/article/details/#6_70)
- [三、配置其他docker服务器从私有镜像仓库拉取镜像](https://blog.csdn.net/zhengzaifeidelushang/article/details/#docker_83)
- - [1）修改其他docker服务器配置文件，指向私有仓库](https://blog.csdn.net/zhengzaifeidelushang/article/details/#1docker_85)
	- [2）重新启动docker](https://blog.csdn.net/zhengzaifeidelushang/article/details/#2docker_94)
	- [3）在10.177.33.45服务器查看10.176.233.24服务器的镜像仓库](https://blog.csdn.net/zhengzaifeidelushang/article/details/#31017733451017623324_99)
	- [4）从私有仓库下载镜像mysql、java-image，查看镜像](https://blog.csdn.net/zhengzaifeidelushang/article/details/#4mysqljavaimage_106)
	- [5）启动下载的镜像](https://blog.csdn.net/zhengzaifeidelushang/article/details/#5_115)
- [四、删除私有镜像仓库镜像](https://blog.csdn.net/zhengzaifeidelushang/article/details/#_120)
- - [1.进入registry容器镜像仓库查看镜像](https://blog.csdn.net/zhengzaifeidelushang/article/details/#1registry_123)
	- [2.查看宿主机本地目录私有镜像仓库镜像，并删除私有镜像仓库镜像](https://blog.csdn.net/zhengzaifeidelushang/article/details/#2_138)

**仓库是集中存放镜像的地方，分为公告仓库和私有仓库。  
注册服务器(Registry)是存放仓库的具体服务器，一个注册服务器上可以有多个仓库，而每个仓库下面可以有多个镜像。仓库可以被认为是一个具体的项目或目录。例如对于仓库地址private-docker.com/ubuntu来说，private-docker.com是注册服务器地址，ubuntu是仓库名。**

## 一、Docker修改国内公共镜像源

### 1）配置国内镜像仓库

| 国内镜像仓库名称 | 链接 |
| --- | --- |
| Docker 官方中国区 | https://registry.docker-cn.com |
| 网易 | http://hub-mirror.c.163.com |
| 中国科学技术大学 | https://docker.mirrors.ustc.edu.cn |
| 阿里云 | https://pee6w651.mirror.aliyuncs.com |

### 2）修改镜像仓库配置
