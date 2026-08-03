---
title: "vue.js - vue如何注册双击事件? - SegmentFault 思否"
source: "https://segmentfault.com/q/1010000015645361"
published: 2018-07-16
created: 2026-01-21
description: "vue如何注册双击事件? 使用@dbclick来注册事件没起效果 {代码...}"
tags:
  - "clippings"
---


vue如何注册双击事件? 使用@dbclick来注册事件没起效果

```
<li @dbclick="getInfo"></li>

getInfo() {
    console.log("dbclick");
}
```

[vue.js](https://segmentfault.com/t/vue.js)

阅读 43.1k

**2 个回答**


✓ 已被采纳

是`dblclick`不是`dbclick`

```
<li @dblclick="getInfo"></li>
```

