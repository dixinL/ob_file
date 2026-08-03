---
title: "带无线网卡的电脑开启热点_pc 无线网卡热点-CSDN博客"
source: "https://blog.csdn.net/qq_41704415/article/details/120876505"
created: 2026-01-26
description: "本文介绍了如何利用Windows系统的命令行功能创建并管理无线网络热点，包括验证无线网卡支持情况、设置热点名称和密码、共享网络以及创建批处理文件以方便快捷操作。通过这种方式，你可以轻松地将有线网络共享为无线热点，供其他设备连接使用。"
tags:
  - "#网络"
  - "#linux"
  - "#网络协议"
---
## 带无线网卡的电脑开启热点

#### 文章目录

- [带无线网卡的电脑开启热点](https://blog.csdn.net/qq_41704415/article/details/#_0)
- - [准备：](https://blog.csdn.net/qq_41704415/article/details/#_2)
	- [共享WiFi的建立](https://blog.csdn.net/qq_41704415/article/details/#WiFi_17)
	- [建立Bat批处理文件](https://blog.csdn.net/qq_41704415/article/details/#Bat_41)

### 准备：

- 无线网卡

大部分笔记本自带或USB无线网卡

- 验证你的无线网卡是否支持承载网络
	按win+R调出命令行，输入命令`netsh wlan show drivers`在弹出的系列结果中找到“支持的承载网络 ： 是”即为支持该模式

![[外链图片转存失败,源站可能有防盗链机制,建议将图片保存下来直接上传(img-kY6UJxQd-1634739639991)(带无线网卡的电脑开启热点.assets/image-20211020211803250.png)]](https://i-blog.csdnimg.cn/blog_migrate/c251c8aadff7b57b39cb9b7292bbf68d.png)

### 共享WiFi的建立

- 按下快捷键Win+R输入cmd回车
- 开启功能并设置名称和密码：`netsh wlan set hostednetwork mode=allow ssid=名称key=密码`，例如
	`netsh wlan set hostednetwork mode=allow ssid=admin key=12345678`
	关闭功能：netsh wlan set hostednetwork mode=disallow
- 开启WIFI：`netsh wlan start hostednetwork`,关闭WIFI：netsh wlan stop hostednetwork
- 显示已连接列表：`netsh wlan show hostednetwork`
- 给创建的热点以数据来源，设置可以上网的无线网卡进行共享
	我可以上网的无线网卡是我的以太网，我要把它共享给我的：本地连接\* 12。让这个虚拟Wifi有数据来源，我们右键可上网的网卡设备，属性，共享，勾选所有框，选择对应的虚拟WIFI网卡后确定。
	这里注意有些系统如果防火墙是关闭状态是共享不出去的，所以可以去Windows防火墙设置打开
	\[外链图片转存失败,源站可能有防盗链机制,建议将图片保存下来直接上传(img-rqyaeviD-1634739627261)(C:\\Users\\Administrator\\AppData\\Roaming\\Typora\\typora-user-images\\image-20211020212525534.png)\]
	\[外链图片转存失败,源站可能有防盗链机制,建议将图片保存下来直接上传(img-dKTn9ejw-1634739627262)(C:\\Users\\Administrator\\AppData\\Roaming\\Typora\\typora-user-images\\image-20211020212326365.png)\]

### 建立Bat批处理文件

快速的解决，以后不用输入命令了

```
cd C:\windows\system32\
@echo off
title "无线网卡开启WiFi"
color 0A
 
:: 以下为默认设置项
 
set SSIDNAME=Virtual_AP
set PASSWORD=Virtual_PW
:SSTART
cls
echo 无线网卡开启WIFI
echo
echo==============================================
echo.
echo 1. 显示无线网络接口
echo.
echo 2. 安装设置名称和密码
echo.
echo 3. 启动WiFi
echo.
echo 4. 关闭WiFi
echo.
echo 5. 显示WiFi连接用户个数
echo.
echo 6. 关闭虚拟AP
echo.
echo Q. 退出程序
echo.
echo==============================================
ECHO.
set type=
set /P type=请选择 [1],[2],[3],[4],[5],[6] 或 [Q]：
if /I "%type%"=="1" goto :showwlaninterface
if /I "%type%"=="2" goto :install
if /I "%type%"=="3" goto :start
if /I "%type%"=="4" goto :stop
if /I "%type%"=="5" goto :show
if /I "%type%"=="6" goto :uninstall
if /I "%type%"=="Q" goto :end
 
:showwlaninterface
netsh wlan show drivers
echo加载完成！按任意键返回！
pause>nul
goto :SSTART
 
:install
set /P SSIDNAME=请输入无线网络名称(SSID，默认为"%SSIDNAME%"):
set /P PASSWORD=请输入密码 (默认为"%PASSWORD%"):
netsh wlan set hostednetwork mode=allow ssid=%SSIDNAME% key=%PASSWORD%
netsh wlan start hostednetwork
echo设置完成！按任意键返回！
pause>nul
goto :SSTART
 
:start
netsh wlan start hostednetwork
echo设置完成！按任意键返回！
pause>nul
goto :SSTART
 
:show
netsh wlan show hostednetwork
echo设置完成！按任意键返回！
pause>nul
goto :SSTART
 
:stop
netsh wlan stop hostednetwork
echo设置完成！按任意键返回！
pause>nul
goto :SSTART
 
:uninstall
netsh wlan stop hostednetwork
netsh wlan set hostednetwork mode=disallow
echo设置完成！按任意键返回！
pause>nul
goto :SSTART
 
:end
exit
```

![[外链图片转存失败,源站可能有防盗链机制,建议将图片保存下来直接上传(img-TLT6B10W-1634739627265)(带无线网卡的电脑开启热点.assets/image-20211020221405060.png)]](https://i-blog.csdnimg.cn/blog_migrate/cf6cdbab3caf39f374ac1546c7991480.png)

![[外链图片转存中...(img-TLT6B10W-1634739627265)]](https://i-blog.csdnimg.cn/blog_migrate/190dc3d5a6eb4d2f053fd2d57a489838.png)
