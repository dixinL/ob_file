---
title: "IE / Edge 自动给数字加下划线_ie怎么划线-CSDN博客"
source: "https://blog.csdn.net/SeekerTime/article/details/62040811"
created: 2026-01-19
description: "本文介绍了一种在网页头部设置元信息的方法，通过在&lt;head&gt;标签中加入特定的&lt;meta&gt;标签来禁用浏览器对于电话号码、邮箱及地址的自动检测与格式化，有助于提高用户体验并确保页面内容按预期展示。"
tags:
  - "clippings"
---
问题：

![](./_resources/IE__Edge_自动给数字加下划线_ie怎么划线-CSDN博客/62ebffd9dac710f0059e5d0e678792dc_MD5.png) 

  

解决方案：

在文档的<head>加入：

```
<head>      <meta name="format-detection" content="telephone=no,email=no,address=no"></head>
```