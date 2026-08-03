---
title: "input中radio对象的使用、获取方法_input radio-CSDN博客"
source: "https://blog.csdn.net/jerrygaoling/article/details/80231929"
created: 2026-01-29
description: "本文详细介绍了HTML中radio按钮的基本用法，包括如何设置单选或多选状态、如何设定默认选项及样式调整，并提供了通过JavaScript获取radio按钮值的方法。"
tags:
  - "#input"
  - "#radio"
  - "#单选"
  - "#多选"
  - "#radio获取"
---
## input 中 radio 对象的使用方法

### radio 对象

`radio` 是单选按钮属性

![](./_resources/input中radio对象的使用、获取方法_input_radio-CSDN博客/c0a08d79415ba646646e63c783eac235_MD5.jpg)

### radio 使用方式

#### 基本使用方式

```
<input type="radio" name="radio" value="1" />
```

#### 设置默认参数

多选情况下，将`name`属性设置为不同的值，如基本使用方式中，此时可对两个选择按钮进行同时选择。

```
<input type="radio" name="radio" value="1" >天
<input type="radio" name="radio1" value="2" >周
```

![](./_resources/input中radio对象的使用、获取方法_input_radio-CSDN博客/8172e1e192303067118679e5e37f52bc_MD5.jpg)

单选情况下，将`name`属性设置为相同的值，此时只能单独选择其中的一个值。

```
<input type="radio" name="radio" value="1" >男
<input type="radio" name="radio" value="2" >女
```

![](./_resources/input中radio对象的使用、获取方法_input_radio-CSDN博客/29ea8fc13467a6edcc7f58a16755c7d9_MD5.jpg)

![](./_resources/input中radio对象的使用、获取方法_input_radio-CSDN博客/788c5787d5641f2377e1d090aefbdfce_MD5.jpg)

#### 设置默认选择对象

在默认状态下，选项按钮是都没有选择的。

![](./_resources/input中radio对象的使用、获取方法_input_radio-CSDN博客/c0a08d79415ba646646e63c783eac235_MD5.jpg)

使用`checked`属性，能够在默认状态下选定一个选项为默认选项。

```
<input type="radio" name="radio1" value="1"  checked="true">天
<input type="radio" name="radio1" value="2" >周
```

![](./_resources/input中radio对象的使用、获取方法_input_radio-CSDN博客/73b1a444856bb58d67f01b15bd856fdd_MD5.jpg)

使用`input`中的属性，对选项框进行设置，如可加入`style`属性，来设置选项框的形态。

```
<input type="radio" name="radio1" value="1" style="width:60px" checked="true">天
<input type="radio" name="radio1" value="2" style="width:15px">周
```

![](./_resources/input中radio对象的使用、获取方法_input_radio-CSDN博客/acac55197f49f811684a06eb4e378903_MD5.jpg)

## radio对象的数据获取方法

```
<script type="text/javascript">
 var scan = $("input[name='radio1']:checked").val();
 alert("选中的radio的值是：" + scan);
</script>
```

此时，当选中一个选项按钮时，通过筛选器，选取出所选择的值。
