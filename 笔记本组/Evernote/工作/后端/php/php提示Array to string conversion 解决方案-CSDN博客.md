---
title: "php提示Array to string conversion 解决方案-CSDN博客"
source: "https://blog.csdn.net/zeroking_vip/article/details/87960319"
created: 2026-01-28
description: "本文探讨了在PHP中常见的数组转字符串错误，通常发生在直接输出数组或使用curl传递二维数组作为POST数据时。文章提供了两种场景的具体示例，并详细解释了如何避免这一错误，包括使用json\_encode和http\_build\_query函数。"
tags:
  - "#php"
  - "#array"
  - "#数组"
  - "#错误"
---
这是个错误是我们在PHP使用中，把数组当成了字符串使用。有两种情况下会出现这种错误。

## 场景一

这种场景比较少，大多数都是新手才会犯，也很容易发现解决错误。就是字面意思，将数组当成字符串使用了。  
示例：

```
$arr = array(0, 1, 2);

//错误1，双引号可以解析变量，但是双引号中，就会认为它是字符串。
var_dump("$arr");
//错误2
echo $arr;
```

这种情况会返回结果：  
PHP Notice: Array to string conversion in /path/test.php on line 5  
Array

解决方案就是将数组转换成字符串再使用：比如使用json\_encode($arr);

## 场景二

这种场景也比较少，而且只看提示 Array to string conversion 很难理解哪里出错了。  
在我们使用curl的时候，通过post传参数，当参数为二维数组的时候，会报这个错，这就很神奇了。  
示例：

```
$data = array([0], [1], [3]);
$ch = curl_init();
curl_setopt($ch, CURLOPT_URL, $url);
curl_setopt($ch, CURLOPT_HEADER, FALSE);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1);
curl_setopt($ch, CURLOPT_POST, 1);

//报错行
curl_setopt($ch, CURLOPT_POSTFIELDS, $data);

$result = curl_exec($ch);
```

这个问题解决方案也很简单  
使用 http\_build\_query()处理一下参数就可以了。建议使用curl的时候，参数都用http\_build\_query处理一下。

```
curl_setopt($ch, CURLOPT_POSTFIELDS, http_build_query($data));
```
