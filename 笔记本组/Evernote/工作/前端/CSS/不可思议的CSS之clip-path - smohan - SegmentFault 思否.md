---
source: https://segmentfault.com/a/1190000010936207
---
本文首发于 **[我的博客](https://smohan.net/blog/eutcdc)**

曾经和某位朋友在聊天中讨论过这样一个话题：综合90%的网站的布局以及页面中的元素不是方的，就是圆的。就像所有的颜色都是由三原色（`RGB`）构成的一样，所有规则的形状似乎也都是由方和圆组成的；抛开设计效果的好看与否不说，似乎不规则的设计在实现（CSS）成本上也是一个麻烦，毕竟在`CSS3`之前，我们实现一个圆都要切图，更何况那些复杂的多边形。好在`CSS3`时代的到来，尤其是`CSS3`在借鉴并增加了众多`SVG`属性的今天，使用纯`CSS`绘制一个多边形已经不再是什么难事。文章中要介绍的`clip-path`这个属性也是一个借鉴了`SVG`的`clipPath`的借鉴品（确切的说应该是css `clip`属性（已被废弃）的替代品，svg `clip-path`属性的延伸品?）。

### clip-path介绍

`clip-path` 直译过来就是裁剪路径，使用SVG或形状定义一个HTML元素的可见区域的方法。想象一下你在`Photoshop`中勾勒路径的场景。[MDN](https://developer.mozilla.org/zh-CN/docs/Web/CSS/clip-path)上是这样介绍 `clip-path`的：

> clip-path属性可以防止部分元素通过定义的剪切区域来显示，仅通过显示的特殊区域。剪切区域是被URL定义的路径代替行内或者外部svg，或者定义路线的方法例如circle().。clip-path属性代替了现在已经弃用的剪切 clip属性。

文字过于苦涩，直接来看看效果：

#### 效果演示

截图基于`clip-path`在线神器 - <http://bennettfeely.com/clippy> 。一个用来生成各种形状（包括随意拖拉自定义）并且可以直接生成代码的网站。 博客 [前端WEB圈](https://smohan.net/links) 页面banner上的形状就直接使用该网站生成。

![](./_resources/不可思议的CSS之clip-path_-_smohan_-_SegmentFault_思否/1460000010936212.gif)

效果虽然吊炸天，兼容性却是个问题。

#### 兼容性

`clip-path`目前兼容性较差，IE和Edge直接不支持，考虑兼容性的同学可以暂时等等?。由于浏览器更新换代太快，很难说一段时间后`clip-path`的兼容性又是如何，因此这里不再截图，可以直接[点击这里](https://caniuse.com/#search=clip-path)来查看。

#### 基本语法

    <clip-source> | [ <basic-shape> || <geometry-box> ] | none
    
    /*属性说明*/
    <clip-source> = <url>
    <basic-shape> = <inset()> | <circle()> | <ellipse()> | <polygon()>
    <geometry-box> = <shape-box> | fill-box | stroke-box | view-box

### 语法详解和示例

为了更明显的表示裁剪区域，我给每个demo添加了同样宽高的透明背景，其中色块表示被裁剪后的部分，透明背景表示被裁剪的区域。

_同时，文章底部有demo可运行查看具体效果。**透明区域表示被裁剪的区域**_

#### 基本图形：inset

> `inset()` : 定义一个矩形 。注意，定义矩形不是`rect`，而是 **`inset`**。

    //语法
    inset( <length-percentage>{1,4} [ round <border-radius> ]? )
    //说明
    inset()可以传入5个参数，分别对应top,right,bottom,left的裁剪位置,round radius（可选，圆角）
    
    //示例
    clip-path: inset(2em 3em 2em 1em round 2em);

![](./_resources/不可思议的CSS之clip-path_-_smohan_-_SegmentFault_思否/1460000010936213.png)

#### 基本图形：circle

> `circle()` : 定义一个圆 。

    //语法
    circle( [ <shape-radius> ]? [ at <position> ]? )
    //说明
    circle()可以传人2个可选参数；
    1. 圆的半径，默认元素宽高中短的那个为直径，支持百分比
    2. 圆心位置，默认为元素中心点
    //半径公式
    如果半径使用百分比：圆的半径 = (sqrt(width^2+height^2)/sqrt(2)) * 百分比 
    
    //示例
    clip-path: circle(30% at 150px 120px);

![](./_resources/不可思议的CSS之clip-path_-_smohan_-_SegmentFault_思否/1460000010936214.png)

#### 基本图形：ellipse

> `ellipse()` : 定义一个椭圆 。

    //语法
    ellipse( [ <shape-radius>{2} ]? [ at <position> ]? )
    //说明
    ellipse()可以传人3个可选参数；
    1. 椭圆的X轴半径，默认是宽度的一半，支持百分比
    2. 椭圆的Y轴半径，默认是高度的一半，支持百分比
    3. 椭圆中心位置，默认是元素的中心点
    
    //示例
    clip-path: ellipse(45% 30% at 50% 50%);

![](./_resources/不可思议的CSS之clip-path_-_smohan_-_SegmentFault_思否/1460000010936215.png)

#### 基本图形：polygon

> `polygon()` : 定义一个多边形 。

    //语法
    polygon( <fill-rule>? , [ <length-percentage> <length-percentage> ]# )
    //说明
    <fill-rule>可选，表示填充规则用来确定该多边形的内部。可能的值有nonzero和evenodd,默认值是nonzero
    后面的每对参数表示多边形的顶点坐标（X,Y），也就是连接点
    
    //示例
    clip-path: polygon(50% 0,100% 50%,0 100%);

![](./_resources/不可思议的CSS之clip-path_-_smohan_-_SegmentFault_思否/1460000010936216.png)

### 使用demo浪起来

如果无法显示，请自备梯子?，你懂得~??

#### [clip-path-demo](https://codepen.io/smohan/full/BdOoyP/)

### 综合实例

如上知识点再加上CSS3的`animation`动画和`linear-gradient`渐变属性，就可以完成 [前端WEB圈](https://smohan.net/links) 页面上的多形状动画Banner效果：
![](./_resources/不可思议的CSS之clip-path_-_smohan_-_SegmentFault_思否/1460000010936217.png)

#### 核心样式

    .shape1 {
      background-image: linear-gradient(to bottom right, #183de7, #48cffe 80%);
      clip-path: inset(0 0 0 0 round 100px);
    }
    .shape2 {
      clip-path: inset(0 0 0 0 round 100px);
      background-image: linear-gradient(to bottom right, #183de7, #48cffe 80%);
      transform: rotate(45deg);
    }
    .shape3 {
      width: 960px;
      height: 960px;
      border-radius: 50%/100% 0;
      background: #00ffff;
    }
    .shape4,.shape5 {
      clip-path: circle();
      background-image: linear-gradient(to right, #0db54c, #00697b 40%);
    }
    .shape6 {
      clip-path: polygon(0 0, 50% 100%, 100% 0);
      background-image: linear-gradient(to right, #f76b71, #a41058 60%);
    }

#### 在线DEMO

#### [clip-path-animation](https://codepen.io/smohan/full/oePqZw/)

### 其他属性

除了 `inset`, `circle`等 `basic-shape`属性外，`clip-path`还具有`url`, `geometry-box`等属性值，具体可以参考[MDN](https://developer.mozilla.org/zh-CN/docs/Web/CSS/clip-path)上的介绍。

### 总结

在`clip-path`之前，我们可以利用盒模型，利用`border-radius`, `border`，`transform`，`box-shadow`等来创建诸如矩形，圆形，椭圆，三角形等一些简单的形状，`clip-path`为我们提供了多边形的创建方案，尽管它现在的支持性，兼容性还不是很好，但我们完全可以在一些特定的场景下使用它来代替图片了。当然，`clip-path`的作用不仅仅是如我上面介绍的那般简单，她还有很多奇妙的用处，尤其是配合动画一起使用，感兴趣的同学可以深入之……

### 参考

* <https://developer.mozilla.org/zh-CN/docs/Web/CSS/clip-path>

* <https://caniuse.com/#search=clip-path>
* <http://bennettfeely.com/clippy/>

本文首发于 **[我的博客](https://smohan.net/blog/eutcdc)**
