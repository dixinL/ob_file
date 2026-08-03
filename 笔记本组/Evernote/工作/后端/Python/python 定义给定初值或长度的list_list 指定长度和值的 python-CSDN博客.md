---
title: "python 定义给定初值或长度的list_list 指定长度和值的 python-CSDN博客"
source: "https://blog.csdn.net/u011032846/article/details/50461004"
created: 2026-01-20
description: "本文详细介绍了 Python 中 list 的创建及基本操作方法，包括如何生成数值递增的 list，以及常用的 list 方法如 append、insert、pop 等，并提供了具体的使用示例。"
tags:
---
1. 给定初值v，和长度l，定义list s

![](./_resources/python_定义给定初值或长度的list_list_指定长度和值的_python-CSDN博客/66f857532e4aee154075b0e7ff6b6461_MD5.jpg) 

或者：

![](./_resources/python_定义给定初值或长度的list_list_指定长度和值的_python-CSDN博客/6ca43f705107394c51172ee561333946_MD5.jpg) 

  

  

2.  产生一个数值递增list

2.1 从0开始以1递增

![](./_resources/python_定义给定初值或长度的list_list_指定长度和值的_python-CSDN博客/c9dde6168ccf80defbb4495c288473ef_MD5.jpg) 

2.2 在\[a,b)区间上以1递增

![](./_resources/python_定义给定初值或长度的list_list_指定长度和值的_python-CSDN博客/3d1816c514e1943abef8ad21a72780b5_MD5.jpg) 

2.3 在\[a,b)区间上以c递增

![](./_resources/python_定义给定初值或长度的list_list_指定长度和值的_python-CSDN博客/506affb1b5061909211dede546e7385d_MD5.jpg) 

  

  

3. list的基本操作

```
L.append(var)   #追加元素L.insert(index,var) L.pop(var)      #返回最后一个元素，并从list中删除之L.remove(var)   #删除第一次出现的该元素L.count(var)    #该元素在列表中出现的个数L.index(var)    #该元素的位置,无则抛异常 L.extend(list)  #追加list，即合并list到L上L.sort()        #排序L.reverse()     #倒序
```
