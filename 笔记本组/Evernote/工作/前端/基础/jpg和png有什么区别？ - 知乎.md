---
title: jpg和png有什么区别？ - 知乎
source: https://www.zhihu.com/question/29758228
published:
created: 2026-01-21
description:
tags:
  - clippings
---
1.[GIF](https://zhida.zhihu.com/search?content_id=39461044&content_type=Answer&match_order=1&q=GIF&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3NjkxMzQ2MjUsInEiOiJHSUYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjozOTQ2MTA0NCwiY29udGVudF90eXBlIjoiQW5zd2VyIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.LGA_cUJzXURu_XtkNjjFbRVDILsTSgE-OUno0J6_CCU&zhida_source=entity)（87年）：使用无损压缩，支持256中颜色（一般叫8 bit彩色），支持单一透明色；

  

2.JPG（92年）：使用的一种失真压缩标准方法，24 bit真彩色，内容比GIF丰富，不支持动画、不支持透明色。JPEG的压缩方式通常是破坏性资料压缩（lossy compression）,意即在压缩过程中图像的品质会遭受到可见的破坏。一张图片多次上传下载后，图片逐渐会失真。

优点

　　JPEG/[JFIF](https://zhida.zhihu.com/search?content_id=39461044&content_type=Answer&match_order=1&q=JFIF&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3NjkxMzQ2MjUsInEiOiJKRklGIiwiemhpZGFfc291cmNlIjoiZW50aXR5IiwiY29udGVudF9pZCI6Mzk0NjEwNDQsImNvbnRlbnRfdHlwZSI6IkFuc3dlciIsIm1hdGNoX29yZGVyIjoxLCJ6ZF90b2tlbiI6bnVsbH0.WvUAW9B0ACfVjp2FFCx-kAwQ_VBKXrTdilI_wMkpfVM&zhida_source=entity)是最普遍在万维网（World Wide Web）上被用来储存和传输照片的格式。JPEG在色调及颜色平滑变化的相片或是写实绘画（painting）上可以达到它最佳的效果。在这种情况下,它通常比完全无失真方法作得更好,仍然可以产生非常好看的影像（事实上它会比其他一般的方法像是GIF产生更高品质的影像,因为GIF对于线条绘画（drawing）和图示的图形是无失真,但针对全彩影像则需要极困难的量化）。

缺点

　　它并不适合于线条绘图（drawing）和其他文字或图示（iconic）的图形,因为它的压缩方法用在这些图形的型态上,会得到不适当的结果；

3.[PNG](https://zhida.zhihu.com/search?content_id=39461044&content_type=Answer&match_order=1&q=PNG&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3NjkxMzQ2MjUsInEiOiJQTkciLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjozOTQ2MTA0NCwiY29udGVudF90eXBlIjoiQW5zd2VyIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.Rttabofb1C_wXmq9EstUTnzCX2Fo0z_4Q4AZc5nEL0g&zhida_source=entity)（96年）：格式是无损数据压缩的,PNG格式有8位、24位、32位三种形式,其中8位PNG支持两种不同的透明形式（索引透明和alpha透明）,24位PNG不支持透明,32位PNG在24位基础上增加了8位透明通道（32-24=8）,因此可展现256级透明程度。

优点

　　\* 支持256色调色板技术以产生小体积文件

　　\* 最高支持48位真彩色图像以及16位灰度图像。

　　\* 支持Alpha通道的半透明特性。

　　\* 支持图像亮度的gamma校正信息。

　　\* 支持存储附加文本信息,以保留图像名称、作者、版权、创作时间、注释等信息。

　　\* 使用无损压缩。

　　\* 渐近显示和流式读写,适合在网络传输中快速显示预览效果后再展示全貌。

　　\* 使用CRC循环冗余编码防止文件出错。

　　\* 最新的PNG标准允许在一个文件内存储多幅图像。

缺点

　　但也有一些软件不能使用适合的预测,而造成过分臃肿的PNG文件。

4.[alpha通道](https://zhida.zhihu.com/search?content_id=39461044&content_type=Answer&match_order=1&q=alpha%E9%80%9A%E9%81%93&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3NjkxMzQ2MjUsInEiOiJhbHBoYemAmumBkyIsInpoaWRhX3NvdXJjZSI6ImVudGl0eSIsImNvbnRlbnRfaWQiOjM5NDYxMDQ0LCJjb250ZW50X3R5cGUiOiJBbnN3ZXIiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.rUAVvTmefNbMGbnnpuGzoure-p6fxY9GLiHYioJd7pQ&zhida_source=entity)：描述图片中的透明区域，此透明区域允许通透地显示背景。

是指一张图片的透明和半透明度。例如：一个使用每个像素16比特存储的位图，对于图形中的每一个像素而言，可能以5个比特表示红色，5个比特表示绿色，5个比特表示蓝色，最后一个比特是阿尔法。在这种情况下，它要么表示透明要么不是，因为阿尔法比特只有0或1两种不同表示的可能性。又如一个使用32个比特存储的位图，每8个比特表示红绿蓝，和阿尔法通道。在这种情况下，就不光可以表示透明还是不透明，阿尔法通道还可以表示256级的半透明度，因为阿尔法通道有8个比特可以有256种不同的数据表示可能性。

5.VS

JPG VS PNG：JPG在图片压缩方面有巨大优势，但采用有损压缩，图片质量有损失。一般截屏用PNG格式不但比JPG质量高 且 文件还更小；

防锯齿PNG非常有优势。

![](./_resources/jpg和png有什么区别？_-_知乎/ac59c4de487e083011e378fad491bb1a_MD5.png)