---
title: "configureWebpack、chainWebpack配置vue.config.js-CSDN博客"
source: "https://blog.csdn.net/weixin_43443341/article/details/108865372"
created: 2026-01-21
description: "本文详细介绍了在VueCLI4中如何通过vue.config.js配置文件修改webpack配置，包括如何修改htmlWebpackPlugin.options.title、添加和修改Loader选项、替换规则的Loader以及添加Plugin。通过chainWebpack和configureWebpack两个方法，实现了对Webpack的灵活配置，如修改项目标题、添加GraphQLLoader、替换SVG规则等，并提供了示例代码和配置检查方法。"
tags:
  - "#webpack"
---
#### configureWebpack、chainWebpack配置vue.config.js

- - [引入问题](https://blog.csdn.net/weixin_43443341/article/details/#_1)
	- [修改htmlWebpackPlugin.options.title](https://blog.csdn.net/weixin_43443341/article/details/#htmlWebpackPluginoptionstitle_11)
	- [chainWebpack](https://blog.csdn.net/weixin_43443341/article/details/#chainWebpack_38)
	- - [修改Loader选项](https://blog.csdn.net/weixin_43443341/article/details/#Loader_40)
		- [添加Loader选项](https://blog.csdn.net/weixin_43443341/article/details/#Loader_67)
		- [替换规则的Loader](https://blog.csdn.net/weixin_43443341/article/details/#Loader_100)
		- [添加plugin](https://blog.csdn.net/weixin_43443341/article/details/#plugin_141)
		- [更多功能](https://blog.csdn.net/weixin_43443341/article/details/#_157)
	- [configureWebpack](https://blog.csdn.net/weixin_43443341/article/details/#configureWebpack_160)

### 引入问题

我们使用`vue create waf-console-vue`[创建一个Vue项目](https://so.csdn.net/so/search?q=%E5%88%9B%E5%BB%BA%E4%B8%80%E4%B8%AAVue%E9%A1%B9%E7%9B%AE&spm=1001.2101.3001.7020)时，新生成的项目我们可以看到在`public/index.html`中有这样的内容：

```
<title><%= htmlWebpackPlugin.options.title %></title>
```

在[Vue CLI 关于HTML和静态资源](https://cli.vuejs.org/zh/guide/html-and-static-assets.html)中有说明：

> `public/index.html`文件是一个会被处理的模板[html-webpack-plugin](https://github.com/jantimon/html-webpack-plugin)处理的模板。在构建过程中，资源链接会被自动注入。

所以我们会想到，这里使用变量的形式访问到的`htmlWebpackPlugin.options.title`，也就是我们在创建项目的时候命名的项目名称，然后被脚手架`Vue CLI`构建项目时自动被处理模板写入了webpack配置中，那我们要如何修改这个配置项呢，这就引出了问题：我们如何在`@vue-cli4`的`vue.config.js`文件中修改webpack中的这个配置项？也就是如何修改这个值`htmlWebpackPlugin.options.title`。

### 修改htmlWebpackPlugin.options.title

因为新的脚手架vue不希望我们直接操作webpack配置文件，所以不再提供`webpack.dev.js`这样的文件了，如果我们想要修改webpack配置需要手动创建文件`vue.config.js`，那我们如何看默认项目已经配置好的webpack配置内容呢？

```
vue inspect > output.js
```

运行后项目中会自动生成一个文件`output.js`，这个就是当前项目的webpack配置内容  
![](./_resources/configureWebpack、chainWebpack配置vue.config.js-CSDN博客/3a4c1e89809dd9474fd9e082fec5ce4b_MD5.png)  
红框中我们看到`title`就是我们的项目名称，现在我们要修改这个值

```
// vue.config.js
module.exports = {
  chainWebpack: config => {
    config
      .plugin('html')
      .tap(args => {
        args[0].title = 'title test'
        return args
      })
  }
}
```

此时，重新启动项目`npm run serve`可以看到项目在浏览器中的`title`变成了我们设置的值`title test`，我们重新导出webpack的配置看看内容是不是改变了

```
vue inspect > output.js
```

![](./_resources/configureWebpack、chainWebpack配置vue.config.js-CSDN博客/41aaa3309d700c978dfcf82714659599_MD5.png)  
到此为止我们就通过修改webpack配置改变了项目`title`值。

### chainWebpack

从上面的应用实例中通过`chainWebpack`链式操作修改了webpack的配置，下面是几个利用链式操作修改的例子

#### 修改Loader选项

这是修改之前的配置  
![](./_resources/configureWebpack、chainWebpack配置vue.config.js-CSDN博客/0c53201d981f1b7d176cf7e9836e27f7_MD5.png)

```
// vue.config.js
module.exports = {
  chainWebpack: config => {
    config
      .plugin('html')
      .tap(args => {
        args[0].title = 'title test'
        return args
      })
    config.module
      .rule('vue')
      .use('vue-loader')
        .loader('vue-loader')
        .tap(options => {
          options.compilerOptions.whitespace = '' // 修改的地方
          return options
        })
  }
}
```

修改后我们`inspect`结果  
![](./_resources/configureWebpack、chainWebpack配置vue.config.js-CSDN博客/d27f82f98d1a2ab3883ce7183a2c107c_MD5.png)  
总结：如果你想修改某个配置项的值我们都可以先使用inspect出webpack的配置内容，对应的每一项都有注释告诉我们应该如何书写，例如上面使用红框框出的`config.plugin('html')`以及`config.module.rule('vue').use('vue-loader')`

#### 添加Loader选项

```
module.exports = {
  chainWebpack: config => {
    config
      .plugin('html')
      .tap(args => {
        args[0].title = 'title test'
        return args
      })
    config.module
      .rule('vue')
      .use('vue-loader')
        .loader('vue-loader')
        .tap(options => {
          options.compilerOptions.whitespace = ''
          return options
        })
    // GraphQL Loader
    config.module
      .rule('graphql')
      .test(/\.graphql$/)
      .use('graphql-tag/loader')
        .loader('graphql-tag/loader')
        .end()
      // 你还可以再添加一个 loader
      .use('other-loader')
        .loader('other-loader')
        .end()
  }
}
```

![](./_resources/configureWebpack、chainWebpack配置vue.config.js-CSDN博客/7b054c7ed4c7f5b6fd7999e380f6f3c3_MD5.png)

#### 替换规则的Loader

如果你要替换某个规则的Loader，如果直接调用链式操作，只是在该规则下增加了一条Loader，所以正确的做法是先把这个规则已有的Loader都给删除，然后再加上自己的Loader，这里以`svg`为例，修改之前的内容是  
![](./_resources/configureWebpack、chainWebpack配置vue.config.js-CSDN博客/502527166265855ba33b83bc08c8598a_MD5.png)

```
module.exports = {
  chainWebpack: config => {
    const svgRule = config.module.rule('svg')
    svgRule.uses.clear() // 清除已有的所有loader
    svgRule
      .use('vue-svg-loader')
        .loader('vue-svg-loader')
    config
      .plugin('html')
      .tap(args => {
        args[0].title = 'title test'
        return args
      })
    config.module
      .rule('vue')
      .use('vue-loader')
        .loader('vue-loader')
        .tap(options => {
          options.compilerOptions.whitespace = ''
          return options
        })
    // GraphQL Loader
    config.module
      .rule('graphql')
      .test(/\.graphql$/)
      .use('graphql-tag/loader')
        .loader('graphql-tag/loader')
        .end()
      // 你还可以再添加一个 loader
      .use('other-loader')
        .loader('other-loader')
        .end()
  }
}
```

此时我们`inspect`结果  
![](./_resources/configureWebpack、chainWebpack配置vue.config.js-CSDN博客/e109259ef01807e7c2302dd925ca5add_MD5.png)

#### 添加plugin

```
const NodePolyfillPlugin = require('node-polyfill-webpack-plugin')

module.exports = {
  chainWebpack: config => {
    config
    	.plugin('node-polyfill-webpack-plugin')
    	.use(NodePolyfillPlugin)
  }
}
```

此时我们`inspect`结果  
![](./_resources/configureWebpack、chainWebpack配置vue.config.js-CSDN博客/1498056a5b3004c2ed25a2051943b83b_MD5.png)

#### 更多功能

更多关于链式调用的方法可以参考 [webpack-chain 文档  
](https://github.com/Yatoo2018/webpack-chain/tree/zh-cmn-Hans)

### configureWebpack

```
// vue.config.js
module.exports = {
  configureWebpack: config => {
    console.log(config)
  },
  chainWebpack: config => {
    console.log(config)
  }
}
```

通过打印出来的值可以看到结果一样，都是webpack的配置内容。  
`configureWebpack`对象返回的值会被`webpack-merge`合并到最终的webpack配置中，如果你需要基于环境有条件的配置行为，或者想要直接修改配置，可以使用这个。该方法的第一个参数就是已经解析好的配置，你可以直接修改配置，或者返回一个将会被合并的对象。像这样：

```
// vue.config.js
module.exports = {
  configureWebpack: config => {
	  if (process.env.NODE_ENV === 'production') {
	    // 为生产环境修改配置
	  } else {
	    // 为开发环境修改配置
	  }
	}
}
```
