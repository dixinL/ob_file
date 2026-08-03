---
title: "JS 中有趣的事实"
source: "https://segmentfault.com/a/1190000019824332"
published: 2019-07-23
created: 2026-01-21
description: "NaN是一个 number 类型。 而且，NaN 不等于它自己。 实际上NaN不等于任何东西，验证一个变量是否是 NaN 可以使用 isNaN() 方法来判断。"
tags:
  - "clippings"
---
> **阿里云最近在做活动，低至2折，有兴趣可以看看：**  
> [https://promotion.aliyun.com/...](https://link.segmentfault.com/?enc=Uuf4ODYWEhH%2BwzLdEy4KBw%3D%3D.CwmlcJlM0LRUoH3W6G0c1aKqkVi8jJb67egVOagWgWztpTyt4rD%2FhwI13mQDhRHwwSxC2yCX3h348E2De7GPxeKvJ4RwqvScSP1QsYScaIA%3D)

---

**为了保证的可读性，本文采用意译而非直译。**

使用 JS 有很多有趣的地方。尽管工程师们每天都在与之打交道，但仍有一些语言没有被开发出来。本广将介绍一些你可能想不到的JS特性。

## NaN 是一个 number 类型

`NaN` 是一个 `number` 类型。 而且， `NaN` 不等于它自己。 实际上 `NaN` 不等于任何东西，验证一个变量是否是 `NaN` 可以使用 `isNaN()` 方法来判断。

```csharp
> typeof(NaN)
"number"

> NaN === NaN
false
```

## null 是一个对象

`null` 是一个对象。 听起来奇怪！ 对？ 但这是事实。

```csharp
> typeof(null)
"object"
```

在这种情况下， `null` 表示没有值。因此， `null` 不应该是 `Object` 的实例。

```javascript
> null instanceof Object
false
```

## undefined 可以被定义

`undefined` 不是 JS 中的保留关键字， 你可以为其指定值也不会报错，如果声明一个变量没有赋值，默认为 `undefined`

```javascript
> var some_var;
undefined
> some_var == undefined
true
> undefined = 'i am undefined'
```

## 0.1 + 0.2 不等于 to 0.3

在JavaScript中， `0.1 +0.2 == 0.3` 返回 `false` 。 事实是，javascript 将浮点数存储为二进制。

```shell
> 0.1 + 0.2
0.30000000000000004
> 0.1 + 0.2 == 0.3
false
```

## Math.max() 比 Math.min() 小

`Math.max() > Math.min()` 返回 `false` 的事实看起来是错误的，但实际上它是正确的。

如果没有参数传给 `min()` 或 `max()` ，那么它将返回以下值。

```javascript
> Math.max()
-Infinity
> Math.min()
Infinity
```

## 018 - 045 = -19

在JavaScript中，前缀 `0` 会把任何数字转换成八进制。但是，八进制中不使用 `8` ，任何包含 `8` 的数字都将被无声地转换为常规的十进制数字。

```shell
> 018 - 045
-19
```

因此， `018-017` 实际上等于十进制表达式 `18-37` ，因为 `045` 是八进制，但 `018` 是十进制。

## 函数可以自执行

只需创建一个函数，并在调用其他函数时立即调用它，并使用 `()` 语法

```javascript
> (function()  { console.log('I am self executing');  })();
I am self executing
```

## 括号的位置问题

```javascript
\`return\` 语句后面没有东西的时候它什么都不返回。 实际上，JS 后面 \`return\` 添加一个 \`;\`。

> function foo() {
   return
   {
      foo: 'bar'
   }
}
> foo(); 
undefined

> function foo() {
   return {
      foo: 'bar'
   }
}
> foo(); 
{foo: "bar"}
```

## 没有整数数据类型

在 JS 中，没有 `int` （整数）数据类型。 所有数字均为 `Number` 类型。 实际上它将 `int` 数的浮点值存储在内存上。

## sort() 函数自动类型转换

`sort()` 函数自动将值转换为字符串，这就会导致奇怪的事情发生。

```shell
> [1,5,20,10].sort()
(4) [1, 10, 20, 5]
```

但是，它可以通过比较来解决:

```
> [1,5,20,10].sort(function(a, b){return a - b});
(4) [1, 10, 20, 5]
```

## 数组和对象的和

```yaml
> !+[]+!![]+!![]+!![]+!![]+!![]+!![]+!![]+!![]
9
> {} + []
0
> [] + {}
"[object Object]"
> [] + []
""
> {} + {}
"[object Object][object Object]"
> {} + [] == [] + {}
true
```

## 交流

干货系列文章汇总如下，觉得不错点个Star，欢迎 加群 互相学习。

> [https://github.com/qq44924588...](https://link.segmentfault.com/?enc=y11hGwPqz4VRsO4KrHxYrg%3D%3D.rDLcj976sW5pTdIwL7L%2FDFJ3liqsfEzuILXwor7Fvbb0LVZwBnGrCbxg6xrUKm%2Fe)

