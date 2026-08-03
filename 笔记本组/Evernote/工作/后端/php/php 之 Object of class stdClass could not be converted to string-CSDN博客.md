---
title: "php 之 Object of class stdClass could not be converted to string-CSDN博客"
source: "https://blog.csdn.net/zunguitiancheng/article/details/22586693"
created: 2026-01-21
description: "本文详细介绍了在PHP中处理输出class stdClass 类型对象的方法，通过使用 var\_dump() 函数获取对象结构，并展示了如何从对象中提取所需信息进行正确输出。"
tags:
---
今天用Php进行输出时遇到了如下错误：

**Catchable fatal error**: Object of class stdClass could not be converted to string in **……\\\*\*\*.php** on line **10**

**具体错误是语句：echo $result;**  
从错误说明中可知$result是class stdClass类型，我们用var\_dump()函数进行了输出，此函数显示关于一个或多个表达式的结构信息，包括表达式的类型与值。数组将递归展开值，通过缩进显示其结构。 语句为

var\_dump($result);

显示结果为：

object(stdClass)＃2 (1) { \["return"\]=> string(46) "Hello, My Friend!"}

很明显，我们想要输出的结果就是“Hello,My Friend!”，代表的就是这个类对象中return变量的值，因此，我们可用如下语句输出我们想要的值：

echo $result->return;

替代原来的echo $result；

转载本文请注明出处：[http://hi.baidu.com/%B9%FA%BC%D9%B2%BB%C2%C3%D3%CE/blog/item/9a79d672460113210dd7da75.html](http://hi.baidu.com/%B9%FA%BC%D9%B2%BB%C2%C3%D3%CE/blog/item/9a79d672460113210dd7da75.html)

[http://hi.baidu.com/zhouence/item/538b613569c88b96b711db9e](http://hi.baidu.com/zhouence/item/538b613569c88b96b711db9e)
