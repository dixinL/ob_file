---
title: "vue中this.$el 和 this.$ref-CSDN博客"
source: "https://blog.csdn.net/zhanglongdream/article/details/75408631"
created: 2026-01-30
description: "本文详细解析了Vue中this.$$𝑒𝑙与𝑡ℎ𝑖𝑠.$$$e l 与 t h i s .$ref的区别及应用场景，包括它们在组件实例化过程中的可用时机及其如何用于DOM操作的具体示例。"
tags:
---
```
<ul class="pd-select-wheel" ref="wheel">
<li class="pd-select-wheel-item" :class="{'hidden':setHidden(el.index)}" :style="setWheelItemDeg(el.index)" :index="el.index" v-for="el,index in renderData " :key="index">{{el.value}}</li>
</ul>
```
  
vue中也是允许进行dome操作的（但是不建议）

  

这里我就说说 this.𝑒𝑙和𝑡ℎ𝑖𝑠.$e l 和 t h i s .$ref的区别

  

  

this.$el是在mounted中才会出现的，在created的时候是没有的所以我们引用的时候

```
mounted () { +      /* 事件绑定 */ +      this.$el.addEventListener('touchstart', this.itemTouchStart) +      this.$el.addEventListener('touchmove', this.itemTouchMove) +      this.$el.addEventListener('touchend', this.itemTouchEnd)
```
  

  

它指的是当前组件的的元素

  

this.$ref

[点击打开链接](https://cn.vuejs.org/v2/guide/components.html#%E5%AD%90%E7%BB%84%E4%BB%B6%E7%B4%A2%E5%BC%95)

  

```
+    <ul class="pd-select-wheel" ref="wheel"> +      <li class="pd-select-wheel-item" :class="{'hidden':setHidden(el.index)}" :style="setWheelItemDeg(el.index)" :index="el.index" v-for="el,index in renderData " :key="index">{{el.value}}</li> +    </ul>
```
  
  

  

```
+      setWheelDeg (updateDeg, type, time = 1000) { +        if (type === 'end') { +          this.$refs.wheel.style.webkitTransition = \`transform ${time}ms cubic-bezier(0.19, 1, 0.22, 1)\` +          this.$refs.wheel.style.webkitTransform = \`rotate3d(1, 0, 0, ${updateDeg}deg)\` +        } else { +          this.$refs.wheel.style.webkitTransition = '' +          this.$refs.wheel.style.webkitTransform = \`rotate3d(1, 0, 0, ${updateDeg}deg)\` +        } +      },
```
