---
title: "input 关于 checked属性的值_input type=checked-CSDN博客"
source: "https://blog.csdn.net/Hanhanyoona/article/details/81032473#comments_10921107"
created: 2026-01-21
description: "本文探讨了HTML中input类型为复选框时checked属性的处理方式。不论checked属性值为何，复选框都会被选中。文章进一步解释了这是由于浏览器会将HTML属性统一转换为字符串形式。"
tags:
  - "#input"
  - "#checked"
  - "#HTML"
---
input的type=checked 则是一个复选框，它是否被选中取决于checked属性。关于checked属性的值有一个有趣的现象：
```
<input type="checkbox" checked="checked">	<input type="checkbox" checked="true">	<input type="checkbox" checked="false">	<input type="checkbox" checked="">	<input type="checkbox" checked=null>	<input type="checkbox" checked=undefined>	<input type="checkbox" checked=0>	<input type="checkbox" checked>	<input type="checkbox" checked=asdfasdfasdf>
```

不管checked属性的值为什么，复选框都是被选中状态。

![](./_resources/input_关于_checked属性的值_input_type=checked-CSDN博客/82058081a24c89a95017d2cdb34ebd1f_MD5.png)  

为什么呢？

我们可以看一下DOM树![](./_resources/input_关于_checked属性的值_input_type=checked-CSDN博客/98214e4f1c3c2f583b60782c28317a81_MD5.png)发现checked属性的值都变为字符串了。这是因为浏览器会对HTML的属性做处理。
