---
title: "vue 组件中的setInterval方法和window的不同_setinterval和window.setinterval-CSDN博客"
source: "https://blog.csdn.net/qq_38310712/article/details/86765102"
created: 2026-01-20
description: "本文探讨了Vue组件中setInterval方法与window下同名方法的差异。Vue中方法返回定时器对象而非ID，需使用箭头函数。推荐统一采用window方法确保定时器正常清除。"
tags:
  - "#vue"
  - "#setInterval"
  - "#定时器"
  - "#js"
  - "#前端"
---
##### vue 组件中的setInterval方法和window的不同

- vue组件中，this指向实例，【实例中重写了setInterval等一整套方法】。所以，千万不能和 window 下挂载的方法混用
- 具体不同在于，window.setInterval执行完比后返回一个id，而vue实例中返回【定时器对象】，当然该对象中包含一个\_id的私有属性
- 因为 clearInterval 方法参数是id，所以最佳实践是统一使用 window 的方法，不要使用 vue组件的方法
- vue中的定时器方法，要使用箭头函数，不要出现 const that = this 的写法
```
//正确的用法
mounted() {
    // 如果不加 window ，则会使用 vue实例的方法，将无法清除定时器
    this.timer = window.setInterval(() => {
      this.date = new Date();
    }, 2000);
    console.log(this.timer);//number
},
methods: {
    clearTimer() {
      window.clearInterval(this.timer);
      this.timer = null;
    }
}
```
