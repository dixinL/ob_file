---
source: https://blog.csdn.net/mr_wanter/article/details/16920945
---
# 【CSS】去除input和textarea点击选中框

我们在写表单的时候会发现一些浏览器对表单赋予了默认的样式，如在Chorme浏览器下，文本框及下拉选择框当载入焦点时，都会出现发光的边框，并且在火狐及谷歌浏览器下，多行文本框textarea还可以自由拖拽拉大，另外还有在IE10下，当文本框输入内容后，在文本框的右侧会出现一个小叉叉，等等。不容置疑，这些效果是在用户体验上得到了提升，但有些时候我们并不需要这些默认的样式，那怎么办呢？下面我们就来分别看一下解决办法。
1、去除Chrome等浏览器文本框默认发光边框

|     |     |
| :--- | :--- |
| 1<br>2<br>3 | input:focus, textarea:focus {<br>    outline: none;<br>} |

当然这样以来，当文本框载入焦点时，所有浏览器下的文本框的边框都不会有颜色上及样式上的变化了，但我们可以重新根据自己的需要设置一下，如：

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4 | input:focus,textarea:focus {<br>    outline: none;<br>    border: 1px solid #f60;<br>} |

这样的话，当文本框载入焦点时，边框颜色就会变为橙色，给用户一个反馈。
2、去除IE10+浏览器文本框后面的小叉叉
只需下面一句就ok了

|     |     |
| :--- | :--- |
| 1<br>2<br>3 | input::-ms-clear {<br>    display: none;<br>} |

3、禁止多行文本框textarea拖拽
这样按下面添加属性多行文本框就不能拖拽放大缩小了：

|     |     |
| :--- | :--- |
| 1<br>2<br>3 | textarea {<br>    resize: none;<br>} |

在这里要提到一个属性resize，这个是CSS3属性，用于元素缩放，它可以取以下几个值：
none 默认值
both 允许水平方向及垂直方向缩放
horizontal 只允许水平方向缩放
vertical 只允许垂直方向缩放
不仅可以针对textarea元素，对大多数元素都适用，如div等，在这里不一一列举，但与textarea不同的是，对div使用时需要加上一句overflow: auto;，也就是这样才有效果：

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4 | div {<br>    resize: both;<br>    overflow: auto;<br>} |

哦了，以上就是关于去除表单浏览器默认样式的一些内容。
