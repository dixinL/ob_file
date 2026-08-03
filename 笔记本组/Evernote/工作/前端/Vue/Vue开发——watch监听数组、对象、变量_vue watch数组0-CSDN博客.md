---
title: "Vue开发——watch监听数组、对象、变量_vue watch数组[0]-CSDN博客"
source: "https://blog.csdn.net/guanguan0_0/article/details/80355029"
created: 2026-01-20
description: "本文详细介绍了Vue.js中Watch特性的应用方法，包括普通Watch、数组Watch、对象Watch及对象具体属性Watch的实现方式，并通过具体示例展示了如何在实际项目中使用这些特性来观察数据变化。"
tags:
  - "#vue"
  - "#watch"
  - "#监听变量"
---
1.普通的watch

```
data() {    return {        frontPoints: 0        }},watch: {    frontPoints(newValue, oldValue) {        console.log(newValue)    }}
```

2.数组的watch：深拷贝

```
data() {    return {        winChips: new Array(11).fill(0)       }},watch: {　　winChips: {　　　　handler(newValue, oldValue) {　　　　　　for (let i = 0; i < newValue.length; i++) {　　　　　　　　if (oldValue[i] != newValue[i]) {　　　　　　　　　　console.log(newValue)　　　　　　　　}　　　　　　}　　　　},　　　　deep: true　　}}
```

3.对象的watch

```
data() {　　return {　　　　bet: {　　　　　　pokerState: 53,　　　　　　pokerHistory: 'local'　　　　}       }},watch: {　　bet: {　　　　handler(newValue, oldValue) {　　　　　　console.log(newValue)　　　　},　　　　deep: true　　}}
```

4.对象的具体属性的watch：

```
data() {　　return {　　　　bet: {　　　　　　pokerState: 53,　　　　　　pokerHistory: 'local'　　　　}       }},computed: {　　pokerHistory() {　　　　return this.bet.pokerHistory　　}},watch: {　　pokerHistory(newValue, oldValue) {　　　　console.log(newValue)　　}}
```
