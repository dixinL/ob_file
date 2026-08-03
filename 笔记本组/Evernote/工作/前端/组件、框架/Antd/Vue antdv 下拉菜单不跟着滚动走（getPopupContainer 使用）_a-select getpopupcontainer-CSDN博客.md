---
title: "Vue antdv 下拉菜单不跟着滚动走（getPopupContainer 使用）_a-select getpopupcontainer-CSDN博客"
source: "https://blog.csdn.net/zz00008888/article/details/109195799"
created: 2026-01-21
description: "本文指导如何在AntDesignVue中使a-select和a-date-picker等组件的下拉菜单随页面滚动而浮动，通过设置getPopupContainer、定位CSS和组件包裹来实现组件响应式布局。"
tags:
  - "#vuejs"
  - "#ant"
---
- 在使用阿里的 Ant Design Vue 框架时，在使用有下拉菜单 a-select 等组件，用在 a-drawer 等组件或者页面上的时候，会发现 a-drawer 等组件能滚动的时候，a-select 等组件的下拉菜单不会跟着走，停留在原地。
- 这是滚动之后停留在原地的状态：

![](./_resources/Vue_antdv_下拉菜单不跟着滚动走（getPopupContainer_使用）_a-select_getpopupcontainer-CSDN博客/346cc622f7be856bfd14982886e95344_MD5.gif)

- 但是我们希望在滚动的时候，下拉菜单也是需要跟着滚动，一直悬浮在输入框下面，这是正常状态：

![](./_resources/Vue_antdv_下拉菜单不跟着滚动走（getPopupContainer_使用）_a-select_getpopupcontainer-CSDN博客/df0ab34b894bbace195957e1c650dfd5_MD5.gif)

---

- `a-select` 代码需要这么写
	```
	<a-select :getPopupContainer="(triggerNode) => triggerNode.parentNode" ></a-select>
	```
- `a-date-picker` 代码需要这么写，这里就不一一举例了，看看文档就行了
	```
	<a-date-picker :getCalendarContainer="(triggerNode) => triggerNode.parentNode" />
	```
- 或者可以手动指定到对应的节点上，举例一个，其他一样
	```
	<a-select :getPopupContainer="() => document.getElementById('xxx')" ></a-select>
	```
