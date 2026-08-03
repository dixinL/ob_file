---
title: "fiddler修改返回数据的三种方法-CSDN博客"
source: "https://blog.csdn.net/StarsionBlog/article/details/73089010"
created: 2026-01-29
description:
tags:
  - "#fiddler"
---
## 背景

访问某个URL地址，正常返回结果是

{"code":0,"msg":"success","rows":\["US","CA","GB","AR","AU","AT","BE","BR","CL","CN","CO","HR","DK","DO","EG","FI","FR","DE","GR"\]}，

而我们需要将response在返回之前将json数据修改成{"code":1,"msg":"fail","rows":\[\]}

  

  

## 方法一

**第一步**：设置响应在服务器返回后的断点（Rules->automatic Breakpoints->选择断点方式）

![](./_resources/fiddler修改返回数据的三种方法-CSDN博客/b9bdd032070ecb15e59d5cb69d967fcf_MD5.png) 

  

**第二步**：在Composer中构造一个request

![](./_resources/fiddler修改返回数据的三种方法-CSDN博客/5e6236b094cdbc22d57ea550959f78b4_MD5.png) 

注意：cookie有可能会过期了，记得及时更换

  

**第三步**：点击右上角execute

![](./_resources/fiddler修改返回数据的三种方法-CSDN博客/290fd4034836879bada3c28a748dc0f7_MD5.png) 

  

**第四步**：修改json数据

  

执行之后左边会话显示如下图

![](./_resources/fiddler修改返回数据的三种方法-CSDN博客/bafeb58658ac29e3a289eca16417bd05_MD5.png) 

  

点击进去

![](./_resources/fiddler修改返回数据的三种方法-CSDN博客/9f938ca405e50afa694c1b9b2df7ab3b_MD5.png) 

  

选择TextView并改数据

![](./_resources/fiddler修改返回数据的三种方法-CSDN博客/ba733c38c921d72c583e673cb688214c_MD5.png) 

  

**第五步**：继续执行

点击Run to Completion继续执行

![](./_resources/fiddler修改返回数据的三种方法-CSDN博客/5251709f7c5531ed740d05eff90998da_MD5.png) 

最后得到的结果就是修改后的json数据

  

## 方法二

  

通过fiddlerScript来修改响应的json数据，脚本代码如下

![](./_resources/fiddler修改返回数据的三种方法-CSDN博客/a22a42564e5803629b1fc7d30d6e88fc_MD5.png) 

  

## **方法三**

通过AutoResponder来改变响应结果

**第一步**：将想要修改的结果写在text文本里面

如下图

![](./_resources/fiddler修改返回数据的三种方法-CSDN博客/d9011943bf21597fd04f2bd693aec896_MD5.png) 

  

**第二步**：进入AutoResponder

如图

![](./_resources/fiddler修改返回数据的三种方法-CSDN博客/324c9af0f0f53c546eb4029c2ac3b632_MD5.png) 

  

**第三步**：设置相关信息

![](./_resources/fiddler修改返回数据的三种方法-CSDN博客/104d93542cb774292d102479aed5b24a_MD5.png) 

  

这里以访问www.baidu.com返回自定义json字符串为例

**第四步**：用fildder或者浏览器访问百度

用fildder访问结果

![](./_resources/fiddler修改返回数据的三种方法-CSDN博客/13bdbe21e855111d54b24b8cea472efa_MD5.png) 

  

用浏览器访问结果如图所示

![](./_resources/fiddler修改返回数据的三种方法-CSDN博客/8a4f6fcfd4cbd80d19a3821d58cf9975_MD5.png) 

