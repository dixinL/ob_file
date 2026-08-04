---
source: https://blog.csdn.net/KlausLily/article/details/122852531
---
### 前序

		2022年了真的懂[requestAnimationFrame](https://so.csdn.net/so/search?q=requestAnimationFrame&spm=1001.2101.3001.7020)么？
	

大家新年好，新年开工之际，让我们来学习个经常出现，很重要，但是不经常使用的知识点 **requestIdleCallback**

本文会解决大家的疑问：

		requestIdleCallback到底是什么呢？
	

		requestIdleCallback 跟React fiber架构有什么关系呢？
	
		requestIdleCallback 对于性能优化有什么帮助呢？
	

如果本文对你有帮助，请加作者微信mokinzhao,入群深入交流哦

### requestIdleCallback 是什么？

requestIdleCallback 是一个还在实验中的 api,可以让我们在浏览器空闲的时候做一些事情

![](./_resources/2022年了,还不懂requestIdleCallback么？-CSDN博客/2f5b6619979b51d882712649c812bd2e.png)

RequestIdleCallback 简单的说，判断一帧有空闲时间，则去执行某个任务。目的是为了解决当任务需要长时间占用主进程，导致更高优先级任务(如动画或事件任务)，无法及时响应，而带来的页面丢帧(卡死)情况。故RequestIdleCallback 定位处理的是: **不重要且不紧急的任务**。

#### 基本语法

    var handle = window.requestIdleCallback(callback[, options])

		返回值 一个ID，可以把它传入 Window.cancelIdleCallback() 方法来结束回调。
	

		callback 一个在事件循环空闲时即将被调用的函数的引用。函数会接收到一个名为 IdleDeadline 的参数，这个参数可以获取当前空闲时间以及回调是否在超时时间前已经执行的状态。
	
		options 可选 包括可选的配置参数。具有如下属性：timeout：如果指定了timeout，并且有一个正值，而回调在timeout毫秒过后还没有被调用，那么回调任务将放入事件循环中排队，即使这样做有可能对性能产生负面影响。
	
		基本应用
	

    1type Deadline = {2  timeRemaining: () => number // 当前剩余的可用时间。即该帧剩余时间。3  didTimeout: boolean // 是否超时。4}5 6function work(deadline:Deadline) { // deadline 上面有一个 timeRemaining() 方法，能够获取当前浏览器的剩余空闲时间，7单位 ms；有一个属性 didTimeout，表示是否超时8  console.log(`当前帧剩余时间: ${deadline.timeRemaining()}`);9  if (deadline.timeRemaining() > 1 || deadline.didTimeout) {10     // 走到这里，说明时间有余，我们就可以在这里写自己的代码逻辑11  }12  // 走到这里，说明时间不够了，就让出控制权给主线程，下次空闲时继续调用13  requestIdleCallback(work);14}15requestIdleCallback(work, { timeout: 1000 }); // 这边可以传一个回调函数（必传）和参数（目前就只有超时这一个参数）

#### 缺点

		这是一个实验中的功能 此功能某些浏览器尚在开发中，请参考浏览器兼容性表格以得到在不同浏览器中适合使用的前缀。由于该功能对应的标准文档可能被重新修订，所以在未来版本的浏览器中该功能的语法和行为可能随之改变。
	

		实验过程实验结论: requestIdleCallback FPS只有20ms，正常情况下渲染一帧时长控制在16.67ms (1s / 60 = 16.67ms)。该时间是高于页面流畅的诉求。
	
		有人认为 RequestIdleCallback 主要用来处理不重要且不紧急的任务，因为React渲染内容，并非是不重要且不紧急。不仅该api兼容一般，帧渲染能力一般，也不太符合渲染诉求，故React 团队自行实现
	

### requestIdleCallback 和 requestAnimationFrame 的区别

requestAnimationFrame 的回调会在每一帧确认执行, 属于高优先级任务. 而 requestIdleCallback 的回调不一定, 属于低优先级任务. 我们看到的页面是浏览器一帧一帧绘制出来的, 通常 FPS 在 60 的时候是比较流畅的, 而 FPS 比较低的时候就会感觉到卡顿. 那么在每一帧里浏览器会做哪些事情呢, 如下图所示:

![](./_resources/2022年了,还不懂requestIdleCallback么？-CSDN博客/de36c884d07ce8f674e2f29f8b91419e.png)

图中一帧包括了用户的交互, JavaScript 脚本执行; 以及 \*\*\*requestAnimationFrame(rAF)\*\*\*的调用, 布局计算以及页面重绘等. 假如某一帧里执行的任务不多, 在不到 16.66ms(1000/60)内就完成了上述任务, 那么这一帧就会有一定空闲时间来执行 _**requestIdleCallback**_ 的回调, 如图所示:

![](./_resources/2022年了,还不懂requestIdleCallback么？-CSDN博客/eb06952912e038c040a2bfafebb56c9f.png)

当程序栈为空页面无需更新的时候, 浏览器其实是处于空闲状态, 这时候留给requestIdleCallback执行的时间就可以适当拉长, 最长达到 50ms, 以防出现不可预测的任务(如用户输入), 避免无法及时响应使用户感知到延迟.![](./_resources/2022年了,还不懂requestIdleCallback么？-CSDN博客/ef90a66ce0e0c9f2e2547907c794f73f.png)

由于requestIdleCallback利用的是帧的空闲时间, 所以有可能出现浏览器一直处于繁忙状态, 导致回调一直无法执行, 那这时候就需要在调用requestIdleCallback的时候传递第二个配置参数timeout了.

    1requestIdleCallback(myNonEssentialWork, { timeout: 2000 });2 3function myNonEssentialWork(deadline) {4  // 当回调函数是由于超时才得以执行的话，deadline.didTimeout为true5  while (6    (deadline.timeRemaining() > 0 || deadline.didTimeout) &&7    tasks.length > 08  ) {9    doWorkIfNeeded();10  }11  if (tasks.length > 0) {12    requestIdleCallback(myNonEssentialWork);13  }14}

如果是因为timeout回调才得以执行的话, 用户就有可能感受到卡顿, 因为一帧的时间已经超过 16ms 了.

### requestIdleCallback 在空闲时间里有哪些能做和不能做

#### 不要做什么

1. 不要在requestIdleCallback 里执行修改[DOM操作](https://so.csdn.net/so/search?q=DOM%E6%93%8D%E4%BD%9C&spm=1001.2101.3001.7020)
	

强烈建议不要在requestIdleCallback里面执行修改 DOM 的操作. 从上面一帧的构成中可以看到, requestIdleCallback回调执行之前, 样式变更以及布局计算等都已经完成. 如果在callback中修改 DOM 的话, 之前所作的布局计算都会失效. 并且如果下一帧里有获取布局相关的操作, 浏览器就需要强制进行重排, 极大的影响性能. 另外由于修改 DOM 的时间是不可预测的, 因此容易超过当前帧空闲的阈值.

推荐的做法是在 \*\*\*requestAnimationFrame\*\*\*里面做 DOM 的修改.

1. 除了不推荐 DOM 修改操作外, \*\*Promise的resolve(reject)\*\*操作也不建议放在里面, 因为Promise的回调会在 idle 的回调执行完成后立即执行, 拉长当前帧的耗时. promise 的回调属于优先级较高的微任务，所以会在 requestIdleCallback 回调结束后立即执行，可能会给这一帧带来超时的风险。
	

#### 能做什么

1. 数据的分析和上报
	

		在用户有操作行为时（如点击按钮、滚动页面）进行数据分析并上报。
	
		处理数据时往往会调用 JSON.stringify ，如果数据量较大，可能会有性能问题。
	

此时我们就可以使用 requestIdleCallback 调度上报时机，避免上报阻塞页面渲染，下面是简单的代码示例（可跳过）

    1const queues = [];2const btns = btns.forEach(btn => {3    btn.addEventListener('click', e => {4        // do something5        pushQueue({6          type: 'click'7          // ...8        }));9        schedule(); // 等到空闲再处理10    });11});12function schedule() {13    requestIdleCallback(deadline => {14          while (deadline.timeRemaining() > 1) {15              const data = queues.pop();16              // 这里就可以处理数据、上传数据17          }18          if (queues.length) schedule();19    });20}

1. 预加载
	

在空闲的时候加载些东西，可以看看 qiankun 的例子，用来预加载 js 和 css

    1function prefetch(entry: Entry, opts?: ImportEntryOpts): void {2  if (!navigator.onLine || isSlowNetwork) {3    // Don't prefetch if in a slow network or offline4    return;5  }6 7  requestIdleCallback(async () => {8    const { getExternalScripts, getExternalStyleSheets } = await importEntry(entry, opts);9    requestIdleCallback(getExternalStyleSheets);10    requestIdleCallback(getExternalScripts);11  });12}

1. 检测卡顿
	

		测量 fps 值，如果连续出现几个 fps 值 ≤ 阈值，则认为是卡顿
	
		开辟一个 worker 线程和主线程之间来个心跳检测，一段时间内没响应，则认为是卡顿
	

回过头来，如果 _**requestIdleCallback**_ 长时间内没能得到执行，说明一直没有空闲时间，很有可能就是发生了卡顿，从而可以打点上报。它比较适用于行为卡顿，举个例子：点击某个按钮并同时添加我们的 _**requestIdleCallback**_ 回调，如果点击后的一段时间内这个回调没有得到执行，很大概率是这个点击操作造成了卡顿。

1. 拆分耗时任务
	

这个思想在 React 中的调度器 Scheduler里面展现的淋漓尽致，虽然 React 自己实现了一套调度逻辑(兼容性、稳定性和优先级等原因)，不过不妨碍我们理解。简单来说 React 把 diff 的过程从早前的递归变成了现在的迭代，对两个大对象进行递归 diff 就是个耗时的任务，如果能够拆解成小任务，那该有多好。但是递归又不能中途终止，所以 React 采用了 fiber 这种数据结构，把递归变成了链表迭代，迭代就可以中途停止，我们就不用一次性 diff 完。ps：不懂链表的同学就简单理解成是数组吧，你想想如果我们要把数组进行遍历，我们可以一次性执行完，但是我们也可以拆成几次执行完，只要我们记录个 index，下次回来继续执行代码的时候就从 index 开始遍历就行，不知道大家 get 到木有。
