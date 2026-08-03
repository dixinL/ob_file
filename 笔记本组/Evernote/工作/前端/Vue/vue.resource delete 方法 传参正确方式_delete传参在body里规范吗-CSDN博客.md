---
title: "vue.resource delete 方法 传参正确方式_delete传参在body里规范吗-CSDN博客"
source: "https://blog.csdn.net/weixin_36429334/article/details/75545376"
created: 2026-01-20
description: "本文介绍了一种使用Vue.js简化HTTP删除请求的方法。通过在请求体中包含特定参数，可以更简便地实现数据删除操作。"
tags:
  - "#resources"
---
**吐槽一下网上说的各种方法太坑，简单实现方法 {body: json参数 } 请以添加 body 这种方式提交～**

```
vm.$http.delete(url,  {body: vm.shipments}).
then(function(response) {
    //code
}, function(response) {
    //code
 })
```
