---
title: "什么是宏任务、微任务？宏任务、微任务有哪些？又是怎么执行的？-CSDN博客"
source: "https://blog.csdn.net/NancyFyn/article/details/118407548"
created: 2026-02-05
description:
tags:
  - "#javascript"
  - "#宏任务、微任务"
---
#### 文章目录

- [前言](https://blog.csdn.net/NancyFyn/article/details/#_7)
- [一、那么宏任务和微任务是什么呢？](https://blog.csdn.net/NancyFyn/article/details/#_12)
- [二、宏任务、微任务有哪些？](https://blog.csdn.net/NancyFyn/article/details/#_33)
- [三、宏任务、微任务是怎么执行的？](https://blog.csdn.net/NancyFyn/article/details/#_39)
- [四、案例](https://blog.csdn.net/NancyFyn/article/details/#_50)
- [总结](https://blog.csdn.net/NancyFyn/article/details/#_164)

---

## 前言

关于 Javascript 的执行顺序，众所周知是按照顺序自上而下执行。但是在我们面试过程中。总会遇到面试官问：这段代码是如何执行的，输出结果是怎样的，然后再讲下为什么。对于这种问题，难的不是输出什么，而是为什么，输出结果我们可以像做选择题一样输出，但是为什么才是问题的关键，但我们很少能够答道点上。

## 一、那么宏任务和微任务是什么呢？

首先，我们要先了解下 Js 。js 是一种单线程语言，简单的说就是：只有一条通道，那么在任务多的情况下，就会出现拥挤的情况，这种情况下就产生了 ‘多线程’ ，但是这种“多线程”是通过单线程模仿的，也就是假的。那么就产生了同步任务和异步任务。

[js 同步任务和异步任务](https://blog.csdn.net/NancyFyn/article/details/118381312)

> ES6 规范中，microtask 称为 jobs，macrotask 称为 task  
> 宏任务是由宿主发起的，而微任务由JavaScript自身发起。

在ES3以及以前的版本中，JavaScript本身没有发起异步请求的能力，也就没有微任务的存在。在ES5之后，JavaScript引入了Promise，这样，不需要浏览器，JavaScript引擎自身也能够发起异步任务了。

| s | 宏任务（macrotask） | 微任务（microtask） |
| --- | --- | --- |
| 谁发起的 | 宿主（Node、浏览器） | JS引擎 |
| 具体事件 | 1\. script (可以理解为外层同步代码)2. setTimeout/setInterval3. UI rendering/UI事件4. postMessage，MessageChannel5. setImmediate，I/O（Node.js） | 1\. Promise2. MutaionObserver3. Object.observe（已废弃；Proxy 对象替代）4. process.nextTick（Node.js） |
| 谁先运行 | 后运行 | 先运行 |
| 会触发新一轮Tick吗 | 会 | 不会 |

## 二、宏任务、微任务有哪些？

> 宏任务：1. script (可以理解为外层同步代码)2. setTimeout/setInterval3. UI rendering/UI事件4. postMessage，MessageChannel5. setImmediate，I/O（Node.js）

> 微任务：1. Promise2.process.nextTick（Node.js） 3. Object.observe（已废弃；Proxy 对象替代）4. MutaionObserver

## 三、宏任务、微任务是怎么执行的？

> 执行顺序：先执行同步代码，遇到异步宏任务则将异步宏任务放入宏任务队列中，遇到异步微任务则将异步微任务放入微任务队列中，当所有同步代码执行完毕后，再将异步微任务从队列中调入主线程执行，微任务执行完毕后再将异步宏任务从队列中调入主线程执行，一直循环直至所有任务执行完毕。

这里容易产生一个\*\*错误的\*\*认识：就是微任务先于宏任务执行。实际上是先执行同步任务，异步任务有宏任务和微任务两种，先将宏任务添加到宏任务队列中，将宏任务里面的微任务添加到微任务队列中。所有同步执行完之后执行异步，再将异步微任务从队列中调入主线程执行，微任务执行完毕后再将异步宏任务从队列中调入主线程执行。之后就一直循环...

![](./_resources/什么是宏任务、微任务？宏任务、微任务有哪些？又是怎么执行的？-CSDN博客/8e14c06828f81bd352a53f03d01990f1_MD5.png)

## 四、案例

例一、

```
setTimeout(function(){
	console.log('1');
});
new Promise(function(resolve){		    
	console.log('2');
	resolve();
}).then(function(){		    
	console.log('3');
}).then(function(){
console.log('4')
}); 		
console.log('5');
// 2 5 3 4 1
```

分析：

> 1.遇到setTimout，异步宏任务，放入宏任务队列中  
> 2.遇到new Promise，new Promise在实例化的过程中所执行的代码都是同步进行的，所以输出2  
> 3.而Promise.then中注册的回调才是异步执行的，将其放入微任务队列中  
> 4.遇到同步任务console.log(‘5’);输出5；主线程中同步任务执行完  
> 5.从微任务队列中取出任务到主线程中，输出3、 4，微任务队列为空  
> 6.从宏任务队列中取出任务到主线程中，输出1，宏任务队列为空

例二、

```
setTimeout(()=>{
  new Promise(resolve =>{
  	resolve();
  }).then(()=>{
  	console.log('test');
  });

  console.log(4);
});

new Promise(resolve => {
  resolve();
  console.log(1)
}).then( () => {
  console.log(3);
  Promise.resolve().then(() => {
    console.log('before timeout');
  }).then(() => {
    Promise.resolve().then(() => {
      console.log('also before timeout')
    })
  })
})
console.log(2);
```

解析：

> 1.遇到setTimeout，异步宏任务，将() => {console.log(4)}放入宏任务队列中；
> 
> 2.遇到new Promise，new Promise在实例化的过程中所执行的代码都是同步进行的，所以输出1；
> 
> 3.而Promise.then中注册的回调才是异步执行的，将其放入微任务队列中  
> 4.遇到同步任务console.log(2)，输出2；主线程中同步任务执行完  
> 5.从微任务队列中取出任务到主线程中，输出3，此微任务中又有微任务，Promise.resolve().then(微任务a).then(微任务b)，将其依次放入微任务队列中；  
> 6.从微任务队列中取出任务a到主线程中，输出 before timeout；  
> 7.从微任务队列中取出任务b到主线程中，任务b又注册了一个微任务c，放入微任务队列中；  
> 8.从微任务队列中取出任务c到主线程中，输出 also before timeout；微任务队列为空  
> 9.从宏任务队列中取出任务到主线程，此任务中注册了一个微任务d，将其放入微任务队列中，接下来遇到输出4，宏任务队列为空  
> 10.从微任务队列中取出任务d到主线程 ，输出test，微任务队列为空

例三、

```
console.log('1');

setTimeout(function() {
    console.log('2');
    process.nextTick(function() {
        console.log('3');
    })
    new Promise(function(resolve) {
        console.log('4');
        resolve();
    }).then(function() {
        console.log('5')
    })
})
process.nextTick(function() {
    console.log('6');
})
new Promise(function(resolve) {
    console.log('7');
    resolve();
}).then(function() {
    console.log('8')
})

setTimeout(function() {
    console.log('9');
    process.nextTick(function() {
        console.log('10');
    })
    new Promise(function(resolve) {
        console.log('11');
        resolve();
    }).then(function() {
        console.log('12')
    })
})
// 1 7 6 8 2 4 3 5 9 11 10 12
```

---

## 总结

对于宏任务和微任务你还有什么不一样的理解，请留言交流~

[ajax 实现异步请求](https://www.cnblogs.com/web-record/p/10298832.html)  
[js 同步任务和异步任务](https://blog.csdn.net/NancyFyn/article/details/118381312)
