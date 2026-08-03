---
source: https://blog.csdn.net/Ge_Daye/article/details/132511515
---
# 【vue3.0中ref与reactive的区别及使用】

## 什么是ref与reactive

ref与reactive都是Vue3.0中新增的API，用于[响应式](https://so.csdn.net/so/search?q=%E5%93%8D%E5%BA%94%E5%BC%8F&spm=1001.2101.3001.7020)数据的处理。

### 1\. ref

ref是一个函数，可以用于将一个普通的[数据类型转换](https://so.csdn.net/so/search?q=%E6%95%B0%E6%8D%AE%E7%B1%BB%E5%9E%8B%E8%BD%AC%E6%8D%A2&spm=1001.2101.3001.7020)成响应式数据。ref返回一个包含value属性的对象，通过修改value属性的值，可以触发组件更新。

使用方式如下：

    import { ref } from 'vue'
    
    const count = ref(0)
    
    // 获取值
    console.log(count.value)
    
    // 修改值
    count.value++
    
    // 在模板中使用
    <template>
      <div>{{ count }}</div>
    </template>
    

### 2\. reactive

reactive是一个函数，用于将一个普通的[对象转换](https://so.csdn.net/so/search?q=%E5%AF%B9%E8%B1%A1%E8%BD%AC%E6%8D%A2&spm=1001.2101.3001.7020)成响应式数据。reactive返回一个响应式的Proxy对象，通过修改该对象的属性值，可以触发组件更新。

使用方式如下：

    import { reactive } from 'vue'
    
    const state = reactive({
      count: 0,
      name: 'Tom'
    })
    
    // 获取值
    console.log(state.count)
    
    // 修改值
    state.count++
    
    // 在模板中使用
    <template>
      <div>{{ state.count }}</div>
    </template>
    

## 区别:

1. ref返回一个包含value属性的对象，而reactive返回一个响应式的Proxy对象。
	
2. 在使用上，ref更方便一些，使用起来更简单直观。而reactive比较灵活，可以将任意对象转换成响应式数据，并且可以进行深层次的响应式处理。
	

#### reactive() API 有一些局限性：

##### 有限的值类型：

它只能用于对象类型 (对象、数组和如 Map、Set 这样的集合类型)。它不能持有如 string、number 或 boolean 这样的原始类型。

##### 不能替换整个对象：

由于 Vue 的响应式跟踪是通过属性访问实现的，因此我们必须始终保持对响应式对象的相同引用。这意味着我们不能轻易地“替换”响应式对象，因为这样的话与第一个引用的响应性连接将丢失：

    let state = reactive({ count: 0 })
    
    // 上面的 ({ count: 0 }) 引用将不再被追踪
    // (响应性连接已丢失！)
    state = reactive({ count: 1 })
    

##### 对解构操作不友好：

当我们将响应式对象的原始类型属性解构为本地变量时，或者将该属性传递给函数时，我们将丢失响应性连接：

    const state = reactive({ count: 0 })
    
    // 当解构时，count 已经与 state.count 断开连接
    let { count } = state
    // 不会影响原始的 state
    count++
    
    // 该函数接收到的是一个普通的数字
    // 并且无法追踪 state.count 的变化
    // 我们必须传入整个对象以保持响应性
    callSomeFunction(state.count)
    

需要注意的是，使用ref和reactive时，不能直接修改属性值的方式来更新数据，而是应该通过修改value或Proxy对象的属性来触发组件更新。例如：

    // ref使用示例
    const count = ref(0)
    count++ // 这样是错误的，应该使用count.value++
    
    // reactive使用示例
    const state = reactive({
      count: 0
    })
    state.count++ // 这样是正确的，会触发组件更新
    

	文章知识点与官方知识档案匹配，可进一步学习相关知识

[Vue入门技能树](https://edu.csdn.net/skill/vue/vue-4d0274888ac942b1842228586af52671?utm_source=csdn_ai_skill_tree_blog)[vue3基础（JS）](https://edu.csdn.net/skill/vue/vue-4d0274888ac942b1842228586af52671?utm_source=csdn_ai_skill_tree_blog)[reactive函数、ref函数](https://edu.csdn.net/skill/vue/vue-4d0274888ac942b1842228586af52671?utm_source=csdn_ai_skill_tree_blog)40469 人正在系统学习中
