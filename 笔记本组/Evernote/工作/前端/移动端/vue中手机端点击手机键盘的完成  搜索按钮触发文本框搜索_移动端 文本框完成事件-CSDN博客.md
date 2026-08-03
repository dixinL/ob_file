---
title: "vue中手机端点击手机键盘的完成 / 搜索按钮触发文本框搜索_移动端 文本框完成事件-CSDN博客"
source: "https://blog.csdn.net/u011019468/article/details/91892447"
created: 2026-02-04
description: "本文介绍在Vue中如何通过手机键盘的【完成】或【搜索】按钮触发文本框搜索功能。关键在于使用form表单和@keyup.13事件，确保input标签外有form并设置action属性，同时监听enter键。"
tags:
  - "#手机端点击键盘的完成或搜索按钮触发文本框搜索"
  - "#手机键盘搜索按钮触发事件"
---
> 看到标题，你可能第一反应是想着监听手机键盘的【完成】或【搜索】按钮，然后触发事件do something  
> but ，No No No ，没有那么艰难复杂。

vue中，要在手机端点击手机键盘的【完成】或【搜索】按钮触发文本框搜索，关键点有两个：

1. form表单，action属性设置
2. @keyup.13 事件 或者 直接keyup 然后事件的处理函数里判断 event.keyCode === 13

必须在input标签外面套上form表单，并设置 `action="javascript:void 0"`，action属性很关键，不能省略。

再就是 @keyup.13 事件， 这是用来绑定enter键的事件。在电脑上是enter键，在手机键盘上就是右下角的完成 / 搜索按钮了。

  

###### 代码如下：

```
<template>
	<div class="wrap">
	   <form class="search-block" action="javascript:void 0">
		  <input type="text" v-model="txtInput" @keyup.13="tapToSearch" @input="tapToSearch" >
	   </form>
	</div>
</template>
```
