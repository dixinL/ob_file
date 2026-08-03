---
title: "Python字典操作全解析-CSDN博客"
source: "https://blog.csdn.net/cadi2011/article/details/85857917"
created: 2026-01-20
description: "本文深入探讨Python字典的多种操作方式，包括创建、删除、修改、遍历及查找元素，通过具体代码示例详细讲解每种方法的使用场景与注意事项。"
tags:
  - "#python"
  - "#字典"
  - "#添加元素"
  - "#dict"
  - "#元素"
---
#### 手动推荐知识点

[字典创建](https://so.csdn.net/so/search?q=%E5%AD%97%E5%85%B8%E5%88%9B%E5%BB%BA&spm=1001.2101.3001.7020)\-> [创建字典](https://blog.csdn.net/cadi2011/article/details/86647835 "创建字典")（7种方式）

[删除元素](https://so.csdn.net/so/search?q=%E5%88%A0%E9%99%A4%E5%85%83%E7%B4%A0&spm=1001.2101.3001.7020)\-> [字典删除元素](https://blog.csdn.net/cadi2011/article/details/86612831 "字典删除元素")（6种方式）

修改元素-> [字典修改元素](https://blog.csdn.net/cadi2011/article/details/86610985 "字典修改元素")（4种方式）

遍历元素-> [字典遍历元素](https://blog.csdn.net/cadi2011/article/details/85838056 "字典遍历元素")（4种方式）

查找元素-> [字典查找元素](https://blog.csdn.net/cadi2011/article/details/86612426 "字典查找元素")（3种方式）

#### 本文使用代码

```
book_dict = {"price": 500, "bookName": "Python设计", "weight": "250g"}
```

#### 第一种方式：使用\[\]

```
book_dict["owner"] = "tyson"
```

说明：中括号指定key，赋值一个value，key不存在，则是添加元素（如果key已存在，则是修改key对应的value）

#### 第二种方式：使用update（）方法，参数为字典对象

```
book_dict.update({"country": "china"})
```

说明：使用dict的update（）方法,为其传入一个新的dict对象，key不存在则是添加元素！（如果这个新的dict对象中的key已经在当前的字典对象中存在了，则会覆盖掉key对应的value）

#### 第三种方式：使用update（）方法，参数为关键字参数

```
book_dict.update(temp = "无语中", help = "帮助")
```

说明：同样使用dict的update方法，但传入的是关键字参数，key不存在则是添加元素（key存在则是修改value）

注意：关键字参数形式，key对象只能是字符串对象

#### 第四种方式：使用update（）方法，参数为字典解包方式

```
my_temp_dict = {"name": "王员外", "age":18}book_dict.update(**my_temp_dict)
```

等同于

```
book_dict.update(name="王员外",age=18)
```

#### 注意：字典在Python3.5及其以下版本为无序的映射集合

1、字典无序：无序是指当你遍历字典的每一个元素时，与你添加元素的顺序、与你访问元素的顺序均无任何关联！（注意：从Python3.6开始，字典改为有序，详见Python官方文档）

2、当你遍历一个字典对象时，如果有序，与你添加元素的顺序一样，仅仅是个巧合而已，需要元素有序的字典请看OrderedDict
