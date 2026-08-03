---
title: "Internet Download Manager has been registered withafake Serial Number-CSDN博客"
source: "https://blog.csdn.net/s_daqing/article/details/100108827"
created: 2026-01-28
description:
tags:
---
破解之后的IDM不定时会跳出这个窗口，比较烦人

##### 1\. 进入任务管理器中，关闭所有的IDM进程

##### 2\. 进入控制面板-系统和安全-管理工具-本地安全策略

![](./_resources/Internet_Download_Manager_has_been_registered_withafake_Serial_Number-CSDN博客/2213df1e85b9863cd0eaa325410c775a_MD5.png)

##### 3.软件限制策略-其他规则-新建路径规则

![](./_resources/Internet_Download_Manager_has_been_registered_withafake_Serial_Number-CSDN博客/4f00b72c65efe20bc7dff92f41f9539a_MD5.png)

![](./_resources/Internet_Download_Manager_has_been_registered_withafake_Serial_Number-CSDN博客/6dd6f02da322b766188477de164e8456_MD5.png)

##### 4\. 同时请删除C:\\software\\Internet Download Manager（注意：这里是你自己安装的目录下，不一定和我相同）下的IDMGrHlp.exe文件，新建空白文本文档，重命名为IDMGrHlp.exe，这样IDM就不会反复弹出错误窗口
