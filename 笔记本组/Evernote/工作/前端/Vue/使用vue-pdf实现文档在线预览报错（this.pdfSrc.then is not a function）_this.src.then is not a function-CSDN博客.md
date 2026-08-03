---
title: "使用vue-pdf实现文档在线预览报错（this.pdfSrc.then is not a function）_this.src.then is not a function-CSDN博客"
source: "https://blog.csdn.net/andy_boke/article/details/108001153"
created: 2026-01-20
description: "本文介绍如何使用vue-pdf组件在移动端预览PDF文件，并解决‘this.pdfSrc.thenisnotafunction’错误。通过正确定义变量和使用promise，确保组件正常工作。"
tags:
---
### 使用vue-pdf实现文档在线预览报错

**最近项目需要实现移动端在线预览PDF文件的功能，最终使用了vue-pdf这个组件，使用vue-pdf组件时候，百度了它的使用方法，但大部分都一样，而且使用了还报错（下图）`this.pdfSrc.then is not a function`。**

![](./_resources/使用vue-pdf实现文档在线预览报错（this.pdfSrc.then_is_not_a_function）_this.src.then_is_not_a_function-CSDN博客/049c0135e74aff0f4553d043354a08d8_MD5.png)

后来看了 [vue-pdf](https://github.com/FranckFreiburger/vue-pdf) 代码仓库发现，百度到的使用方法少了个 `promise`，我不知道他们的为什么能够直接成功，但是如果你的也报错了，可以试试我的操作。  
`不要忘记定义变量pdfSrc、numPages`。

```
<pdf
 	v-for="i in numPages"
    :key="i"
    :src="pdfSrc"
	:page="i">
</pdf>
import pdf from 'vue-pdf'
components: { pdf}

previewPdf(url){
 	this.pdfSrc=url  
   	this.pdfSrc = pdf.createLoadingTask(this.pdfSrc)
   	this.pdfSrc.promise.then(pdf => {
     	this.numPages = pdf.numPages
   	})
 },
```

使用方法我参考的是 [https://www.cnblogs.com/qdlhj/p/11237040.html](https://www.cnblogs.com/qdlhj/p/11237040.html)  
如果对你有帮助，点个赞，亲
