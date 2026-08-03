---
title: "JS和Jquery判断鼠标点击位置在元素内，还是在元素外_js如何判断鼠标点击到的是某个元素区域的外部-CSDN博客"
source: "https://blog.csdn.net/qq_41090476/article/details/96111016"
created: 2026-01-29
description: "本文介绍了一种使用JavaScript和jQuery来判断用户点击事件是否发生在指定HTML元素内部的方法。通过两个不同的实现方式，可以准确地判断用户的点击是否落在特定的子元素内。"
tags:
  - "#Javascript"
  - "#Jquery"
  - "#鼠标点击位置"
---
### html实例:

```
<!DOCTYPE html><html><head>	<title>test</title>	<style type="text/css">		#parent{			height:500px;			width: 200px;			border: 1px solid red;			margin:auto;		}		#child_one{			height: 200px;			width: 100px;			border: 1px solid blue; 		}		.child_two{			height: 100px;			width: 50px;			border: 1px solid black;		}		#first{			height: 100px;			width: 50px;			border: 1px solid green;		}	</style>	　<script src="http://code.jquery.com/jquery-2.1.4.min.js"></script></head><body>	<div id="parent">		<div id="child_one">			<div id="first">							</div>		</div>		<div class="child_two">					</div>	</div> </body></html>
```

### 方法一：通过JS

```
document.getElementById('parent').onclick=function(e){        var e = e || window.event;        var elem = e.target;        var targetArea = document.getElementById('child_one');        if(targetArea.contains(elem)){            alert("在区域内");        }else{            alert("在区域外");        }    }
```

### 方法二：通过Jquery

```
$('#parent').click(function(e){	var e = e || window.event;	var elem = e.target;	if($(elem).is('#child_one') || $(elem).is('#child_one *')){		alert("在区域内");	}else{		alert("在区域外");	}	})
```

