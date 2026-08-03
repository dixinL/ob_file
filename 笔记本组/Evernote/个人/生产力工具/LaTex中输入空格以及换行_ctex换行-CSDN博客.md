---
title: "LaTex中输入空格以及换行_ctex换行-CSDN博客"
source: "https://blog.csdn.net/luolang_103/article/details/81289529"
created: 2026-01-30
description:
tags:
---
**1\. 使用\\ 表示空格**

以及调整空格的大小

| quad空格 | a \\qquad b | ![a \qquad b](Evernote/%E4%B8%AA%E4%BA%BA/%E7%94%9F%E4%BA%A7%E5%8A%9B%E5%B7%A5%E5%85%B7/_resources/LaTex%E4%B8%AD%E8%BE%93%E5%85%A5%E7%A9%BA%E6%A0%BC%E4%BB%A5%E5%8F%8A%E6%8D%A2%E8%A1%8C_ctex%E6%8D%A2%E8%A1%8C-CSDN%E5%8D%9A%E5%AE%A2/0dc5494350ed88e111dfa0098d6bef6f_MD5.png) | 两个*m*的宽度 |
| --- | --- | --- | --- |
| quad空格 | a \\quad b | ![a \quad b](http://upload.wikimedia.org/math/d/a/8/da8c1d9effa4501fd80c054e59ad917d.png) | 一个*m*的宽度 |
| 大空格 | a\\ b | ![a\ b](Evernote/%E4%B8%AA%E4%BA%BA/%E7%94%9F%E4%BA%A7%E5%8A%9B%E5%B7%A5%E5%85%B7/_resources/LaTex%E4%B8%AD%E8%BE%93%E5%85%A5%E7%A9%BA%E6%A0%BC%E4%BB%A5%E5%8F%8A%E6%8D%A2%E8%A1%8C_ctex%E6%8D%A2%E8%A1%8C-CSDN%E5%8D%9A%E5%AE%A2/e13c8018dc002d95ec6f4a42cfa654d5_MD5.png) | 1/3*m*宽度 |
| 中等空格 | a\\;b | ![a\;b](http://upload.wikimedia.org/math/b/5/a/b5ade5d5393fd7727bf77fa44ec8b564.png) | 2/7*m*宽度 |
| 小空格 | a\\,b | ![a\,b](http://upload.wikimedia.org/math/7/b/e/7bea99aed60ba5e1fe8a134ab43fa85f.png) | 1/6*m*宽度 |
| 没有空格 | ab | ![ab\,](http://upload.wikimedia.org/math/b/6/b/b6bd9dba2ebfca24731ae6dc3913e625.png) |  |
| 紧贴 | a\\!b | ![a\!b](http://upload.wikimedia.org/math/0/f/b/0fbcad5fadb912e8afa6d113a75c83e4.png) | 缩进1/6*m*宽度 |

\\quad、1em、em、m代表当前字体下接近字符‘M’的宽度。

**2.使用\\\\ 表示换行**
