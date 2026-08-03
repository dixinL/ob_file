---
title: "PHP解析HTTP_USER_AGENT 获取客户端浏览器以及版本号_php 解析各类浏览器的 useragent-CSDN博客"
source: "https://blog.csdn.net/u012757419/article/details/90241342"
created: 2026-01-21
description: "本文详细介绍了IE、Firefox、Opera、Safari、Chrome等经典浏览器的HTTP\_USER\_AGENT字符串格式及版本号提取方法，通过正则表达式匹配，帮助开发者识别用户浏览器类型与版本。"
tags:
  - "#浏览器"
  - "#HTTP_USER_AGENT"
  - "#web"
  - "#php"
---
各大经典浏览器HTTP\_USER\_AGENT详细

IE 各个版本典型的userAgent如下：

  Mozilla/4.0 (compatible; MSIE 8.0; Windows NT 6.0)

  Mozilla/4.0 (compatible; MSIE 7.0; Windows NT 5.2)

  Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1)

  Mozilla/4.0 (compatible; MSIE 5.0; Windows NT)

  其中，版本号是MSIE之后的数字。

  Firefox  几个版本的userAgent大致如下：

  Mozilla/5.0 (Windows; U; Windows NT 5.2) Gecko/2008070208 Firefox/3.0.1

  Mozilla/5.0 (Windows; U; Windows NT 5.1) Gecko/20070309 Firefox/2.0.0.3

  Mozilla/5.0 (Windows; U; Windows NT 5.1) Gecko/20070803 Firefox/1.5.0.12  其中，版本号是Firefox之后的数字。

  Opera 典型的userAgent如下：

  Opera/9.27 (Windows NT 5.2; U; zh-cn)

  Opera/8.0 (Macintosh; PPC Mac OS X; U; en)

  Mozilla/5.0 (Macintosh; PPC Mac OS X; U; en) Opera 8.0  

  其中，版本号是靠近Opera的数字。

  Safari 典型的userAgent如下：

  Mozilla/5.0 (Windows; U; Windows NT 5.2) AppleWebKit/525.13 (KHTML, like Gecko) Version/3.1 Safari/525.13

  Mozilla/5.0 (iPhone; U; CPU like Mac OS X) AppleWebKit/420.1 (KHTML, like Gecko) Version/3.0 Mobile/4A93 Safari/419.3

  其版本号是Version之后的数字。

Chrome 的userAgent是：

Mozilla/5.0 (Windows; U; Windows NT 5.2) AppleWebKit/525.13 (KHTML, like Gecko) Chrome/0.2.149.27 Safari/525.13  

  其中，版本号在Chrome之后的数字。

Navigator 的userAgent是：

Mozilla/5.0 (Windows; U; Windows NT 5.1; en-US; rv:1.8.1.12) Gecko/20080219 Firefox/2.0.0.12 Navigator/9.0.0.6

其中，版本号在Navigator之后的数字。

 ```
 /\*\*  
     \* 获取客户端浏览器以及版本号  
     \* @param $agent    //$\_SERVER\['HTTP\_USER\_AGENT'\]  
     \* @return array\[browser\]       浏览器名称  
     \* @return array\[browser\_ver\]   浏览器版本号  
     \*/      
    function getClientBrowser($agent = '') {  
        $browser = '';  
        $browser\_ver = '';  
        if (preg\_match('/OmniWeb\\/(v\*)(\[^\\s|;\]+)/i', $agent, $regs)) {  
            $browser = 'OmniWeb';  
            $browser\_ver = $regs\[2\];  
        }  
        if (preg\_match('/Netscape(\[\\d\]\*)\\/(\[^\\s\]+)/i', $agent, $regs)) {  
            $browser = 'Netscape';  
            $browser\_ver = $regs\[2\];  
        }  
        if (preg\_match('/safari\\/(\[^\\s\]+)/i', $agent, $regs)) {  
            $browser = 'Safari';  
            $browser\_ver = $regs\[1\];  
        }  
        if (preg\_match('/MSIE\\s(\[^\\s|;\]+)/i', $agent, $regs)) {  
            $browser = 'Internet Explorer';  
            $browser\_ver = $regs\[1\];  
        }  
        if (preg\_match('/Opera\[\\s|\\/\](\[^\\s\]+)/i', $agent, $regs)) {  
            $browser = 'Opera';  
            $browser\_ver = $regs\[1\];  
        }  
        if (preg\_match('/NetCaptor\\s(\[^\\s|;\]+)/i', $agent, $regs)) {  
            $browser = '(Internet Explorer '.$browser\_ver.') NetCaptor';  
            $browser\_ver = $regs\[1\];  
        }  
        if (preg\_match('/Maxthon/i', $agent, $regs)) {  
            $browser = '(Internet Explorer '.$browser\_ver.') Maxthon';  
            $browser\_ver = '';  
        }  
        if (preg\_match('/360SE/i', $agent, $regs)) {  
            $browser = '(Internet Explorer '.$browser\_ver.') 360SE';  
            $browser\_ver = '';  
        }  
        if (preg\_match('/SE 2.x/i', $agent, $regs)) {  
            $browser = '(Internet Explorer '.$browser\_ver.') 搜狗';  
            $browser\_ver = '';  
        }  
        if (preg\_match('/FireFox\\/(\[^\\s\]+)/i', $agent, $regs)) {  
            $browser = 'FireFox';  
            $browser\_ver = $regs\[1\];  
        }  
        if (preg\_match('/Lynx\\/(\[^\\s\]+)/i', $agent, $regs)) {  
            $browser = 'Lynx';  
            $browser\_ver = $regs\[1\];  
        }  
        if (preg\_match('/Chrome\\/(\[^\\s\]+)/i', $agent, $regs)) {  
            $browser = 'Chrome';  
            $browser\_ver = $regs\[1\];  
        }  
        if (preg\_match('/MicroMessenger\\/(\[^\\s\]+)/i', $agent, $regs)) {  
            $browser = '微信浏览器';  
            $browser\_ver = $regs\[1\];  
        }  
        if ($browser != '') {  
            return \['browser'=>$browser, 'browser\_ver'=>$browser\_ver\];  
        } else {  
            return \['browser'=>'未知','browser\_ver'=> ''\];  
        }  
    }
 ```
