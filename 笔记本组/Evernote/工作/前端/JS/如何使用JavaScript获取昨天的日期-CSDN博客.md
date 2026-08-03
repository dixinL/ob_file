---
title: "如何使用JavaScript获取昨天的日期-CSDN博客"
source: "https://blog.csdn.net/cuk0051/article/details/108342846"
created: 2026-01-28
description: "本文介绍了一种在JavaScript中获取昨天日期的方法。通过创建当前日期的实例，然后使用setDate()方法减去一天，即可轻松实现。即使在每月第一天，JavaScript也能智能地返回上个月的最后一天。"
tags:
  - "#javascript"
  - "#java"
  - "#ios"
  - "#ViewUI"
---
Well, first you get the date at the current time (today), then you subtract a day from it:

好吧，首先获取当前时间(今天)的日期，然后从中减去一天：

```
const today = new Date()const yesterday = new Date(today) yesterday.setDate(yesterday.getDate() - 1) today.toDateString()yesterday.toDateString()
```

We use the `setDate()` method on `yesterday`, passing as parameter the current day minus one.

我们在`yesterday`使用`setDate()`方法，将当前日期减一作为参数传递。

Even if it’s day 1 of the month, JavaScript is logical enough and it will point to the last day of the previous month.

即使是每月的第一天，JavaScript也足够逻辑，它将指向上个月的最后一天。

> 翻译自: [https://flaviocopes.com/how-to-get-yesterday-date-javascript/](https://flaviocopes.com/how-to-get-yesterday-date-javascript/)

相关资源：[js*获取*当前时间*(**昨天*、今天、明天*)*\_js*获取*当前时间,js*获取*明天的...](https://download.csdn.net/download/weixin_38651468/12988841?spm=1001.2101.3001.5697)
