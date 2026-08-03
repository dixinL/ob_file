---
title: "如何制作并发布一个vue的组件的npm包_怎么写一个vue的组件发布成npm依赖包-CSDN博客"
source: "https://blog.csdn.net/hamupp/article/details/79337643"
created: 2026-01-21
description: "本文详细介绍如何将Vue组件制作成NPM包并发布至NPM仓库，包括编写符合规范的Vue组件、设置Webpack打包配置及发布流程。"
tags:
---
前提：1.会vue基础，以及vue的组件(官网：https://cn.vuejs.org/v2/guide/components.html)相关的基础。

因为本文主要是讲如何把一个vue组件做成npm包并发布。

分为2大步骤：

一.按照相应格式写我们的vue代码（就如同写一个[jquery](https://so.csdn.net/so/search?q=jquery&spm=1001.2101.3001.7020)插件时、有其固定的格式一样）。

二.发布到npm上的流程

### 一、书写一个vue组件

不用脚手架，我们自己从头开始做起，因为脚手架会附带很多没用的东西。

就做一个最简单的vue组件：就是传入用户名字，页面打印出‘hello,用户名’的组件。

比如，我的预期目标是其他vue项目中，npm install本组件后，可以如此使用该组件：

```
<template>    <div class="index">         <div class="demo1">          <Msg :data="myData"></Msg>        </div>     </div></template><script>    import Msg from 'npm-study-hamupp';     export default {        components: {            Msg        },        data(){            return {                myData: {                    name: '天天',                    country: 'china'                }            }        }    }</script>
```

然后网页上会显示：

![](./_resources/如何制作并发布一个vue的组件的npm包_怎么写一个vue的组件发布成npm依赖包-CSDN博客/9c6c853782ae126581c0e3161354d211_MD5.png)

### OJBK，现在开搞：

1.新建一个空文件夹,进入到根目录下。执行

```
npm init
```

初始化项目。然后会让你填一些项目相关的信息，跟着提示填就是了。没啥说的。注意name不要和现有的其他npm包重名了，不然一会儿发Npm包的时候会失败，可以先去npmjs.com搜一下有没有重名的。

这一步完成后，会生成package.json文件。

2.由于本例是一个vue的组件包，而且使用了es6和webpack，所以在devDependencies字段中，应该至少加入以下依赖：

package.json

```
{	"name": "npm-study-hamupp",	"version": "1.0.3",	"description": "",	"main": "dist/helloMsg.min.js",	"scripts": {		"test": "echo \"Error: no test specified\" && exit 1",		"start": "webpack-dev-server --hot --inline",		"build": "webpack --display-error-details --config webpack.config.js"	},	"repository": {		"type": "git",		"url": "git+https://github.com/hamuPP/npmStudy.git"	},	"author": "",	"license": "ISC",	"bugs": {		"url": "https://github.com/hamuPP/npmStudy/issues"	},	"homepage": "https://github.com/hamuPP/npmStudy#readme",	"devDependencies": {		"babel-core": "^6.26.0",		"babel-loader": "^7.1.2",		"babel-plugin-transform-object-rest-spread": "^6.26.0",		"babel-plugin-transform-runtime": "^6.23.0",		"babel-polyfill": "^6.26.0",		"babel-preset-es2015": "^6.24.1",		"css-loader": "^0.28.7",		"es6-promise": "^4.1.1",		"less": "^2.7.3",		"less-loader": "^4.0.5",		"style-loader": "^0.19.0",		"url-loader": "^0.6.2",		"vue": "^2.5.9",		"vue-hot-reload-api": "^2.2.4",		"vue-html-loader": "^1.2.4",		"vue-loader": "^13.5.0",		"vue-router": "^3.0.1",		"vue-style-loader": "^3.0.3",		"vue-template-compiler": "^2.5.9",		"vuex": "^3.0.1",		"webpack": "^3.9.1",		"webpack-dev-server": "^2.9.5"	}}
```

这些依赖的用处分别都是啥，自己查。

3.执行npm install，下载这些依赖包。

4.新建2个文件夹：dist和src，名字按照个人习惯吧。我习惯dist代表发布时的目录，src是开发目录。dist里面的js是到时候通过webpack打包后的文件。待会只会提交dist目录到npm官网上，src不提交。

src里：我们比较常规的写一个vue组件

![](./_resources/如何制作并发布一个vue的组件的npm包_怎么写一个vue的组件发布成npm依赖包-CSDN博客/f6302b39cdf579d3743123cf180215b1_MD5.png)

样式就不说了，照常写。

app.vue(写法上也很常规):

```
<style scoped lang="less">    @import 'styles/common.less';</style><template>    <div class="msg-wrapper">        <span>hello!</span>        <span class="account">{{data.name}}</span>    </div></template><script>    export default {        name:'Msg',        data () {            return {}        },        props:{            data:{                type:Object            }        },        methods: {         },        created(){            let that = this;        }    }</script>
```

index.js(**这里的写法就与普通vue项目有所不同了，主要要把它export出去**)：

```
import Msg from './app.vue'export default Msg;
```

5.加入webpack打包配置，并把src中的内容打包进dist目录内：

根目录下新增webpack.config.js文件

```
const path = require("path");const webpack = require("webpack");const uglify = require("uglifyjs-webpack-plugin"); module.exports = {    devtool: 'source-map',    entry: "./src/index.js",//入口文件，就是上步骤的src目录下的index.js文件，    output: {        path: path.resolve(__dirname, './dist'),//输出路径，就是上步骤中新建的dist目录，        publicPath: '/dist/',        filename: 'helloMsg.min.js',        libraryTarget: 'umd',        umdNamedDefine: true    },    module: {        rules: [{                test: /\.vue$/,                loader: 'vue-loader'            },            {                test: /\.less$/,                use: [                    { loader: "style-loader" },                    { loader: "css-loader" },                    { loader: "less-loader" }                ]            },            {                test: /\.js$/,                exclude: /node_modules|vue\/dist|vue-router\/|vue-loader\/|vue-hot-reload-api\//,                loader: 'babel-loader'            },            {                test: /\.(png|jpg|gif|ttf|svg|woff|eot)$/,                loader: 'url-loader',                query: {                    limit: 30000,                    name: '[name].[ext]?[hash]'                }            }        ]    },    plugins: [        new webpack.DefinePlugin({            "process.env": {                NODE_ENV: JSON.stringify("production")            }        })    ]};
```

然后执行npm run build，就会在dist目录下生成helloMsg.min.js。**这即是我们这个npm包的主文件。**

6.修改package.json中的main字段中指向的主文件信息

package.json

```
{	...	"main": "dist/helloMsg.min.js",
```

7.新建一个文件，名为.npmignore，是不需要发布到npm的文件和文件夹，规则和.gitignore一样。如果你的项目底下有.gitignore但是没有.npmignore，那么会使用.gitignore里面的配置。

例如我的:

.npmignore

```
.**.md*.ymlbuild/node_modules/src/test/gulpfile.js
```

至此，一个npm组件包就做完了，剩下的，只是提交到npm官网去。

(如果要严谨点，当然还需要加入单元测试通过后再发包。。。但是。。。![](./_resources/如何制作并发布一个vue的组件的npm包_怎么写一个vue的组件发布成npm依赖包-CSDN博客/3f3dea8053cda7fe8c259db27e10ae51_MD5.png)

### 二、发布到npm上的流程

1.前提，得有个npm账号，没有就新注册一个账号，

https://www.npmjs.com/signup?utm\_source=house&utm\_medium=package%20page&utm\_campaign=free%20orgs&utm\_term=Sign%20up%20for%20npm

2.进入到项目的根目录下，运行 npm login

它会让你输入你的用户名，密码和邮箱，若登录成功，会显示：

```
Logged in as 你的名字 on https://registry.npmjs.org/.
```

3.然后执行npm publish，即可将这个npm包发布到npm官网上拉。

4.更新、发新包。

需要发新包时，需要自己手动修改package.json中的version版本号，惯例是+1啦，比如1.0.0-->1.0.1。然后npm login,npm publish。即可。

### 三、结语：

1.发包时的常见错误：

name名重名、name名还有大写字母。。。

2.本项目的git地址：

https://github.com/hamuPP/npmStudy，如果你对本文说的不太明白，可以下载这个项目，自己随便改一下app.vue里面的东西，然后修改package.json中的name和version(一定要改哦)，提交到npm上试试

3.我还按照该项目结构，做了一个基于vue 的同步树的npm组件包。

https://github.com/hamuPP/t-vue-tree
