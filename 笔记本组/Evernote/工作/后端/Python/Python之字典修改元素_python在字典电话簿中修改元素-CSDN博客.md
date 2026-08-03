---
title: "Python之字典修改元素_python在字典电话簿中修改元素-CSDN博客"
source: "https://blog.csdn.net/cadi2011/article/details/86610985"
created: 2026-01-20
description: "本文详细介绍四种更新Python字典的方法：直接使用方括号、update方法的不同用法，包括使用关键字参数、解包字典及更新整个字典对象，帮助读者掌握高效操作字典的技能。"
tags:
---
#### 本文中使用的字典对象：

smart\_girl = {"name":"yuan wai", "age": 25}

**第一种方式：\[key\]**

```
smart_girl["age"] = 35
```

说明：字典中存在key时为修改value、不存在key则是添加key-value到字典中

####  

#### 第二种方式：update方法（使用关键字参数）

```
smart_girl.update(name = "tyson", age = 80)
```

说明：update方法执行时，dict中未找到对应的key，也会自动添加一个key-value到字典中

####  

#### 第三种方式：update方法（使用解包字典）

```
smart_girl.update(**{"age":50})
```

等同于

```
smart_girl.update(age=50)
```

#### 第四种方式：update方法（使用字典对象）   

```
smart_girl.update({"name": "da ye", "age" : 30, "address" : "beijing "})
```

说明：update方法里面也可以直接处理一个dict对象
