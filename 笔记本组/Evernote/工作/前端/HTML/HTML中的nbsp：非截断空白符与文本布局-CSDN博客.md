---
title: "HTML中的nbsp：非截断空白符与文本布局-CSDN博客"
source: "https://blog.csdn.net/qq_40882724/article/details/116210030"
created: 2026-01-30
description:
tags:
  - "#html"
  - "#css"
---
> nbsp的全称是：no breaking space,意为非截断空白符，该符号与前后单词合并为一个单词，不应该被截断,除非设置css`word-break:break-all;`。

### HTML中的应用

html会将多余的空白符合并为一个，如果需要在html里添加多余一个空白，就可以使用`&nbsp;`  
除了在内容里添加空白以外，还可以发挥`非截断`的效用

比如，这里有一个段落

```
<p>Hello,everyone,my name is he zebing</p>
```

当盒子空间狭小时会发生这行，导致姓、名分处两行：  
![](./_resources/HTML中的nbsp：非截断空白符与文本布局-CSDN博客/90fa7a6a68f2e138913f8fb056d97a0b_MD5.png)

如果想让姓、名处同一行，就可以借助nbsp：

```
<p>Hello,everyone,my name is he&nbsp;zebing</p>
```

![](./_resources/HTML中的nbsp：非截断空白符与文本布局-CSDN博客/3f0e4a3f5796d8cfb5876afa392410b1_MD5.png)

可以看到由于空间狭小无法放下姓名，姓名`作为一个单词整体`折到下一行了。

### nbsp与空格的区别

这里的空格指的是通过键盘上的空格键敲出的字符，它是ASCII码表里的第32个字符：  
![](./_resources/HTML中的nbsp：非截断空白符与文本布局-CSDN博客/f3a031be250da7cf982f3c90e5585296_MD5.png)

其Unicide码点(codePoint)为32；而nbsp的unicode码点(codePoint)为160。二者是不同的。

```
<p>&nbsp;</p>
```
```
var spaceTypedStr = " ";
var nbspStr = document.querySelector('p').innerText;
console.log(spaceTypedStr === nbspStr) 
//output --> false

//获取space空格的码点
console.log(spaceTypedStr.codePointAt(0));
//output --> 32

//获取nbsp码点
console.log(nbspStr.codePointAt(0));
//output --> 160
```

因此不可以将nbsp与空格混为一谈；

### 正则里二者统一视为空白符

值得注意的是正则里的`\s`既可以匹配`空格`也可以匹配`nbsp`:

```
/\s/.test(" ")
//output --> true

//nbsp的码点值160 的16进制表示为：a0
/\s/.test("\xa0")
//output --> true
```

但不排除某些手机设备实现有出入，比如jQuery里就有以下补丁：  
![](./_resources/HTML中的nbsp：非截断空白符与文本布局-CSDN博客/d1254cbf4e7adde660efd58dd7cd0940_MD5.png)
