---
title: "element  this.$confirm确定框内容换行显示"
source: "https://www.jianshu.com/p/f2b62f443c2c"
published: 2018-12-12
created: 2026-04-22
description: "element 确定框 // 把写的提示信心需要换行的地方分成数组 confirmTextconst confirmText = ['是否将基金产品从我的自选中移出？',  ..."
tags:
  - "clippings"
---
element 确定框

> // 把写的提示信心需要换行的地方分成数组 confirmText  
> const confirmText = \['是否将基金产品从我的自选中移出？', '注意：此操作将从我的自选中的所有分组中移除该产品。'\]  
> const newDatas = \[\]  
> const h = this.$createElement  
> for (const i in confirmText) {  
> newDatas.push(h('p', null, confirmText\[i\]))  
> }  
> this.$confirm(  
> '提示',  
> {  
> title: '提示',  
> message: h('div', null, newDatas),  
> showCancelButton: true,  
> confirmButtonText: '确定',  
> cancelButtonText: '取消',  
> type: 'warning'  
> } ).then(() => { })

---

换行效果图

![Clippings/_resources/element  this.$confirm确定框内容换行显示/a6660469cf7551117d4d96e64313d0a8_MD5.webp](./_resources/element__this.$confirm确定框内容换行显示/a6660469cf7551117d4d96e64313d0a8_MD5.webp)