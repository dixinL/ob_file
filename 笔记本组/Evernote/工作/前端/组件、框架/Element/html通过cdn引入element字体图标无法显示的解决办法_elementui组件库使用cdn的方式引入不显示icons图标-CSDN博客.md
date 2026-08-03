---
title: "html通过cdn引入element字体图标无法显示的解决办法_elementui组件库使用cdn的方式引入不显示icons图标-CSDN博客"
source: "https://blog.csdn.net/qq_35469137/article/details/123551696"
created: 2026-01-29
description:
tags:
  - "#html"
  - "#vuejs"
  - "#elementui"
---
**问题：element通过cdn引入时，按官网引入线上css样式图标样式正常显示没问题，如果引入本地css则字体图标不显示**

```
<!-- <link rel="stylesheet" href="https://unpkg.com/element-ui/lib/theme-chalk/index.css"> --><!--线上css地址-->    <!-- import Vue before Element --><script src="../js/vue.js"></script><!-- import JavaScript  注意vue.js的引入一定要在element前面！！！--><script src="https://unpkg.com/element-ui/lib/index.js"></script><link rel="stylesheet" href="../css/element.css">
```

**解决办法：**

新建font文件夹，把这两个文件下载下来，下载链接[https://unpkg.com/browse/element-ui@2.13.0/lib/theme-chalk/fonts/](https://unpkg.com/browse/element-ui@2.13.0/lib/theme-chalk/fonts/ "https://unpkg.com/browse/element-ui@2.13.0/lib/theme-chalk/fonts/")

![](./_resources/html通过cdn引入element字体图标无法显示的解决办法_elementui组件库使用cdn的方式引入不显示icons图标-CSDN博客/f6973ce8fa0d8ece52fb70679ee9ad07_MD5.png)

打开本地css(浏览器输入线上css地址，复制粘贴下来)，搜索**@font-face，把地址替换成你自己保存的font里面的地址就可以了**

![](./_resources/html通过cdn引入element字体图标无法显示的解决办法_elementui组件库使用cdn的方式引入不显示icons图标-CSDN博客/8d29a946706075882ac80c770358c21c_MD5.png)

 即可正常使用

![](./_resources/html通过cdn引入element字体图标无法显示的解决办法_elementui组件库使用cdn的方式引入不显示icons图标-CSDN博客/fb81a6792b5a75787c774091bce8da94_MD5.png)
