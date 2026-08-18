---
source: https://www.cnblogs.com/coco1s/p/8124815.html
---
# [不可思议的混合模式 background-blend-mode](https://www.cnblogs.com/coco1s/p/8124815.html)

本文接前文：[不可思议的混合模式 mix-blend-mode](https://github.com/chokcoco/iCSS/issues/16) 。由于 `mix-blend-mode` 这个属性的强大，很多应用场景和动效的制作不断完善和被发掘出来，遂另起一文继续介绍一些使用 `mix-blend-mode` 制作的酷炫动画。

CSS3 新增了一个很有意思的属性 -- `mix-blend-mode` ，其中 mix 和 blend 的中文意译均为混合，那么这个属性的作用直译过来就是混合混合模式，当然，我们我们通常称之为混合模式。

混合模式最常见于 photoshop 中，是 PS 中十分强大的功能之一。当然，瞎用乱用混合模式谁都会，利用混合模式将多个图层混合得到一个新的效果，只是要用到恰到好处，或者说在 CSS 中利用混合模式制作出一些效果则需要对混合模式很深的理解及不断的尝试。

## mix-blend-mode 简介

关于 `mix-blend-mode` 最基本的用法和描述，可以简单看看上篇文章 [不可思议的混合模式 mix-blend-mode](https://github.com/chokcoco/iCSS/issues/16)。

## background-blend-mode 简介

除了 `mix-blend-mode` ，CSS 还提供一个 `background-blend-mode` 。也就是背景的混合模式。

* 可以是背景图片与背景图片的混合，

* 也可以是背景图片和背景色的之间的混合。

`background-blend-mode` 的可用取值与 `mix-blend-mode`一样，不重复介绍，下面直接进入应用阶段。

## background-blend-mode 基础应用

对于 `background-blend-mode` ，最简单的应用就是将两个或者多个图片利用混合模式叠加在一起。假设我们存在下述两张图片，可以利用背景混合模式 `background-blend-mode` 叠加在一起：

[![./_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/34369102-3ea353ac-eaf4-11e7-9d27-f7d28c6a66f6.jpg](_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/40d80933d5a76ce1ab3b8fef0b1ec5ec_MD5.jpg)
[![./_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/34369175-c14ae23e-eaf4-11e7-96f1-e146e5e5a96b.jpg](_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/9b7fefe79ecf2553ef34ae3bec553c26_MD5.jpg)

经过背景混合模式 `background-blend-mode:lighten` 处理之后：

[![./_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/34369251-38f9199a-eaf5-11e7-84a2-613e947129ca.png](_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/aba66c28871af672bfe28de9a28b499c_MD5.png)

[CodePen Demo -- image mix by bg-blend-mode](https://codepen.io/Chokcoco/pen/OzWvNN)

当然，这里使用的是 `background-blend-mode:lighten` 变亮这个混合模式，核心代码如下：

|     |     |
| :--- | :--- |
| 1   | `<``div` `class="container"></``div``>` |

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5 | `.container {`<br>    `background``:` `url``($pic``1``),` `url``($pic``2``);`<br>    `background-``size``: cover;`<br>    `background-blend-mode: lighten;`<br>`}` |

我们可以尝试其他的组合，也就是改变 `background-blend-mode` 的各种取值，将会得到各种不同的感官效果。

## 使用 `background-blend-mode: difference` 制作黑白反向动画

黑色白色这两种颜色，无疑是使用频率最高也是我认为最搭的两个颜色。当这两种颜色结合在一起，总是能碰撞出不一样的火花。

扯远了，借助 `difference` 差值混合模式，配合黑白 GIF，能产生奇妙的效果，假设我们拥有这样一张 GIF 图（图片来自网络，侵删）：

[![./_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/34104896-4442e35e-e42d-11e7-80e8-3cf98219f23d.gif](_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/b40ab5fa9e8fb1072b5b453128d3516c_MD5.gif)

利用 `background-blend-mode: difference` ，将它叠加到不同的黑白背景之下（黑白背景由 CSS 画出来）：

[![./_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/34106100-e14b865c-e431-11e7-8419-ed58fa1479e3.png](_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/d32bb2e5cc38c3f5129cc456c03f6f73_MD5.png)

产生的效果如下：

[![./_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/34141560-07988702-e4bd-11e7-96bc-e3ae8e931230.gif](_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/299cebb71136c57dea220caa3640de1a_MD5.gif)

<https://codepen.io/Chokcoco/pen/vpLWBW>
<https://codepen.io/Chokcoco/pen/vpLWBW>
<https://codepen.io/Chokcoco/pen/vpLWBW>
<https://codepen.io/Chokcoco/pen/vpLWBW>
<https://codepen.io/Chokcoco/pen/vpLWBW>
<https://codepen.io/Chokcoco/pen/vpLWBW>

<https://codepen.io/Chokcoco/pen/vpLWBW>* <https://codepen.io/Chokcoco/pen/vpLWBW>[HTML](https://codepen.io/Chokcoco/embed/vpLWBW/?height=265&theme-id=0&default-tab=css,result&embed-version=2#html-box)

* [SCSS](https://codepen.io/Chokcoco/embed/vpLWBW/?height=265&theme-id=0&default-tab=css,result&embed-version=2#css-box)

* [Result](https://codepen.io/Chokcoco/embed/vpLWBW/?height=265&theme-id=0&default-tab=css,result&embed-version=2#result-box)

[EDIT ON ![](./_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/embedded.svg)](https://codepen.io/Chokcoco/pen/vpLWBW) 

    $img: 'https://user-images.githubusercontent.com/8554143/34104896-4442e35e-e42d-11e7-80e8-3cf98219f23d.gif';
    $img2: 'https://user-images.githubusercontent.com/8554143/34146030-68a604c8-e4d3-11e7-90d1-1f025efc6f40.gif';
    
    div {
        width: 300px;
        height: 300px;
        margin: 50px;
        float: left;
        box-sizing: border-box;
    }
    
    .bg1 {
        border-radius: 50%;
        border: 5px solid #000;
        background: url($img),
            linear-gradient(45deg, #fff 0%, #fff 50%, #000 50%, #000 100%);
        background-size: 280px 280px, 25% 25%;
        background-position: center;
        background-repeat: no-repeat, repeat;
        background-blend-mode: difference;
    }
    
    .bg2 {
        border: 5px solid #000;
        background: url($img),
            linear-gradient(#fff 0%, #fff 50%, #000 50%, #000 100%);
        background-size: 280px 280px, 25% 25%;
        background-position: center;
        background-repeat: no-repeat, repeat;
        background-blend-mode: difference;
    }
    
    .bg3 {
        border-radius: 50%;
        border: 5px solid #000;
        background: url($img),
            linear-gradient(90deg, #fff 0%, #fff 50%, #000 50%, #000 100%);
        background-size: 280px 280px, 10% 10%;
        background-position: center;
        background-repeat: no-repeat, repeat;
        background-blend-mode: difference;
    }
    
    .bg4 {
        border: 5px solid #000;
        background: url($img2),
            linear-gradient(45deg, #fff 0%, #fff 50%, transparent 50%, transparent 100%);
        background-size: 280px 280px, 20% 20%;
        background-position: center, 50% 50%, 50% 50%;
        background-repeat: no-repeat, repeat, repeat;
        background-blend-mode: difference;
    }

[View Compiled](https://codepen.io/Chokcoco/embed/vpLWBW/?height=265&theme-id=0&default-tab=css,result&embed-version=2#0)

### External CSS

This Pen doesn't use any external CSS resources.

### External JavaScript

This Pen doesn't use any external JavaScript resources.

我们可以尝试其他的组合，将会得到各种不同的感官效果。

## 使用 `background-blend-mode` 制作 hover 效果

想象一下，在上面第一个例子中，如果背景的黑白蒙层不是一开始就叠加在 GIF 图下，而是通过某些交互手段叠加上去。

应用这种方式，我们可以使用 `background-blend-mode` 来制作点击或者 hover 时候的蒙板效果。

假设我们有这样一张原图（黑白效果较好）：

[![./_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/34238564-52f2ceb6-e63d-11e7-9812-dd987f98e9da.png](_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/1ac02fd55305617978b9c98d2de6ede1_MD5.png)

通过混合渐变背景色，配合 Hover 效果，我们可以给这些图配上一些我们想要的色彩：

[![./_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/34238979-8f4b598a-e63f-11e7-84e8-10d5ccf2bcba.gif](_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/0ee554a053b572066cd7c306a7d98670_MD5.gif)

* [HTML](https://codepen.io/Chokcoco/embed/baejNL/?height=265&theme-id=0&default-tab=css,result&embed-version=2#html-box)

* [SCSS](https://codepen.io/Chokcoco/embed/baejNL/?height=265&theme-id=0&default-tab=css,result&embed-version=2#css-box)

* [Result](https://codepen.io/Chokcoco/embed/baejNL/?height=265&theme-id=0&default-tab=css,result&embed-version=2#result-box)

[EDIT ON ![](./_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/embedded.1.svg)](https://codepen.io/Chokcoco/pen/baejNL) 

    $img: 'https://user-images.githubusercontent.com/8554143/34238564-52f2ceb6-e63d-11e7-9812-dd987f98e9da.png';
    
    .pic {
        width: 300px;
        height: 200px;
        margin: 30px;
        float: left;
        background: url($img),
            linear-gradient(#f00, #00f);
        background-size: cover, 100% 100%;
        background-position: 0 0, -300px 0;
        background-blend-mode: luminosity;
        background-repeat: no-repeat;
        transition: .5s background-position linear;
        cursor: pointer;
    }
    
    .pic1 {
        background-image: url($img),
            linear-gradient(90deg, #ff5722, #03a9f4); 
    }
    
    .pic2 {
        background-image: url($img),
            linear-gradient(-180deg, #00bcd4, #fa1a09); 
    }
    
    .pic3 {
        background-image: url($img),
            linear-gradient(45deg, #ffc107, #3f51b5, #4caf50, #ff0057, #fae105, #5c00ff); 
    }
    
    .pic:hover { 
        background-position: 0 0, 0 0; 
    }
    

[View Compiled](https://codepen.io/Chokcoco/embed/baejNL/?height=265&theme-id=0&default-tab=css,result&embed-version=2#0)

### External CSS

This Pen doesn't use any external CSS resources.

### External JavaScript

This Pen doesn't use any external JavaScript resources.

代码非常简单，示意如下：

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13 | `.pic {`<br>    `background``:` `url``($img),`<br>        `linear-gradient(``#f00``,` `#00f``);`<br>    `background-``size``: cover,` `100%` `100%``;`<br>    `background-position``:` `0` `0``,` `-300px` `0``;`<br>    `background-blend-mode: luminosity;`<br>    `background-repeat``:` `no-repeat``;`<br>    `transition: .``5``s background-position linear;`<br>`}`<br><br>`.pic:hover {`<br>    `background-position``:` `0` `0``,` `0` `0``;`<br>`}` |

这里有几点需要注意的：

* 这里使用了背景色渐变动画，[背景色的渐变动画](https://github.com/chokcoco/iCSS/issues/10)有几种方式实现（戳这里了解更多方法），这里使用的是位移 `background-position`
* 实现上述效果使用的 `background-blend-mode` 不限制具体某一种混合模式，可以自己多尝试

## 使用 mix-blend-mode || background-blend-mode 改变图标的颜色

如果再运用上一篇文章介绍的知识 [两行 CSS 代码实现图片任意颜色赋色技术](https://github.com/chokcoco/iCSS/issues/32) ，我们可以实现 ICON 的颜色的动态改变。

假设我们有这样一张 ICON 图，注意主色是黑色，底色的白色（底色不是透明色），所以符合要求的 JPG、PNG、GIF 图都可以：

[![./_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/34350345-4812d23a-ea51-11e7-98eb-461188ce9125.png](_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/361e14ab8eb93c7aad11d27c9e4309aa_MD5.png)

利用 `background-blend-mode: lighten` 可以实现动态改变图标主色的效果：

[![./_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/34350563-702857ee-ea52-11e7-89fc-5f298ccef692.gif](_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/948af3e066a9bd7ca22f619d996dd54d_MD5.gif)

而且这里的具体颜色（渐变、纯色皆可），动画方向都可以可以随意控制的。

<https://codepen.io/Chokcoco/pen/KZapjq>
<https://codepen.io/Chokcoco/pen/KZapjq>
<https://codepen.io/Chokcoco/pen/KZapjq>
<https://codepen.io/Chokcoco/pen/KZapjq>
<https://codepen.io/Chokcoco/pen/KZapjq>
<https://codepen.io/Chokcoco/pen/KZapjq>

<https://codepen.io/Chokcoco/pen/KZapjq>* <https://codepen.io/Chokcoco/pen/KZapjq>[HTML](https://codepen.io/Chokcoco/embed/KZapjq/?height=265&theme-id=0&default-tab=css,result&embed-version=2#html-box)

* [SCSS](https://codepen.io/Chokcoco/embed/KZapjq/?height=265&theme-id=0&default-tab=css,result&embed-version=2#css-box)

* [Result](https://codepen.io/Chokcoco/embed/KZapjq/?height=265&theme-id=0&default-tab=css,result&embed-version=2#result-box)

[EDIT ON ![](./_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/embedded.2.svg)](https://codepen.io/Chokcoco/pen/KZapjq) 

    $img: 'https://user-images.githubusercontent.com/8554143/34350345-4812d23a-ea51-11e7-98eb-461188ce9125.png';
    
    .pic {
        width: 100px;
        height: 100px;
        margin: 50px auto;
        cursor: pointer;
        transition: .5s all ease-out;
    }
    
    .pic1 {
        background-image: url($img), linear-gradient(#f09, #09f, #f0f);
        background-blend-mode: lighten;
        background-size: cover;
        background-position: 0 0, 0 120px;
        background-repeat: no-repeat;
    }
    
    .pic1:hover {
        background-position: 0 0, 0 0;
    }

[View Compiled](https://codepen.io/Chokcoco/embed/KZapjq/?height=265&theme-id=0&default-tab=css,result&embed-version=2#0)

### External CSS

This Pen doesn't use any external CSS resources.

### External JavaScript

This Pen doesn't use any external JavaScript resources.

又或者是这种 hover fadeIn 效果：

[![./_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/34356186-c2d5424e-ea76-11e7-89de-f4a407408707.gif](_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/857dd8472ec0f08292210c3b958b450f_MD5.gif)

<https://codepen.io/Chokcoco/pen/opBLKx>
<https://codepen.io/Chokcoco/pen/opBLKx>
<https://codepen.io/Chokcoco/pen/opBLKx>
<https://codepen.io/Chokcoco/pen/opBLKx>
<https://codepen.io/Chokcoco/pen/opBLKx>
<https://codepen.io/Chokcoco/pen/opBLKx>

<https://codepen.io/Chokcoco/pen/opBLKx>* <https://codepen.io/Chokcoco/pen/opBLKx>[HTML](https://codepen.io/Chokcoco/embed/opBLKx/?height=265&theme-id=0&default-tab=css,result&embed-version=2#html-box)

* [SCSS](https://codepen.io/Chokcoco/embed/opBLKx/?height=265&theme-id=0&default-tab=css,result&embed-version=2#css-box)

* [Result](https://codepen.io/Chokcoco/embed/opBLKx/?height=265&theme-id=0&default-tab=css,result&embed-version=2#result-box)

[EDIT ON ![](./_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/embedded.3.svg)](https://codepen.io/Chokcoco/pen/opBLKx) 

    $img: 'https://user-images.githubusercontent.com/8554143/34350345-4812d23a-ea51-11e7-98eb-461188ce9125.png';
    
    .container {
        width: 100px;
        height: 100px;
        margin: 50px auto;
        background: transparent;
        transition: .5s background ease-out;
    }
    
    .container:hover {
        background: #09f;
    }
    
    .pic {
        width: 100px;
        height: 100px;
        margin: 50px auto;
        background-image: url($img);
        background-size: cover;
        cursor: pointer;
        background-position: 0 0;
        background-repeat: no-repeat;
        mix-blend-mode: lighten;
    }
    
    

[View Compiled](https://codepen.io/Chokcoco/embed/opBLKx/?height=265&theme-id=0&default-tab=css,result&embed-version=2#0)

### External CSS

This Pen doesn't use any external CSS resources.

### External JavaScript

This Pen doesn't use any external JavaScript resources.

## 使用 `mix-blend-mode` 制作文字背景图

我们将上面 ICON 这个场景延伸一下，ICON 图可以延伸为任意黑色主色白色底色图片，而颜色则可以是纯色、渐变色、或者是图片。

那么我们可以尝试让文字带上渐变色，或者说让文字透出图片。当然这个效果有一些 CSS 属性也可以完成。

譬如 `background-clip: text` 背景裁剪就可以让文字带上渐变色或者展示图片，可以戳这里看看 [使用 background-clip 实现文字渐变](https://codepen.io/Chokcoco/pen/oWwRmE?q=clip&limit=mine)。

这里我们使用 `mix-blend-mode` 也能够轻易实现，我们只需要构造出黑色文字，白色底色的文字 div ，叠加上图片，再运用 `mix-blend-mode` 即可，简单原理如下：

[![./_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/34352651-d2081074-ea5e-11e7-901f-90e6dcfe0c3c.png](_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/307e2c68229e5b627608372162a9287e_MD5.png)

核心代码如下，可以看看：

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4 | `<div class=``"container"``>`<br>    `<div class=``"pic"``></div>`<br>    `<div class=``"text"``>IMAGE</div>`<br>`</div>` |

|     |     |
| :--- | :--- |
| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8<br>9<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17 | `.pic {`<br>    `position``:` `relative``;`<br>    `width``:` `100%``;`<br>    `height``:` `100%``;`<br>    `background``:` `url``($img);`<br>    `background-repeat``:` `no-repeat``;`<br>    `background-``size``: cover;`<br>`}`<br><br>`.text {`<br>    `position``:` `absolute``;`<br>    `width``:``100%``;`<br>    `height``:``100%``;`<br>    `color``:` `#000``;`<br>    `mix-blend-mode: lighten;`<br>    `background-color``:` `#fff``;`<br>`}` |

<https://codepen.io/Chokcoco/pen/xpgwPN>
<https://codepen.io/Chokcoco/pen/xpgwPN>
<https://codepen.io/Chokcoco/pen/xpgwPN>
<https://codepen.io/Chokcoco/pen/xpgwPN>
<https://codepen.io/Chokcoco/pen/xpgwPN>
<https://codepen.io/Chokcoco/pen/xpgwPN>

<https://codepen.io/Chokcoco/pen/xpgwPN>* <https://codepen.io/Chokcoco/pen/xpgwPN>[HTML](https://codepen.io/Chokcoco/embed/xpgwPN/?height=265&theme-id=0&default-tab=css,result&embed-version=2#html-box)

* [SCSS](https://codepen.io/Chokcoco/embed/xpgwPN/?height=265&theme-id=0&default-tab=css,result&embed-version=2#css-box)

* [Result](https://codepen.io/Chokcoco/embed/xpgwPN/?height=265&theme-id=0&default-tab=css,result&embed-version=2#result-box)

[EDIT ON ![](./_resources/不可思议的混合模式_background-blend-mode_-_ChokCoco_-_博客园/embedded.4.svg)](https://codepen.io/Chokcoco/pen/xpgwPN) 

    $img: "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1493353832&di=c063b6b9c89082e96ffee0766112ffec&imgtype=jpg&er=1&src=http%3A%2F%2Fpic2016.5442.com%3A82%2F2016%2F0111%2F07%2F3.jpg%21960.jpg";
    
    .container {
        position: relative;
        width: 500px;
        height: 300px;
        margin: auto;
    }
    
    .pic {
        position: relative;
        width: 100%;
        height: 100%;
        background: url($img);
        background-repeat: no-repeat;
        background-size: cover;
    }
    
    .text {
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        font-size:140px;
        line-height:320px;
        width:100%;
        height:100%;
        font-weight:bold;
        text-align:center;
        color: #000;
        mix-blend-mode: lighten;
        z-index: 99;
        background-color: #fff;
    }

[View Compiled](https://codepen.io/Chokcoco/embed/xpgwPN/?height=265&theme-id=0&default-tab=css,result&embed-version=2#0)

IMAGE

### External CSS

This Pen doesn't use any external CSS resources.

### External JavaScript

This Pen doesn't use any external JavaScript resources.

