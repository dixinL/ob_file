---
title: "SVG Polygon元素详解-CSDN博客"
source: "https://blog.csdn.net/lujunql/article/details/6260628"
created: 2026-01-20
description:
tags:
  - "#图形"
  - "#web"
---
以下来源：[http://www.w3school.com.cn/svg/svg\_polygon.asp](http://www.w3school.com.cn/svg/svg_polygon.asp)

**<polygon> 标签用来创建含有不少于三个边的图形。**

### <polygon> 标签

<polygon> 标签用来创建含有不少于三个边的图形。

请把下面的代码拷贝到记事本，然后把文件保存为 "polygon1.svg"。把此文件放入您的 web 目录：

<?xml version="1.0" standalone="no"?>
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" 
"http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd">

<svg width="100%" height="100%" version="1.1"
xmlns="http://www.w3.org/2000/svg">

<polygon points="220,100 300,210 170,250"
style="fill:#cccccc;
stroke:#000000;stroke-width:1"/>

</svg>

#### 代码解释：

points 属性定义多边形每个角的 x 和 y 坐标

[查看例子](http://www.w3school.com.cn/svg/polygon1.svg)

下面的例子创建一个四边形：

<?xml version="1.0" standalone="no"?>
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" 
"http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd">

<svg width="100%" height="100%" version="1.1"
xmlns="http://www.w3.org/2000/svg">

<polygon points="220,100 300,210 170,250 123,234"
style="fill:#cccccc;
stroke:#000000;stroke-width:1"/>

</svg>

[查看例子](http://www.w3school.com.cn/svg/polygon2.svg)
