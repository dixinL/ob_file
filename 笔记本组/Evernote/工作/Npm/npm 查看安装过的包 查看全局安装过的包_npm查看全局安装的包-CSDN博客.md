---
title: "npm 查看安装过的包 查看全局安装过的包_npm查看全局安装的包-CSDN博客"
source: "https://blog.csdn.net/dyw3390199/article/details/116480385"
created: 2026-01-28
description: "本文介绍了如何使用npm命令来查看全局安装的Node.js包，包括列出所有全局包和检查特定包是否已安装。通过运行`npm list -g --depth 0`可以获取全局包的列表，而`npm ls vue/cli -g`则用于确认vue/cli包是否已全局安装。"
tags:
  - "#npm"
  - "#nodejs"
---
#### 1\. 查看全局安装的包

```
npm list -g --depth 0
// -g:全局的安装包
// list：已安装的node包
// –depth 0：列表搜索深度0级 不加这参数 会默认所有
```

![](./_resources/npm_查看安装过的包_查看全局安装过的包_npm查看全局安装的包-CSDN博客/cd41651f21695d510e01b36a301650ef_MD5.png)

#### 2\. 查看全局是否安装过某个包

```
npm ls vue/cli -g
```

![](./_resources/npm_查看安装过的包_查看全局安装过的包_npm查看全局安装的包-CSDN博客/241a1f74988393f96affcdfd9ed80c46_MD5.png)
