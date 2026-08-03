---
title: "子组件通过v-if 来控制显示隐藏与 ref ，DOM渲染的问题！_v-if ref-CSDN博客"
source: "https://blog.csdn.net/weixin_45944856/article/details/107815224"
created: 2026-01-21
description: "本文探讨了在Vue.js中使用v-if控制子组件显示隐藏时，遇到的子组件this.$refs为undefined的问题。详细分析了原因，并提出了两种解决方案：一是使用定时器（不推荐），二是利用this.$nextTick确保DOM更新后操作$refs。"
tags:
  - "#vuejs"
---
注释：通过v-if来控制子组件显示隐藏，然后发现子组件的this.$refs都是undefind.的问题

**首先是父组件通过 poprs来进行传递数据控制子组件的显示隐藏。**

![](./_resources/子组件通过v-if_来控制显示隐藏与_ref_，DOM渲染的问题！_v-if_ref-CSDN博客/80ce38d7d8b0a4414af25aa2a50e3ad3_MD5.png)子组件再父组件的引用

**子组件是通过该属性然后v-if来控制显示隐藏。**

![](./_resources/子组件通过v-if_来控制显示隐藏与_ref_，DOM渲染的问题！_v-if_ref-CSDN博客/4a2cf122a08124fbd46c62b73db3f683_MD5.png)

**然后操作就是获取子组件的$refs的DOM元素，结果发现获取不到，再mothed里面也是获取不到的。**

![](./_resources/子组件通过v-if_来控制显示隐藏与_ref_，DOM渲染的问题！_v-if_ref-CSDN博客/8611ccb6baab64b678d451864aef05bf_MD5.png)

![](./_resources/子组件通过v-if_来控制显示隐藏与_ref_，DOM渲染的问题！_v-if_ref-CSDN博客/c2338dff98f108244dd40d00e43f6559_MD5.png)

**后面查资料后发现，refs不是动态，需要等页面渲染完成后才能拿到DOM元素。**

![](./_resources/子组件通过v-if_来控制显示隐藏与_ref_，DOM渲染的问题！_v-if_ref-CSDN博客/1e4c78da106b40798a93a6737a9e63e9_MD5.png)

问题清晰后，有几种方法可以解决，就是解决v-if当中渲染完成后再进行操作ref。

1，可以采用 定时器（不推荐）

2，用this.$nextTick来进行判断当前是否数据和dom已经加载完成了

![](./_resources/子组件通过v-if_来控制显示隐藏与_ref_，DOM渲染的问题！_v-if_ref-CSDN博客/21501abaa0ed45034441685404943ab5_MD5.png)

可以再请求数据的后面then里面写，也可以写在数据获取到后外面方法上面，都是可以实现的。
