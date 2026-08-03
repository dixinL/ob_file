---
title: "Mysql 两个字段合成一个字段显示_两个字段作为一个字段输出-CSDN博客"
source: "https://blog.csdn.net/qq_41725333/article/details/83900525"
created: 2026-01-28
description:
tags:
---
在工作中，有时会产生需要合并两个字段的情况使用下面都可以：

[CONCAT](https://so.csdn.net/so/search?q=CONCAT&spm=1001.2101.3001.7020)(str1,str2,...)

CONCAT\_WS(separator,str1,str2,...)

#### 1、CONCAT(str1,str2,...)

SELECT floorNo,unit,CONCAT(floorNo,unit)  FROM base\_room\_info

![](./_resources/Mysql_两个字段合成一个字段显示_两个字段作为一个字段输出-CSDN博客/117dd9b9eff32f1079f362e80fc4e7eb_MD5.png)

SELECT floorNo,unit,CONCAT(floorNo,unit,NULL)  FROM base\_room\_info

![](./_resources/Mysql_两个字段合成一个字段显示_两个字段作为一个字段输出-CSDN博客/000233caae4c68b72969080baa53bfdf_MD5.png)

**\*  concat中有一个参数为NULL，查出来的就为NULL**

#### 2、CONCAT\_WS(separator,str1,str2,...)

SELECT  CONCAT\_WS('-',floorNo,unit) from base\_room\_info

![](./_resources/Mysql_两个字段合成一个字段显示_两个字段作为一个字段输出-CSDN博客/4a8a2ffaa8092f6aa6c1a29829015779_MD5.png)

SELECT  CONCAT\_WS('-',floorNo,unit,NULL) from base\_room\_info

![](./_resources/Mysql_两个字段合成一个字段显示_两个字段作为一个字段输出-CSDN博客/c73e04c9575c29aa0d5368a35f21c55f_MD5.png)

#### 3、GROUP\_CONCAT(expr)

**group\_concat(\[DISTINCT\] 要连接的字段 \[Order BY ASC/DESC 排序字段\] \[Separator ‘分隔符’\])**

注：以recordId 分组，把money字段的值打印在一起，逗号分隔(默认)

SELECT GROUP\_CONCAT(money),recordId from m\_pay\_record    
GROUP BY recordId

![](./_resources/Mysql_两个字段合成一个字段显示_两个字段作为一个字段输出-CSDN博客/0a698755dda52c9f46a8c3fdf0323242_MD5.png)
