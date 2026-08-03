---
title: "Python中的itertools.permutations(关键词：itertools/permutations)_python报错itertools.permutations at 0xc582528报错-CSDN博客"
source: "https://blog.csdn.net/qq_33528613/article/details/79372174"
created: 2026-01-20
description:
tags:
  - "#编程语言"
  - "#Python"
  - "#itertools"
  - "#permutations"
---
通俗地讲，就是返回可迭代对象的所有数学[全排列](https://so.csdn.net/so/search?q=%E5%85%A8%E6%8E%92%E5%88%97&spm=1001.2101.3001.7020)方式。

```
Python 2.7.12 (default, Nov 20 2017, 18:23:56)
[GCC 5.4.0 20160609] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> from itertools import permutations
>>> permutations(['a', 'b', 'c'])
<itertools.permutations object at 0x7ff7b1411890>
>>> for item in permutations(['a', 'b', 'c']):
...     print item
...
('a', 'b', 'c')
('a', 'c', 'b')
('b', 'a', 'c')
('b', 'c', 'a')
('c', 'a', 'b')
('c', 'b', 'a')
```
```
>>> for i in itertools.permutations('123', 2):
...     print i
...
('1', '2')
('1', '3')
('2', '1')
('2', '3')
('3', '1')
('3', '2')
>>> itertools.permutations('123', 2)
<itertools.permutations object at 0x7f5addcca8f0>
```

参考文献：  
1\. [Python中itertools模块用法详解 - 脚本之家](http://www.jb51.net/article/55626.htm)；  
2\. [itertools.permutations - Python标准库](https://docs.python.org/2/library/itertools.html#itertools.permutations)。
