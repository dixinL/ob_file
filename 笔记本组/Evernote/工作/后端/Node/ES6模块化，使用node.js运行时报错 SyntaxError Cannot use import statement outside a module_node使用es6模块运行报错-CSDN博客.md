---
title: "ES6模块化，使用node.js运行时报错 SyntaxError: Cannot use import statement outside a module_node使用es6模块运行报错-CSDN博客"
source: "https://blog.csdn.net/LI_RONGHUA/article/details/106321772?utm_medium=distribute.pc_relevant_t0.none-task-blog-BlogCommendFromMachineLearnPai2-1.channel_param&depth_1-utm_source=distribute.pc_relevant_t0.none-task-blog-BlogCommendFromMachineLearnPai2-1.channel_param"
created: 2026-01-20
description: "本文介绍如何解决在Node.js环境下运行ES6模块化代码时遇到的'SyntaxError: Cannot use import statement outside a module'错误。通过使用Babel将ES6代码转换为ES5代码，可以确保代码在Node.js环境中正确执行。"
tags:
  - "#es6/es7"
---
### 问题描述：

ES6模块化，使用[node](https://so.csdn.net/so/search?q=node&spm=1001.2101.3001.7020).js运行时报错:  
SyntaxError: Cannot use import statement outside a module  
![](./_resources/ES6模块化，使用node.js运行时报错_SyntaxError_Cannot_use_import_statement_outside_a_module_node使用es6模块运行报错-CSDN博客/97eb4366a338969d2fec1c129886129d_MD5.png)

### 原因：

ES6的模块化代码无法在Node.js中执行

### 解决：

使用Babel转码成ES5后再执行

Babel的使用方法：

```
# 转码结果写入一个文件
mkdir dist1
# --out-file 或 -o 参数指定输出文件
babel src/example.js --out-file dist1/compiled.js
# 或者
babel src/example.js -o dist1/compiled.js

# 整个目录转码
mkdir dist2
# --out-dir 或 -d 参数指定输出目录
babel src --out-dir dist2
# 或者
babel src -d dist2
```

示例：  
![](./_resources/ES6模块化，使用node.js运行时报错_SyntaxError_Cannot_use_import_statement_outside_a_module_node使用es6模块运行报错-CSDN博客/8f0294131728315e132b418668f79632_MD5.png)  
转码完成后，使用新生成的ES5模块化代码运行！！！
