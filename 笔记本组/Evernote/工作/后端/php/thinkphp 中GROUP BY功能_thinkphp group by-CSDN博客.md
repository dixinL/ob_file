---
title: "thinkphp 中GROUP BY功能_thinkphp group by-CSDN博客"
source: "https://blog.csdn.net/qq_36602939/article/details/76854069"
created: 2026-01-21
description:
tags:
---
再比如，我要查询表：  
表名：a  
name fruit  
中国 苹果  
美国 香蕉  
日本 桃子  
中国 梨  
中国 木瓜  
  
  
我只用一次查询直接查出： 中国 水果数：3，美国水果数： 1，日本水果数：1；  

应该怎么写？

  

```
$data=$modal->field("count(*) as count,name")->group("name")->select();
```
