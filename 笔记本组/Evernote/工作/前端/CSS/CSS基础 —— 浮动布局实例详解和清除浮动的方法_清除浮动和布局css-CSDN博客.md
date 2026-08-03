---
title: "CSS基础 —— 浮动布局实例详解和清除浮动的方法_清除浮动和布局css-CSDN博客"
source: "https://blog.csdn.net/qq_32614411/article/details/82223666"
created: 2026-01-28
description: "博客指出非浮动布局时包裹元素高度自适应，给p标签增加浮动属性会出现高度塌陷问题。介绍了五种清除浮动的方法，如追加空元素、增加overflow属性等，还提到触发BFC可清除浮动，最后指出flex布局能替代浮动布局。"
tags:
---
## 案例解析： 

非浮动布局时，包裹元素高度自适应 。

![](./_resources/CSS基础_——_浮动布局实例详解和清除浮动的方法_清除浮动和布局css-CSDN博客/b2dead9b4c915907112ef007f1d4a6b6_MD5.png)

若给p标签增加浮动属性： 包裹元素高度为0，出现高度塌陷问题。在实际应用中，这并不是我们想要的效果，这时就需要[清除浮动](https://so.csdn.net/so/search?q=%E6%B8%85%E9%99%A4%E6%B5%AE%E5%8A%A8&spm=1001.2101.3001.7020)，即闭合浮动元素

![](./_resources/CSS基础_——_浮动布局实例详解和清除浮动的方法_清除浮动和布局css-CSDN博客/16bbd0642cd8ad4397bf5c52f19d9318_MD5.png)

## 解决办法：

#### 方法1：为包裹元素追加一个内容为空的元素，设置clear: both属性

![](./_resources/CSS基础_——_浮动布局实例详解和清除浮动的方法_清除浮动和布局css-CSDN博客/1b13d9ba78b8953929629a3076728416_MD5.png)

这种方法通俗易懂，但添加了无意义的空标签，违背了结构和表现分离的原则 ，对于后续维护不友好。

#### 方法2：为包裹元素增加overflow: auto/hidden属性

![](./_resources/CSS基础_——_浮动布局实例详解和清除浮动的方法_清除浮动和布局css-CSDN博客/684cadabdd32d0cfdc258d769ab29b8d_MD5.png)

 增加overflow属性，浮动元素会回到容器层，将容器高度撑开，达到清除浮动的效果。

#### 方法3：为包裹元素设置浮动属性

![](./_resources/CSS基础_——_浮动布局实例详解和清除浮动的方法_清除浮动和布局css-CSDN博客/450c3ba5591a3ffaf9c924cffd80057f_MD5.png)

 给浮动元素的包裹元素添加浮动属性，能达到清除浮动的效果。但包裹元素整体浮动，若该包裹元素外层还有其他元素，则会影响整个页面的布局。

#### 方法4（推荐）：使用after伪元素

原理同方法1，在元素末尾添加一个看不见的块状元素来清除浮动。

[zoom:1，兼容ie6和ie7及更深层次问题](https://blog.csdn.net/qq_32614411/article/details/82979972)

```
.clearfix:after {    content: "";    display: block;    height: 0;    clear: both;    visibility: hidden;}.clearfix {    zoom: 1;}
```

![](./_resources/CSS基础_——_浮动布局实例详解和清除浮动的方法_清除浮动和布局css-CSDN博客/d98f58e69b01a1636c5993cfd26b7049_MD5.png)

####  方法5（优化）：只要促发BFC，就能清除浮动，以上方法都是触发了BFC

dispaly: table;不需要再设置其他样式去隐藏content， 创建了匿名的表格单元，可促发BFC

```
.clearfix:after {    content: " ";    display: table;    clear: both;}
```

也可以这么写。加上before对于清除浮动没有必要， 但可以避免浏览器顶部的空白崩溃（margin-top和上一个盒子的margin-bottom会发生重叠）。若不需要防止这种margin叠加，可以去掉before。

```
.clearfix:before,.clearfix:after {    content: " ";    display: table;} .clearfix:after {    clear: both;}
```

## 最后：

flex布局能够替代浮动布局。

> 与君共勉：再牛逼的梦想，也抵不住傻逼般的坚持！
