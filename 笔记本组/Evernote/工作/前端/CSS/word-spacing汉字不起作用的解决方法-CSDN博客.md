---
title: "word-spacing汉字不起作用的解决方法-CSDN博客"
source: "https://blog.csdn.net/weixin_34234823/article/details/90133243"
created: 2026-01-20
description: "本文介绍了一种在前端开发中调整汉字间距的方法。通过对比word-spacing和letter-spacing属性, 发现仅letter-spacing能有效应用于汉字，而word-spacing则适用于英文单词间。文章通过实例演示了这一技巧的应用。"
tags:
  - "#前端"
  - "#ViewUI"
---
异常处理汇总-前端系列 [http://www.cnblogs.com/dunitian/p/4523015.html](http://www.cnblogs.com/dunitian/p/4523015.html)

调节文字间的距离，发现word-spacing汉字不起作用

![](./_resources/word-spacing汉字不起作用的解决方法-CSDN博客/83bcf24e29ce4871ae5317f3f4691a6d_MD5.png)

研究发现，使用：letter-spacing才可以（可以这样理解：word-spacing==>单词间隔，letter-spacing==>字母/汉子间隔）

![](./_resources/word-spacing汉字不起作用的解决方法-CSDN博客/e1960e6286ef3c312c089cd1620ba361_MD5.png)

  

本文转自毒逆天博客园博客，原文链接：http://www.cnblogs.com/dunitian/p/5312181.html，如需转载请自行联系原作者

相关资源：[div+pre标签的组合实现文本原格式显示与自动换行资源](https://download.csdn.net/download/weixin_38703866/12886041?spm=1001.2101.3001.5697)
