---
title: "docker搭建nginx服务完成后，访问403问题_阿里云docker nginx 403-CSDN博客"
source: "https://blog.csdn.net/Snow_python/article/details/103913302"
created: 2026-01-21
description: "本文详细介绍了如何使用Docker拉取并启动Nginx镜像，重点讲解了容器端口映射、目录映射及权限设置，确保宿主机上的HTML文件能在Nginx中正确显示，避免403错误。"
tags:
---
1.通过docker拉取nginx镜像，略  
2.拉去成功后，启动镜像： docker run --name test\-nginx -p 8888:80 -d -v $PWD/nginx/test.html:/usr/share/nginx/html/test.html --privileged=true nginx

3.–name 给镜像重命名  
\-p 把容器里面的[端口映射](https://so.csdn.net/so/search?q=%E7%AB%AF%E5%8F%A3%E6%98%A0%E5%B0%84&spm=1001.2101.3001.7020)出来，和宿主机进行映射，端口一定要是没有占用的，而且云服务器上安全组已经配置完成的  
\-d 后台运行  
\-v 将容器的目录映射出来，和宿主机的目录进行映射  
–privileged=true 修改容器权限，给容器加特权  
4.此处需要特别注意的是：宿主机映射的目录最好不要在root下新建文件夹，因为也会涉及到权限问题，所以可以在别的目录下新建。（如果宿主机和容器都没有把权限配置好就会出现访问403）  
5.关于访问。nginx搭建成功后，可以去windows上输入ip地址加上刚才映射的宿主机端口进行访问，但是发现访问的界面是nginx界面，而不是，我放进去的html文件，原因是：nginx默认只能识别index.html页面  
所以可以在访问的url路径, 加上test.html这个路由进行访问
