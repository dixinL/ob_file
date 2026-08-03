---
title: "原生JS发送GET、POST请求_js原生post-CSDN博客"
source: "https://blog.csdn.net/weixin_43719622/article/details/103153322"
created: 2026-01-21
description: "本文详细介绍了如何使用XMLHttpRequest进行网络请求，包括创建对象、发送GET和POST请求的具体步骤，并提供了处理响应数据的方法。"
tags:
  - "#GET"
  - "#POST"
  - "#JS"
---
## 一、使用[XMLHttpRequest](https://so.csdn.net/so/search?q=XMLHttpRequest&spm=1001.2101.3001.7020)

主要分三步：

第一步：创建需要的对象，这里主要用到的是XMLHttpRequest，注意需要考虑早期的IE；

第二步：连接和发送；

第三步：接收；

### 二、发送post请求并处理

```
var httpRequest = new XMLHttpRequest();
    httpRequest.open("POST",url,true);
    httpRequest.setRequestHeader("Content-Type","application/x-www-form-urlencoded");
    httpRequest.send("keyword="+keyword+"&name="+name);
    httpRequest.onreadystatechange = ()=>{
        if(httpRequest.readyState == 4 && httpRequest.status == 200){
            var data = JSON.parse(httpRequest.responseText);
            console.log(data);
        }
    }
```

### 发送Get请求并处理

```
var httpRequest = new XMLHttpRequest();//第一步：建立所需的对象
        httpRequest.open('GET', 'url', true);//第二步：打开连接  将请求参数写在url中  ps:"./Ptest.php?name=test&nameone=testone"
        httpRequest.send();//第三步：发送请求  将请求参数写在URL中
        /**
         * 获取数据后的处理程序
         */
        httpRequest.onreadystatechange = function () {
            if (httpRequest.readyState == 4 && httpRequest.status == 200) {
                var json = httpRequest.responseText;//获取到json字符串，还需解析
                console.log(json);
            }
        };
```
