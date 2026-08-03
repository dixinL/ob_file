---
title: "npm安装依赖成功但package.json文件未更新_npm 安装依赖 package无变化-CSDN博客"
source: "https://blog.csdn.net/qq_20659435/article/details/90899964"
created: 2026-01-20
description:
tags:
---
- ##### 问题描述
```
cnpm install 依赖名称
```

npm安装依赖成功但package.json文件未更新，这里用的cnpm淘宝镜像

- ##### 解决方法
```
cnpm install 依赖名称 --save-dev    //在命令后加–save-dev
```
