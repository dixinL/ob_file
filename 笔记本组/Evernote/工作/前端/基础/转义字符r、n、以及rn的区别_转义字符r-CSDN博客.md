---
title: "转义字符\r、\n、以及\r\n的区别_转义字符r-CSDN博客"
source: https://blog.csdn.net/GL3_24/article/details/93774122
created: 2026-02-13
description: 本文详细解析了转义字符如 、 、 在不同操作系统中的作用，以及它们如何影响文本文件的换行。通过CR、LF、CRLF的概念，深入探讨了Linux、Windows和Mac中回车与换行的具体实现。
tags:
  - "#转义字符"
  - "#区别"
---
### 一、转义字符

**转义字符**用来表示常见的那些不能显示的ASCII字符。  
常见的转义字符有\\t、\\n、\\r、\\\\等等，详见[常见的转义字符及其意义(C语言)](https://baike.baidu.com/item/%E8%BD%AC%E4%B9%89%E5%AD%97%E7%AC%A6)

### 二、\\r、\\n、以及\\r\\n的区别

\\r ：将当前位置移到本行开头。又叫回车，对应键盘上的return键  
\\n：将当前位置移到下一行开头。又叫换行，newline。

这时候可能就有人陷入了思考中，在文本中**回车**不就相当于**换行**了吗？**换行**不就相当于到了下一行了吗？其实按道理说这样理解是没有问题的，但是在不同的操作系统中，**换行**是由不同的方式来表示的。

**Linux中\\n表示回车并换行；  
Windows中\\r\\n表示回车并换行。  
Mac中\\r表示回车并换行。**

以上这种表示方式的理解可以通过打开一个文本文件来进行理解，但是需要引入三个概念。CR、LF、CRLF。

### 三、CR、LF、CRLF

**CR**：Carriage Return，对应ASCII中转义字符\*\*\\r\*\*，表示回车  
**LF**：Linefeed，对应ASCII中转义字符\*\*\\n\*\*，表示换行  
**CRLF**：Carriage Return & Linefeed，**\\r\\n**，表示回车并换行

### 四、举例理解

随便编辑打开一个txt文件，然后选择菜单栏中的**编辑----->档案格式转换---->转换为Windows格式**  
![](./_resources/转义字符r、n、以及rn的区别_转义字符r-CSDN博客/0a92fab70fadca242ff62c4476f72b64_MD5.png)

然后选择菜单栏中的**视图---->显示符号---->显示行尾符**  
![](./_resources/转义字符r、n、以及rn的区别_转义字符r-CSDN博客/eb633d3fb945782a07e620b63eac2e12_MD5.png)  
这样就可以看到行尾符了，可以看到每一行的末尾都有**CRLF**这就代表回车并换行  
![](./_resources/转义字符r、n、以及rn的区别_转义字符r-CSDN博客/498bdd2a0b5653a0d0e17f1eafe850f7_MD5.png)

作者：GL3\_24  
来源：CSDN  
著作权归作者所有。转载请注明来源。  
https://blog.csdn.net/GL3\_24/article/details/93774122
