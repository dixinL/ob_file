---
title: "PHP打印输出到日志文件【应用场景：回调函数调试等】_php打印日志到指定文件-CSDN博客"
source: "https://blog.csdn.net/netuser1937/article/details/99292132"
created: 2026-01-28
description: "本文介绍了一种使用PHP进行日志记录的方法，通过file\_put\_contents函数将字符串和数组转换为日志文件的内容。具体展示了如何将字符串直接写入日志以及如何利用var\_export将数组转换为字符串形式写入日志，适用于回调函数调试等场景。"
tags:
---
1、打印:字符串 111 到 Result1.txt 日志文件 

```
file_put_contents("./Result1.txt",111);
```

2、打印:数组 $arr 到 Result2.txt 日志文件 

```
file_put_contents("./Result2.txt",var_export($arr,true));
```

备注：  
0、应用场景:回调函数调试等  
1、日志文件都将保存生成在 WEB 根目录  
2、var\_export可以将一个数组转为一个字符串不同于var\_dump，var\_export并不会输出数据的类型以及字符大小等，  
只会简单把数组的key跟value拼接成一个字符串

```
<?php    $arr = [    'key1'=>'val1',    'key2'=>'val2',    'key3'=>'val3',    'key4'=>'val4',    'key5'=>'val5'    ];    $str = var_export($arr,true);    echo $str;//结果 array ( 'key1' => 'val1', 'key2' => 'val2', 'key3' => 'val3', 'key4' => 'val4', 'key5' => 'val5', )?>
```
