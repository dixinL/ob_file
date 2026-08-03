---
title: "Vue3只读代理---readonly、isReadonly、shallowReadonly_vue中无法为“active”赋值,因为它是只读属性。-CSDN博客"
source: "https://blog.csdn.net/weixin_47886687/article/details/112979205"
created: 2026-02-04
description: "本文探讨了Vue中的readonly和shallowReadonly特性，讲解了它们如何使对象属性变为只读，并比较了两者的深度冻结效果。通过实例演示了在组件中使用它们来确保数据的不可变性。"
tags:
  - "#javascript"
  - "#前端"
  - "#vuejs"
---
#### readonly

> 获取一个对象 (响应式或纯对象) 或 ref 并返回原始代理的只读代理,不能给属性重新赋值。只读代理是递归的：访问的任何嵌套 property 也是只读的。

```
<template>
  <div>
    <div ref="state">{{ state.name }}</div>
    <div ref="state">{{ state.attr.age }}</div>
    <div ref="state">{{ state.attr.height }}</div>
    <button @click="handelClick">按钮</button>
  </div>
</template>

<script>
import { readonly } from "vue";
export default {
  setup() {
    let state = readonly({ name: "山竹", attr: { age: 18, height: 1.88 } }); //本质是reactive({value:null})
    function handelClick() {
      state.name = "杀生丸";
      state.attr.age = 19;
      state.attr.height = 1.99;
      console.log(state);
    }
    return { state, handelClick };
  },
};
</script>
```

**效果,没有任何变动**  
![](./_resources/Vue3只读代理---readonly、isReadonly、shallowReadonly_vue中无法为“active”赋值,因为它是只读属性。-CSDN博客/73c4364f1f231f29ea38e8003d738d56_MD5.png)

#### shallowReadonly

> 使其自身的 property 为只读，但不执行嵌套对象的深度只读转换 (暴露原始值)。

![](./_resources/Vue3只读代理---readonly、isReadonly、shallowReadonly_vue中无法为“active”赋值,因为它是只读属性。-CSDN博客/ebd1fa9bcfab3cf213552889ea8b83b8_MD5.png)

#### isReadonly

> 检查对象是否是由readonly创建的只读代理。

![](./_resources/Vue3只读代理---readonly、isReadonly、shallowReadonly_vue中无法为“active”赋值,因为它是只读属性。-CSDN博客/1edca8e463a412e08546ff338bfdd0b5_MD5.png)
