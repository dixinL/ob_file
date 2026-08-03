---
title: "element table表格去掉白边的方式_element table 切换表格闪烁有白边-CSDN博客"
source: "https://blog.csdn.net/m0_37780367/article/details/105198955"
created: 2026-01-20
description: "本文详细介绍了在使用el-table组件时，加入gutter属性导致的边框错位及白边现象，并提供了一种有效的CSS样式解决方案，帮助开发者解决这一常见问题。"
tags:
---
el-table使用:gutter属性时，在表格中会出现border错位，出现白边的现象，解决方式如下：

```
body .el-table th.gutter{   /*解决el-table加了gutter后 边框出现白边*/
    display: table-cell!important;  
}
```
