---
title: "[Vue]解决less-loader 报错 TypeError: this.getOptions is not a function_typeerror: this.getoptions is not a function at ob-CSDN博客"
source: "https://blog.csdn.net/weixin_43438052/article/details/114140449"
created: 2026-01-26
description: "本文介绍了在Vue项目中遇到less-loader报错'TypeError: this.getOptions is not a function'的问题，详细解析了问题原因，主要是由于webpack和less-loader的版本不兼容。为了解决这个问题，提出了降低less-loader版本并安装指定版本的解决方案。"
tags:
  - "#vue"
---
## 问题

`less-loader` 报错 `TypeError: this.getOptions is not a function at Object.lessLoader`：

```
Failed to compile.

./src/views/Login.vue?vue&type=style&index=0&id=26084dc2&lang=less&scoped=true& (./node_modules/css-loader/dist/cjs.js
```
