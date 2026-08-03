---
title: "制作并发布一个Vue组件npm包_vue组件怎么生成npm包-CSDN博客"
source: "https://blog.csdn.net/caoluotuo/article/details/122666483"
created: 2026-02-09
description:
tags:
  - "#vuejs"
  - "#npm"
---
### 创建npm账户（若是已经有账号此步可跳过）

1. 需要您在npm官网中创建一个账号并登录  
	npm 账号注册
```
npm adduser
```
2. 根据提示依次填写自己的用户名、密码、邮箱
3. 成功之后，npm会把认证信息存储在~/.npmrc中，可查看npm当前使用的用户：
```
npm whoami
```
4. npm登录，可以命令方式登录或者官网登录  
	4.1 命令方式，根据提示依次填写自己的用户名、密码、邮箱
```
npm login
```

4.2 官网链接登录  
https://www.npmjs.com/

### 创建npm组件并发布到npm

1. 首先创建一个vue项目 vue create my-app
2. 进入my-app，执行npm run serve
3. 在src下创建一个package文件夹 ，以后需要上传到npm的都可以在这个下面写组件，如下图  
	![](./_resources/制作并发布一个Vue组件npm包_vue组件怎么生成npm包-CSDN博客/c0e0054a8304affcdb21264fe707e560_MD5.png)  
	例如：
4. 创建一个pig-button的组件，创建pig-button文件夹同时在下面index.vue的组件，里面写你想写的内容即可：
