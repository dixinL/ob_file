---
title: "Python判断列表中是否存在某元素_判断列表中是否有某元素-CSDN博客"
source: "https://blog.csdn.net/u014769180/article/details/83896266"
created: 2026-01-20
description: "本文详细介绍了Python中的成员运算符（in, not in）和身份运算符（is, is not），并通过实例展示了如何使用这些运算符来检查元素是否存在于序列中，以及判断两个变量是否引用同一对象。"
tags:
---
### **成员运算符**

| 运算符    | 描述                               |
| ------ | -------------------------------- |
| in     | 如果在指定的序列中找到值返回 True，否则返回 False   |
| not in | 如果在指定的序列中没有找到值返回 True，否则返回 False |

**实例：**

```
#-*- coding:utf-8 -*- python 3.6.2

lista=[1,'5','s','cf']
if 1 in lista:
    print('1 在列表lista中')
if '1' in lista:
    print('"11" 在列表lista中')
if 'cf' in lista:
    print('cf 在列表lista中')
if 'ss' in lista:
    print('ss 在列表lista中')
```

结果：

> 1 在列表lista中  
> cf 在列表lista中

### **身份运算符**

| 运算符 | 描述 |
| --- | --- |
| is | is 是判断两个标识符是不是引用自一个对象 |
| is not | is not 是判断两个标识符是不是引用自不同对象 |

```
#-*- coding:utf-8 -*- python 3.6.2
a=1
b=1
lista=[1,'5','s','cf']
listb=[1,'5','s','cf']

if a is b:
    print('a=b')
if listb is lista:
    print('lista is listb')
if lista == listb:
    print('lista=listb')
```

结果：

> a=b  
> lista=listb

is 与 == 区别：  
is 用于判断两个变量引用对象是否为同一个， == 用于判断引用变量的值是否相等。
