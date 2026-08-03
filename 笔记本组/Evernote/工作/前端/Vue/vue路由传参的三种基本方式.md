---
title: "vue路由传参的三种基本方式"
source: "https://segmentfault.com/a/1190000012393587?utm_source=tag-newest"
published: 2017-12-12
created: 2026-01-21
description: "现有如下场景，点击父组件的li元素跳转到子组件中，并携带参数，便于子组件获取数据。父组件中： {代码...} methods： 方案一： {代码...} 方案一，需要对应..."
tags:
  - "clippings"
---


现有如下场景，点击父组件的li元素跳转到子组件中，并携带参数，便于子组件获取数据。  
父组件中：

```
<li v-for="article in articles" @click="getDescribe(article.id)">
```

methods：

## 方案一：

```javascript
getDescribe(id) {
//   直接调用$router.push 实现携带参数的跳转
        this.$router.push({
          path: \`/describe/${id}\`,
        })
```

方案一，需要对应路由配置如下：

```
{
     path: '/describe/:id',
     name: 'Describe',
     component: Describe
   }
```

很显然，需要在path中添加/:id来对应 $router.push 中path携带的参数。在子组件中可以使用来获取传递的参数值。

```csharp
this.$route.params.id
```

## 方案二：

父组件中：通过路由属性中的name来确定匹配的路由，通过params来传递参数。

```php
this.$router.push({
          name: 'Describe',
          params: {
            id: id
          }
        })
```

对应路由配置: 这里可以添加:/id 也可以不添加，不添加数据会在url后面显示，不添加数据就不会显示

```
{
     path: '/describe',
     name: 'Describe',
     component: Describe
   }
```

子组件中: 这样来获取参数

```csharp
this.$route.params.id
```

## 方案三：

父组件：使用path来匹配路由，然后通过query来传递参数  
这种情况下 query传递的参数会显示在url后面?id=？

```php
this.$router.push({
          path: '/describe',
          query: {
            id: id
          }
        })
```

对应路由配置：

```
{
     path: '/describe',
     name: 'Describe',
     component: Describe
   }
```

对应子组件: 这样来获取参数

```
this.$route.query.id
```

> 这里要特别注意 在子组件中 获取参数的时候是$route.params 而不是  
> $router 这很重要~~~

\[*更多详情*\]（ [https://github.com/vuejs/vue-...](https://link.segmentfault.com/?enc=D4Sv1iWtmwTIdGxE67a6Ew%3D%3D.ReXverhSmHJsnFWFmzwqGJ8maAZJZBvy%2FunvDO7JKK2phGKxH6tEtce0ksQdocRx)）

> tips  
> 可能上面少了this 会误导新手 直接使用 $route来获取，所以这边加上this

> tips 很多人说方案二有问题。 统计下 下面回复的有问题的地方

- 需要在路由配置后面添加对应的参数即 需要添加/:id
- 如果不添加：id数据会在刷新的时候消失。

首先，如果使用方案二 是可以在子路由获取到数据的。  
对于页面刷新数据消失，原因是这样的，路由传递数据 那么什么是路由传递数据，是否可以理解，页面跳转的时候携带的数据。如果你已经在子页面了，你点击刷新，这个时候 并没有触发 你在父级页面定义的 this.$router.push()方法。所以为什么会有数据呢。

还有使用params 我的目的就是为了在url后面不会携带参数。所以我为什么要添加:/id 这样的写法呢。

所以 没有对错 只是需求的不同 难道不是么

> 对于 注意这里不能使用:/id来传递参数了，因为父组件中，已经使用params来携带参数了。 这句话确实有点武断。 已经修改

[vue.js](https://segmentfault.com/t/vue.js)

阅读 366.9k

---

下一篇 »


你的方案2是错的  
“对应路由配置: 注意这里不能使用:/id来传递参数了，因为父组件中，已经使用params来携带参数了”这是你方案二的一句话，但是就算用params传值，也是需要：xx的！如果你没有：xx，那么同样的跳转链接，不同的参数，你会发现第一个可以获取到参数，第二个就获取不到参数了，我认为是地址栏没更改，所以第二个也就没有执行！

[https://router.vuejs.org/guid...](https://link.segmentfault.com/?enc=PfJ928E11jwXIYG83SDwjQ%3D%3D.wbdmoZgk8HFRThZtiLSdwQfE%2Bw70PD0O5Krt%2BRlUZj8ikVGGxX2phx4ct2eOmVKR23%2FJaXuJEOZzxtDUan4SFQ%3D%3D) 你可以看下官方文档！  
2万的阅读量！！！望改正！

2018-08-27

[**Time\_s**](https://segmentfault.com/u/time_s) ：

[@苟活不如不活](https://segmentfault.com/u/gouhuoburubuhuo) 还是应该按照官方文档来, 第二种方法, 如果没有在路由设置的path中加上`:xx`,刷新以后, 数据就会丢失, 添加`:xx` 后, 刷新数据也不会丢失.

