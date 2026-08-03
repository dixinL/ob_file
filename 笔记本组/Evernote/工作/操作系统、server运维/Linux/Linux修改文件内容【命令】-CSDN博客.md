---
title: "Linux修改文件内容【命令】-CSDN博客"
source: "https://blog.csdn.net/zengmingen/article/details/50802555"
created: 2026-01-20
description: "本文详细介绍了在Linux环境下使用vi/vim编辑器、echo命令以及cat命令进行文件内容编辑的方法，并阐述了各自的特点及应用场景。"
tags:
  - "#Linux"
---
在/opt/hello/world.txt文件中增加一行  hello linux world !

## 方法一：

命令是：vi，vim

vi 编辑器，相当于记事本，有编辑功能，但较弱  
vim 复杂的编辑器，相当于windows的 editplus, notepad++ 等  

\------------------------

步骤：

1、执行 vi world.txt  进入编辑器（默认命令模式），

2、点击a或i进入编辑模式，敲入内容：hello linux world !  
3、然后按键盘上的esc键退出编辑模式（进入到命令模式），

4、最后敲冒号：，

5、再敲wq保存并退出。

\-------  
wq解释为：write quite  
不想保存，q  
强制退出 q!

![](./_resources/Linux修改文件内容【命令】-CSDN博客/f415e3fedaf89b1de9d1c0e177f540e2_MD5.png) 

  

## 方法二

对于简单的，使用 echo 打印命令。 

echo "字符串"，功能：在屏幕上打印 字符串。  
用 echo  >或 echo >>  导入到文件里。

  
echo 'hello linux' >> /data/hello.txt  这个在企业里很常用：单行内容追加到文件结尾。  
  
一个大于号**\>，是覆盖重定向**，会清除文件里的所有以前数据，增加新数据。  
两个大于号**\>>，是追加重定向**，文件结尾加入内容，不会删除已有文件的内容。  

  

![](./_resources/Linux修改文件内容【命令】-CSDN博客/3998904b0a845bdc413fe81c93307336_MD5.png) 

## 方法三：特殊用法使用cat

  
cat>>/data/hello.txt<<EOF  
hello world world  
EOF  
\----------  
EOF要成对出现，且是增加的内容里没有的，EOF可以被任意成对内容替换。  

  

cat 是查看文件内容的命令


