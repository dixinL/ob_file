---
title: "【鬼脸原创】github搭建动态网站"
source: "https://www.cnblogs.com/lanleiming/p/5056775.html"
published: 2015-12-18
created: 2026-02-27
description: "目录简介github注册及基本使用git基本使用github站点配置域名映射后台服务搭建前端页面搭建总结一、简介 github提供了免费的仓库，并且支持个人站点搭建，以及域名映射；而网上也有一些免费的后台服务。 今天我就利用 github + 后台服务 搭建一个免费的动态网站。 演示地址：..."
tags:
  - "clippings"
---
目录

1. [简介](https://www.cnblogs.com/lanleiming/p/5056775.html#p1)
2. [github注册及基本使用](https://www.cnblogs.com/lanleiming/p/5056775.html#p2)
3. [git基本使用](https://www.cnblogs.com/lanleiming/p/5056775.html#p3)
4. [github站点配置](https://www.cnblogs.com/lanleiming/p/5056775.html#p4)
5. [域名映射](https://www.cnblogs.com/lanleiming/p/5056775.html#p5)
6. [后台服务搭建](https://www.cnblogs.com/lanleiming/p/5056775.html#p6)
7. [前端页面搭建](https://www.cnblogs.com/lanleiming/p/5056775.html#p7)
8. [总结](https://www.cnblogs.com/lanleiming/p/5056775.html#p8)

一、简介

     github提供了免费的仓库，并且支持个人站点搭建，以及域名映射； 而网上也有一些免费的后台服务。

     今天我就利用 github + 后台服务  搭建一个免费的动态网站。     

     演示地址：  [http://lanleiming1.github.io](http://lanleiming1.github.io/)

二、github注册及基本使用（网上一搜一大堆，直接贴个地址了）

      http://jingyan.baidu.com/article/f7ff0bfc7181492e27bb1360.html

三、git基本使用（这个也是，有好多教程了）

      传送门：[廖雪峰的官方网站--git教程](http://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000)

四、github个人站点配置

      [![](./_resources/%E3%80%90%E9%AC%BC%E8%84%B8%E5%8E%9F%E5%88%9B%E3%80%91github%E6%90%AD%E5%BB%BA%E5%8A%A8%E6%80%81%E7%BD%91%E7%AB%99/85944d3fc01bd2fc38779dd91e3cce0a_MD5.png)](https://images2015.cnblogs.com/blog/438361/201512/438361-20151218142204881-677987332.png)  

      自动生成站点

     [![](./_resources/%E3%80%90%E9%AC%BC%E8%84%B8%E5%8E%9F%E5%88%9B%E3%80%91github%E6%90%AD%E5%BB%BA%E5%8A%A8%E6%80%81%E7%BD%91%E7%AB%99/4a3bc93ce68319da13d4ab00ea69c7a3_MD5.png)](https://images2015.cnblogs.com/blog/438361/201512/438361-20151218144622896-1570692710.png)

          [![](./_resources/%E3%80%90%E9%AC%BC%E8%84%B8%E5%8E%9F%E5%88%9B%E3%80%91github%E6%90%AD%E5%BB%BA%E5%8A%A8%E6%80%81%E7%BD%91%E7%AB%99/03635826b62f87f5ccd6fc9d663cdb71_MD5.png)](https://images2015.cnblogs.com/blog/438361/201512/438361-20151218144655412-1572164990.png)

        [![](./_resources/%E3%80%90%E9%AC%BC%E8%84%B8%E5%8E%9F%E5%88%9B%E3%80%91github%E6%90%AD%E5%BB%BA%E5%8A%A8%E6%80%81%E7%BD%91%E7%AB%99/3dd4f31bfbc2aec81e2254b43bfe4ad1_MD5.png)](https://images2015.cnblogs.com/blog/438361/201512/438361-20151218144703881-798370688.png)

         [![](./_resources/%E3%80%90%E9%AC%BC%E8%84%B8%E5%8E%9F%E5%88%9B%E3%80%91github%E6%90%AD%E5%BB%BA%E5%8A%A8%E6%80%81%E7%BD%91%E7%AB%99/ff8ca7d86e1c8aff1c37e7ac1b2a85c7_MD5.png)](https://images2015.cnblogs.com/blog/438361/201512/438361-20151218144723756-459725085.png)

五、域名映射

     如果你有自己的域名的话，可以映射到github上。

     1）在github仓库中，新建一个CNAME文件，内容直接写需要绑定的域名

          [![](./_resources/%E3%80%90%E9%AC%BC%E8%84%B8%E5%8E%9F%E5%88%9B%E3%80%91github%E6%90%AD%E5%BB%BA%E5%8A%A8%E6%80%81%E7%BD%91%E7%AB%99/5f73c0e2ccc9beb5d33d9856559d1274_MD5.png)](https://images2015.cnblogs.com/blog/438361/201512/438361-20151218145406990-450523877.png)

     2)前往你的DNS服务商新建一个CNAME解析至你的github page个人主页地址

       [![](./_resources/%E3%80%90%E9%AC%BC%E8%84%B8%E5%8E%9F%E5%88%9B%E3%80%91github%E6%90%AD%E5%BB%BA%E5%8A%A8%E6%80%81%E7%BD%91%E7%AB%99/9cc9bef167af5df820d43fe6f1b8d233_MD5.png)](https://images2015.cnblogs.com/blog/438361/201512/438361-20151218145655334-877067389.png)

  等待更改生效，一般几分钟就可以使用你自定义的域名进行访问了

 六、后台服务搭建

       网上有一些免费的后台服务提供商，我这里用的是[bmob](http://www.bmob.cn/)，需要注册下。

       [![](./_resources/%E3%80%90%E9%AC%BC%E8%84%B8%E5%8E%9F%E5%88%9B%E3%80%91github%E6%90%AD%E5%BB%BA%E5%8A%A8%E6%80%81%E7%BD%91%E7%AB%99/4915f5c966f4a3c0044098a4db7c735e_MD5.png)](https://images2015.cnblogs.com/blog/438361/201512/438361-20151218150623584-115520696.png)

      [![](./_resources/%E3%80%90%E9%AC%BC%E8%84%B8%E5%8E%9F%E5%88%9B%E3%80%91github%E6%90%AD%E5%BB%BA%E5%8A%A8%E6%80%81%E7%BD%91%E7%AB%99/c8392dd098cec53150b506b94deb9adc_MD5.png)](https://images2015.cnblogs.com/blog/438361/201512/438361-20151218150635490-421784637.png)

    **这里只简单实现一个记录站点访问总次数的功能**；

    [![](./_resources/%E3%80%90%E9%AC%BC%E8%84%B8%E5%8E%9F%E5%88%9B%E3%80%91github%E6%90%AD%E5%BB%BA%E5%8A%A8%E6%80%81%E7%BD%91%E7%AB%99/a0ed714f3a1bfdec80bf7a0ca8618411_MD5.png)](https://images2015.cnblogs.com/blog/438361/201512/438361-20151218162052177-405798387.png)

[![](./_resources/%E3%80%90%E9%AC%BC%E8%84%B8%E5%8E%9F%E5%88%9B%E3%80%91github%E6%90%AD%E5%BB%BA%E5%8A%A8%E6%80%81%E7%BD%91%E7%AB%99/495bfc0d4b02d38a726cbf9433148a8b_MD5.png)](https://images2015.cnblogs.com/blog/438361/201512/438361-20151218162101568-1745460568.png)

[![](./_resources/%E3%80%90%E9%AC%BC%E8%84%B8%E5%8E%9F%E5%88%9B%E3%80%91github%E6%90%AD%E5%BB%BA%E5%8A%A8%E6%80%81%E7%BD%91%E7%AB%99/9fc10f13137a401658455ad73867dcef_MD5.png)](https://images2015.cnblogs.com/blog/438361/201512/438361-20151218162109412-545082849.png)

接下来就是通过JSONP，来调用这两个方法了。 

 1 <script type="text/javascript">   
 2    /*
 3      url中的1cf19cbebb0bdf1a 就是应用秘钥中的Secret Key
 4      getTotalPV  就是云端代码中设置的方法名，注意大小写
 5   */    
 6     $.ajax({  
 7         url:"http://cloud.bmob.cn/1cf19cbebb0bdf1a/getTotalPV",  
 8         dataType:'jsonp',  
 9         data:'',  
10         jsonp:'callback',  
11         success:function(result) {  
12            alert(result.results[0].totalPV);
13 }      
14 }); 
15     
16 </script>

 七、前端页面搭建

|   |   |
|---|---|
|1<br><br>2<br><br>3<br><br>4<br><br>5<br><br>6<br><br>7<br><br>8<br><br>9<br><br>10<br><br>11<br><br>12<br><br>13<br><br>14<br><br>15<br><br>16<br><br>17<br><br>18<br><br>19<br><br>20<br><br>21<br><br>22<br><br>23<br><br>24<br><br>25<br><br>26<br><br>27<br><br>28<br><br>29<br><br>30<br><br>31<br><br>32<br><br>33<br><br>34<br><br>35<br><br>36<br><br>37|`1、将原先aside中的内容替换如下`<br><br> `<``aside` `id="sidebar">`<br><br>           `<``p` `style="font-size:16px;font-weight:bold;color:#FF7256;">网站访问次数：<``label` `id="lb_count">0</``label``></``p``>`<br><br>        `</``aside``>`<br><br>`2、引用jquery文件，编写js文件，操作dom`<br><br>`<``script` `src="jquery.js" type="text/javascript"></``script``>`<br><br>   `<``script` `type="text/javascript">`   <br><br>      `$(function(){`<br><br>       `getTotalPV();`<br><br>    `});`<br><br>    `function getTotalPV()`<br><br>    `{`<br><br>        `$.ajax({` <br><br>            `url:"http://cloud.bmob.cn/1cf19cbebb0bdf1a/getTotalPV",` <br><br>            `dataType:'jsonp',` <br><br>            `data:'',` <br><br>            `jsonp:'callback',` <br><br>            `success:function(result) {` <br><br>                   `//result.results[0].totalPV`<br><br>               `$('#lb_count').html(result.results[0].totalPV);`<br><br>               `//更新次数`<br><br>               `setTotalPV();`<br><br>            `}`     <br><br>        `});`    <br><br>    `}`  <br><br>    `function setTotalPV()`<br><br>    `{`<br><br>      `$.ajax({` <br><br>            `url:"http://cloud.bmob.cn/1cf19cbebb0bdf1a/setTotalPV",` <br><br>            `dataType:'jsonp',` <br><br>            `data:'',` <br><br>            `jsonp:'callback',` <br><br>            `success:function(result) {`               <br><br>            `}`     <br><br>        `});`<br><br>    `}`<br><br>`</``script``>`|

效果如下：

[![](./_resources/%E3%80%90%E9%AC%BC%E8%84%B8%E5%8E%9F%E5%88%9B%E3%80%91github%E6%90%AD%E5%BB%BA%E5%8A%A8%E6%80%81%E7%BD%91%E7%AB%99/4fc3727e37ffbd9cc95c169c48a5eea0_MD5.png)](https://images2015.cnblogs.com/blog/438361/201512/438361-20151218165605334-297503801.png)

八、总结

     上述只是简单的构建了一个动态站点，抛砖引块玉，更深入一点的可以自行扩展！