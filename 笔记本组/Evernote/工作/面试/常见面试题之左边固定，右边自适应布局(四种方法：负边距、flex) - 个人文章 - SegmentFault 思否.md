---
source: https://segmentfault.com/a/1190000010415257
---

这个布局是最简单的布局之一，但是网络上大多是copy，而没有认真解释以及用新的特性实现。下面就做一个新的概括.

> 要求： 左边固定100px, 右边自适应

### 左position:absolute, 右margin-left **_入门写法_**

    <div class="parent">
      <div class="l-child">左边固定1  左边固定2 左边固定3</div>
      <div class="r-child">右边自适应1 右边自适应2 右边自适应3</div>
    </div>

    //父元素相对定位，作为子元素绝对定位的参考
    .parent{display:relative; background:#ddd }
    .l-child{position:absolute; width:100px;background:#bbb }
    .r-child{margin-left:100px;background:#999 }

[demo展示](http://jsbin.com/levewix/edit?html,css,output)

### 左边float，触发父元素宽度计算 **_入门写法_**

html结构同上

    .parent{background:#ddd;overflow:hidden; }
    .l-child{float:left;width:100px;background:#bbb;z-index:10000; }
    .r-child{margin-left:100px;background:#999;}

[demo展示](http://jsbin.com/levewix/2/edit?html,css,output)

### 左右float，右边使用负边距 **_奇技淫巧_**

这个技能要这样get：

1. 父元素清除浮动
	

		A元素宽100%不变，margin-left:-100px后，外部的文档流认为以边框为界，A减少了100px，而A是右浮动，也就是左边开始有100px空白可填充的文档流空间；
	
		子元素A1是认为父元素大小没有变化，margin-left:100px后，正好等于父元素在外部空出来的文档流空间。
	
		B元素左浮动，且是后面的dom节点，正好占据并且覆盖A空出来的空间
	

    <div class="parent">
      <div class="r-box">
        <div class="r-content">
          右边自适应1 右边自适应2 右边自适应3
        </div>
      </div>
      <div class="l-box">
        左边固定1  左边固定2 左边固定3
      </div>
    </div>

    .parent{background:#ddd;overflow:hidden; }
    .l-box{float:left;width:100px;background:#bbb;}
    .r-box{float:right;width:100%;margin-left:-100px;background:#999;}
    .r-content{margin-left:100px;}

[demo展示](http://jsbin.com/xoxoluh/edit?html,css,output)

### flex布局 **_高大尚_**

父元素flex布局后，子元素默认就是弹性布局，除非你确定子元素的弹性方式
ps：这个方法完美之处还在于，垂直方向也自动填充，轻松实现了等高布局！！
html同第一个demo

    .parent{display:flex; background:#ddd }
    .l-child{flex:0 0 100px; background:#bbb }
    .r-child{background:#999}
