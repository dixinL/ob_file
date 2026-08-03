---
title: "函数的rest参数_函数的 rest 形参-CSDN博客"
source: "https://blog.csdn.net/hjc256/article/details/86542058"
created: 2026-01-28
description: "本文详细介绍了ES6中新增的Rest参数功能，演示了如何使用Rest参数收集并处理函数中的多个参数，比较了Rest参数与传统arguments对象的区别，强调了Rest参数在函数参数处理上的便利性和高效性。"
tags:
  - "#函数"
  - "#javascript"
  - "#ES6"
---
如果想要实现为函数传入多个参数，那么可以使用`arguments`对象，例如

```
function foo(){
    for(let num of arguments){
        console.log(num);
    }
}
foo(1,2,3);
/*
1
2
3
*/
```

可是我们都知道`arguments`只是一个类似数组的对象而并不是数组，所以如果我们想使用一些数组上的方法例如`sort`方法就很不方便。

ES6中新增加了`rest`参数（形式为`...变量名`）。所谓的`rest`，顾名思义就是获取剩余的参数，函数中所有多余的参数都会放进数组中然后赋值给这个`rest`参数。

```
function foo(...args){
    console.log(args);
}

foo(1,2,3,4,5,6);   //[1,2,3,4,5,6]
```

**需要注意的是，由于是获取“剩余”的参数，也就是说`rest`参数后面不允许再有其他的参数，否则就会报错。**
