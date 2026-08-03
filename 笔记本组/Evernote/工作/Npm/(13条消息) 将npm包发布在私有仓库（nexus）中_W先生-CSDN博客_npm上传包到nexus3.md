---
source: https://blog.csdn.net/wjyyhhxit/article/details/103595333
---
![](./_resources/(13条消息)_将npm包发布在私有仓库（nexus）中_W先生-CSDN博客_npm上传包到nexus3/embedded.svg)
有时候需要将自己写的一些前端项目打包发布到公司内部的nexus仓库中。

## 在nexus中新建一个 repository

### 打开nexus,登录以后，按照下图操作

![](./_resources/(13条消息)_将npm包发布在私有仓库（nexus）中_W先生-CSDN博客_npm上传包到nexus3/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_.3.png)

### 选择 npm (hosted)

![](./_resources/(13条消息)_将npm包发布在私有仓库（nexus）中_W先生-CSDN博客_npm上传包到nexus3/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_.11.png)

### 填写 repository 相关信息

![](./_resources/(13条消息)_将npm包发布在私有仓库（nexus）中_W先生-CSDN博客_npm上传包到nexus3/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_.6.png)
这里的 Blob store最好选择为 npm 专属的
![](./_resources/(13条消息)_将npm包发布在私有仓库（nexus）中_W先生-CSDN博客_npm上传包到nexus3/20191218115245822.png)
如果没有需要在Blob Stores新建
![](./_resources/(13条消息)_将npm包发布在私有仓库（nexus）中_W先生-CSDN博客_npm上传包到nexus3/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_.2.png)
在Hosted选择：Allow redeploy
![](./_resources/(13条消息)_将npm包发布在私有仓库（nexus）中_W先生-CSDN博客_npm上传包到nexus3/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_.7.png)
否则在后面上传的时候会报错
![](./_resources/(13条消息)_将npm包发布在私有仓库（nexus）中_W先生-CSDN博客_npm上传包到nexus3/20191218115309576.png)

npm ERR! code E400
npm ERR! 400 Bad Request - PUT http://xxx.xxx.xxx.xxx:xxxx/repository/npm-hosted/demo-test - Repository does not allow updating assets: npm-hosted

npm ERR! A complete log of this run can be found in:
npm ERR! /Users/wjy/.npm/\_logs/2019-12-18T03\_09\_27\_631Z-debug.log

重新查看配置如下：
![](./_resources/(13条消息)_将npm包发布在私有仓库（nexus）中_W先生-CSDN博客_npm上传包到nexus3/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_.5.png)
点击Create repository创建

## 配置npm

### 查看仓库地址

在 Repositories 列表中选择刚刚建的 npm-hosted ，点击copy
![](./_resources/(13条消息)_将npm包发布在私有仓库（nexus）中_W先生-CSDN博客_npm上传包到nexus3/20191218115330847.png)

在弹出的弹框中可以看到仓库地址：
![](./_resources/(13条消息)_将npm包发布在私有仓库（nexus）中_W先生-CSDN博客_npm上传包到nexus3/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_.13.png)

### 配置仓库地址

在npm 中配置仓库地址，执行命令：

npm config set registry 仓库地址

### 验证配置是否正确

执行命令：

npm config list

![](./_resources/(13条消息)_将npm包发布在私有仓库（nexus）中_W先生-CSDN博客_npm上传包到nexus3/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_.png)
即配置正确。

## 添加nexus权限

在Realms菜单中，将npm Bearer Token Realm添加到Active中。
![](./_resources/(13条消息)_将npm包发布在私有仓库（nexus）中_W先生-CSDN博客_npm上传包到nexus3/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_.10.png)
移动后的结果：
![](./_resources/(13条消息)_将npm包发布在私有仓库（nexus）中_W先生-CSDN博客_npm上传包到nexus3/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_.12.png)
然后点击Save按钮保存
这里一定要移动，不然会报错。
![](./_resources/(13条消息)_将npm包发布在私有仓库（nexus）中_W先生-CSDN博客_npm上传包到nexus3/20191218115416913.png)

npm ERR! code E401
npm ERR! Unable to authenticate, need: BASIC realm\="Sonatype Nexus Repository Manager"

npm ERR! A complete log of this run can be found in:
npm ERR! /Users/wjy/.npm/\_logs/2019-12-18T02\_29\_24\_122Z-debug.log

## 上传nexus

### 新建一个 demo-test 项目

1.新建一个目录 demo-test,并切换到其中

mkdir demo-test && cd demo-test

初始化一个项目

npm init

然后一路回车，最后键入y即可
![](./_resources/(13条消息)_将npm包发布在私有仓库（nexus）中_W先生-CSDN博客_npm上传包到nexus3/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_.9.png)

### 添加用户

npm adduser -registry 仓库地址

![](./_resources/(13条消息)_将npm包发布在私有仓库（nexus）中_W先生-CSDN博客_npm上传包到nexus3/20191218115437523.png)

npm adduser -registry http://xxx.xx.x.x:xxxx/repository/npm-hosted/
Username: admin
Password:
Email: (this IS public) demo-test@devops.com
Logged in as admin on http://xxx.xx.x.x:xxxx/repository/npm-hosted/.

### 上传包

> 上传的包一定要确保根目录下有package.json,否则会报错。

### 第一种方式

执行命令：

npm publish -registry 仓库地址

![](./_resources/(13条消息)_将npm包发布在私有仓库（nexus）中_W先生-CSDN博客_npm上传包到nexus3/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_.4.png)

demo-test npm publish -registry http://xx.xx.xx.xx:xxx/repository/npm-hosted/
npm notice
npm notice demo-test@1.0.0
npm notice \==\= Tarball Contents \==\=
npm notice 348B package.json
npm notice \==\= Tarball Details \==\=
npm notice name: demo-test
npm notice version: 1.0.0
npm notice package size: 320 B
npm notice unpacked size: 348 B
npm notice shasum: c897041e0aa1cbf68734be9e4058e39490de8eb3
npm notice integrity: sha512-Seb61XX1ronMM\[...\]ioQBdXs2fEW+Q\==
npm notice total files: 1
npm notice
\+ demo-test@1.0.0
➜ demo-test

此时即上传成功。

### 第二种方式

在[package](https://blog.csdn.net/wjyyhhxit/article/details/103595333undefined).json 中添加

"publishConfig": {
"registry": "仓库地址"
},

即：
![](./_resources/(13条消息)_将npm包发布在私有仓库（nexus）中_W先生-CSDN博客_npm上传包到nexus3/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_.1.png)
然后执行：

npm publish

## 验证是否上传成功

![](./_resources/(13条消息)_将npm包发布在私有仓库（nexus）中_W先生-CSDN博客_npm上传包到nexus3/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_.8.png)
