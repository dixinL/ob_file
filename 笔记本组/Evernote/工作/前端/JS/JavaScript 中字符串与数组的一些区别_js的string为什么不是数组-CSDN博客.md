---
title: "JavaScript 中字符串与数组的一些区别_js的string为什么不是数组-CSDN博客"
source: "https://blog.csdn.net/qq_40993415/article/details/89884601"
created: 2026-01-28
description: "博客介绍了JavaScript中字符串和数组的特性差异。字符串是不可变的，其成员函数不改变原始值，而是返回新字符串；数组是可变的，成员函数在原始值上操作。还提及字符串反转问题，数组有reverse()方法，字符串需先转数组处理，简单字符串适用，复杂字符不适用。"
tags:
  - "#JavaScript"
---
JavaScript 中字符串是不可变的，而数组是可变的  
![](./_resources/JavaScript_中字符串与数组的一些区别_js的string为什么不是数组-CSDN博客/70c5d310dcf3bc25533524458a2ec170_MD5.png)  
![](./_resources/JavaScript_中字符串与数组的一些区别_js的string为什么不是数组-CSDN博客/901d157fa42c40cd283a51af506b61a6_MD5.png)  
字符串不可变是指 字符串的成员函数不会改变其原始值，而是创建并返回一个新的字符串。而数组的成员函数都是在其原始值上进行操作。

还有一个不同点在与字符串反转（JS常见面试问题）。  
数组有reverse()的方法，而字符串没有。![](./_resources/JavaScript_中字符串与数组的一些区别_js的string为什么不是数组-CSDN博客/b86690f00bb377ecf3d9cf8f449a7c33_MD5.png)  
可以通过先将字符串转换成数组，处理完成后再转换成字符串![](./_resources/JavaScript_中字符串与数组的一些区别_js的string为什么不是数组-CSDN博客/cea2b0a1fda2540496a3d30c19864801_MD5.png)  
上述方法适用于简单字符串，而对于包含复杂字符（Unicode，如星号、多字节字符）则不适用
