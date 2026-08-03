---
source: https://www.zhangxinxu.com/wordpress/2017/06/webkit-text-stroke-css-text-shadow/
---
## \-webkit-text-stroke文字描边CSS属性及展开

这篇文章发布于 2017年06月4日，星期日，21:32，归类于 [CSS相关](https://www.zhangxinxu.com/wordpress/category/css/)。 阅读 47876 次, 今日 84 次 [14 条评论](https://www.zhangxinxu.com/wordpress/2017/06/webkit-text-stroke-css-text-shadow/#comments)

by [zhangxinxu](http://www.zhangxinxu.com/) from <http://www.zhangxinxu.com/wordpress/?p=6206>
本文可全文转载，但需得到原作者书面许可，同时保留原作者和出处，摘要引流则随意。

### 一、即将荣耀的-webkit-text-stroke属性

无风不起浪，事出必有因，CSS文字描边属性`text-stroke`我最早在2010年的“[CSS3 text-fill-color简介及应用展示](http://www.zhangxinxu.com/wordpress/?p=901)”一文中就有提及，如今差不多七年过去了，期间并没有专门的文章介绍`text-stroke`文字描边属性，那本文到底是什么风吹过来的呢？

今天，我使用[caniuse](http://caniuse.com/#search=text-stroke)查看`text-stroke`兼容性的时候，发现了一件令我震惊的事情，最新版的Firefox以及Edge已经支持`text-stroke`描边属性了，并且全部都是采用`-webkit-`私有前缀。

![](./_resources/-webkit-text-stroke文字描边CSS属性及展开_«_张鑫旭-鑫空间-鑫生活/2017-06-04_153710.png)

![](./_resources/-webkit-text-stroke文字描边CSS属性及展开_«_张鑫旭-鑫空间-鑫生活/2017-06-04_153932.png)

没想到很多年前的言论居然成为了现实。我在12年的时候曾经翻译了一篇名为“[即将到来的CSS私有前缀灾难](http://www.zhangxinxu.com/wordpress/?p=2223)”的文章，此文内容源自于下面的言论：

> CSS工作组(CSS Working Group)联合主席Daniel Glazmang[告知大家](http://www.glazman.org/weblog/dotclear/index.php?post/2012/02/09/CALL-FOR-ACTION%3A-THE-OPEN-WEB-NEEDS-YOU-NOW)非WebKit的浏览器厂商正在考虑支持`-webkit-`前缀CSS属性。

没想到，在`text-stroke`属性上，真的所有其他非WebKit的浏览器厂商都支持了`-webkit-`前缀，看来主席不经意的一件或若干年后也会成为现实，这件事告诉我们的道理，要多看看新闻联播，看主席都讲了哪些话，说不定有时候的一些只言片语就是若干年后巨大的商机。

至于为何其他浏览器也使用`-webkit-`前缀，我猜想可能与`text-stroke`目前并非CSS标准属性有关，SVG的`stroke`属性是标准的。

由于各大浏览器厂商都已经确定开始支持，文字描边属性`text-stroke`，这就意味着在不久的将来，要实现文字描边效果，我们就可以使用原生的`text-stroke`属性，不用担心兼容性问题，到时候估计很多网站的设计风格就会变得更加的华丽，尤其在文本展现这一块，于是就有了好好介绍`text-stroke`属性的契机。

### 二、-webkit-text-stroke文字描边简介

CSS `text-stroke`属性的语法并不复杂，和`border`，`background`属性类似，其实是若干个CSS属性合并后的名称写法，不过仅仅是下面这两个CSS属性合体：`text-stroke-width`和`text-stroke-color`，也就是描边的宽度和描边的颜色，和`border`不同，对于`text-stroke`属性，我们无法指定描边的类型，只能是实线描边，不支持点线或者虚线，也无法指定描边是外描边还是内描边还是居中描边。

简单示意：

.stroke {
  -webkit-text-stroke: 2px red;
}

等同于：

.stroke {
  -webkit-text-stroke-width: 2px;
  -webkit-text-stroke-color: red;
}

另外，和`border`属性还有一个不同之处是宽度的默认值不一样。`border-width`的默认值是`medium`，最终表现等同于设置`3px`，但是`text-stroke-width`的默认值确是`0`，这就意味着，当我们使用`text-stroke`属性的时候，描边宽度是必不可少的，颜色理论上可以不设置，但是由于颜色缺省的时候会使用文字的`color`所谓描边色，导致最终的效果只是单纯的文字变得更壮实了，已然不是描边效果了，例如：

.stroke {
  font-size: 40px;
  -webkit-text-stroke: 2px;
}

然后下图是有描边和没有描边时候的对比图：

![](./_resources/-webkit-text-stroke文字描边CSS属性及展开_«_张鑫旭-鑫空间-鑫生活/2017-06-04_162731.png)

### 三、-webkit-text-stroke是外描边，内描边还是居中描边？

`-webkit-text-stroke`是外描边，内描边还是居中描边？

答案是**居中描边**。

要验证此观点，就弄个简单的demo就可以了，您可以狠狠地点击这里：[text-stroke是外描边，内描边还是居中描边测试demo](http://www.zhangxinxu.com/study/201705/text-stroke-position.html)

下图是demo页面测试结果截图：

![](./_resources/-webkit-text-stroke文字描边CSS属性及展开_«_张鑫旭-鑫空间-鑫生活/2017-06-04_175554.png)

如果`text-stroke`是外描边，则上图最后两行文字红色部分大小应该是一样的；如果`text-stroke`是内描边，则最后文字重叠的时候，红色边框应该是看不见的；而最终的结果是，最后两行红色边框大小不一，差不多一半大小的样子，由此可以说明`text-stroke`是居中描边效果。

**居中描边特性的应用**
`text-stroke`的居中描边特性，本质上让真实文本的字重削弱了，例如文字在页面上渲染时候，线条粗细大概是`1`像素，这时候我们设置个`1`像素宽的描边，则真实显示粗细岂不是只剩下`0.5`像素，如果真是这样，我们其实可以模拟`font-weight`属性的不同字重效果。

现代开源字体，你有思源黑体或者思源宋体，或者苹方字体都有丰富的字重，`font-weight:100`和`font-weight:400`可以明显看出文字的粗细不一样，但是对于微软雅黑字体，由于字重的缺失，`font-weight:100`和`font-weight:400`粗细都是一样的，都是正常粗细，这其实很难满足挑剔的设计师的需求，在一些弱表现场景，设计师其实希望我们这粗细更细一点，以营造更精致的感觉。在OS X苹果系的产品下很好实现，因此苹方等字体字重丰富，但是，在大头windows系统下，中文字体弱的很，除了正常和粗就没有其他表现。但是，有了`text-stroke`的居中描边特性，理论上，在windows系统也有了字重解决方案。

对于更大的字重，直接类似`-webkit-text-stroke:1px`即可，关键是如何表现更小的字重。

#### 1\. 文字所在背景是纯色

我们只要设置`-webkit-text-stroke-color`描边颜色和背景色保持一致，就可以让文字变细了。话是这么讲没错，但是实际的效果……我们直接看图吧~

Chrome浏览器下（左侧数值是描边大小，上面是字号设置大小）：

![](./_resources/-webkit-text-stroke文字描边CSS属性及展开_«_张鑫旭-鑫空间-鑫生活/2017-06-04_194715.png)

Firefox浏览器下：

![](./_resources/-webkit-text-stroke文字描边CSS属性及展开_«_张鑫旭-鑫空间-鑫生活/2017-06-04_194743.png)

可以看到最终的效果，似乎确实变细的，但是，又似乎不够细腻，尤其字号较小的时候，文字线条的边缘好像被狗啃了一样，并没有丝滑之感，我们不妨放大一探究竟：

![](./_resources/-webkit-text-stroke文字描边CSS属性及展开_«_张鑫旭-鑫空间-鑫生活/2017-06-04_195627.png)

由于鄙人的显示器屏幕密度有限，为`1`，最小显示单位为`1`像素，所以，如果要想小数大小的描边效果生效，就需要特殊的文字边缘渲染算法进行视觉上的处理，而由于字符线条切线角度往往是不规则多变的，这就导致细节渲染上无法尽善尽美，于是视觉上会有某县线条位置会有“狗啃”的感觉。如果类似iMac这种5K屏幕，最小渲染单位为`0.2`像素，则显示效果一定非常细腻，这就是为什么高清屏显示效果更佳出众的原因。

但是，如果我们的文字字号比较大，例如`slogan`这种标题文字，则字号变细的效果则要好很多：

![](./_resources/-webkit-text-stroke文字描边CSS属性及展开_«_张鑫旭-鑫空间-鑫生活/2017-06-04_201052.png)

您可以狠狠地点击这里：[text-stroke与文字font-weight字重变细demo](http://www.zhangxinxu.com/study/201705/text-stroke-font-weight-thin.html)

#### 2\. 文字所在背景非纯色

目前为止我还没想到什么好办法。

![](./_resources/-webkit-text-stroke文字描边CSS属性及展开_«_张鑫旭-鑫空间-鑫生活/sad.gif)

### 四、text-shadow与文字的外描边效果

如果想要有文字的外描边效果，可以使用CSS3 `text-shadow`属性模拟，兼容IE10+，例如：

.strok-outside {
    text-shadow: 0 1px red, 1px 0 red, -1px 0 red, 0 -1px red;
}

由于`text-shadow`不支持阴影扩展（`box-shadow`支持），因此，我们使用四向阴影叠加实现，效果类似下面这样：

![](./_resources/-webkit-text-stroke文字描边CSS属性及展开_«_张鑫旭-鑫空间-鑫生活/2017-06-04_205440.png)

基本效果达成，但是，实际上，并不是真正外描边效果，因为一个矩形四面投影的时候，四个角实际上会有空隙，这就导致方方正正的汉字最终的外描边效果显得比较的圆润，有点幼圆字体的感觉。

如果设计师对外描边效果比较苛刻，可以使用`-webkit-text-stroke`描边文字和非描边文字相互重叠覆盖的方法模拟，技巧就在于`-webkit-text-stroke`描边文字的描边宽度要是要实现的外描边效果宽度的2倍。本文的第一个demo中的“重叠描边”实际上已经演示了如何操作，这里就不再展开啦！

### 四、-webkit-text-stroke与多重描边效果

`text-shadow`属性值可以不断累加，但是`text-stroke`属性却不行，如果想要实现多重描边效果，可以借助伪元素多层叠加模拟。

例如：

<p data-text="多重描边">多重描边</p>
p {
    -webkit-text-stroke: 1px #fff;
    font-size: 40px;
    position: relative;
    z-index: 0;
}
p::before,
p::after {
    content: attr(data-text);
    position: absolute; left: 0;
    z-index: -1;
}
p::before {
    -webkit-text-stroke: 7px yellow;
}
p::after {
    -webkit-text-stroke: 4px red;
}

最后效果这般丰富多彩：

![](./_resources/-webkit-text-stroke文字描边CSS属性及展开_«_张鑫旭-鑫空间-鑫生活/2017-06-04_211947.png)

### 五、结束语

webkit-background-clip: text;
-webkit-text-fill-color: transparent;

这个CSS声明组合可以让文字正体显示为背景模样，于是文字可以是渐变色或者甚至图案，再配合`-webkit-text-stroke`描边，文本的表现力又可以更上一层楼。

对了，忘记告诉大家了，Firefox浏览器已经支持`webkit-background-clip:text`以及`-webkit-text-fill-color`属性了，也就是说，文字渐变效果在Firefox浏览器下页已经可以无压力实现，至于Edge 15，由于我身边并没有对应设备测试，所以并不确定结果，按照我的判断，应该也跟进支持了。希望有条件的小伙伴可以告知测试结果，我这里更新下，顺便帮你微博或者知乎挂了链接打个广告。

以上就是本文的全部内容，感谢阅读！

![](./_resources/-webkit-text-stroke文字描边CSS属性及展开_«_张鑫旭-鑫空间-鑫生活/14.png)

[《CSS世界》](https://weidian.com/item/?itemID=2225312451)签名版独家发售，包邮，可指定寄语，[点击显示购买码](https://image.zhangxinxu.com/image/blog/201801/my-weidian.png)

（本篇完）// 想要打赏？点击[这里](#)。有话要说？点击[这里](https://www.zhangxinxu.com/wordpress/2017/06/webkit-text-stroke-css-text-shadow/#comment)。

<http://www.zhufengpeixun.cn/main/course/index.html?ref=zhangxinxu>

« [我对知乎前端相关问题的十问十答](https://www.zhangxinxu.com/wordpress/2017/06/ten-question-about-frontend-zhihu/)
[利用HTML5 Web Audio API给网页JS交互增加声音](https://www.zhangxinxu.com/wordpress/2017/06/html5-web-audio-api-js-ux-voice/) »

猜你喜欢

* [CSS3 text-fill-color简介及应用展示](https://www.zhangxinxu.com/wordpress/2010/06/css3-text-fill-color%e7%ae%80%e4%bb%8b%e5%8f%8a%e5%ba%94%e7%94%a8%e5%b1%95%e7%a4%ba/) (0.607)

* [小tip: CSS3与文字渐变光影流动动画效果实现](https://www.zhangxinxu.com/wordpress/2014/02/css3%e4%b8%8e%e6%96%87%e5%ad%97%e6%b8%90%e5%8f%98%e6%b0%b4%e7%ba%b9%e6%b3%a2%e5%8a%a8%e6%95%88%e6%9e%9c/) (0.589)
* [小tips: CSS3 webkit下彩条文字效果实现](https://www.zhangxinxu.com/wordpress/2015/03/css3-colorful-text/) (0.589)
* [让IE6/IE7/IE8浏览器支持CSS3属性](https://www.zhangxinxu.com/wordpress/2010/04/%e8%ae%a9ie6ie7ie8%e6%b5%8f%e8%a7%88%e5%99%a8%e6%94%af%e6%8c%81css3%e5%b1%9e%e6%80%a7/) (0.411)
* [CSS "渐进增强"在web制作中常见应用举例](https://www.zhangxinxu.com/wordpress/2010/04/css-%e6%b8%90%e8%bf%9b%e5%a2%9e%e5%bc%ba%e5%9c%a8web%e5%88%b6%e4%bd%9c%e4%b8%ad%e5%b8%b8%e8%a7%81%e5%ba%94%e7%94%a8%e4%b8%be%e4%be%8b/) (0.411)
* [CSS3模拟window7炫酷界面效果展示](https://www.zhangxinxu.com/wordpress/2010/05/css3%e6%a8%a1%e6%8b%9fwindow7%e7%82%ab%e9%85%b7%e7%95%8c%e9%9d%a2%e6%95%88%e6%9e%9c%e5%b1%95%e7%a4%ba/) (0.411)
* [IE下实现类似CSS3 text-shadow文字阴影的几种方法](https://www.zhangxinxu.com/wordpress/2011/05/ie%e4%b8%8b%e5%ae%9e%e7%8e%b0%e7%b1%bb%e4%bc%bccss3-text-shadow%e6%96%87%e5%ad%97%e9%98%b4%e5%bd%b1%e7%9a%84%e5%87%a0%e7%a7%8d%e6%96%b9%e6%b3%95/) (0.411)
* [等宽字体在web布局中应用以及CSS3 ch单位嘿嘿](https://www.zhangxinxu.com/wordpress/2016/07/monospaced-font-css3-ch-unit/) (0.393)
* [关于gif图片（或png8）杂边锯齿的问题](https://www.zhangxinxu.com/wordpress/2009/09/%e5%85%b3%e4%ba%8egif%e5%9b%be%e7%89%87%ef%bc%88%e6%88%96png8%ef%bc%89%e6%9d%82%e8%be%b9%e9%94%af%e9%bd%bf%e7%9a%84%e9%97%ae%e9%a2%98/) (0.019)
* [CSS3 transition实现超酷图片墙动画效果](https://www.zhangxinxu.com/wordpress/2009/12/css3-transformtransition%e5%ae%9e%e7%8e%b0%e8%b6%85%e9%85%b7%e5%9b%be%e7%89%87%e5%a2%99%e5%8a%a8%e7%94%bb%e6%95%88%e6%9e%9c/) (0.019)
* [CSS3 box-shadow兼容loading效果兼IE10+ CSS Hack介绍](https://www.zhangxinxu.com/wordpress/2013/05/css3-box-shadow-animation-loading-ie10-css-hack/) (RANDOM - 0.019)
分享到：<https://www.zhangxinxu.com/wordpress/2017/06/webkit-text-stroke-css-text-shadow/#><https://www.zhangxinxu.com/wordpress/2017/06/webkit-text-stroke-css-text-shadow/#><https://www.zhangxinxu.com/wordpress/2017/06/webkit-text-stroke-css-text-shadow/#><https://www.zhangxinxu.com/wordpress/2017/06/webkit-text-stroke-css-text-shadow/#><https://www.zhangxinxu.com/wordpress/2017/06/webkit-text-stroke-css-text-shadow/#><https://www.zhangxinxu.com/wordpress/2017/06/webkit-text-stroke-css-text-shadow/#><https://www.zhangxinxu.com/wordpress/2017/06/webkit-text-stroke-css-text-shadow/#>.

标签： [css3](https://www.zhangxinxu.com/wordpress/tag/css3/), [text-fill-color](https://www.zhangxinxu.com/wordpress/tag/text-fill-color/), [text-shadow](https://www.zhangxinxu.com/wordpress/tag/text-shadow/), [text-stroke](https://www.zhangxinxu.com/wordpress/tag/text-stroke/), [描边](https://www.zhangxinxu.com/wordpress/tag/%e6%8f%8f%e8%be%b9/), [文字描边](https://www.zhangxinxu.com/wordpress/tag/%e6%96%87%e5%ad%97%e6%8f%8f%e8%be%b9/)
