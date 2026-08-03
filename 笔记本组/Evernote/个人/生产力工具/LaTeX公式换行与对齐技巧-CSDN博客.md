---
title: "LaTeX公式换行与对齐技巧-CSDN博客"
source: "https://blog.csdn.net/hyluglare/article/details/89215541"
created: 2026-01-28
description:
tags:
---
latex在写公式时往往会遇到长公式或者连续等于的情况，这时可以选择公式换行操作：

```
\begin{equation}    \begin{aligned}        a &= b+c\\          &= c+b    \end{aligned}\end{equation}
```

得到如下的效果：

![](./_resources/LaTeX公式换行与对齐技巧-CSDN博客/f0f9b8440a3a547e9b5a1788e7883b8b_MD5.png)

其中&是用于标注需要对齐的位置，例如示例代码中放在“=”前，旨在两行公式的等号位置对齐；而\\\\则放置在需要开始换行的位置。
