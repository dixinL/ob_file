---
title: "window.open( ) 下载文件重命名_window.open中下载如何携带名字-CSDN博客"
source: "https://blog.csdn.net/Silent_Night/article/details/126034882"
created: 2026-02-04
description: "博客介绍了如何优化前端从后端下载文件的体验。当后端返回随机文件名时，使用window.open结合attname参数可以为文件指定用户友好的名称，避免了使用download属性在跨域情况下可能无效的问题。这种方法简洁且实用。"
tags:
  - "#前端"
  - "#javascript"
  - "#开发语言"
---
后端生成实体文件，并返回了全路径,前端使用window.open实现下载,文件名即为后端生成的随机名称,不利于用户体验，此是可以利用属性attname来解决:

var fileUrl="https://test.nsfocus.com/group1/CgX9O2AH0v.docx";  
window.open( fileUrl + "?attname= 文件名称.docx");

注：如果使用创建[a标签](https://so.csdn.net/so/search?q=a%E6%A0%87%E7%AD%BE&spm=1001.2101.3001.7020) ，使用download属性设置文件名的话，对于不同源的文件是无效的。而且相对来说没有使用attname简单
