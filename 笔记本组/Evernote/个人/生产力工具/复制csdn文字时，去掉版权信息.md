---
title: "复制csdn文字时，去掉版权信息"
source: "https://blog.csdn.net/qq_42522740/article/details/146897746"
created: 2026-01-19
description:
tags:
  - "clippings"
---
感觉随时可能下架，且看且珍惜。

        这个黑科技也是我偶然发现的，之前我还特地搜过方法去掉后面的版权信息，结果没搜到，我都放弃了，结果在我下的一个不知名工具里发现了。倒不是不支持版权，只是稍微长一点的文字它都要带，就很烦。

###         言归正传，这个黑科技就是：ModHeader

 插件商店：[ModHeader - Modify HTTP headers - Microsoft Edge Addons](https://microsoftedge.microsoft.com/addons/detail/modheader-modify-http-h/opgbiafapkbbnbnjcdomjaghbckfkglc?refid=bingshortanswersdownload "ModHeader - Modify HTTP headers - Microsoft Edge Addons")

        [官网](https://modheader.com/ "官网")：[ModHeader - Modify HTTP headers](https://modheader.com/ "ModHeader - Modify HTTP headers")

######         它的主要功能是：

                - 添加/修改/删除请求标头和响应标头(您可以使用此选项设置[X-Forwarded-For](https://so.csdn.net/so/search?q=X-Forwarded-For&spm=1001.2101.3001.7020)、授权、访问控制允许源：\*)  
                - 修改Cookie请求标头中的单个Cookie/设置Cookie响应标头  
                - 将URL重定向到另一个  
                - 根据URL和/或资源类型有条件地启用标头修改  
                - 按选项卡、选项卡组或窗口进行高级筛选

        我说实话这些我都用不懂，我都忘记我是怎么下的它了，它是一个插件，我是偶然点开了它的悬浮窗，它就一个小圆，以前我都没在意：

![](./_resources/复制csdn文字时，去掉版权信息/5c401fef71e580e1cec61cc8907779aa_MD5.png)

![](./_resources/复制csdn文字时，去掉版权信息/d72dc78d5e612e84d9b7188cb77c2eb5_MD5.png)

        还是有很多功能的，对搞前端的可能更有用。

        我用到的就是那个允许网页复制，点击它就可以复制比如需要会员的文章，我试了一下豆丁网，可以复制，只是标点它识别不准，也能用。

        重点是复制csdn，csdn文字只要稍微长一点点，复制就会带一点版权信息，只是很多文章的文字都被其他内容分割成一块一块的，复制就会有很多次版权信息，删起来太麻烦。打开这个功能再复制就不会带版权信息了。

示例：

        没开：

```
云端就有本地的代码了。 3、分支管理        git有一个分支管理的思想。         就是有一个主线master，支线develop，你可以每次把未确定版本放在支线里，等你开发到比较好的程度时，再放到主线里。         本地一般只有主线。————————————————                             版权声明：本文为博主原创文章，遵循 CC 4.0 BY-SA 版权协议，转载请附上原文出处链接和本声明。                        原文链接：https://blog.csdn.net/qq_42522740/article/details/126721718
```

           开了：

```
云端就有本地的代码了。3、分支管理        git有一个分支管理的思想。        就是有一个主线master，支线develop，你可以每次把未确定版本放在支线里，等你开发到比较好的程度时，再放到主线里。        本地一般只有主线。
```

在复制这个示例的时候**发现个问题**，他可能会永久改变对这个网站的设置，因为我去其他文章复制的时候没有出版权信息了，重新开关那个功能才行。差点以为csdn在我写这个文章时候去点那个版权功能咯。
本来我是放在我的小工具文章的，后来我觉得这等黑科技还是单独出来比较好，要不别人找不到。
