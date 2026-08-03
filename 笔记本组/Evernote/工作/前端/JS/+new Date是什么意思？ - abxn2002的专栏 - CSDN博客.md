---
source: https://blog.csdn.net/abxn2002/article/details/53420816
---
转

# +new Date是什么意思？

2016年12月01日 14:09:36 [abxn2002](https://me.csdn.net/abxn2002) 阅读数：7140更多
个人分类： [javascript学习笔记](https://blog.csdn.net/abxn2002/article/category/866271)

转载地址:https://w3ctrain.com/tags/new-Date/

JavaScript中可以在某个元素前使用 ‘+’ 号，这个操作是将该元素转换秤Number类型，如果转换失败，那么将得到 NaN。

所以 +new Date 将会调用 Date.prototype 上的 valueOf 方法，而根据 [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/valueOf) ，Date.prototype.value 方法等同于 Date.prototype.getTime() 。

所以下列代码效果相同：

```
console.log(+new Date);
console.log(new Date().getTime());
console.log(new Date().valueOf());
console.log(new Date() * 1);
```
