---
title: "uniapp中图片不居中问题_uniapp图片居中-CSDN博客"
source: "https://blog.csdn.net/weixin_43131046/article/details/116130593"
created: 2026-02-02
description: "本文主要介绍了如何使用CSS的display属性来调整元素的显示方式。通过将uni-image的display设置为inline-block，使其成为行内块元素。此外，还讨论了如何通过将其更改为block并应用margin：0 auto；实现居中效果。"
tags:
  - "#uniapp"
---
uni-image {  
display: inline-block;  
}  
可见是行内块

可以转换为 display:block 然后[margin](https://so.csdn.net/so/search?q=margin&spm=1001.2101.3001.7020)： 0 auto；
