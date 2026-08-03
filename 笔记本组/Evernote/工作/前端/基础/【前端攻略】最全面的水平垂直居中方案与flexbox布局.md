---
title: "【前端攻略】最全面的水平垂直居中方案与flexbox布局"
source: "https://www.cnblogs.com/coco1s/p/4444383.html"
published: 2015-04-21
created: 2026-03-02
description: "最近又遇到许多垂直居中的问题，这是Css布局当中十分常见的一个问题，诸如定长定宽或不定长宽的各类容器的垂直居中，其实都有很多种解决方案。而且在Css3的flexbox出现之后，解决各类居中问题变得更加容易了。搜了搜园子内关于flexbox的文章觉得很多不够详尽，故想借介绍flexbox的同时好好总结"
tags:
  - "clippings"
---
最近又遇到许多垂直居中的问题，这是Css布局当中十分常见的一个问题，诸如定长定宽或不定长宽的各类容器的垂直居中，其实都有很多种解决方案。而且在Css3的flexbox出现之后，解决各类居中问题变得更加容易了。搜了搜园子内关于flexbox的文章觉得很多不够详尽，故想借介绍flexbox的同时好好总结一番各类垂直居中的方法。由简至繁：

**行内元素的水平居中**    

要实现行内元素（<span>、<a>等）的水平居中，只需把行内元素包裹在块级父层元素（<div>、<li>、<p>等）中，并且在父层元素CSS设置如下：

|   |   |
|---|---|
|1<br><br>2<br><br>3|`#container{`<br><br>    `text-align``:``center``;`<br><br>`}`|

并且适用于文字，链接，及其inline或者inline-block、inline-table和inline-flex。

![](./_resources/%E3%80%90%E5%89%8D%E7%AB%AF%E6%94%BB%E7%95%A5%E3%80%91%E6%9C%80%E5%85%A8%E9%9D%A2%E7%9A%84%E6%B0%B4%E5%B9%B3%E5%9E%82%E7%9B%B4%E5%B1%85%E4%B8%AD%E6%96%B9%E6%A1%88%E4%B8%8Eflexbox%E5%B8%83%E5%B1%80/d27a4dd1024b9e304d85059d74e15aa0_MD5.jpg)

