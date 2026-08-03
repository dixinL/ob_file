---
title: "【前端】使用wow.js这个插件（实现页面动画效果），提高前端开发效率。-CSDN博客"
source: "https://blog.csdn.net/rensheng2020/article/details/122537201"
created: 2026-02-28
description: "本文介绍了一个基于animate.css的页面滚动动画库wow.js。该库支持60多种动画效果，并介绍了其基本用法、兼容性问题及自定义配置方法。"
tags:
---
### 1.简介

有的页面在向下滚动的时候，有些元素会产生细小的动画效果。比如需要做到滚动条滑到某个位置时，才能显示动画。  
wow.js 依赖 animate.css，所以它支持 animate.css 多达 60 多种的动画效果，能满足您的各种需求。
### 2.兼容性

![在这里插入图片描述](./_resources/%E3%80%90%E5%89%8D%E7%AB%AF%E3%80%91%E4%BD%BF%E7%94%A8wow.js%E8%BF%99%E4%B8%AA%E6%8F%92%E4%BB%B6%EF%BC%88%E5%AE%9E%E7%8E%B0%E9%A1%B5%E9%9D%A2%E5%8A%A8%E7%94%BB%E6%95%88%E6%9E%9C%EF%BC%89%EF%BC%8C%E6%8F%90%E9%AB%98%E5%89%8D%E7%AB%AF%E5%BC%80%E5%8F%91%E6%95%88%E7%8E%87%E3%80%82-CSDN%E5%8D%9A%E5%AE%A2/381aef119ba8423b23d21a6d9bc46e41_MD5.png)

IE6、IE7 等老浏览器不支持 CSS3 动画，所以没有效果；而 wow.js 也使用了 querySelectorAll 方法，IE 低版本会报错。为了达到更好的兼容，最好加一个浏览器及版本判断。

### 3.如何使用？

1、wow.js依赖于animate.css，首先在头部引用animate.css或者animate.min.css。

```
<link rel="stylesheet" type="text/css" href="css/animate.min.css">
```

2、在最底部或引入的css下面引用wow.js或者wow.min.js，然后再下面再写一行javascript代码。（**无需引用jquery**）

```
<script type="text/javascript" src="js/wow.min.js"></script>
<script type="text/javascript">
    new WOW().init();//WOW要大写
</script>
```

如果需要自定义配置，可如下使用：

```
<script><
```
