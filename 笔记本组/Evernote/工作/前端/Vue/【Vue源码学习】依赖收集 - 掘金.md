---
source: https://juejin.cn/post/7058444984432721957
---
# 【Vue源码学习】依赖收集

[前端南玖](https://juejin.cn/user/219558057873005/posts)

> 前面我们学习了vue的响应式原理，我们知道了vue2底层是通过`Object.defineProperty`来实现数据响应式的，但是单有这个还不够，我们在data中定义的数据可能没有用于模版渲染，修改这些数据同样会出发setter导致重新渲染，所以vue在这里做了优化，通过收集依赖来判断哪些数据的变更需要触发视图更新。

## 前言

如果这篇文章有帮助到你，❤️关注+点赞❤️鼓励一下作者，文章公众号首发，关注 **前端南玖** 第一时间获取最新的文章～

**我们先来考虑两个问题：**

* 1.我们如何知道哪里用了data里面的数据？

* 2.数据变更了，如何通知render更新视图？

在视图渲染过程中，被使用的数据需要被记录下来，并且只针对这些数据的变化触发视图更新

这就需要做依赖收集，需要为属性创建 dep 用来收集渲染 watcher

我们可以来看下官方介绍图，这里的`collect as Dependency`就是源码中的`dep.depend()`依赖收集，`Notify`就是源码中的`dep.notify()`通知订阅者

![](./_resources/【Vue源码学习】依赖收集_-_掘金/f3d6e75830bd4e878f160b58617f6cba~tplv-k3u1fbpfcp-z.webp)

## 依赖收集中的各个类

Vue源码中负责依赖收集的类有三个：

		Observer：`可观测类`，将数组/对象转成可观测数据，每个`Observer`的实例成员中都有一个`Dep`的实例（上一篇文章实现过这个类）
	

		Dep：`观察目标类`，每一个数据都会有一个`Dep`类实例，它内部有个subs队列，subs就是subscribers的意思，保存着依赖本数据的`观察者`，当本数据变更时，调用`dep.notify()`通知观察者
	
		Watcher：`观察者类`，进行`观察者函数`的包装处理。如`render()`函数，会被进行包装成一个`Watcher`实例
	

依赖就是`Watcher`,只有`Watcher`触发的`getter`才会收集依赖，哪个`Watcher`触发了`getter`，就把哪个`watcher`收集到`Dep`中。Dep使用发布订阅模式，当数据发生变化时，会循环依赖列表，把所有的`watcher`都通知一遍，这里我自己画了一张更清晰的图：

![](./_resources/【Vue源码学习】依赖收集_-_掘金/7455057cc80a4436883825f72f8f6e60~tplv-k3u1fbpfcp-z.webp)

## Observer类

这个类我们上一期已经实现过了，这一期我们主要增加的是`defineReactive`在劫持数据`gētter`时进行依赖收集，劫持数据`setter`时进行通知依赖更新，这里就是Vue收集依赖的入口

`1class Observer { 2     constructor(v){ 3         _// 每一个Observer实例身上都有一个Dep实例_ 4         this.dep = new Dep() 5        _// 如果数据层次过多，需要递归去解析对象中的属性，依次增加set和get方法_ 6        def(v,'__ob__',this)  _//给数据挂上__ob__属性，表明已观测_ 7        if(Array.isArray(v)) { 8            _// 把重写的数组方法重新挂在数组原型上_ 9            v.__proto__ = arrayMethods 10            _// 如果数组里放的是对象，再进行监测_ 11            this.observerArray(v) 12        }else{ 13            _// 非数组就直接调用defineReactive将数据定义成响应式对象_ 14            this.walk(v) 15        } 16         17     } 18     observerArray(value) { 19         for(let i=0; i<value.length;i++) { 20             observe(value[i]) 21         } 22     } 23     walk(data) { 24         let keys = Object.keys(data); _//获取对象key_ 25         keys.forEach(key => { 26            defineReactive(data,key,data[key]) _// 定义响应式对象_ 27         }) 28     } 29 } 30 31 function  defineReactive(data,key,value){ 32     const dep = new Dep() _//实例化dep,用于收集依赖，通知订阅者更新_ 33     observe(value) _// 递归实现深度监测，注意性能_ 34     Object.defineProperty(data,key,{ 35         configurable:true, 36         enumerable:true, 37         get(){ 38             _//获取值_ 39             _// 如果现在处于依赖的手机阶段_ 40             if(Dep.target) { 41                 dep.depend() 42             } 43            _//  依赖收集_ 44            return value 45         }, 46         set(newV) { 47             _//设置值_ 48            if(newV === value) return 49            observe(newV) _//继续劫持newV,用户有可能设置的新值还是一个对象_ 50            value = newV 51            console.log('值变化了:',value) 52            _// 发布订阅模式，通知_ 53            dep.notify() 54            _// cb() //订阅者收到消息回调_ 55         } 56     }) 57 }`

将`Observer`类的实例挂在`__ob__`属性上，提供后期数据观察时使用，实例化`Dep`类实例，并且将`对象/数组`作为value属性保存下来 - 如果value是个对象，就执行`walk()`过程，遍历对象把每一项数据都变为可观测数据（调用`defineReactive`方法处理） - 如果value是个数组，就执行`observeArray()`过程，递归地对数组元素调用`observe()`。

## Dep类（订阅者）

`Dep`类的角色是一个`订阅者`，它主要作用是用来存放`Watcher`观察者对象，每一个数据都有一个`Dep`类实例，在一个项目中会有多个观察者，但由于JavaScript是单线程的，所以在同一时刻，只能有一个`观察者`在执行，此刻正在执行的那个`观察者`所对应的`Watcher`实例就会赋值给`Dep.target`这个变量，从而只要访问`Dep.target`就能知道当前的观察者是谁。

`1var uid = 0 2export default class Dep { 3    constructor() { 4        this.id = uid++ 5        this.subs = [] _// subscribes订阅者，存储订阅者，这里放的是Watcher的实例_ 6    } 7 8    _//收集观察者_ 9    addSub(watcher) { 10        this.subs.push(watcher) 11    } 12    _// 添加依赖_ 13    depend() { 14        _// 自己指定的全局位置，全局唯一_ 15      _//自己指定的全局位置，全局唯一,实例化Watcher时会赋值Dep.target = Watcher实例_ 16        if(Dep.target) { 17            this.addSub(Dep.target) 18        } 19    } 20    _//通知观察者去更新_ 21    notify() { 22        console.log('通知观察者更新～') 23        const subs = this.subs.slice() _// 复制一份_ 24        subs.forEach(w=>w.update()) 25    } 26}`

`Dep`实际上就是对`Watcher`的管理，`Dep`脱离`Watcher`单独存在是没有意义的。

* `Dep`是一个发布者，可以订阅多个观察者，依赖收集之后`Dep`中会有一个`subs`存放一个或多个观察者，在数据变更的时候通知所有的`watcher`。

* `Dep`和`Observer`的关系就是`Observer`监听整个data，遍历data的每个属性给每个属性绑定`defineReactive`方法劫持`getter`和`setter`, 在`getter`的时候往`Dep`类里塞依赖`（dep.depend）`，在`setter`的时候通知所有`watcher`进行`update(dep.notify)`。

## Watcher类（观察者）

`Watcher`类的角色是`观察者`，它关心的是数据，在数据变更之后获得通知，通过回调函数进行更新。

由上面的`Dep`可知，`Watcher`需要实现以下两个功能：

* `dep.depend()`的时候往subs里面添加自己

* `dep.notify()`的时候调用`watcher.update()`，进行更新视图

**同时要注意的是，watcher有三种：render watcher、 computed watcher、user watcher(就是vue方法中的那个watch)**

`1var uid = 0 2import {parsePath} from "../util/index" 3import Dep from "./dep" 4export default class Watcher{ 5    constructor(vm,expr,cb,options){ 6        this.vm = vm _// 组件实例_ 7        this.expr = expr _// 需要观察的表达式_ 8        this.cb = cb _// 当被观察的表达式发生变化时的回调函数_ 9        this.id = uid++ _// 观察者实例对象的唯一标识_ 10        this.options = options _// 观察者选项_ 11        this.getter = parsePath(expr) 12        this.value = this.get() 13    } 14 15    get(){ 16        _// 依赖收集,把全局的Dep.target设置为Watcher本身_ 17        Dep.target = this 18        const obj = this.vm 19        let val 20        _// 只要能找就一直找_ 21        try{ 22            val = this.getter(obj) 23        } finally{ 24            _// 依赖收集完需要将Dep.target设为null，防止后面重复添加依赖。_ 25            Dep.target = null 26        } 27        return val 28         29    } 30    _// 当依赖发生变化时，触发更新_ 31    update() { 32        this.run() 33    } 34    run() { 35        this.getAndInvoke(this.cb) 36    } 37    getAndInvoke(cb) { 38        let val = this.get() 39 40        if(val !== this.value || typeof val == 'object') { 41            const oldVal = this.value 42            this.value = val 43            cb.call(this.target,val, oldVal) 44        } 45    } 46}`

要注意的是，`watcher`中有个`sync`属性，绝大多数情况下，`watcher`并不是同步更新的，而是采用异步更新的方式，也就是调用`queueWatcher(this)`推送到观察者队列当中，待`nextTick`的时候进行调用。

这里的`parsePath`函数比较有意思，它是一个高阶函数，用于把表达式解析成getter，也就是取值，我们可以试着写写看：

`1export function parsePath (str) { 2   const segments = str.split('.') _// 先将表达式以.切割成一个数据_ 3  _// 它会返回一个函数_ 4  	return obj = > { 5      for(let i=0; i< segments.length; i++) { 6        if(!obj) return 7        _// 遍历表达式取出最终值_ 8        obj = obj[segments[i]] 9      } 10      return obj 11    } 12}`

## Dep与Watcher的关系

watcher 中实例化了 dep 并向 dep.subs 中添加了订阅者, dep 通过 notify 遍历了 dep.subs 通知每个 watcher 更新。

## 总结

#### 依赖收集

1. `initState` 时,对 `computed` 属性初始化时,触发 `computed watcher` 依赖收集

* `initState` 时,对侦听属性初始化时,触发 `user watcher` 依赖收集(这里就是我们常写的那个watch)
* `render()`时,触发 `render watcher` 依赖收集
* `re-render` 时,`render()`再次执行,会移除所有 `subs` 中的 `watcer` 的订阅,重新赋值。

`1observe->walk->defineReactive->get->dep.depend()-> 2watcher.addDep(new Dep()) ->  3watcher.newDeps.push(dep) ->  4dep.addSub(new Watcher()) ->  5dep.subs.push(watcher)`

#### 派发更新

1. 组件中对响应的数据进行了修改,触发`defineReactive`中的 `setter` 的逻辑
2. 然后调用 `dep.notify()`
3. 最后遍历所有的 `subs（Watcher 实例）`,调用每一个 `watcher` 的 `update` 方法。

`1set ->  2dep.notify() ->  3subs[i].update() ->  4watcher.run() || queueWatcher(this) ->  5watcher.get() || watcher.cb ->  6watcher.getter() ->  7vm._update() ->  8vm.__patch__()`

## 推荐阅读

* [【Vue源码学习】响应式原理探秘](https://juejin.cn/post/7056586928568664094)
* [JS定时器执行不可靠的原因及解决方案](https://juejin.cn/post/7053989703883685901)
* [从如何使用到如何实现一个Promise](https://juejin.cn/post/7051364317119119396)
* [超详细讲解页面加载过程](https://juejin.cn/post/7028385332391477255)

> 原文首发地址[点这里](https://link.juejin.cn/?target=https%3A%2F%2Fmp.weixin.qq.com%2Fs%2FR92WHF8-E5ntU-9Rh4ZBCA),欢迎大家关注公众号 **「前端南玖」**。

**我是南玖，我们下一期见！！！**
