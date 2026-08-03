---
title: "php如何获取客户端请求ip地址的方法_php 获取接口请求的ip-CSDN博客"
source: "https://blog.csdn.net/guo_qiangqiang/article/details/114366449"
created: 2026-01-21
description: "本文介绍了一个PHP函数，用于从客户端请求中获取真实的IP地址。该函数首先检查HTTP\_CLIENT\_IP和HTTP\_X\_FORWARDED\_FOR头部信息，如果这些信息不可用，则使用REMOTE\_ADDR获取IP地址。"
tags:
---
#### php如何获取客户端请求ip地址的方法

- - [获取客户端ip地址的函数](https://blog.csdn.net/guo_qiangqiang/article/details/#ip_3)

### 获取客户端ip地址的函数

```
function getip()
    {
        $ip = false;
        if (!empty($_SERVER["HTTP_CLIENT_IP"])) {
            $ip = $_SERVER["HTTP_CLIENT_IP"];
        }
        if (!empty($_SERVER['HTTP_X_FORWARDED_FOR'])) {
            $ips = explode(", ", $_SERVER['HTTP_X_FORWARDED_FOR']);
            if ($ip) {
                array_unshift($ips, $ip);
                $ip = FALSE;
            }
            for ($i = 0; $i < count($ips); $i++) {
                if (!preg_match("/^(10│172.16│192.168)./i", $ips[$i])) {
                    $ip = $ips[$i];
                    break;
                }
            }
        }
        return ($ip ? $ip : $_SERVER['REMOTE_ADDR']);
    }

$ip = getip();
```
