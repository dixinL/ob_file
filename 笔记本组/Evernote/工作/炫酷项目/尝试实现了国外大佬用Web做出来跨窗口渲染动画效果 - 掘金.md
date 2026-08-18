---
source: https://juejin.cn/post/7304537142122266674
---

先看个图
![](./_resources/尝试实现了国外大佬用Web做出来跨窗口渲染动画效果_-_掘金/2fbdeb6b320d437fbe39bc2ab58185cd~tplv-k3u1fbpfcp-j.webp)
原地址：[twitter.com/_nonfigurat…](https://link.juejin.cn/?target=https%3A%2F%2Ftwitter.com%2F_nonfigurativ_%2Fstatus%2F1722543833408286927)
今天大佬群里分享了一个视频，有个国外大佬用Web做出来一个可以跨多浏览器窗口实时互动的渲染动画效果，看评论说有用到了window.screenX\`\`window.screenY以及localStorage做的。
搜了下api，看起来思路不是太复杂，而且是纯js，也不依赖第三方，开干！
整体思路就是先用canvas在每个窗口中心画出一个圆形，然后把自己的相对屏幕的坐标信息存在localStorage里，然后再从localStorage里获取其它窗口的坐标信息，然后在自己窗口里画出连接线以及其它窗口的圆。
先看下实现后的动画效果 ![](./_resources/尝试实现了国外大佬用Web做出来跨窗口渲染动画效果_-_掘金/186a10a36d9849a286ce9249fb5d0642~tplv-k3u1fbpfcp-j.webp) 
本文只是提供个思路，把多窗口实时移动、互动效果实现出来了，其它银河系云图粒子效果、以及移动窗口时的阻尼缓冲效果，还需要其它大佬启发了。

### 知识点：

1. window.requestAnimationFrame浏览器用于定时循环操作的一个接口，类似于setTimeout，主要用途是按帧对网页进行重绘，比如画动画。
2. const { screenX, screenY } = window获取浏览器相对屏幕坐标。
3. const barHeight = window.outerHeight - window.innerHeight获取浏览器body顶部地址栏高度
4. canvas画图api。
5. localStorage本地存储器，同一域名下的多页面共享。

### 先画个圆

1<body\>
2 <div id\="alert1" style\="white-space:pre-wrap;"\></div\>
3 <br />
4 <div id\="alert2" style\="white-space:pre-wrap;"\></div\>
5 <canvas id\="canvas1" style\="position:absolute;left:0;top:0;"\></canvas\>
6</body\>


1const alert1 = document.getElementById('alert1');
2const alert2 = document.getElementById('alert2');
3const canvas1 = document.getElementById('canvas1');
4const ctx = canvas1.getContext('2d');
5const color = 'red';
6
7function draw() {
8 const { clientWidth, clientHeight } = document.body; _// 获取body高宽_
9 const { screenX, screenY } = window; _// 获取浏览器相对屏幕坐标_
10 const barHeight = window.outerHeight - window.innerHeight; _// 获取浏览器body顶部地址栏高度_
11
12 _// 记录log_
13 alert1.textContent = JSON.stringify({ clientWidth, clientHeight, screenX, screenY, barHeight }, '', 2);
14
15 _// 设置canvas为整个body高宽，铺满body_
16 canvas1.width = clientWidth;
17 canvas1.height = clientHeight;
18
19 _// 获取自己的圆心坐标，为body中心_
20 const x = clientWidth / 2;
21 const y = clientHeight / 2;
22
23 _// 画圆_
24 ctx.fillStyle = color;
25 ctx.beginPath();
26 ctx.arc(x, y, 15, 0, Math.PI \* 2);
27 ctx.fill();
28
29 window.requestAnimationFrame(draw);
30}
31window.requestAnimationFrame(draw);

效果如下图 ![](./_resources/尝试实现了国外大佬用Web做出来跨窗口渲染动画效果_-_掘金/772992499b5b421495388e60fb191a85~tplv-k3u1fbpfcp-j.webp) 

### 把当前窗口position信息存localStorage

key暂时用int 0，存相对屏幕的横纵坐标，以及颜色。


1const key = 0; _// storage key_
2...
3
4_// 记录自己的position_
5const position = {
6 top: y + barHeight + screenY, _// 相对屏幕坐标_
7 left: x + screenX,
8 color: color, _// 自己的颜色_
9};
10
11_// 更新自己窗口的position_
12localStorage.setItem(key, JSON.stringify(position));
13
14_// 记录log_
15alert2.textContent = JSON.stringify(localStorage, '', 2);

效果如下图，可以看到storage存了一个"0"记录。 ![](./_resources/尝试实现了国外大佬用Web做出来跨窗口渲染动画效果_-_掘金/222ab8e4fc0c445bbe566ca9eb82a0b1~tplv-k3u1fbpfcp-j.webp) 

### 给不同窗口定义不同storage key

由于storage里得存多个窗口的圆心位置信息，所以得给不同窗口定义不同key值，规范来说应该弄个方法获取浏览器唯一标识，但是没有现成好用api，就暂时弄成自增index序号机制。


1const keys = getStorageKeys(); _// 获取其它窗口的storage keys_
2const key = keys.length == 0 ? 1 : keys.at(-1) + 1; _// 自增最大的key序号，定义自己窗口storage key_
3const color = \['red', 'blue', 'green'\]\[key % 3\]; _// 获取圆颜色_
4
5_// 窗口关闭时删除自己窗口storage_
6window.onunload = function () {
7 localStorage.removeItem(key);
8}
9
10function getStorageKeys() {
11 const keys = \[\];
12 for (let i = 0; i < localStorage.length; i++) {
13 const k = Number(localStorage.key(i));
14 !isNaN(k) && keys.push(k);
15 }
16 return keys.sort((a, b) => a - b);
17}

然后在把key值通过log打在页面上，先清空下storage：localStorage.clear()，然后运行两个窗口。 效果如下图，可以看到两个窗口都有自己的唯一key，storage里也存了对应position信息。 ![](./_resources/尝试实现了国外大佬用Web做出来跨窗口渲染动画效果_-_掘金/783a383c2b464fc0956ef852a140e9eb~tplv-k3u1fbpfcp-j.webp) 

### 画出跟其它窗口圆心的连接线

思路是遍历其它窗口存在storage里的location，然后遍历，计算相对自己窗口圆心的横纵间距，最后画线。

1_// 获取其它窗口position，并遍历_
2getStorageKeys().forEach(k => {
3 const position2 = JSON.parse(localStorage.getItem(k)); _// 获取其中一个窗口的圆心position_
4 const w = position2.left - position.left; _// 获取相对自己圆心的横向间距_
5 const h = position2.top - position.top; _// 获取相对自己圆心的纵向间距_
6
7 _// 画连接线_
8 ctx.strokeStyle = "black";
9 ctx.beginPath();
10 ctx.moveTo(x, y);
11 ctx.lineTo(x + w, y + h);
12 ctx.stroke();
13})

开三个窗口，看看效果。 ![](./_resources/尝试实现了国外大佬用Web做出来跨窗口渲染动画效果_-_掘金/5d8575e0332d4c2c9039de915f74a295~tplv-k3u1fbpfcp-j.webp) 

### 覆盖

当多窗口重叠覆盖时，原视频里会出现在顶层窗口里同时出现效果，如下图。 ![](./_resources/尝试实现了国外大佬用Web做出来跨窗口渲染动画效果_-_掘金/7107ab05a544485397d5eebf112b96ad~tplv-k3u1fbpfcp-j.webp) 思路是，把其它圆也画在当前窗口里，也就是说需要在所有窗口里，画出所有圆，只是其它圆坐标会在窗口外面，所以在窗口里看不到而已。

1_// 获取其它窗口position，并遍历_
2getStorageKeys().forEach(k => {
3 const position2 = JSON.parse(localStorage.getItem(k)); _// 获取其中一个窗口的圆心position_
4 const w = position2.left - position.left; _// 获取相对自己圆心的横向间距_
5 const h = position2.top - position.top; _// 获取相对自己圆心的纵向间距_
6
7 _// 在自己的canvas上画出该圆_
8 ctx.fillStyle = position2.color;
9 ctx.beginPath();
10 ctx.arc(x + w, y + h, 15, 0, Math.PI \* 2);
11 ctx.fill();
12
13 _// 画连接线_
14 ctx.strokeStyle = "black";
15 ctx.beginPath();
16 ctx.moveTo(x, y);
17 ctx.lineTo(x + w, y + h);
18 ctx.stroke();
19})

看下效果，有两个窗口覆盖时，俩圆在最上层窗口同时显示了，但是这里有个bug，蓝色和绿色俩圆没有连接线，所以还需要画下其它窗口的连接线。 ![](./_resources/尝试实现了国外大佬用Web做出来跨窗口渲染动画效果_-_掘金/e7f435b7fd314fa39aed36021e1265ae~tplv-k3u1fbpfcp-j.webp) 

### 完整代码

1const alert1 = document.getElementById('alert1');
2const alert2 = document.getElementById('alert2');
3const canvas1 = document.getElementById('canvas1');
4const ctx = canvas1.getContext('2d');
5
6const keys = getOtherKeys(); _// 获取其它窗口的storage keys_
7const key = keys.length == 0 ? 1 : keys.at(-1) + 1; _// 自增最大的key序号，定义自己窗口storage key_
8const color = \['red', 'blue', 'green'\]\[key % 3\]; _// 获取圆颜色_
9
10_// 窗口关闭时删除自己窗口storage_
11window.onunload = function () {
12 localStorage.removeItem(key);
13}
14
15function getOtherKeys() {
16 const keys = \[\];
17 for (let i = 0; i < localStorage.length; i++) {
18 const k = Number(localStorage.key(i));
19 !isNaN(k) && keys.push(k);
20 }
21 return keys.sort((a, b) => a - b);
22}
23
24function draw() {
25 const { clientWidth, clientHeight } = document.body; _// 获取body高宽_
26 const { screenX, screenY } = window; _// 获取浏览器相对屏幕坐标_
27 const barHeight = window.outerHeight - window.innerHeight; _// 获取浏览器body顶部地址栏高度_
28
29 _// 记录log_
30 alert1.textContent = JSON.stringify({ key, clientWidth, clientHeight, screenX, screenY, barHeight }, '', 2);
31
32 _// 设置canvas为整个body高宽，铺满body_
33 canvas1.width = clientWidth;
34 canvas1.height = clientHeight;
35
36 _// 获取自己的圆心坐标，为body中心_
37 const x = clientWidth / 2;
38 const y = clientHeight / 2;
39
40 _// 画自己的圆_
41 ctx.fillStyle = color;
42 ctx.beginPath();
43 ctx.arc(x, y, 15, 0, Math.PI \* 2);
44 ctx.fill();
45
46 _// 记录自己的position_
47 const position = {
48 top: y + barHeight + screenY,
49 left: x + screenX,
50 color: color,
51 };
52 _// 获取其它窗口position，并遍历_
53 getOtherKeys().forEach(k => {
54 const position2 = JSON.parse(localStorage.getItem(k)); _// 获取其中一个窗口的圆心position_
55 const w = position2.left - position.left; _// 获取相对自己圆心的横向间距_
56 const h = position2.top - position.top; _// 获取相对自己圆心的纵向间距_
57
58 _// 在自己的canvas上画出该圆_
59 ctx.fillStyle = position2.color;
60 ctx.beginPath();
61 ctx.arc(x + w, y + h, 15, 0, Math.PI \* 2);
62 ctx.fill();
63
64 _// 画连接线_
65 ctx.strokeStyle = "black";
66 ctx.beginPath();
67 ctx.moveTo(x, y);
68 ctx.lineTo(x + w, y + h);
69 ctx.stroke();
70 })
71
72 _// 更新自己窗口的position_
73 localStorage.setItem(key, JSON.stringify(position));
74
75 _// 记录log_
76 alert2.textContent = JSON.stringify(localStorage, '', 2);
77
78 window.requestAnimationFrame(draw);
79}
80window.requestAnimationFrame(draw);

## 总结

本文只是简单的实现了下多窗口位置计算、介绍下相关window api、简单的画图方法、以及localStorage的用法。
还有待优化：

1. 当有多个窗口覆盖时，还需要画下其它窗口的连接线。
2. 优化算法，现在的循环算法还有很大优化空间，比如：
	1. 先把position存到storage里，然后遍历每个窗口position信息；
	2. 然后在每个窗口上画出所有圆，所有连接线（无论连接线是不是连自己的）；
	3. 也就是说，每个窗口画的内容都是一样的，只是canvas的基础坐标位置不一样，都是自己的窗口中心点。
3. 其它效果还没实现，比如云图粒子的动画、还有移动窗口时的阻尼缓冲动画效果。

## 更新

GitHub源码：[github.com/markz-demo/…](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2Fmarkz-demo%2Fmark-cross-window-render)
Demo：[markz-demo.github.io/mark-cross-…](https://link.juejin.cn/?target=https%3A%2F%2Fmarkz-demo.github.io%2Fmark-cross-window-render%2F)
码上掘金，可以切换效果视图，然后多开浏览器窗口。

另外国外原作者也更新了源码：[github.com/bgstaal/mul…](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2Fbgstaal%2FmultipleWindow3dScene)
简单看了下源码，作者通过延迟初始化，注册visibilitychange、resize、storage等事件，来监听和更新记录各窗口的位置等数据，requestAnimationFrame只用来使用这些数据来渲染three.js，可以有效提高渲染速度，减小浏览器压力。
不像我，把所有数据的获取都放在requestAnimationFrame里，包括对storage的读写，如果渲染3d的话肯定更卡。另外如果只是像我例子那样是静态的画面，其实用不到requestAnimationFrame，但是吧，找不到窗口移动的事件，只能用它了。
