---
source: https://blog.csdn.net/weixin_40645546/article/details/97612501?utm_medium=distribute.pc_relevant_t0.none-task-blog-2%7Edefault%7EBlogCommendFromMachineLearnPai2%7Edefault-1.no_search_link&depth_1-utm_source=distribute.pc_relevant_t0.none-task-blog-2%7Edefault%7EBlogCommendFromMachineLearnPai2%7Edefault-1.no_search_link
---

目前好像安卓7以后不信任安装的外部证书，需要采取root。所以完成所有的安装步骤后，手机上的HTTPS的请求是抓不到的，但HTTP的请求是可以抓得到的。

\-------------------------更新-------------------------------

在Charles中要与手机连接（手机和电脑要在同一局域网，可电脑热点，用手机连接电脑热点）：

一下步骤请按照顺序操作

1. 打开Charles，选择proxy—〉proxy setting，查看charles，端口

* 勾选Enable transparent HTTP proxying
* 点击Charles界面的Proxy SSL Proxying Settings选项，Ddd Location：Host：\*，Port=\* 
* 点击Charles界面的Help SSL Proxying—>Install Charles Root Certificate
* 点击Charles界面的Help SSL Proxying—>Install Charles Root Certificate on a Mobile Device and Remote Browser.然后会弹出一下界面，点击确定，之后就可以安装下图提示配置手机设置了。
* CMD  ipconfig，查看自己电脑的ip地址，ipv4
* 打开手机设置->无线局域网，连接电脑发送的wifi热点后，手机上配置该网络
* HTTP代理处设置为“手动”，服务器填写为电脑的IP地址，端口填写Charles上显示的端口号，此处为8888,然后保存，此时charles会给出提示。有新的连接。点击allow
* 为手机安装SSL证书，进手机浏览器输入chls.pro/ssl之后会进入下图界面，点击安装Charles Proxy CA.**此处iPhone会自动识别安装，但部分安卓手机是无法安装，只能现在到手机存储，然后再手机 设置-->安全与隐私中找到从存储中安装，即可安装CA**。
* 连接成功，此时手机发送的内容，charles可以抓到。
