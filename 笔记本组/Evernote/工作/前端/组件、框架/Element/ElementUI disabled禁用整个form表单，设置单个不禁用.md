---
title: "ElementUI disabled禁用整个form表单，设置单个不禁用"
source: "https://juejin.cn/post/7223653429356625978"
published: 2023-04-19
created: 2026-04-29
description: "如果你遇到需要把整个form表单都置灰，只保留一个，例：查看时，需要设置置灰显示，但是有个按钮你需要点击，请看下面方法 给 el-form 设置了 disabled，要给其中的一个 el-form-i"
tags:
  - "clippings"
---
如果你遇到需要把整个form表单都置灰，只保留一个，例：查看时，需要设置置灰显示，但是有个按钮你需要点击，请看下面方法

给 el-form 设置了 disabled，要给其中的一个 el-form-item 取消禁用，嵌入一个子 form 就行了。

```js
<el-form label-width="100px" :model="form" :disabled="true">
    <el-form-item label="禁用:">
      <el-button @click="doSomething()" size="mini">禁用 </el-button>
    </el-form-item>

    <el-form label-width="100px" :model="form">
      <el-form-item label="不禁用:">
        <el-button @click="doSomething()" size="mini">不禁用 </el-button>
      </el-form-item>
    </el-form>

</el-form>
```