---
title: "vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs props-CSDN博客"
source: "https://blog.csdn.net/Yukinoshita_kino/article/details/116531214"
created: 2026-01-26
description: "本文详细探讨了在Vue3.x中，如何使用ref、toRef和toRefs处理props和setup中的响应式数据。通过多个示例展示了不同情况下，这三种方式对基础类型和引用类型数据的复制及修改效果，揭示了它们在数据修改和页面更新上的行为差异。"
tags:
  - "#vuejs"
---
#### 文章目录

- - - - [一. 场景](https://blog.csdn.net/Yukinoshita_kino/article/details/#__1)
			- [二. 产生条件](https://blog.csdn.net/Yukinoshita_kino/article/details/#__22)
			- [三. 实际应用](https://blog.csdn.net/Yukinoshita_kino/article/details/#__27)
			- - [3.1 当响应式数据为props的情况](https://blog.csdn.net/Yukinoshita_kino/article/details/#31_props_28)
				- - [3.1.1 ref 复制数据](https://blog.csdn.net/Yukinoshita_kino/article/details/#311_ref__29)
					- [3.1.1.1 ref 第一种情况，ref复制的数据为引用类型时](https://blog.csdn.net/Yukinoshita_kino/article/details/#3111_ref_ref_30)
					- [3.1.1.2 ref 第二种情况，ref复制的数据为基础类型时](https://blog.csdn.net/Yukinoshita_kino/article/details/#3112_ref_ref_81)
					- [3.1.2 toRef 复制数据时，注意！一次只能复制props中的一个数据](https://blog.csdn.net/Yukinoshita_kino/article/details/#312_toRef_props_129)
					- [3.1.2.1 toRef 第一种情况，toRef复制的数据为基础类型时](https://blog.csdn.net/Yukinoshita_kino/article/details/#3121_toRef_toRef_130)
					- [3.1.2.2 toRef 第二种情况，toRef复制的数据为引用类型时](https://blog.csdn.net/Yukinoshita_kino/article/details/#3122_toRef_toRef_178)
					- [3.1.3 toRefs 复制数据时，一次可以复制props中的一个或多个数据](https://blog.csdn.net/Yukinoshita_kino/article/details/#313_toRefs_props_235)
				- [3.2 当响应式数据为setup中创建的情况](https://blog.csdn.net/Yukinoshita_kino/article/details/#32_setup_294)
				- - [3.2.1 ref 复制数据](https://blog.csdn.net/Yukinoshita_kino/article/details/#321_ref__295)
					- [3.2.1.1 ref 第一种情况，ref复制的数据为引用类型时](https://blog.csdn.net/Yukinoshita_kino/article/details/#3211_ref_ref_296)
					- [3.2.1.2 ref 第二种情况，ref复制的数据为基础类型时](https://blog.csdn.net/Yukinoshita_kino/article/details/#3212_ref_ref_350)
					- [3.2.2 toRef 复制数据时，注意！一次只能复制setup创建的数据中的一个](https://blog.csdn.net/Yukinoshita_kino/article/details/#322_toRef_setup_403)
					- [3.2.2.1 toRef 第一种情况，toRef复制的数据为基础类型时](https://blog.csdn.net/Yukinoshita_kino/article/details/#3221_toRef_toRef_404)
					- [3.2.2.2 toRef 第二种情况，toRef复制的数据为引用类型时](https://blog.csdn.net/Yukinoshita_kino/article/details/#3222_toRef_toRef_458)
					- [3.2.3 toRefs 复制数据时，一次可以复制setup创建的数据中的一个或多个数据](https://blog.csdn.net/Yukinoshita_kino/article/details/#323_toRefs_setup_514)

##### 一. 场景

在vue2.x项目中使用vue3.x的组合式api （内容有点多…）

```
1. 安装依赖
npm install @vue/composition-api

2.全局注入 （main.js中）
import Vue from 'vue';
import VueCompositionAPI from '@vue/composition-api';
Vue.use(VueCompositionAPI);

3.在对应的组件引入需要的功能
import { toRefs, toRef, ref } from "@vue/composition-api";
```

主要分为两大类分析：

**1.1 ref、toRef、toRefs复制的数据为props中的数据**

**1.2 ref、toRef、toRefs复制的数据为setup中设置的数据**

##### 二. 产生条件

在 Vue 组件中，我们将使用组合式 API的位置称为 setup。新的 setup 组件选项在创建组件之前执行，一旦 props 被解析，就作为组合式 API 的入口点。

由于在执行 setup 时，组件实例尚未被创建，因此在 setup 选项中没有 this。这意味着，除了 props 之外，你将无法访问组件中声明的任何属性——如本地状态、计算属性或方法。

##### 三. 实际应用

###### 3.1 当响应式数据为props的情况

###### 3.1.1 ref 复制数据

###### 3.1.1.1 ref 第一种情况，ref复制的数据为引用类型时

```
// 父组件里面
<practice :title="滴滴滴"/>

// 子组件 practice.vue
<template>
  <div>
    <div>练习页面</div>
    <p>原始数据：{{ title }}</p>
    <p>复制数据：{{ data.title }}</p>
    <p @click="checkVal">点击是否页面刷新</p>
  </div>
</template>

<script>
import { toRefs, toRef, ref } from "@vue/composition-api";

export default {
  name: "practiceOne",
  props: {
    title: {
      type: String,
      default: "",
    },
  },
  setup(props) {
    const data = ref(props);
    function checkVal() {
      data.value.title = "雪之下";
    }
    return { data, checkVal };
  },
};
</script>
```

点击前页面：

![](./_resources/vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs_props-CSDN博客/57a510fa72189f1a5331399b6929046d_MD5.png)

点击后页面：红色部分为，警告避免直接更改prop，因为每当父组件重新渲染时，该值都会被覆盖。

![](./_resources/vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs_props-CSDN博客/46f90f0ebc36f15f67c94932657812e8_MD5.png)

结论：响应式数据为**props**时，当**ref**复制的数据为**引用类型**

① 修改ref复制的数据**会修改**原始数据

② 修改ref复制的数据页面**会实时刷新**

###### 3.1.1.2 ref 第二种情况，ref复制的数据为基础类型时

```
// 父组件里面
<practice :title="滴滴滴"/>

// 子组件 practice.vue
<template>
  <div>
    <div>练习页面</div>
    <p>原始数据：{{ title }}</p>
    <p>复制数据：{{ name }}</p>
    <p @click="checkVal">点击是否页面刷新</p>
  </div>
</template>

<script>
import { toRefs, toRef, ref } from "@vue/composition-api";

export default {
  name: "practiceOne",
  props: {
    title: {
      type: String,
      default: "",
    },
  },
  setup(props) {
    const name = ref(props.title);
    function checkVal() {
      name.value = "雪之下";
    }
    return { name, checkVal };
  },
};
</script>
```

点击前页面：

![](./_resources/vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs_props-CSDN博客/f4d6313dcb3bc9380e2cc66d3febff5e_MD5.png) 
点击后页面：

![](./_resources/vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs_props-CSDN博客/ebdd76056abb3e9bc3bf5c594dde1e19_MD5.png) 
结论：响应式数据为**props**时，当**ref**复制的数据为**基础类型**

① 修改ref复制的数据**不会修改**原始数据

② 修改ref复制的数据页面**会实时刷新**

###### 3.1.2 toRef 复制数据时，注意！一次只能复制props中的一个数据

###### 3.1.2.1 toRef 第一种情况，toRef复制的数据为基础类型时

```
// 父组件里面
<practice :title="滴滴滴"/>

// 子组件 practice.vue
<template>
  <div>
    <div>练习页面</div>
    <p>原始数据：{{ title }}</p>
    <p>复制数据：{{ name }}</p>
    <p @click="checkVal">点击是否页面刷新</p>
  </div>
</template>

<script>
import { toRefs, toRef, ref } from "@vue/composition-api";

export default {
  name: "practiceOne",
  props: {
    title: {
      type: String,
      default: "",
    },
  },
  setup(props) {
    const name = toRef(props, "title");
    function checkVal() {
      name.value = "雪之下";
    }
    return { name, checkVal };
  },
};
</script>
```

点击前页面：

![](./_resources/vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs_props-CSDN博客/1275bd28c07608514d09a6986c84b106_MD5.png) 
点击后页面：红色部分为，警告避免直接更改prop，因为每当父组件重新渲染时，该值都会被覆盖。

![](./_resources/vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs_props-CSDN博客/58f7922de01452401ddf27e930bcf53c_MD5.png) 
结论：响应式数据为**props**时，**toRef**复制的数据为**基础类型**

① 修改toRef复制的数据**会修改**原始数据

② 修改toRef复制的数据页面**会实时刷新**

###### 3.1.2.2 toRef 第二种情况，toRef复制的数据为引用类型时

```
// 父组件里面
<practice :title="滴滴滴"/>

// 子组件 practice.vue
<template>
  <div>
    <div>练习页面</div>
    <p>原始数据：{{ content.text }}</p>
    <p>复制数据：{{ name.text }}</p>
    <p @click="checkVal">点击是否页面刷新</p>
  </div>
</template>

<script>
import { toRefs, toRef, ref } from "@vue/composition-api";

export default {
  name: "practiceOne",
  props: {
    title: {
      type: String,
      default: "",
    },
    content: {
      type: Object,
      default() {
        return {
          text: "嗒嗒嗒",
        };
      },
    },
  },
  setup(props) {
    const name = toRef(props, "content");
    function checkVal() {
      name.value.text = "雪之下";
    }
    return { name, checkVal };
};
</script>
```

点击前页面：

![](./_resources/vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs_props-CSDN博客/6e78b2b935b5487f91f5f31e2c8b2958_MD5.png) 
点击后页面：

![](./_resources/vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs_props-CSDN博客/9c63d14da5a5dbbade88f24d819b9504_MD5.png) 
结论：响应式数据为**props**时，**toRef**复制的数据为**引用类型**

① 修改toRef复制的数据**会修改**原始数据

② 修改toRef复制的数据页面**会实时刷新**

###### 3.1.3 toRefs 复制数据时，一次可以复制props中的一个或多个数据

下面示例：同时复制一个基础类型和一个引用类型

```
// 父组件里面
<practice :title="滴滴滴"/>

// 子组件 practice.vue
<template>
  <div>
    <div>练习页面</div>
    <p>原始基础数据：{{ title }}</p>
    <p>原始引用数据：{{ content.text }}</p>
    <p @click="checkVal">点击是否页面刷新</p>
  </div>
</template>

<script>
import { toRefs, toRef, ref } from "@vue/composition-api";

export default {
  name: "practiceOne",
  props: {
    title: {
      type: String,
      default: "",
    },
    content: {
      type: Object,
      default() {
        return {
          text: "嗒嗒嗒",
        };
      },
    },
  },
  setup(props) {
    const { title, content } = toRefs(props);
    function checkVal() {
      title.value = "雪之下";
      content.value.text = "比企谷";
    }
    return { checkVal };
  },
};
</script>
```

点击前页面：

![](./_resources/vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs_props-CSDN博客/8c7200861d426b3e1ae50ee22490bf98_MD5.png) 
点击后页面：红色部分为，警告避免直接更改prop，因为每当父组件重新渲染时，该值都会被覆盖。

![](./_resources/vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs_props-CSDN博客/7f39d7b1f26c1921c648c666304ff6a6_MD5.png) 
结论：响应式数据为**props**时，**toRefs**复制的数据不管为**引用类型**还是**基础类型**

① 修改toRefs复制的数据**都会修改**原始数据

② 修改toRefs复制的数据页面**都会实时刷新**

###### 3.2 当响应式数据为setup中创建的情况

###### 3.2.1 ref 复制数据

###### 3.2.1.1 ref 第一种情况，ref复制的数据为引用类型时

```
// 父组件里面
<practice :title="滴滴滴"/>

// 子组件 practice.vue
<template>
  <div class="two-three">
    <div>练习页面</div>
    <p>原始数据：{{ personData.name }}</p>
    <p>复制数据：{{ data.name }}</p>
    <p class="pointer" @click="checkVal">点击是否页面刷新</p>
  </div>
</template>

<script>
import { toRefs, toRef, ref } from "@vue/composition-api";

export default {
  name: "practiceTwo",
  props: {
    title: {
      type: String,
      default: "",
    },
  },
  setup(props) {
    const personData = {
      name: "滴滴滴",
      age: 16,
    };
    
    const data = ref(personData);
    function checkVal() {
      data.value.name = "雪之下";
    }
    return { personData, data, checkVal };
  },
};
</script>
```

点击前页面：

![](./_resources/vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs_props-CSDN博客/cde243cc2ed5c6a2b821ef4097cc8125_MD5.png) 
点击后页面：

![](./_resources/vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs_props-CSDN博客/9ca90020f822ebe8dc56c94ae1053d7a_MD5.png) 
结论：响应式数据为**setup**里面创建时，当**ref**复制的数据为**引用类型**

① 修改ref复制的数据**会修改**原始数据

② 修改ref复制的数据页面**会实时刷新**

###### 3.2.1.2 ref 第二种情况，ref复制的数据为基础类型时

```
// 父组件里面
<practice :title="滴滴滴"/>

// 子组件 practice.vue
<template>
  <div class="two-three">
    <div>练习页面</div>
    <p>原始数据：{{ personData.name }}</p>
    <p>复制数据：{{ data }}</p>
    <p class="pointer" @click="checkVal">点击是否页面刷新</p>
  </div>
</template>

<script>
import { toRefs, toRef, ref } from "@vue/composition-api";

export default {
  name: "practiceTwo",
  props: {
    title: {
      type: String,
      default: "",
    },
  },
  setup(props) {
    const personData = {
      name: "滴滴滴",
      age: 16,
    };
    
    const data = ref(personData.name);
    function checkVal() {
      data.value = "雪之下";
    }
    return { personData, data, checkVal };
  },
};
</script>
```

点击前页面：

![](./_resources/vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs_props-CSDN博客/7ae434093f53c765b348aad4d94189e1_MD5.png) 
点击后页面：

![](./_resources/vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs_props-CSDN博客/34457cb0044e1c2ffed3d75c5c7e66bf_MD5.png) 
结论：响应式数据为**setup**里面创建时，当**ref**复制的数据为**基础类型**

① 修改ref复制的数据**不会修改**原始数据

② 修改ref复制的数据页面**会实时刷新**

###### 3.2.2 toRef 复制数据时，注意！一次只能复制setup创建的数据中的一个

###### 3.2.2.1 toRef 第一种情况，toRef复制的数据为基础类型时

```
// 父组件里面
<practice :title="滴滴滴"/>

// 子组件 practice.vue
<template>
  <div class="two-three">
    <div>练习页面</div>
    <p>原始数据：{{ personData.name }}</p>
    <p>复制数据：{{ data }}</p>
    <p class="pointer" @click="checkVal">点击是否页面刷新</p>
  </div>
</template>

<script>
import { toRefs, toRef, ref } from "@vue/composition-api";

export default {
  name: "practiceTwo",
  props: {
    title: {
      type: String,
      default: "",
    },
  },
  setup(props) {
    const personData = {
      name: "滴滴滴",
      age: 16,
    };

    const data = toRef(personData, "name");
    function checkVal() {
      data.value = "雪之下";
      console.log(data.value);
    }
    return { personData, data, checkVal };
  },
};
</script>
```

点击前页面：

![](./_resources/vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs_props-CSDN博客/c0249dada47c4949c0f0399a416debb1_MD5.png) 
点击后页面：

![](./_resources/vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs_props-CSDN博客/81f5f14d12eaabf2c03048125922a0d8_MD5.png) 
响应式数据为**setup**里面创建时，当**toRef**复制的数据为**基础类型**

① 修改toRef复制的数据**会修改**原始数据

② 修改toRef复制的数据页面**不会实时刷新**

###### 3.2.2.2 toRef 第二种情况，toRef复制的数据为引用类型时

```
// 父组件里面
<practice :title="滴滴滴"/>

// 子组件 practice.vue
<template>
  <div class="two-three">
    <div>练习页面</div>
    <p>原始数据：{{ personData.name.text }}</p>
    <p>复制数据：{{ data.text }}</p>
    <p class="pointer" @click="checkVal">点击是否页面刷新</p>
  </div>
</template>

<script>
import { toRefs, toRef, ref } from "@vue/composition-api";

export default {
  name: "practiceTwo",
  props: {
    title: {
      type: String,
      default: "",
    },
  },
  setup(props) {
    const personData = {
      name: {
        text: "滴滴滴",
      },
      age: 16,
    };

    const data = toRef(personData, "name");
    function checkVal() {
      data.value.text = "雪之下";
      console.log(data.value.text);
    }
    return { personData, data, checkVal };
  },
};
</script>
```

点击前页面：

![](./_resources/vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs_props-CSDN博客/0cb770936fc5f0fcdf30f374300d3dcd_MD5.png) 
点击后页面：

![](./_resources/vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs_props-CSDN博客/7588797738d7069d1f808822266ec8c3_MD5.png) 
响应式数据为**setup**里面创建时，当**toRef**复制的数据为**引用类型**

① 修改toRef复制的数据**会修改**原始数据

② 修改toRef复制的数据页面**不会实时刷新**

###### 3.2.3 toRefs 复制数据时，一次可以复制setup创建的数据中的一个或多个数据

下面示例：同时复制一个基础类型和一个引用类型

```
// 父组件里面
<practice :title="滴滴滴"/>

// 子组件 practice.vue
<template>
  <div class="two-three">
    <div>练习页面</div>
    <p>原始基础数据：{{ personData.age }}</p>
    <p>原始引用数据：{{ personData.name.text }}</p>
    <p class="pointer" @click="checkVal">点击是否页面刷新</p>
  </div>
</template>

<script>
import { toRefs, toRef, ref } from "@vue/composition-api";

export default {
  name: "practiceTwo",
  props: {
    title: {
      type: String,
      default: "",
    },
  },
  setup(props) {
    const personData = {
      name: {
        text: "滴滴滴",
      },
      age: 16,
    };

    const { name, age } = toRefs(personData);
    function checkVal() {
      age.value = 18;
      name.value.text = "雪之下";
      console.log(personData.age);
      console.log(personData.name.text);
    }
    return { personData, name, checkVal };
  },
};
</script>
```

点击前页面：红色部分，toRefs（）需要一个反应对象，但收到一个普通对象。初步认为toRefs方法只适合props对象

![](./_resources/vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs_props-CSDN博客/5eb46d2251e3c8b3284a853de88e286f_MD5.png) 
点击后页面：红色部分，toRefs（）需要一个反应对象，但收到一个普通对象。初步认为toRefs方法只适合props对象

![](./_resources/vue3组合式api中的ref、toRef、toRefs三个函数的简单使用示例_torefs_props-CSDN博客/625e39b03a79898cd81dbb7abd39699a_MD5.png) 
结论：响应式数据为**setup**里面创建时，**toRefs**复制的数据不管为**引用类型**还是**基础类型**

① 修改toRefs复制的数据**都会修改**原始数据

② 修改toRefs复制的数据页面**都不会实时刷新**

**（完）赶时间写出来的，有写错或者写不对的地方还望大家指出来，Thanks♪(･ω･)ﾉ**
