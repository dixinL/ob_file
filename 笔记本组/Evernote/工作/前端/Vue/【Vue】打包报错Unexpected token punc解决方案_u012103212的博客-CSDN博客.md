---
source: https://blog.csdn.net/u012103212/article/details/80966914?utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromMachineLearnPai2%7Edefault-1.control&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromMachineLearnPai2%7Edefault-1.control
---
# 【Vue】打包报错Unexpected token: punc解决方案

项目中有一个功能模块是使用Vue写的，然后蛋疼的来了，写Vue的同事走了，今天需要改，懵逼状态啊，这是什么？代码还没看懂，就给我出了一个Exception。记录一下，蛋疼历程。

ERROR in static/js/app.33254a875dd731a0b538.js from UglifyJs

Unexpected token: punc (() \[./src/mixin/mixin.js:6,8\]\[static/js/app.33254a875dd731a0b538.js:13,19\]

好看不？

各种百度啊，有人说，下载新的vue-cli，webpack项目,拷贝.babelrc文件到原项目根目录下

然后再百度，怎么下载vue-cli，更刺激的来了，根本看不懂，一堆cmd，对于一个小白来说，简直残忍啊。

最后找到了一个大神的回复，懒惰的我，当然选择粘贴复制嘞。

解决方案：

1.在工程目录下新建.babelrc文件，注意文件类型选择File就可以了

2.cv大法（懒人专用）

    1{2  "presets": [3 4    ["env", {5      "modules": false,6      "targets": {7        "browsers": ["> 1%", "last 2 versions", "not ie <= 8"]8      }9    }],10    "stage-2"11  ],12  "plugins": ["transform-runtime"],13  "env": {1415    "test": {16      "presets": ["env", "stage-2"],17      "plugins": ["istanbul"]18    }19  }20}

3.此时npm run build, ok了。

贴个完整的图片：

![](./_resources/【Vue】打包报错Unexpected_token_punc解决方案_u012103212的博客-CSDN博客/70.jpeg)
