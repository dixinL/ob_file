---
title: "【动画演示】：JS 作用域链不在话下"
source: "https://segmentfault.com/a/1190000021387573"
published: 2019-12-30
created: 2026-02-26
description: "点赞再看，养成习惯本文 GitHub [链接] 上已经收录，更多往期高赞文章的分类，也整理了很多我的文档，和教程资料。欢迎Star和完善，大家面试可以参照考点复习..."
tags:
  - "clippings"
---
> 作者：Lydia Hallie  
> 译者：前端小智  
> 来源：dev

> **点赞再看，养成习惯**
> 
> **本文 `GitHub` [https://github.com/qq44924588...](https://link.segmentfault.com/?enc=%2F4xXvCDBZGIVo%2BBv7R6e5Q%3D%3D.NElrH1eQx1pqO684QDpfB%2B%2FtZRxI%2FQohnEuZ%2BsL7Dzu63KYDJkQ6v1kPhUosPTfF) 上已经收录，更多往期高赞文章的分类，也整理了很多我的文档，和教程资料。欢迎Star和完善，大家面试可以参照考点复习，希望我们一起有点东西。**

---

本篇我们来看看啥是作用域以及作用域链，首先，来看看下面的代码：

```javascript
const name = "Lydia"
const age = 21
const city = "San Francisco"

function getPersonInfo() {
  const name = "Sarah"
  const age = 22

  return \`${name} is ${age} and lives in ${city}\`
}

console.log(getPersonInfo())
// Sarah is 22 and lives in San Francisco
```

我们调用 `getPersonInfo` 函数，它返回一个包含姓名、年龄和城市变量值的字符串:`Sarah is 22 and lives in San Francisco` 。但是,`getPersonInfo` 函数中不包含变量 `city` ，它是怎么取到 `city` 的值？

首先，JS 引擎为不同的上下文设置内存空间。我们有默认的全局上下文(浏览器中的 `window` 、Node 中的 `global` )，以及已经调用的 `getPersonInfo` 函数的本地上下文，每个上下文还有 **一个作用域链** 。

对于 `getPersonInfo` 函数，作用域链看起来是这样的：

![](./_resources/【动画演示】：JS_作用域链不在话下/389128c8b0178cfaf9cb63345ff3eafb_MD5.png)

作用域链基本上是对对象的“引用链”，其中包含对在执行上下文中可引用的值(和其他作用域)的引用。作用域是在创建执行上下文时创建的，这说明它是在运行时创建的。

在本文中，不会讨论 **激活对象** 或执行上下文，我们只关注作用域。 在以下示例中，执行上下文中的键/值对表示使**作用域链**对变量的引用。

![](./_resources/【动画演示】：JS_作用域链不在话下/421f5813e5408c79bbc940f7a8db5e43_MD5.png)

**全局执行上下文(GLOBAL EXECUTION CONTEXT)** 的作用域链引用了 `3` 个变量:值为 `Lydia` 的 `name` 、值为 `21` 的 `age` 和值为 `San Francisco` 的 `city` 。在 **本地执行上下文(LOCAL EXECUTION CONTEXT)** 中，我们引用了两个变量:`name` 值为 `Sarah`, `age` 值为 `22` 。

当我们试图访问 `getPersonInfo` 函数中的变量时，JS引擎首先检查局部作用域链。

![](./_resources/【动画演示】：JS_作用域链不在话下/281d3926b2ceb73ddc201b0b0569a582_MD5.gif)

本地作用域链有一个 `name` 和 `age` 的引用!name的值是Sarah, age的值是22。但是现在，当它试图访问 `city` 变量时会发生什么？

为了找到变量 `city` 的值，JS 引擎沿着作用域链向上查找，直到在外部作用域内为找到了一个 `city` 的值，本地作用域有一个引用，在本例中是 **全局对象** 。

![](./_resources/【动画演示】：JS_作用域链不在话下/c8c5cb9a1ba6f00e5db0d416b8e15a6d_MD5.gif)

在全局上下文中，我们用 `San Francisco` 的值声明了变量 `city` ，因此有一个对变量 `city` 的引用。现在我们有了变量的值，函数 `getPersonInfo` 可以返回字符串 `Sarah is 22 and lives in San Francisco ` 。

我们可以沿着作用域链向下走，但是我们不能沿着作用链向上走，这可能会让人困惑，因为我们大都会说“向上”而不是“向下”，所以换一种说法:你可以进入外部作用域，但不能进入内部作用域，可以把它想象成瀑布模型：

![](./_resources/【动画演示】：JS_作用域链不在话下/2d9b20b59e941db2ea0e499961a9e5fc_MD5.png)

更深的嵌套：

![](./_resources/【动画演示】：JS_作用域链不在话下/94b6a3dff56a3f7b1ab105db9ac62829_MD5.png)

以这段代码为例：

![](./_resources/【动画演示】：JS_作用域链不在话下/1f8e2f33b3dfce24e4a251c06582ff1b_MD5.png)

这个跟上个例子代码几乎是一样的，但是有一个很大的区别:我们现在只在`getPersonInfo`函数中声明`city`，而不在全局作用域中。这里也没有调用`getPersonInfo`函数，所以也没有创建本地上下文。然而，我们试图在全局上下文中访问`name`、`age`和`city`的值。

![](./_resources/【动画演示】：JS_作用域链不在话下/1547a3c76f8bfc797ceb243b4f7ccbcc_MD5.gif)

这里分抛出一个`ReferenceError`异常，因为 JS 在全局范围内找不到一个名为`city`的变量的引用，因为已处于顶部作用域，也没法向上的作用域查找了。

通过这种方式，我们可以将作用域用作“保护”变量并重新使用变量名的方法。

除了全局作用域和局部作用域之外，还有一个 **块作用域** 。使用 `let` 或 `const` 关键字声明的变量的作用域就是块作用域。

```javascript
const age = 21

function checkAge() {
  if (age < 21) {
    const message = "You cannot drink!"
    return message
  } else {
    const message = "You can drink!"
    return message
  }
}
```

可以将上面的作用域可视化为：

![clipboard.png](Evernote/%E5%B7%A5%E4%BD%9C/%E5%89%8D%E7%AB%AF/%E6%BA%90%E7%A0%81%E8%A7%A3%E6%9E%90/_resources/%E3%80%90%E5%8A%A8%E7%94%BB%E6%BC%94%E7%A4%BA%E3%80%91%EF%BC%9AJS_%E4%BD%9C%E7%94%A8%E5%9F%9F%E9%93%BE%E4%B8%8D%E5%9C%A8%E8%AF%9D%E4%B8%8B/ebdb4da2f7c886188f49fad8a33fcd56_MD5.png "clipboard.png")

这里有一个全局作用域、一个函数作用域和两个块作用域。我们可以两次声明变量 `message` ，因为message 变量处在不同的作用域中。

**快速回顾：**

- 可以将“作用域链”看作是在当前上下文中访问的值的引用链。
- 作用域还可以重用在该该作用域链上定义的变量名，因为它会沿着作用域链向上查找。

---

原文： [https://dev.to/lydiahallie/ja...](https://link.segmentfault.com/?enc=Bnt45UVnTWAKpg%2BF4ZwoEA%3D%3D.2x47Zyzgv8JAU%2F0ur%2FtabLa2cUJiaNeAxcUlwi%2FXFLQFzGqRvX%2FJ0nqM6eq%2Fbc1qXHf7kzuXuOzNTkvApKM7Et02PBmu9Z8FoVBgPLP0SvI%3D)

**代码部署后可能存在的BUG没法实时知道，事后为了解决这些BUG，花了大量的时间进行log 调试，这边顺便给大家推荐一个好用的BUG监控工具 [Fundebug](https://link.segmentfault.com/?enc=Pr71l9Y34ci40CzJEQsJgA%3D%3D.0qeREo%2FaDCYJoGY1VN69Sp3TF0kWg1eWp0qvBigo0UJ%2F5HzZMFx%2BKAz1cHhcPPVx) 。**

---

**交流**

干货系列文章汇总如下，觉得不错点个Star，欢迎 加群 互相学习。

> [https://github.com/qq44924588...](https://link.segmentfault.com/?enc=g0ke5oZLQcLgj7yKjWSYFw%3D%3D.si5qwMP9nPILLwx23BEb%2Bu5Bc8jVFiAeiq%2Bz4cMI%2BbDWmBNyEwg9ead3kTu4iYAA)

我是小智，公众号「大迁世界」作者， **对前端技术保持学习爱好者。我会经常分享自己所学所看的干货** ，在进阶的路上，共勉！

关注公众号，后台回复 **福利** ，即可看到福利，你懂的。
