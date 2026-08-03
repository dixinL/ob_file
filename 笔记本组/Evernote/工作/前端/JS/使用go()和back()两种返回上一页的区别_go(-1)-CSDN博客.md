---
title: "使用go()和back()两种返回上一页的区别_go(-1)-CSDN博客"
source: "https://blog.csdn.net/qq_42618566/article/details/91045282"
created: 2026-01-26
description: "本文详细对比了浏览器中history.go与back方法的区别，包括它们对页面表单内容的影响及刷新行为。history.go(-1)会导致表单内容丢失并进行刷新，而back()则保留表单内容仅执行后退操作。"
tags:
  - "#返回上一页"
  - "#vue"
  - "#前端"
---
### go(-1): 原页面表单中的内容会丢失；

history.go(-1):后退+刷新；

history.go(1) ：前进

### back(): 原页表表单中的内容会保留；

history.back():后退 ；

history.back(0) 刷新；

history.back(1)：前进  
![](./_resources/使用go()和back()两种返回上一页的区别_go(-1)-CSDN博客/56de3d4cf288b6426f27e4c692e48024_MD5.png)
