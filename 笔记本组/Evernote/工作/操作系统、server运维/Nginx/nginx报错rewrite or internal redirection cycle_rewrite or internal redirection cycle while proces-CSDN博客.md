---
title: "nginx报错rewrite or internal redirection cycle_rewrite or internal redirection cycle while proces-CSDN博客"
source: "https://blog.csdn.net/wuzuyu365/article/details/99650431"
created: 2026-01-21
description: "本文详细解析了一个Nginx配置中出现的重写循环错误，通过修改rewrite指令后的参数，成功解决了/web/index.php路径下的无限重定向问题。关键在于将last改为break，避免了内部重定向循环。"
tags:
---
rewrite or internal redirection cycle while [processing](https://so.csdn.net/so/search?q=processing&spm=1001.2101.3001.7020) "/web/index.php/index.php/index.php/index.php/index.php/index.php/index.php/index.php/index.php/index.php/index.php/Home/User/login", 

```
server {        listen       80;        server_name  www.test.cn ;        root   "D:\php_projects\test";        location / {            index  index.html index.htm index.php;            #autoindex  on;			if (!-e $request_filename) {                #一级目录                #rewrite ^/(.*)$ /index.php/$1 last;                #二级目录                rewrite ^/web/(.*)$ /web/index.php/$1 last;            }          }         location ~ \.php(.*)$ {            fastcgi_pass   127.0.0.1:9000;           fastcgi_index  index.php;            fastcgi_split_path_info  ^((?U).+\.php)(/?.+)$;             fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;             fastcgi_param  PATH_INFO  $fastcgi_path_info;            fastcgi_param  PATH_TRANSLATED  $document_root$fastcgi_path_info;             include        fastcgi_params;          }}
```

把 rewrite 后面的last 改为break 就ok了
