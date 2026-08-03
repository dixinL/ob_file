---
title: "JavaScript给元素添加class属性_js添加class-CSDN博客"
source: "https://blog.csdn.net/qq_37908043/article/details/89607377"
created: 2026-01-28
description: "本文详细介绍了在IE9及以下版本浏览器中如何避免使用不兼容的classList方法来添加和删除元素的class属性。提供了多种兼容性更好的替代方案，如直接操作className属性。"
tags:
  - "#JavaScript"
---
注意：element.classList.remove()、element.classList.add() — ie9及以下不兼容

```
// 移除div的class属性
obj.classList.remove('active');
      
// 添加class属性值
// 方式一
obj.className += 'new active';

// 方式二
// obj.className = 'new active';

// 方式三：属性值不能有空格，例如'new active'
// obj.classList.add('newActive');
```

1、执行`obj.classList.remove('active');`移除原先的class属性  
![](./_resources/JavaScript给元素添加class属性_js添加class-CSDN博客/55d131c349df65066b220ec5529e646c_MD5.png)  
2、添加新的class属性  
![](./_resources/JavaScript给元素添加class属性_js添加class-CSDN博客/744fe8873577de3833946b73ed7a0278_MD5.png)  
3、有空格的情况下执行`obj.classList.add('new active');`会报错  
![](./_resources/JavaScript给元素添加class属性_js添加class-CSDN博客/97efbef1e5ddf4bbeb0ce3be18fa3064_MD5.png)  
改成`obj.classList.add('newActive')`可以正常执行  
![](./_resources/JavaScript给元素添加class属性_js添加class-CSDN博客/c661f37f9292871dbc91f13ce18f0248_MD5.png)  
![](./_resources/JavaScript给元素添加class属性_js添加class-CSDN博客/dd05dbf0351b091cf8558586de0473e6_MD5.png)
