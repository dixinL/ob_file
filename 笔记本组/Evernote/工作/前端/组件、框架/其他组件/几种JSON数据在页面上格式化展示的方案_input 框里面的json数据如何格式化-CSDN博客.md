---
title: "几种JSON数据在页面上格式化展示的方案_input 框里面的json数据如何格式化-CSDN博客"
source: "https://blog.csdn.net/weixin_42534940/article/details/97035136#3.%20ACE%20%E7%BC%96%E8%BE%91%E5%99%A8"
created: 2026-01-20
description: "本文介绍了三种格式化JSON数据的方法：使用JSON.stringify()方法、json-viewer插件及ACE编辑器。通过这些方法，可以方便地对JSON数据进行格式化处理，便于阅读和调试。"
tags:
  - "#JSON格式化输出"
  - "#页面格式化JSON"
  - "#json-viewer"
  - "#acejs"
  - "#ace编辑器"
---
**目录**

[1. JSON.stringify()方法](https://blog.csdn.net/weixin_42534940/article/details/#t0)

[2. json-viewer插件](https://blog.csdn.net/weixin_42534940/article/details/#t1)

[3\. ACE 编辑器](https://blog.csdn.net/weixin_42534940/article/details/#t2)

---

### 1. JSON.stringify()方法

如下示例，original是一个 textarea，会在输入框失去焦点的时候格式化JSON数据

```
<textarea class="form-control" id="original" rows="20" placeholder="Please input JSON data here ..." style="white-space:nowrap; overflow:scroll;"></textarea>
```
```
<!--失去焦点的时候格式化 JSON 数据-->        $('#original').blur(function() {            var input;            try {                if ($('#original').val().length == 0) {                        return;                }                 input = eval('(' + $('#original').val() + ')');            } catch (error) {                return alert("Input data is not valid JSON, please check. Error: " + error);            }             $('#original').val(JSON.stringify(input, null, 4));        });
```

### 2. json-viewer插件

所要的CSS和JS文件下载地址：

[https://github.com/abodelot/jquery.json-viewer/tree/master/json-viewer](https://github.com/abodelot/jquery.json-viewer/tree/master/json-viewer)

首先引入CSS：

```
<!-- JSON Viewer --><link href="/static/css/campaign/jquery.json-viewer.css" rel="stylesheet">
```

然后引入JS： 

```
<!-- JSON viewer --><script src="/static/js/campaign/jquery.json-viewer.js"></script>
```

如下方法可以将JSON数据进行格式化：

```
$('#btn-json-viewer').click(function() {            try {                var input = eval('(' + $('#original').val() + ')');            } catch (error) {                return alert("Cannot eval JSON: " + error);            }             $('#original').hide();            $('#json-renderer').show();             $('#btn-json-viewer').hide();            $('#btn-json-viewer1').show();             $('#json-renderer').jsonViewer(input, {collapsed: false, withQuotes: true});        });
```

效果如下：

![](./_resources/几种JSON数据在页面上格式化展示的方案_input_框里面的json数据如何格式化-CSDN博客/baa0bf5984c465b96235571935de0a03_MD5.png)

### 3\. ACE 编辑器

下载并引入ace.js：[https://github.com/ajaxorg/ace/tree/master/lib/ace](https://github.com/ajaxorg/ace/tree/master/lib/ace)

```
<script type="text/javascript" src="/static/js/campaign/ace/ace.js"></script>
```

JS代码：

```
<script>    $(document).ready(function () {    });     var editor = ace.edit("editor");    editor.setOptions({        mode: 'ace/mode/json',        theme: 'ace/theme/twilight',        tabSize: 2,        wrap: true,    })        <!-- 这里获取JSON数据，并将其放入Editor中 -->    editor.setValue(JSON.stringify(data, null, '\t')); </script>
```

HTML组件：

```
<div class="ibox-content" style="height: 700px">                        <style type="text/css" media="screen">                            #editor {                                height: 650px;                            }                        </style>                        <div id="editor"></div>                    </div>
```

实现效果：

![](./_resources/几种JSON数据在页面上格式化展示的方案_input_框里面的json数据如何格式化-CSDN博客/e04431cb45c8000b6ba1189addb1373d_MD5.png)

获取输入值的参考：

```
$(function() {        <!--点击校验-->        $('#btn-validate').click(function() {            var jsonDataEle = ace.edit("jsonData");            var jsonSchemaEle = ace.edit("jsonSchema");             var jsonData = jsonDataEle.session.getValue();            var jsonSchema = jsonSchemaEle.session.getValue();        });    });
```

更多关于ACE的使用：

[https://ace.c9.io/#nav=howto](https://ace.c9.io/#nav=howto)
