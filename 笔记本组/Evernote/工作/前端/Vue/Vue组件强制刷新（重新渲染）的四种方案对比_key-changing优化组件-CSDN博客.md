---
title: "Vue组件强制刷新（重新渲染）的四种方案对比_key-changing优化组件-CSDN博客"
source: "https://blog.csdn.net/lpw_cn/article/details/90404117"
created: 2026-01-20
description: "Vue双向绑定方便，但特定情况下需手动触发“刷新”操作，有四种方案可选，即刷新整个页面、使用标记、使用内置方法、使用优化组件。本文重点介绍后两种，包括组件内置的force update方法及key - changing原理。"
tags:
  - "#vuejs"
  - "#javascript"
  - "#前端"
---
Vue的[双向绑定](https://so.csdn.net/so/search?q=%E5%8F%8C%E5%90%91%E7%BB%91%E5%AE%9A&spm=1001.2101.3001.7020)用着确实方便，但自动档虽好，手动档也不是一无是处；在特定的情况下，还真的要手工触发“刷新”操作，目前有四种方案可以选择：

1. 刷新整个页面（最low的，可以借助`route`机制）
2. 使用`v-if`标记（比较low的）
3. 使用内置的`forceUpdate`方法（较好的）
4. 使用`key-changing`优化组件（最好的）

前面两种种不多介绍了，我们重点介绍后面的两个：

### force update

组件内置`$forceUpdate`方法，使用前需要在配置中启用。

```
import Vue from 'vue'
Vue.forceUpdate()

export default {
  methods: {
    handleUpdateClick() {
      // built-in
      this.$forceUpdate()
    }
  }
}
```

### key-changing

原理很简单，vue使用`key`标记组件身份，当`key`改变时就是释放原始组件，重新加载新的组件。

```
<template>
  <div>
    <span :key="key"></span>
  </div>
</template>
<script>
  export default {
    data() {
      return {
        key: 0
      }
    },
    methods: {
      handleUpdateClick() {
        this.key += 1 
      }
    }
  }
</script>
```