[Demo](http://runjs.cn/code/fd4bc28v) 

**块状元素的水平居中**    

要实现块状元素（display:block）的水平居中，我们只需要将它的左右外边距margin-left和margin-right设置为auto，即可实现块状元素的居中，要水平居中的块状元素CSS设置如下：

|   |   |
|---|---|
|1<br><br>2<br><br>3|`#``center``{`<br><br>    `margin``:``0` `auto``;`<br><br>`}`|

![](./_resources/%E3%80%90%E5%89%8D%E7%AB%AF%E6%94%BB%E7%95%A5%E3%80%91%E6%9C%80%E5%85%A8%E9%9D%A2%E7%9A%84%E6%B0%B4%E5%B9%B3%E5%9E%82%E7%9B%B4%E5%B1%85%E4%B8%AD%E6%96%B9%E6%A1%88%E4%B8%8Eflexbox%E5%B8%83%E5%B1%80/9ac112216198545598e441451b08bc93_MD5.jpg)

[Demo](http://runjs.cn/code/oxsa8aia)

**多个块状元素的水平居中**    

要实现多个水平排列的块状元素的水平居中，传统的方法是将要水平排列的块状元素设为display:inline-block，然后在父级元素上设置text-align:center，达到与上面的行内元素的水平居中一样的效果。

|   |   |
|---|---|
|1<br><br>2<br><br>3<br><br>4<br><br>5<br><br>6<br><br>7|`#container{`<br><br>    `text-align``:``center``;`<br><br>`}`<br><br>`#``center``{`<br><br>    `display``:inline-``block``;`<br><br>`}`|

![](./_resources/%E3%80%90%E5%89%8D%E7%AB%AF%E6%94%BB%E7%95%A5%E3%80%91%E6%9C%80%E5%85%A8%E9%9D%A2%E7%9A%84%E6%B0%B4%E5%B9%B3%E5%9E%82%E7%9B%B4%E5%B1%85%E4%B8%AD%E6%96%B9%E6%A1%88%E4%B8%8Eflexbox%E5%B8%83%E5%B1%80/774ae83816a160420ffbda299ba359e0_MD5.jpg)

[Demo](http://runjs.cn/code/t2mbfexa)

## **使用flexbox实现多个块状元素的水平居中**

在使用之前，首先介绍一下**flexbox**。

Flexbox布局（Flexible Box)模块旨在提供一个更加有效的方式制定、调整和分布一个容器里的项目布局，即使他们的大小是未知或者是动态的。是CSS3 中一个新的布局模式，为了现代网络中更为复杂的网页需求而设计。

Flexbox 已经被浏览器快速支持。Chrome 22+, Opera 12.1+, 和 Opera Mobile 12.1+ ，firefox18+已经支持了本文中所描述的 Flexbox。

## **学会使用flexbox**

要为元素设置flexbox布局，只需将display属性值设置为flex。

|   |   |
|---|---|
|1<br><br>2<br><br>3|`#container {`<br><br>    `display``: flex;`<br><br>`}`|

flexbox的默认为一个块级元素，如果需要定义为一个行内级的元素，同理：

|   |   |
|---|---|
|1<br><br>2<br><br>3|`#container {`<br><br>    `display``: inline-flex;`<br><br>`}`|

flexbox由伸缩容器和伸缩项目组成。通过设置元素的display属性为flex或者inline-flex可以得到一个伸缩容器。设置为flex的容器被渲染为一个块级元素，而设置为inline-flex的容器则渲染为一个行内元素。而每一个被设置为flex的容器，它的内部元素都将变成一个flex项目，即是一个伸缩项目。简单的说，flex 定义了伸缩容器内伸缩项目该如何布局。

回到正题，利用flexbox实现多块状元素的水平居中，只需要将父级容器的Css设置如下：

|   |   |
|---|---|
|1<br><br>2<br><br>3<br><br>4|`#container{`<br><br>    `justify-``content``:``center``;`<br><br>    `display``:flex;`<br><br>`}`|

![](./_resources/%E3%80%90%E5%89%8D%E7%AB%AF%E6%94%BB%E7%95%A5%E3%80%91%E6%9C%80%E5%85%A8%E9%9D%A2%E7%9A%84%E6%B0%B4%E5%B9%B3%E5%9E%82%E7%9B%B4%E5%B1%85%E4%B8%AD%E6%96%B9%E6%A1%88%E4%B8%8Eflexbox%E5%B8%83%E5%B1%80/085684416c62546d4ddd143b786f39f5_MD5.jpg)

[Demo](http://runjs.cn/code/pgwgqu1x)

**已知高度宽度元素的水平垂直居中**    

## **法一** 绝对定位与负边距实现

利用绝对定位，将元素的top和left属性都设为50%，再利用margin边距，将元素回拉它本身高宽的一半，实现垂直居中。核心CSS代码如下：

|   |   |
|---|---|
|1<br><br>2<br><br>3<br><br>4<br><br>5<br><br>6<br><br>7<br><br>8<br><br>9<br><br>10<br><br>11<br><br>12|`#container{`<br><br>    `position``:``relative``;`<br><br>`}`<br><br>`#``center``{`<br><br>    `width``:``100px``;`<br><br>    `height``:``100px``;`<br><br>    `position``:``absolute``;`<br><br>    `top``:``50%``;`<br><br>    `left``:``50%``;`<br><br>    `margin``:``-50px` `0` `0` `-50px``;`<br><br>`}`|

![](./_resources/%E3%80%90%E5%89%8D%E7%AB%AF%E6%94%BB%E7%95%A5%E3%80%91%E6%9C%80%E5%85%A8%E9%9D%A2%E7%9A%84%E6%B0%B4%E5%B9%B3%E5%9E%82%E7%9B%B4%E5%B1%85%E4%B8%AD%E6%96%B9%E6%A1%88%E4%B8%8Eflexbox%E5%B8%83%E5%B1%80/ddeed2042d4b3276911625ffdcea86cd_MD5.jpg)

[Demo](http://runjs.cn/code/vofzjlxc)

## **法二** 绝对定位与margin

这种方法也是利用绝对定位与margin，但是无需知道被垂直居中元素的高和宽。核心代码如下：

|   |   |
|---|---|
|1<br><br>2<br><br>3<br><br>4<br><br>5<br><br>6<br><br>7<br><br>8<br><br>9<br><br>10<br><br>11<br><br>12|`#container{`<br><br>    `position``:``relative``;`<br><br>`}`<br><br>`#``center``{`<br><br>    `position``:``absolute``;`<br><br>    `margin``:``auto``;`<br><br>    `top``:``0``;`<br><br>    `bottom``:``0``;`<br><br>    `left``:``0``;`<br><br>    `right``:``0``;`<br><br>`}`|

（同上故不再截图）

[Demo](http://runjs.cn/code/pbqtr8ut)

## **未知高度和宽度元素的水平垂直居中**    

**法一.  当要被居中的元素是inline或者inline-block元素**

当要被居中的元素是inline或者inline-block的时候，可以巧妙的将父级容器设置为display:table-cell，配合text-align:center和vertical-align:middle即可以实现水平垂直居中。  

核心代码如下：

|   |   |
|---|---|
|1<br><br>2<br><br>3<br><br>4<br><br>5<br><br>6<br><br>7<br><br>8<br><br>9|`#container{`<br><br>    `display``:``table-cell``;`<br><br>    `text-align``:``center``;`<br><br>    `vertical-align``:``middle``;`<br><br>`}`<br><br>`#``center``{`<br><br>`}`|

![](./_resources/%E3%80%90%E5%89%8D%E7%AB%AF%E6%94%BB%E7%95%A5%E3%80%91%E6%9C%80%E5%85%A8%E9%9D%A2%E7%9A%84%E6%B0%B4%E5%B9%B3%E5%9E%82%E7%9B%B4%E5%B1%85%E4%B8%AD%E6%96%B9%E6%A1%88%E4%B8%8Eflexbox%E5%B8%83%E5%B1%80/014dd7dfd77ebe81c1163cb50a8dc9a9_MD5.jpg)

[Demo](http://runjs.cn/code/zbeb6eby)

**法二. Css3显威力**  

利用Css3的transform，可以轻松的在未知元素的高宽的情况下实现元素的垂直居中。

核心代码如下：

|   |   |
|---|---|
|1<br><br>2<br><br>3<br><br>4<br><br>5<br><br>6<br><br>7<br><br>8<br><br>9<br><br>10|`#container{`<br><br>    `position``:``relative``;`<br><br>`}`<br><br>`#``center``{`<br><br>    `position``:` `absolute``;`<br><br>    `top``:` `50%``;`<br><br>    `left``:` `50%``;`<br><br>    `transform: translate(``-50%``,` `-50%``);`<br><br>`}`|

![](./_resources/%E3%80%90%E5%89%8D%E7%AB%AF%E6%94%BB%E7%95%A5%E3%80%91%E6%9C%80%E5%85%A8%E9%9D%A2%E7%9A%84%E6%B0%B4%E5%B9%B3%E5%9E%82%E7%9B%B4%E5%B1%85%E4%B8%AD%E6%96%B9%E6%A1%88%E4%B8%8Eflexbox%E5%B8%83%E5%B1%80/9ee7684bd7aebd55d3abb0ffea5d2802_MD5.jpg)

[Demo](http://runjs.cn/code/i0brxxuf)

**法三. flex布局轻松解决**

使用flex布局，无需绝对定位等改变布局的操作，可以轻松实现元素的水平垂直居中。

核心代码如下：

|   |   |
|---|---|
|1<br><br>2<br><br>3<br><br>4<br><br>5<br><br>6<br><br>7<br><br>8<br><br>9|`#container{`<br><br>    `display``:flex;`<br><br>    `justify-``content``:``center``;`<br><br>    `align-items:` `center``;`<br><br>`}`<br><br>`#``center``{`<br><br>`}`|

![](./_resources/%E3%80%90%E5%89%8D%E7%AB%AF%E6%94%BB%E7%95%A5%E3%80%91%E6%9C%80%E5%85%A8%E9%9D%A2%E7%9A%84%E6%B0%B4%E5%B9%B3%E5%9E%82%E7%9B%B4%E5%B1%85%E4%B8%AD%E6%96%B9%E6%A1%88%E4%B8%8Eflexbox%E5%B8%83%E5%B1%80/41b0ea3ae7c9eb782b80cf32f0f7f3f5_MD5.jpg)

[Demo](http://runjs.cn/code/cz1zt2qo)

## **总结**    

CSS3的transform和flex固然好用，但在项目的实际运用中必须考虑兼容问题，大量的hack代码可能会导致得不偿失。

某些浏览器仍需使用前缀写法:

|   |   |
|---|---|
|1<br><br>2<br><br>3<br><br>4|`.flexboxtest{`<br><br>  `display``: flex;`<br><br>  `display``: -webkit-flex; //Safari仍旧需要使用特定的浏览器前缀`<br><br>`}`|

浏览器对最新版本的flexbox 的支持情况如下：

- Chrome 29+
- Firefox 28+
- Internet Explorer 11+
- Opera 17+
- Safari 6.1+ (prefixed with -webkit-)
- Android 4.4+
- iOS 7.1+ (prefixed with -webkit-)

文中介绍的flex用法只是一小部分，flex还有着其他强大的功能。本文主要介绍水平垂直居中的方法，具体的flex教学，可以移步：[图解CSS3 Flexbox属性](http://www.w3cplus.com/css3/a-visual-guide-to-css3-flexbox-properties.html)

原创文章，文笔有限，才疏学浅，文中若有不正之处，万望告知。