---
source: https://juejin.cn/post/7320288231111016498#heading-17
---

CSS 的发展速度比以往任何时候都要快。在 [Flexbox 和 Grid](https://s.juejin.cn/ds/i8TmVYNt/) 之后，CSS 的发展似乎经历了一段漫长的停滞期，但在近几年，[CSS 已经新增了许多新功能可用](https://s.juejin.cn/ds/i8Tmg379/)，而且还会有更多新功能即将推出。这个发展速度是令人兴奋的，同时也有些压倒性。

虽然 [CSS 新增了很多新功能](https://s.juejin.cn/ds/i8Tmg379/)，但很多 Web 开发者都认为这些花里胡哨的东西并没有给自己带来实质上的变化。换句话说，所有这些花里胡哨的东西（CSS 新特性）实际上改变了你编写 CSS 的方式吗？对于大多数 Web 开发者而言，CSS 的新特性确实影响了今天编写 CSS 的方式，但也许并没有像我预期的那样彻底。

虽然我看到很多博客文章以及我自己的小册《[现代 CSS](https://s.juejin.cn/ds/i8Tmg379/)》中有关这些新潮事物的介绍和示例，但我还没有看到这些实际应用在生产或日常中使用。这并不是对任何人或任何事情的抱怨。就我个人而言，我对 CSS 的演进感到非常兴奋。许多最新的功能是我们多年来一直渴望的。确实，其中有一些功能正在逐渐融入我的 CSS 中。虽然不是彻底改变，但足以让我比以往更喜欢编写 CSS。

## 2023 年对 CSS 来说是重要的一年！

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/2ed3790de37f443b85a9bd3d547a0228~tplv-k3u1fbpfcp-j.webp)

从年初的 [2023 Google I/O 大会](https://link.juejin.cn/?target=https%3A%2F%2Fdeveloper.chrome.com%2Fblog%2Fwhats-new-css-ui-2023)到年底的 [WWDC23 大会](https://link.juejin.cn/?target=https%3A%2F%2Fdeveloper.apple.com%2Fvideos%2Fplay%2Fwwdc2023%2F10121%2F)，还有 [@Bramus 在乌得勒支@Frontmania 大会上的分享](https://link.juejin.cn/?target=https%3A%2F%2Fwww.bram.us%2F2023%2F10%2F13%2Fwhats-new-in-css-2022-10-12-frontmania%2F)以及最近 Chrome 团队分享的《[CSS Wrapped: 2023!](https://link.juejin.cn/?target=https%3A%2F%2Fdeveloper.chrome.com%2Fblog%2Fcss-wrapped-2023)》都在聊 CSS 的最新特性。我也不例外，[我花了半年的时间专门以小册的形式在阐述 CSS 现代特性](https://s.juejin.cn/ds/i8Tmg379/)。很庆幸的是，[我的小册所介绍的 CSS 最新特性](https://s.juejin.cn/ds/i8Tmg379/)基本上（达 `95%` 以上的特性）都在前面这些大会的主题上出现过。

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/c6f5515a3ab54b988004ce47427752cf~tplv-k3u1fbpfcp-j.webp)

> 小册地址：[juejin.cn/book/722323…](https://juejin.cn/book/7223230325122400288)

可以说，零零总总有几十个 CSS 新特性得到了主流 Web 平台的支持，可以说 2023 年是 CSS 很重要的一年。这些进展使开发者们曾经认为在 Web 平台上不可能实现的功能成为现实。现在，主流的现代 Web 浏览器都支持 CSS 容器查询（[尺寸查询](https://juejin.cn/book/7223230325122400288/section/7259668032165773368)、[样式查询和状态查询](https://juejin.cn/book/7223230325122400288/section/7259316003635462201)等）、[子网格](https://juejin.cn/book/7161370789680250917/section/7160657953932967967)（`subgrid`）、[关系型选择器 :has()](https://juejin.cn/book/7223230325122400288/section/7224404685615005728) （也常被称为父选择器）、复杂的第 `n-*` 选择器，以及一系列新的[颜色空间](https://juejin.cn/book/7223230325122400288/section/7233227753909125178)和[函数](https://juejin.cn/book/7223230325122400288/section/7237288025221234744)，例如 `color()` 和 `color-mix()` 。Chrome 浏览器还支持仅用 [CSS 实现的滚动驱动动画](https://juejin.cn/book/7223230325122400288/section/7259272255786450981)，以及在 [Web 视图之间平滑过渡的视图过渡效果](https://juejin.cn/book/7223230325122400288/section/7259669097242329145)（如果你对 Web 动画感兴趣，可以移步阅读《[Web 动画之旅](https://s.juejin.cn/ds/i8T4KsX7/)》）。最重要的是，有许多新的基础特性出现，例如 CSS[图层（@layer）](https://juejin.cn/book/7223230325122400288/section/7259563116462080037)、 [嵌套和作用域](https://juejin.cn/book/7223230325122400288/section/7259668111974989882)等，可以更好的提高Web 开发者编写 CSS 的体验，甚至是改变 Web 开发者编写、维护和管理 CSS 的方式。

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/85d8d63a89ab4dafaddc0368c89ea15b~tplv-k3u1fbpfcp-j.webp)

很精彩的一年吧！看到这么多新特性，你是否有点迟疑了，CSS 有这么多新东西？甚至还有可能会令你感到困惑，这还是你认识的 CSS 吗？

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/a90f2519f5404b52b836bf2e2894b41f~tplv-k3u1fbpfcp-j.webp)

试问一下，自己认识多少，又用过多少。更重要的是这些新特性有没有真正的给你自己带来变化！

## 放弃你的迟疑

通常情况之下，人面对新鲜事物的表现因个体差异有所不同，有的人可能表现为好奇、兴奋和积极，而有的人可能表现为恐惧和抵触。同样的，Web 开发者面对 CSS 的新特性时，也可能会表现出多种反应和行为，这些反应和行为取决于他们的技术水平、项目需求、个人偏好以及对新技术的接受程度。比如，有的同学会对 CSS 新特性感到好奇、兴奋（比如我），对于这部分同学而言，他们会立即行动起来，去学习和实践这些新特性，甚至还有同学会积极参与社区建设，使这些新特性更完善。当然，也有一部分同学会表现出抗拒、保守，甚至是排斥。而且在中国社区，这部分人占多数，因为我经会听到身边小伙伴对新特性感迟疑。这些花里胡哨的东西，能用吗？兼容性好吗？等等！

在这里，我想说的是，随着时间的推移，新特性会不断进化和改进。正如当年在推广 CSS3 特性的时候，被问得最多的是“新特性能兼容 IE 吗”？

现如今，我同样会被问类似的问题：“这些新特性兼容性如何？” 同时，会有很多同学问我，如何以及在哪里可以获得这些新特性？其实，这是一件好事，意味着有更多的同学在放弃对新特性的迟疑、恐惧和排斥等。

这已经是一种改变。

事实上，当下的环境对于 Web 开发者而言是友好的，我们可以通过不同的方式获得新特性的版本发布信息、兼容性数据、互操作性以及 Web 平台的提供的信息。

### 版本发布

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/2984f53e8a9d4e04b64c5c31270c2ac1~tplv-k3u1fbpfcp-j.webp)

我们可以在 [Chrome](https://link.juejin.cn/?target=https%3A%2F%2Fchromestatus.com%2Froadmap)、[Safari](https://link.juejin.cn/?target=https%3A%2F%2Fdeveloper.apple.com%2Fdocumentation%2Fsafari-release-notes) 和 [Firefox](https://link.juejin.cn/?target=https%3A%2F%2Fwhattrainisitnow.com%2Fcalendar%2F) 等主流浏览器发版中获得各 Web 平台引入的新功能、错误修复等相关信息。

### 发布说明

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/71511ad9a4d04765bd3502177934b74a~tplv-k3u1fbpfcp-j.webp)

Web 平台（[Chrome](https://link.juejin.cn/?target=https%3A%2F%2Fdeveloper.chrome.com%2Fblog)、[Safari](https://link.juejin.cn/?target=https%3A%2F%2Fwebkit.org%2Fblog%2F) 和 [Firefox](https://link.juejin.cn/?target=https%3A%2F%2Fwww.mozilla.org%2Fen-US%2Ffirefox%2Freleases%2F)）每一次发布新版本都会提供相应的文档，其中包含有关新功能、改进和问题修复的详细信息。Web 开发者可以通过阅读发布说明来了解相关的信息。同样的，我们在相应的文档中也能获得 CSS 相关的信息，包括最新功能、功能改进和问题修复等信息。

### 兼容性数据

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/1bdef29b003849f79587574a09ade8c2~tplv-k3u1fbpfcp-j.webp)

Web 开发对 CSS 新特性止步的关键因素还是跨平台的兼容性。如果你想了解某个新特性的兼容性相关数据，可以通过 [Can I Use](https://link.juejin.cn/?target=https%3A%2F%2Fcaniuse.com%2F)、[Browser Compat Data](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2Fmdn%2Fbrowser-compat-data%2F) 和 [Time to Stable](https://link.juejin.cn/?target=https%3A%2F%2Ftime-to-stable.deno.dev%2F) 等平台上获取。

### 互操作性

Interop 是一项跨浏览器的努力，旨在提高 Web 的互操作性。互操作性指的是为改善 Web 技术在不同浏览器中的互操作性而进行的努力。互操作性是指确保在不同环境下（尤其是不同浏览器）使用相同的 Web 技术时，能够获得一致的行为和效果。简单地说，每种技术在所有浏览器中达到完全相同的状态。

Interop 是从 2021 年开始，现代浏览器都参与进来了，到目前已有 [Interop2021](https://link.juejin.cn/?target=https%3A%2F%2Fwpt.fyi%2Finterop-2021)、[Interop2022](https://link.juejin.cn/?target=https%3A%2F%2Fwpt.fyi%2Finterop-2022) 和 [Interop2023](https://link.juejin.cn/?target=https%3A%2F%2Fwpt.fyi%2Finterop-2023)：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/79f02fcbb28b45ffb23845501e8038ec~tplv-k3u1fbpfcp-j.webp)

从上图中，你就能发现 2023 年各 Web 平台对 CSS 付出的努力，这也是为什么 2023 年会有这么多 CSS 新特性得到主流 Web 浏览器的支持。

### 平台新闻

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/067427777f354c6dac2d083a410f6a20~tplv-k3u1fbpfcp-j.webp)

在 [web.dev 的博客中](https://link.juejin.cn/?target=https%3A%2F%2Fweb.dev%2Fblog)，你将获得每个月关于 Web 平台的最新消息。这可能包括有关Web 技术的更新、改进或变化的信息：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/d2f57964044f4e81b5f30a3b55f6b8ea~tplv-k3u1fbpfcp-j.webp)

正如上图所示，它陈述了 2023 年 12 月份 Web 平台上的新功能。

### Baseline

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/05f6c4ccd13a426aa4aa2d2b45b11655~tplv-k3u1fbpfcp-j.webp)

在 2023年 Google I/O 大会上推出了[基准](https://link.juejin.cn/?target=https%3A%2F%2Fweb.dev%2Fbaseline%3Fhl%3Dzh-cn)，旨在明确说明网络平台功能是否可供使用。[Baseline 的原始定义](https://link.juejin.cn/?target=https%3A%2F%2Fweb.dev%2Fblog%2Fbaseline-definition-update)是，当所有主流浏览器（Chrome、Edge、Firefox 和 Safari）的现行版本和以往版本均支持这些功能时，这些功能已纳入 Baseline。

Baseline 即将登陆 [caniuse.com](https://link.juejin.cn/?target=https%3A%2F%2Fcaniuse.com%2F)！这篇博文将介绍这项集成，并探索 2023 年 Baseline 中包含的一些功能。根据[基准的新定义](https://link.juejin.cn/?target=https%3A%2F%2Fweb.dev%2Fblog%2Fbaseline-definition-update%3Fhl%3Dzh-cn)，功能生命周期分为两个阶段。第一个选项是_新推出_，然后在 30 个月后_全面推出_。如果某个功能在以下浏览器中可互操作，便会成为 Baseline 新提供的功能的一部分：

		Safari（macOS 和 iOS）
	

		Firefox（桌面版和 Android 版）
	
		Chrome（桌面版和 Android 版）
	
		Edge（桌面设备）
	

以后大家在 [caniuse.com](https://link.juejin.cn/?target=https%3A%2F%2Fcaniuse.com%2F) 查看兼容数据时，你会看到一个标志，告知你相应功能是否已在 Baseline 中广泛提供。换句话说，如果你看到这个标志，你就可以大胆的使用，不用再担心跨浏览器的兼容性问题。这也就解决你对 CSS 新特性最大的疑惑——兼不兼容：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/0fdbd8e4b74c4df4906b1e681c22dcab~tplv-k3u1fbpfcp-j.webp)

通过上面所述这些资源，你将获得 Web 平台的第一手信息，也你将获得 CSS 相关的最新信息。如果你对 CSS 感兴趣，或者说对 Web 平台相关技术感兴趣，那么请订阅它们，这样能确保你时刻获得跨平台的最新信息。有助于掌握更多的技能。

请留意接下来所介绍的 CSS 特性标题前的表情符，该表情符表示的是新 Baseline 徽章！具体详细性请猛击[此处](https://link.juejin.cn/?target=https%3A%2F%2Fweb.dev%2Fblog%2Fbaseline-definition-update%3Fhl%3Dzh-cn)：

		：新增主要浏览器的所有稳定版 （放心使用）
	

		️：主要浏览器只支持部分功能（还得等一等）
	

## 架构基础

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/ea983ea88b7b474fb3107d7a06b78a1b~tplv-k3u1fbpfcp-j.webp)

让我们从 CSS 的核心功能开始。这些是对你如何编写和组织 CSS 具有基础性作用的特性，这些基础性特性解决了 CSS 中一直令 Web 开发者感到头痛的问题。可以说，这些特性将直接改变你编写、管理和维护 CSS 代码的姿势。

### 级联层

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/2ecd7cf13cfc4e5ba196f04e2cc2dc28~tplv-k3u1fbpfcp-j.webp)

级联层是 CSS 中最为重要的一个概念，很多 Web 开发者惧怕级联层，其中原因之一就是编写的 CSS 很容易造成冲突或者被覆盖。例如：


`1ul[class] { _/* (0,1,1) */_ 2    margin: 0;  3    padding: 0;  4    list-style-type: none; 5}  6 7.nav { _/* (0,1,0) */_ 8    margin: 0 40px; _/* 被 ul[class] 中的 margin 覆盖 */_ 9}`

为了决定哪个声明（CSS 样式规则）会“获胜”（从而被应用到元素上），级联提供了相应的算法。了解级联算法有助于帮助我们理解浏览器是如何解决样式规则冲突，也就是浏览器决定哪个样式规则运用到元素上。但需要知道的是，级联算法在不同的规范中有不同的描述，在 Level 5 中提供了六个不同的级别。在不考虑级联层的情况下，其标准如下：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/8bd8daa7acbc40e1b9dbe9d4555162d0~tplv-k3u1fbpfcp-j.webp)

如上面示例，我们根据该标准需要提高 `.nav` 权重：


`1ul[class] { _/* (0,1,1) */_ 2    margin: 0;  3    padding: 0;  4    list-style-type: none; 5}  6 7ul.nav { _/* (0,1,1) */_ 8    margin: 0 40px; 9}`

熟悉 CSS 的同学，应该知道这些标准的优先级从高到低排列，并且一个接一个地检查，直到确定一个获取的声明。如果在较高的标准上不能确定哪一个属性声明会获胜，级联将转到下一个标准。比如下图所示：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/73071efeb04144e58d62d5df9e47ff52~tplv-k3u1fbpfcp-j.webp)

为了解决诸如此类的问题（级联与权重），CSS 新增了一个级联层的规则，即 `@layer` 。

简单地说： **级联层提供了一种结构化的方式来组织和平衡单一来源中的 CSS 规则，最终决定谁获胜**！。

由于 CSS 的级联层在 CSS 级联中有着独特的地位，使用它有一些好处，使开发者对级联有更多的控制。CSS 的级联层一般位于 “Style 属性”（Style Attribute）和 CSS 选择器权重（Specificity）之间，即：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/3e64ef3fd906423dae1c96e3f80bf98b~tplv-k3u1fbpfcp-j.webp)

有了 `@layer` 之后，我们可以像下面这样改造前面所展示的代码：


`1@layer reset, components; 2 3@layer reset { 4    ul[class] { 5        margin: 0;  6        padding: 0;  7        list-style-type: none; 8    }  9} 10 11@layer components { 12    .nav { 13        margin: 0 40px; 14    } 15}`

我使用下图来阐述有级联层 `@layer` 前后，CSS 级联的差异：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/5158e765f0b449ca8903edda2b9d13df~tplv-k3u1fbpfcp-j.webp)

带来的直接变化是权重计算规则变了：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/85a728069e784afeaa58fc7d06bd11a4~tplv-k3u1fbpfcp-j.webp)

有了 CSS 级联层 `@layer` 特性之后，你可以抛弃以前的一些 CSS 方法论（例如 ITCSS），因为 `@layer` 能更好的帮助你管理 CSS 的级联。

简单地说，级联层 `@layer` 是 CSS 的一个新特性，它影响着样式规则的应用和优先级。以下是级联层的一些关键细节：

		添加到级联层： 可以通过 `@layer` 规则将样式添加到指定的级联层中。这使得开发者能够更有序地组织样式。
	

		匿名级联层： 如果未使用 `@layer` 规则，样式将被放入默认的匿名级联层。这样可以确保未指定级联层的样式不会影响到指定级联层的样式。
	
		预定义级联层顺序： 级联层可以预定义一个顺序，确保在样式规则中未明确指定级联层的情况下，样式按照默认的预定义级联层顺序应用。
	
		加载外部 CSS 文件到级联层： 可以通过 `@layer` 规则加载外部 CSS 文件到指定的级联层中，这样可以更灵活地组织和加载样式。
	
		无级联层样式： 可以使用 `@layer unlayered` 规则将样式添加到无级联层的样式层，这样的样式在默认情况下不会被任何级联层继承。
	
		级联层嵌套： 可以将一个级联层嵌套在另一个级联层中，以创建更复杂的样式层次结构。
	
		回滚级联层： 可以通过 `@layer` 规则回滚到之前的级联层状态，以便撤销某些样式的更改。
	

级联层为开发者提供了更精细的样式管理和组织的能力，使得在大型项目中更容易维护和扩展样式。

> 有关于 CSS 级联层 `@layer` 特性更详细的介绍，请移步阅读《[现代 CSS](https://s.juejin.cn/ds/i8wsdWCn/)》中的《[CSS 分层：@layer](https://juejin.cn/book/7223230325122400288/section/7259563116462080037) 》课程！

### 嵌套

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/154c46e66b2144b597a0ce8580456afd~tplv-k3u1fbpfcp-j.webp)

通常情况之下，Web 开发者如果不使用 CSS 处理器，例如 Sass（或 SCSS）、LESS 和 Stylus 等，每个 CSS 选择器都需要显式声明，彼此之间分开。例如：


`1table.colortable td { 2    text-align: center; 3}  4 5table.colortable td .c { 6    text-transform: uppercase; 7} 8  9table.colortable td:first-child, 10table.colortable td:first-child + td { 11    border: 1px solid black; 12} 13 14table.colortable th { 15    text-align: center; 16    background: black; 17    color: white; 18}` 

这将使得样式代码重复、冗余和分散。正因此，很多 Web 开发者会基于 CSS 处理器特性上，使用嵌套的方式来编写 CSS 的选择器。例如，上面的代码用 SCSS 的嵌套语法编写的话，会像下面这样：

`1table.colortable { 2    td { 3        text-align: center; 4        .c { 5            text-transform: uppercase; 6        } 7        &:first-child { 8            border: 1px solid black; 9            + td { 10                border: 1px solid black; 11            } 12        } 13    } 14    th { 15        text-align: center; 16        background: black; 17        color: white; 18    } 19}`

现在，CSS 也具备像 SCSS 相似的嵌套特性，可以将相关样式规则分组到选择器中，从而继续创建选择器。


`1table.colortable { 2    & td { 3        text-align: center; 4        .c { 5            text-transform: uppercase; 6        } 7        &:first-child, 8        &:first-child + td { 9            border: 1px solid black; 10        } 11    } 12    & th {  13        text-align: center; 14        background: black; 15        color: white; 16    }  17}` 

嵌套可以减少样式表的大小、减少重复选择器的开销，并集中组件样式。该语法最初发布时存在一个限制：“**CSS 的任何选择器都可以嵌套到另一个选择器中，但它必须以** **`&`** **、** **`.`** **（类名）、** **`#`** **（ID）、** **`@`** **（** **`@`** **规则）、** **`:`** **、** **`::`** **、** **`*`** **、** **`+`** **、** **`~`** **、** **`>`** **或** **`[`** **符号开头。** ” 这些符号是一些识别符号，它会向解析器发出信号，表示它正在使用嵌套样式。后来，通过嵌套宽松的语法更新，该限制已被解决，例如不需要在元素选择器之前添加 `&` 识别符：


`1table.colortable { 2    td { 3        text-align: center; 4        .c { 5            text-transform: uppercase; 6        } 7        &:first-child, 8        &:first-child + td { 9            border: 1px solid black; 10        } 11    } 12    th {  13        text-align: center; 14        background: black; 15        color: white; 16    }  17}`

同样的，它也可以和 `@` 规则相互嵌套，例如：


`1h1 { 2    font-size: 2em; 3     4    @media (width >= 40em) { 5        & { 6            font-size: 4em; 7        } 8    } 9} 10 11_/* 宽松语法 */_ 12 13h1 { 14    font-size: 2em; 15     16    @media (width >= 40em) {   17        font-size: 4em; 18    } 19}`

> 有关于 CSS 嵌套特性更详细的介绍，请移步阅读《[现代 CSS](https://s.juejin.cn/ds/i8wsdWCn/)》中的《[CSS 的嵌套和作用域： & 和 @scope](https://juejin.cn/book/7223230325122400288/section/7259668111974989882) 》课程！

### ️ 作用域

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/c288c07767524fe78231774e3edd6ac9~tplv-k3u1fbpfcp-j.webp)

众所周知，CSS 语言和其他程序语言不同，它是没有作用域的概念。通常情况之下，开发者需要通过 DOM 结构和选择器来达到类似作用域的功能。这使得 Web 开发者在编写选择器时，可能会发现自己在两个世界之间交替。一方面，Web 开发者需要明确具体选择哪些元素；另一方面，Web 开发者希望选择器保持晚于替换，而不是与 DOM 结构紧密耦合。这也是 [tailwindcss](https://link.juejin.cn/?target=https%3A%2F%2Ftailwindcss.com%2F) 备受欢迎的原因之一。

为此，W3C 的 CSS 工作小组为 CSS 新增了作用域 `@scope` 特性，该特性首先得到了 Chrome （118版本）的支持。`@scope` 是一个 `@` 规则，它主要有两个卖点：**基于接近度的样式**和**为选择器设置下限**。换句话说，作用域给 CSS 带来了两个关键的东西：

		一组样式可以根据在 DOM 中的接近程度覆盖另一组样式
	
		更多地控制选择器针对哪些元素（即更好地操作 CSS 的级联）
	

这意味着，`@scope` 规则可以让你将选择器的范围限定为文档的特定子树。借助作用域样式，你可以非常具体地选择元素，而无需编写过于具体的选择器或将它们与 DOM 结构紧密耦合。

`1_/* 根作用域 */_  2 3@scope (.card) { 4    img { 5        border-color: green; 6    } 7}`

限定了作用域的样式规则 `img { … }` 实际上只能选择在所匹配 `.card` 元素[范围内](https://link.juejin.cn/?target=https%3A%2F%2Fdrafts.csswg.org%2Fcss-cascade-6%2F%23in-scope)的 `<img>` 元素。如需阻止卡片内容区域 (`.card__content`) 内的 `<img>` 元素处于选中状态，你可以使用更具体的 `img` 选择器。另一种方法是利用 `@scope` at 规则这一事实，也接受用于确定下限的_范围限制_。


`1@scope (.card) to (.card__content) { 2    img { 3        border-color: green; 4    } 5}`

此限定了范围的样式规则仅定位到祖先树中位于 `.card` 和 `.card__content` 元素之间的 `<img>` 元素。这种包含上下边界的范围通常称为“圆环图范围”。

下面这个案例中，由于应用了范围限制，轮播图组件中的 `<img>` 元素不匹配：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/a3b140e479f548d28130507ecc212dc8~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/web-dot-dev…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fweb-dot-dev%2Fpen%2FYzBLdjG)

在 [CSS 级联](https://juejin.cn/book/7223230325122400288/section/7259563116462080037)内，`@scope` 还添加了一个新条件：**确定邻近区域**。该步骤在特异性之后，但出现在呈现顺序之前。

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/f02ef869493f4a8d91ece357a805a3d9~tplv-k3u1fbpfcp-j.webp)

按照[规范](https://link.juejin.cn/?target=https%3A%2F%2Fdrafts.csswg.org%2Fcss-cascade-6%2F%23cascade-proximity)：“比较出现在具有不同范围根的样式规则中的声明时，范围根和限定范围的样式规则主题之间具有最少的代数或同级元素跃点的声明胜出”。

> 有关于 CSS 嵌套特性更详细的介绍，请移步阅读《[现代 CSS](https://s.juejin.cn/ds/i8wsdWCn/)》中的《[CSS 的嵌套和作用域： & 和 @scope](https://juejin.cn/book/7223230325122400288/section/7259668111974989882) 》课程，或者请参阅《[如何使用 @scope 限制选择器的覆盖面](https://link.juejin.cn/?target=https%3A%2F%2Fdeveloper.chrome.com%2Farticles%2Fat-scope%2F%3Fhl%3Dzh-cn)》和 @Miriam Suzanne 的《[CSS @scope](https://link.juejin.cn/?target=https%3A%2F%2F12daysofweb.dev%2F2023%2Fcss-scope%2F)》。

### 选择器 :is() 和 :where()

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/d7ada281316442c594f700d9da14d5bc~tplv-k3u1fbpfcp-j.webp)

`:is()` 和 `:where()` 是两个伪类选择器，可以用于选择多个简单选择器的集合，并将它们作为一个整体来进行选择，以简化和优化选择器的编写。

		`:is()` 函数接受一个包含多个简单选择器的列表，它返回一个与其中任何一个简单选择器匹配的元素，类似于数组中的 `||`（逻辑或）。
	
		`:where()` 函数也接受一个包含多个简单选择器的列表，将选择器中的元素组合在一起，使其更易读、易用。
	

`:is()` 和 `:where()` 选择器属于宽容型选择器，使用 `:is()` 或 `:where()` 时，如果一个选择器无法解析，整个选择器列表不会被视为无效，而是会忽略不正确或不支持的选择器，并使用其他的选择器。另外，它们的使用方式基本相似，唯一的差别就是 \*\*\*\***`:where()`** **选择器权重总是为** **`0`** **，而** **`:is()`** **选择器的权重计数等同于选择器列表中最高权重的值**。

正因为 `:where()` 和 `:is()` 选择器可以用来改变选择器权重，因此，可以使用它们来做为级联层的一种简单替代方案。比如，你正在创建一个框架或者一个库，那么可以使用 `:where()` 伪类函数，将框架或库中的选择器权重降低至 `0` 。这样做的好处是，使用你的框架或库的 Web 开发者，无需处理选择器权重的问题，它可以很轻易的覆盖你框架或库中的样式规则。

简单地说，`:is()` 和 `:where()` 可以帮助我们更好地管理 CSS 选择器权重。最为有效的使用方式是：

		在构建 CSS 框架或库的时候，使用 `:where()` 来管理所有选择器的权重，将选择器权重降至为 `0`
	
		在使用框或库的时候，可以使用 `:is()` 来提高选择器权重，在不改变 HTML 代码的情况之下，可以将选择器权重提高到最高级别
	

考虑到 `:is()` 和 `:where()` 之间的差异，使用哪个选择器，最终还是取决于你的具体需求。

> 有关于 CSS 嵌套特性更详细的介绍，请移步阅读《[现代 CSS](https://s.juejin.cn/ds/i8wsdWCn/)》中的《[CSS 选择器：:where() vs. :is()](https://juejin.cn/book/7223230325122400288/section/7226251495069450278) 》课程！

### 选择器 :has()

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/c1eccbe14ad84bdba1ac5aad7811cfbd~tplv-k3u1fbpfcp-j.webp)

> CSS 的 `:has()` 选择器被称为 CSS 的父选择器！它和 CSS 的容器查询特性一样，一直以来是 Web 开发者最想要的 CSS 功能。

就我个人而言，CSS 的 `:has()` 是最接近 `if ... else ...` 功能的。它与 HTML 的 DOM 关系紧密相连，这也是它被称之为是关系型选择器的主要原因。比如下面这个示例，你正在寻找后代元素的存在，但应用的样式将是父元素。


`1_<!-- Case ① -->_ 2<figure>  3    <figcaption>CSS Pseudo-Class Specification</figcaption>  4    <img src="https://picsum.photos/1240/?random=11" alt="">  5</figure>  6 7_<!-- Case ② -->_ 8<figure>  9    <div class="media">  10        <img src="https://picsum.photos/1240/?random=12" alt="">  11    </div>  12    <figcaption>CSS Pseudo-Class Specification</figcaption>  13</figure>  14 15_<!-- Case ③ -->_ 16<figure>  17    <img src="https://picsum.photos/1240/?random=13" alt="">  18    <figcaption>CSS Pseudo-Class Specification</figcaption>  19</figure>`

这三个 Case 对应的 DOM 树如下图所示：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/043f48d987e241549e9025bf68f3c9fd~tplv-k3u1fbpfcp-j.webp)

添加下面这样一段 CSS 代码：


`1_/* 匹配包含<figcaption>后代元素的<figure>元素 */_  2figure:has(figcaption) {  3    background-color: #3f51b5;  4}` 

`figure:has(figcaption)` 将能匹配所有 `figure` ，因为 `figure` 都包含了 `figcaption` 元素：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/e4298468056643dc9b2338481a1991a9~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/airen/full/…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fairen%2Ffull%2FjOeMapz)

上面你所看到的只是 `:has()` 最简单地使用，它可以帮助你做更为复杂的事情，甚至是一些带交互行为的操作。比如下面这个示例，使用 `:has()` 选择器和状态选择器，可以实现一个纯 CSS 制作的评分组件（StarRating）：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/e9ac5d0b26dc420ab3e4f74dfe0786b6~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/airen/full/…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fairen%2Ffull%2FpoxeoeE)

也正因如此，我在《[防御式 CSS 精讲](https://juejin.cn/book/7199571709102391328?utm_source=profile_book)》中，将 `:has() 纳入到条件 CSS 的范畴`，因为它在很多时候，能根据相关的动态条件，允许你使用不同的 CSS。

`:has()` 选择器是强大的，它除了能让我们不使用 JavaScript 脚本实现一些具有挑战性的 GUI 之外（比如上面这个示例），它还有很多其他的功能，比如 [@wesbos](https://link.juejin.cn/?target=https%3A%2F%2Ftwitter.com%2Fwesbos) 前段时间在 [Twitter 分享一张图](https://link.juejin.cn/?target=https%3A%2F%2Ftwitter.com%2Fwesbos%2Fstatus%2F1737148340322652632)，介绍了 `:has()` 选择器十个小技巧：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/5fffb8c8ff3d4450bbb3748686068d13~tplv-k3u1fbpfcp-j.webp)

> 图片来源：[twitter.com/wesbos/stat…](https://link.juejin.cn/?target=https%3A%2F%2Ftwitter.com%2Fwesbos%2Fstatus%2F1737148340322652632)

有关于 `:has()` 选择器更详细的介绍，你还可以参阅：

		[CSS 父选择器：:has()](https://juejin.cn/book/7223230325122400288/section/7224404685615005728)
	
		[CSS 选择器：:has() 能解决哪些问题](https://juejin.cn/book/7223230325122400288/section/7224404685799555111)
	
		[CSS 选择器：:has() 和 :not() 的组合](https://juejin.cn/book/7223230325122400288/section/7226251495276609569)
	

### 复杂的第 n-\* 选择

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/0ef2a472fb594a4bb0a6db19770af18d~tplv-k3u1fbpfcp-j.webp)

[CSS 选择器级别 4](https://link.juejin.cn/?target=https%3A%2F%2Fwww.w3.org%2FTR%2Fselectors-4%2F) 中的新功能是可以选择将选择器列表传递到 `:nth-child()` 和 `:nth-last-child()`。


`1:nth-child(An+B [of S]?) 2:nth-last-child(An+B [of S]?)`

指定 `of S` 后，`An+B` 逻辑仅应用于与给定选择器列表 `S` 匹配的元素。这实际上意味着，你可以在 `An+B` 执行操作之前预先过滤子项。

我们借助 `:nth-child()` 伪类选择器，可以按索引选择 DOM 中的元素。你可以使用 `An+B 微语法`精确控制要选择哪些元素。

默认情况下，`:nth-*()` 伪代码会考虑所有子元素。从 Chrome 111 开始，你可以选择将选择器列表传递到 `:nth-child()` 和 `:nth-last-child()`。这样一来，就可以在 `An+B` 执行操作之前预先过滤子项列表。

在下面的演示中，通过使用 `of .small` 对小玩偶进行预过滤，`3n+1` 逻辑仅应用于它们。使用下拉菜单可动态更改所使用的选择器。

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/c376d556270147449a94141be1ba4e22~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/web-dot-dev…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fweb-dot-dev%2Ffull%2FYzBLdLW)

更有意思的是，我们可以使用 `:has()` 、`:not()` 、`~` 和 `+` 组合在一起模拟 `:nth-child(An+B [of S]?)` 和 `:nth-last-child(An+B [of S]?)` 选择器，甚至是 CSS 中不存在的选择器：

		**`:first-in-ElementGroups-of-class(.)`** \*\*\*\*，即选中元素组（`ElementGroups`）中第一个元素（类名为 `.`），对应的选择器为 `.:not(:has(+ .))` 。
	
		**`:last-in-ElementGroups-of-class(.)`** \*\*\*\*，即选中元素组（`ElementGroups`）中最后一个元素（类名为 `.`），对应的选择器为 `.:not(:has(+ .))` 。
	
		**`:single-in-ElementGroups-of-class(.)`** ，即选中元素组（`ElementGroups`）中仅有的一个元素（类名为 `.`），对应的选择器为 `.:not(. + .):not(:has(+ .))` 。
	
		**`:nth-in-ElementGroups-of-class(.)`** \*\*\*\*，即选中元素组（`ElementGroups`）中的第 `n` 个元素（类名为 `.`）。比如 `.:not(. + .) + .` 选择元素组中第 `2` 个元素（类名为 `.`）；`.:not(. + .) + . + .` 选择元素组中第 `3` 个元素（类名为 `.`）。
	
		**`:nth-last-in-island-of-class(.special)`** ，即选中元素组（`ElementGroups`）中的倒数第 `n` 个元素（类名为 `.`）。比如 `.:not(:has(+ . + .)):has(+ .)` 选中元素组中倒数第 `2` 个元素（类名为 `.`），`.:not(:has(+ . + . + .)):has(+ . + .)` 选中元素组中倒数第 `3` 个元素（类名为 `.`）。
	

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/8bd1ae41d78f4071a8e6727be24016ab~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/airen/full/…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fairen%2Ffull%2FrNqmGrN)

### CSS 三角函数

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/f9385810036e4837889b589181adc96c~tplv-k3u1fbpfcp-j.webp)

在 W3C 规范的 [CSS 值和单位模块 Level 4](https://link.juejin.cn/?target=https%3A%2F%2Fwww.w3.org%2FTR%2Fcss-values-4%2F) （CSS Values and Units Module Level 4）为 Web 开发者提供了[数学表达式](https://link.juejin.cn/?target=https%3A%2F%2Fwww.w3.org%2FTR%2Fcss-values-4%2F%23math)相关的能力。除了我们所熟悉的 `calc()` 函数和 [CSS 比较函数](https://juejin.cn/book/7223230325122400288/section/7241401565653762108)（比如 `min()` 、`max()` 和 `clamp()`）之外，还有 [CSS 的三角函数](https://link.juejin.cn/?target=https%3A%2F%2Fwww.w3.org%2FTR%2Fcss-values-4%2F%23trig-funcs)，比如 `sin()` 、`cos()` 、`tan()` 、 `asin()` 、 `acos()` 、 `atan()` 和 `atan2()` 等。

现在，使用 CSS 的三角函数，你可以更轻松地在以一点为中心的圆圈上布置元素：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/b8805fd96b8f47b19e5997bc4440c9c2~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/web-dot-dev…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fweb-dot-dev%2Ffull%2FpoGVqLO)

[如果你是一名动画爱好者或者说平时经常有开发动画的需求](https://s.juejin.cn/ds/i8K8poEy/)，那么 CSS 三角函数将是你最好的助手。动画开发过程中，你可以这样来使用 CSS 的三角函数：

		`sin()` 函数可用于改变元素尺寸或控制动画时长；
	
		`cos()` 函数可用于保持旋转元素的尺寸不变；
	
		`tan()` 函数可用于绘制平行四边形；
	
		`asin()` 、`acos()` 、`atan()` 和 `atan2()` 函数可用于旋转元素。
	

除此之外，三角函数在动画中有多种应用和作用，以下是一些常见的例子：

		**平滑运动和缓动效果**： 通过使用三角函数，特别是正弦（`sin()`）和余弦（`cos()`）函数，可以实现元素的平滑运动和缓动效果。这有助于使动画看起来更自然，避免了突然的加速和减速。
	
		**周期性动画**： 正弦（`sin()`）和余弦（`cos()`）函数是周期性的，因此它们经常用于创建具有循环或重复动作的动画效果。例如，通过调整正弦（`sin()`）函数的参数，可以创建水波纹或震荡效果。
	
		**旋转动画**： 三角函数的旋转性质使其成为创建对象旋转动画的理想选择。通过在正弦（`sin()`）和余弦（`cos()`）函数中使用时间变量，可以实现平滑的旋转效果。
	
		**路径动画**： 三角函数的周期性和平滑性使其适用于定义对象沿着复杂路径运动的动画。通过适当调整三角函数的参数，可以创建各种路径动画。
	
		**振荡效果**： 通过使用正弦（`sin()`）函数，可以模拟振荡效果，例如摆动或弹簧的弹性动画。
	
		**相位和频率调整**： 调整三角函数的相位和频率可以改变动画的速度和周期，从而提供更多的创造性控制。
	

这些只是三角函数在动画中的一些常见应用，创意的设计师和开发者可以发挥出更多的潜力，创造出丰富多彩且引人入胜的动画效果。例如下面这个摩天轮旋转动效，就应用了 CSS 的三角函数：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/f70eb29d29b346bb8bd71809dbd90f6d~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/airen/full/…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fairen%2Ffull%2FJjxzWgW)

你可以从《[CSS 的三角函数](https://juejin.cn/book/7223230325122400288/section/7242216512176521277)》和 《[数学的魔法：探索数学在动画中的应用](https://juejin.cn/book/7288940354408022074/section/7307213432616648745)》两节课中获得 CSS 三角函数更多的信息！

### 子网格 subgrid

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/9f971cfceec64bc79aab8df0e0565e33~tplv-k3u1fbpfcp-j.webp)

借助 CSS 子网格 `subgrid` ，你可以创建更复杂的网格布局，并在子布局之间实现更好的对齐。

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/e72c605bbbf54c0a9f658e6190530e5c~tplv-k3u1fbpfcp-j.webp)

它允许另一个网格内的网格将外部网格的行和列作为自己的行和列，方法是使用 `subgrid` 作为网格行或列的值。

简单地说，在一个网格项目上显式设置 `display` 的值为 `grid` 或 `inline-grid` ，或者继承其父网格容器的 `display` 值，就意味着该网格项目是一个独立的网格格式化上下文。同时，子网格的 `grid-template-columns` 和（或）`grid-template-rows` 显式设置值为 `subgrid` 时，就意味着子网格的内容参与其父网格的格式化上下文，而不会建立一个新的网格格式化上下文。

网格布局中的子网格是非常有用的，它将为我们提供更多的方法来实现 CSS 网格之前不可能实现的功能。`subgrid` 非常适合用来根据彼此的动态内容对齐同级，借助 `subgrid`，可以调整布局以适应内容。

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/1b5690f1ba934f8184178a01cbcddfad~tplv-k3u1fbpfcp-j.webp)

> 如果你对子网格布局特性感兴趣，可以移步阅读《[现代 Web 布局](https://s.juejin.cn/ds/i8KNNR7j/)》中的《[网格布局中的子网格和嵌套网格](https://juejin.cn/book/7161370789680250917/section/7160657953932967967)》！

## 排版

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/c91d7728b40447dc8f63d489d2d462b7~tplv-k3u1fbpfcp-j.webp)

一直以来，Web 上的排版都是非常复杂的，所涉及到的知识也很多。在刚刚已过去的 2023 年，Web 排版取得了一些重要的更新。例如，你可以使用 `text-wrap 属性实现排版布局调整`，你可以使用 `initial-letter 实现首字下沉的效果`，你甚至还可以在 Web 上使用[可变字体](https://juejin.cn/book/7223230325122400288/section/7246384512219742266)和[彩色字体](https://juejin.cn/book/7223230325122400288/section/7247046282135470139)，为用户提供更好的阅读体验。

### ️ 首字下沉

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/58967303a24547588c8c8024379ef8be~tplv-k3u1fbpfcp-j.webp)

首字下沉最早出现在印刷媒体上，例如报纸、杂志、小说、教科书等。它可以为章节或段落的第一个字母增添一些时尚感。这些下沉字母能够吸引读者的注意力，并且还可以使用非常华丽的字体，因为它只会对一串文字中的一个字母进行处理，不会影响到文本的可读性。

[CSS 内联布局模块 Level 3](https://link.juejin.cn/?target=https%3A%2F%2Fwww.w3.org%2FTR%2Fcss-inline-3%2F)（CSS Inline Layout Module Level 3）提供的 `initial-letter 属性`允许你更精细化的控制首字母下沉的样式。它可以指定下沉首字母、凹陷首字母和凸起首字母的大小和下沉行数。


`1p::first-letter { 2    initial-letter: 3 2; 3}`

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/cbb5501f5f5f4510991d00649c942f23~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/web-dot-dev…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fweb-dot-dev%2Ffull%2FXWOKGaL)

`initial-letter` 是一个小而美的 CSS 特性，可用于为首字母的放置位置设置样式。

> 有关于 CSS 首字母下沉 `initial-letter` 特性更详细的介绍，请移步阅读《[现代 CSS](https://s.juejin.cn/ds/i8wsdWCn/)》中的《[首字母下沉：initial-letter](https://juejin.cn/book/7223230325122400288/section/7246991031319658557)》课程！

### ️ 均衡和美观

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/aa8f97f0a08c4578a5d0fe9fa0ab5c39~tplv-k3u1fbpfcp-j.webp)

作为开发者，你不知道标题或段落的最终大小、字体大小，甚至是语言。有效且美观处理文本换行所需的所有变量均在浏览器中提供。由于浏览器了解所有因素（例如字体大小、语言和分配区域），因此非常适合用于处理高级、优质文本布局。

这就需要我们采用两种新的文本换行技术，一种称为 `balance`，另一种称为 `pretty`。`balance` 值旨在创建一个和谐的文本块，而 `pretty` 旨在防止孤立字符并确保健康的断字。传统上，这两项任务都是手动完成的，将这项工作交给浏览器，让它支持任何翻译的语言，真是太棒了。

`text-wrap: balance;` 会对行数有一个限制，但这取决于文本宽度下有多少行。使用 `text-wrap: balance;` 时，由于浏览器对文本包装的行数有限制，因此应该仅用于标题和副标题。将其应用于大段文本将没有效果，并且会带来性能成本，因为浏览器尽管不会应用任何内容，但仍在尝试计算最佳平衡。

文本排版时，你需要在平衡和美观做抉择。对于标题和副标题，使用 `text-wrap: balance;`。对于文本段落，使用 `text-wrap: pretty;` 以消除最后一行的孤立单词。这些特性是渐进增强的好候选项。如果某人不在支持的浏览器中，它不会对体验产生负面影响，但对于在支持的浏览器中的页面视觉平衡会有所提升。

> 有关于 CSS `text-wrap` 特性更详细的介绍，请移步阅读《[现代 CSS](https://s.juejin.cn/ds/i8wsdWCn/)》中的《[经典排版技术：使用 text-wrap: balance 实现文本平衡换行](https://juejin.cn/book/7223230325122400288/section/7249196160626196515)》课程，在这节课中还涵盖了 CSS 中各种断词和换行的排版技术！

注意，这里仅向大家介绍了 `initial-letter` 和 `text-wrap` 两个排版特性，其实在 2023 年还有其他一些排版方面的特性得到 Web 平台的支持。例如：

		[F-mods：可用于 @font-face 的新特性](https://juejin.cn/book/7223230325122400288/section/7243643072888700985)
	
		[CSS 的 text-box-trim 和 text-box-edge 给排版带来的变化](https://juejin.cn/book/7223230325122400288/section/7244118525081485351)
	
		[Web 上的可变字体](https://juejin.cn/book/7223230325122400288/section/7246384512219742266)
	
		[Web 上的彩色字体](https://juejin.cn/book/7223230325122400288/section/7247046282135470139)
	

## 颜色

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/f9763fbaa9454c0f9fc66895f51d70f6~tplv-k3u1fbpfcp-j.webp)

2023年是 Web 平台的色彩之年。通过新的颜色空间和函数，可以实现动态颜色主题，你可以创建丰富、鲜艳的主题，而且还可以进行定制！

### 高清色彩空间

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/6d85a25edfbb4e45b3efba49fa98907c~tplv-k3u1fbpfcp-j.webp)

> URL：[www.saji8k.com/displays/co…](https://link.juejin.cn/?target=https%3A%2F%2Fwww.saji8k.com%2Fdisplays%2Fcolor-space%2F)

颜色与 Web 的问题在于，**CSS 并不支持高清晰度的准备工作**。CSS 在 1996 年引入 Web 时，大多数计算机显示器都非常糟糕，大多不是高清的。无论是使用 RGB 、HSL 或 HEX （十六进制）定义的颜色，都是在 sRGB 色域内，仅适用于当时的显示器。

现在，大多数新设备都具备广色域显示能力，比如使用 Display P3 色域，甚至还有像 Rec.2020 更大的色域。在2023年，我们拥有了新的颜色、更多的颜色、新的颜色空间、颜色函数和新的功能。

CSS 和颜色现在可以做到：

		检查用户屏幕硬件是否支持广色域 HDR颜色
	
		检查用户的浏览器是否理解像OKLCH 或 Display P3 这样的颜色语法
	
		在 OKLAB、OKLCH、HWB、Display P3、Rec.2020、XYZ 等颜色空间中指定 HDR 颜色
	
		创建带有 HDR 颜色的渐变
	
		在替代颜色空间中插值渐变
	
		使用 `color-mix()` 混合颜色
	
		使用相对颜色语法创建颜色变体
	

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/2ca8f2b1ba8441feadc20dfa9978fc0b~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/web-dot-dev…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fweb-dot-dev%2Ffull%2FyLZzmGM)

CSS 颜色将会在哪个颜色空间中解析颜色，主要分为 `sRGB` 和非 `sRGB` 。其中在 `sRGB` 颜色空间中解析的颜色有：

		十六进制颜色
	
		`rgb()` 和 `rgba()`
	
		`hsl()` 和 `hsla()`
	
		`hwb()`
	
		命名颜色，例如 `red` ，`black` 等
	

在非 `sRGB` 颜色空间中解析的颜色有：

		Lab 和 LCH：`lab()` 和 `lch()`
	
		OKLAB 和 OKLCH ：`oklab()` 和 `oklch()`
	
		任何颜色空间：`color()`
	

有关于这方面更详细的介绍，可以参阅：

		[现代 CSS 中的颜色格式：RGB、HSL、HWB、LAB 和 LCH](https://juejin.cn/book/7223230325122400288/section/7231515598088306720)
	
		[新的 CSS 颜色空间：为 Web 设置高清颜色](https://juejin.cn/book/7223230325122400288/section/7233227753909125178)
	
		[CSS 中的 OKLAB 和 OKLCH](https://juejin.cn/book/7223230325122400288/section/7235205520154427429)
	

### color-mix() 函数

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/8152c82c2e1149dbb00dfba8fed35b93~tplv-k3u1fbpfcp-j.webp)

混合颜色是一项经典任务，在 2023 年，CSS 也可以做到这一点。你不仅可以为颜色混合白色或黑色，还可以混合透明度，并且可以在你选择的任何颜色空间中执行所有这些操作。相对于传统的颜色混合方法（比如，简单平均值、线性加权平均值等），`color-mix()` 函数提供了更灵活的混合方式。除此之外，它可以在不同的颜色空间进行混合，这在调整颜色时更加灵活，并且可以根据需要选择合适的颜色空间进行混合。

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/b64a949345ac43108ecf9ca355217b73~tplv-k3u1fbpfcp-j.webp)

你可以把 `color-mix()` 想象成渐变中的一个时间点。在渐变中，我们可以看到从蓝色到白色的所有路段，而 `color-mix()` 只显示其中的一个步骤。当你开始考虑颜色空间并学习混合颜色空间与结果有多大差异时，事情就变得更加复杂。

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/804c76ef1d3c4981b8813f21f0c2c766~tplv-k3u1fbpfcp-j.webp)

> URL: [color-mix.style/](https://link.juejin.cn/?target=https%3A%2F%2Fcolor-mix.style%2F)

有关于 `color-mix()` 更详细的介绍，请移步阅读《[现代 CSS](https://s.juejin.cn/ds/i8wsdWCn/)》中的《[CSS 的混合颜色：color-mix()](https://juejin.cn/book/7223230325122400288/section/7237288025221234744)》课程！

### ️ 相对颜色语法

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/c4e3ccf27bda45608e22bddbe7314f62~tplv-k3u1fbpfcp-j.webp)

**[CSS 颜色模块 Level 5](https://link.juejin.cn/?target=https%3A%2F%2Fwww.w3.org%2FTR%2Fcss-color-5%2F%23relative-colors)** 为 CSS 颜色函数引入[相对颜色语法](https://link.juejin.cn/?target=https%3A%2F%2Fwww.w3.org%2FTR%2Fcss-color-5%2F%23relative-colors)，进一步增强了颜色函数功能。此语法允许你基于另一个颜色定义新颜色。你可以通过首先使用 `from` 关键字定义起始颜色，然后像往常一样在颜色函数中指定新颜色的通道来使用它。

当你提供起始颜色时，你就可以访问“通道关键字”，这些关键字允许你在颜色空间中引用每个通道。关键字取决于你使用的颜色函数。对于 `rgb()`，你将有 `r`，`g` 和 `b` 通道关键字。对于 `oklch()`，你将有 `l`，`c` 和 `h` 关键字。对于每个颜色函数，你还有一个透明通道关键字，它引用起始颜色的 Alpha 通道。例如：


`1:root { 2    --theme-primary: #8832CC; 3} 4.bg-primary-100 { 5    background-color: hsl(from var(--theme-primary) h s 90%); 6} 7 8.bg-primary-200 { 9    background-color: hsl(from var(--theme-primary) h s 80%); 10} 11 12.bg-primary-300 { 13    background-color: hsl(from var(--theme-primary) h s 70%); 14} 15 16.bg-primary-400 { 17    background-color: hsl(from var(--theme-primary) h s 60%); 18}`

拿其中的 `hsl(from var(--theme-primary) h s 30%)` 为例吧：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/161723cec062400e94f379cf09c0966e~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/airen/full/…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fairen%2Ffull%2FRweBMeY)

相对颜色语法 (RCS) 是对 `color-mix()` 的补充，用于创建颜色变体。它比 `color-mix()` 更强大，但同时也是不同的颜色处理策略。`color-mix()` 可能会混入白色来调亮颜色，通过 RCS 可以精确访问亮度通道，并能够在通道上使用 `calc()`，以编程方式降低或提高亮度。

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/509a591142be4eef88c07bc1a83d1524~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/web-dot-dev…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fweb-dot-dev%2Ffull%2FYzBrmdB)

RCS 可让你对颜色进行相对和绝对处理。相对变化是指采用当前的饱和度或亮度值，并使用 `calc()` 进行修改。绝对变化是指将渠道值替换为全新的值，例如将不透明度设置为 `50%`。此语法可为时间变体等提供有意义的主题设置工具。

> 有关于相对颜色语法（RCS）更详细的介绍，请移步阅读《[现代 CSS](https://s.juejin.cn/ds/i8wsdWCn/)》中的《[现代 CSS 中的颜色格式：RGB、HSL、HWB、LAB 和 LCH](https://juejin.cn/book/7223230325122400288/section/7231515598088306720)》课程中的[相对颜色语法](https://juejin.cn/book/7223230325122400288/section/7231515598088306720#heading-14)！

除此之外，你还可以使用 [CSS 的 accent-color 和 color-scheme 来定制 Web 控件的 UI 颜色](https://juejin.cn/book/7223230325122400288/section/7238477651873103927)，以及使用 `color-contrast() 函数`设置颜色的对比度，提高用户体验！

### ️ 响应浅色或深色模式的 light-dark() 函数

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/101143fdec6f45ad89291bf71240fecc~tplv-k3u1fbpfcp-j.webp)

为了根据使用的是浅色模式还是深色模式来更改颜色，通常会使用 `prefers-color-scheme 媒体查询`。为了让事情变得更简单，CSS 现在提供了一个名为 `light-dark()` 的实用函数。该函数接受两个颜色值作为参数。根据你当前使用的颜色方案，它将输出第一个或第二个参数。

[根据规范](https://link.juejin.cn/?target=https%3A%2F%2Fdrafts.csswg.org%2Fcss-color-5%2F%23light-dark)：

> 如果使用的颜色方案是浅色或未知的，该函数计算为第一个颜色的计算值；如果使用的颜色方案是深色，则计算为第二个颜色的计算值。

使用的颜色方案不仅基于用户的浅色或深色模式设置，还基于 `color-scheme 属性的值`。这类似于 System Colors 的计算方式。

`color-scheme 属性`允许元素指示其设计为使用哪些颜色方案进行渲染。这些值与用户的偏好进行协商，最终形成一个使用的颜色方案。这意味着，要使 `light-dark()` 生效，你必须还包含一个 `color-scheme` 声明。


`1:root { 2    color-scheme: light dark; 3} 4 5:root { 6    --text-color: light-dark(#333, #ccc); _/* 在浅色模式下返回第一个值。在深色模式下返回第二个值。 */_ 7}`

由于 `color-scheme` 被考虑在内，这也意味着你可以在每个元素上覆盖它的值，以强制其进入特定模式：


`1.dark { 2    color-scheme: dark; _/* light-dark() 在此元素及其子元素上始终返回 dark */_ 3}`

相比而言，使用 `light-dark()` 函数要比使用 `prefers-color-scheme` 媒体查询要简单和方便得多。
## 响应式设计

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/1019df97743c47c6b790ec6f1146ea6a~tplv-k3u1fbpfcp-j.webp)

[@Una Kravets](https://link.juejin.cn/?target=https%3A%2F%2Ftwitter.com%2Funa) 在 2021 的 [Google I/O 大会上的分享](https://link.juejin.cn/?target=https%3A%2F%2Fio.google%2F2021%2Fsession%2Fa1760fa3-879a-4e98-a616-994ca8d3aab5%2F%3Flng%3Dzh-CN) 提出新的响应式设计：**组件驱动式 Web 设计（Component-Driven Web Design）** 。Web 生态即将进入响应式 Web 设计的新时代，并转变我们对其含义的看法，也为会 Web 设计带来新的变化。组件式驱动 Web 设计（或开发）也被称为是**下一代响应式 Web 设计**。

也就是说，我们又一次见证了响应式设计生态系统的演变，即 **CSS 新增的特性将直接基于组件而不是基于页面注入样式响应能力**。这种能力被称为 **组件驱动 Web 设计（Component-Driven Web Design）** ，基于组件驱动的开发将会成为一种真正流行的开发模式。

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/01ad5efee81548ce913c57b15aede5b1~tplv-k3u1fbpfcp-j.webp)

> 我在《[现代 Web 布局](https://s.juejin.cn/ds/i8KDJgVN/)》中也专门花了一节课的篇幅与大家一起探讨了这方面的话题：《[下一代响应式 Web 设计：组件驱动式 Web 设计](https://juejin.cn/book/7161370789680250917/section/7165845190614188062)》！

时隔两年之后，也就是 2023 年，可以说是响应式 Web 设计的一个突破性年份。这一年促成了多项新功能，这些功能彻底改变了我们构建响应式 Web 的方式，并开创了基于组件的响应式设计新模式。CSS 容器查询（[尺寸查询](https://juejin.cn/book/7223230325122400288/section/7259668032165773368)、[样式查询和状态查询](https://juejin.cn/book/7223230325122400288/section/7259316003635462201)）和 `:has() 选择器`的结合支持组件根据其父元素的大小以及任何子元素的存在或状态拥有其自己的响应式和逻辑样式。这意味着你终于可以将页面级别的布局（宏观布局）与组件级别的布局（微观布局）分开，并只需编写一次逻辑即可在所有地方使用你的组件！

### 容器查询之尺寸查询

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/e7fd2d6137164b4e96f5f665be0cef4a~tplv-k3u1fbpfcp-j.webp)

容器查询允许你根据元素容器的大小、计算样式和状态来应用样式。其最大的特点是： **容器查询允许开发者定义任何一个元素为包含上下文，查询容器的后代元素可以根据查询容器的大小或计算样式、状态的变化来改变风格** ！

换句话说，一个查询容器是通过使用容器类型属性（`container-type` 或 `container`）来指定其查询类型。同时，查询容器的后代元素的样式规则可以通过使用 `@container` 条件组规则进行独立设置。简单地说，**查询容器（也被称为 CSS 包容）提供了一种方法来隔离页面的各个部分，并向浏览器声明这些部分在样式和布局方面与页面的其他部分是独立的** 。

容器查询最早是只有尺寸查询，但随着时间的推移，容器查询新增了样式查询和状态查询。也就是说，容器查询包含三种类型：

		**尺寸查询**：根据查询容器大小来调整其后代元素的样式
	

		**样式查询**：根据查询容器样式或 CSS 变量来调整其后代元素的样式
	
		**状态查询**：根据查询容状态来调整其后代元素的样式
	

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/462d4a2f18634eaf92182fa0a33c17b8~tplv-k3u1fbpfcp-j.webp)

其中尺寸查询支持查询父元素的尺寸，而不是使用视口（浏览器视窗）的全局尺寸信息来应用 CSS 样式。这意味着，你可以在多个布局和多个视图中为组件设置动态样式。

如需使用此功能，请先在要查询的元素上设置元素，然后与媒体查询类似，使用带有尺寸参数的 `@container` 来应用样式。除了容器查询，你还可以获得容器查询大小。在以下演示中，容器查询大小 `cqi`（表示内嵌容器的大小）用于调整卡片标头的大小。

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/127da776ed3f480aa3ea2599e533fa35~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/web-dot-dev…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fweb-dot-dev%2Ffull%2FeYxBNQy)

如果你对该特性感兴趣，可以移步阅读《[下一代响应式 Web 设计：容器查询](https://juejin.cn/book/7161370789680250917/section/7164357178164248612)》和《[CSS 容器查询之尺寸查询](https://juejin.cn/book/7223230325122400288/section/7259668032165773368)》。注意，上成提到的 `cqi` 是容器查询单位，它有点类似于视窗单位，这方面更详细的介绍，可以参阅《[现代 CSS 中的相对单位](https://juejin.cn/book/7223230325122400288/section/7249357892611440700)》。

### ️ 容器查询之样式查询

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/f8101652e0984711a6baf55c1b2aeaba~tplv-k3u1fbpfcp-j.webp)

样式查询与尺寸查询是非常相似的，你可以使用样式查询查询容器的计算样式，但通过 `style()` 函数来区分尺寸查询，`style()` 函数接受任何有效的样式声明：


`1@container style(font-style: italic) { 2    em { 3        background: var(--highlight); 4        color: var(--highlight-text); 5    } 6} 7 8@container style(--button: pill) { 9    button { 10        border-radius: 50%; 11        padding-inline: 1em; 12    } 13} 14 15@container colors style(background-color: black) { 16    a:any-link { 17        color: var(--link-on-dark); 18    } 19}`

注意，样式查询的条件（即 `style()` 函数中的声明）比较的是计算值。

很多时候，样式查询也同样能达到尺寸查询相同的结果：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/4a9bc1cacb1b41da9bad661863f2db36~tplv-k3u1fbpfcp-j.webp)

也就是说，你可以在使用 `@container style()` 时查询父元素上的自定义属性的值。例如，查询自定义属性值是否存在，或者是否设置为特定的值，例如 `@container style(--rain: true)` ：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/33278f74f77844e09648df85b2143483~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/web-dot-dev…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fweb-dot-dev%2Ffull%2FmdvBgqv)

尽管这听起来类似于在 CSS 中使用类名称，但样式查询具有一些优势。首先，对于样式查询，您可以根据伪状态的需要更新 CSS 中的值。此外，在未来版本的实现中，你将能够查询值的范围（例如 `style(60 <= --weather <= 70)`）和根据属性值对（例如 `style(font-style: italic)`）来确定应用的样式。

> 有关于样式查询更详细的介绍，请移步阅读《[现代 CSS](https://s.juejin.cn/ds/i8wsdWCn/)》中的《[CSS 容器查询之样式查询和状态查询](https://juejin.cn/book/7223230325122400288/section/7259316003635462201)》课程！

### ️ 容器查询之状态查询

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/dd73acbebdac4ab683253b671b081ce4~tplv-k3u1fbpfcp-j.webp)

@Una Kravets 在 2023 年的 **[CSS Day](https://link.juejin.cn/?target=https%3A%2F%2Fcssday.nl%2F2023)** 中分享了一个“[CSS 社区现状](https://link.juejin.cn/?target=https%3A%2F%2Fcssday.nl%2F2023%2Fspeakers%23una)”相关的话题，主题内容中就有 CSS 容器查询的状态查询相关的话题。

事实上，CSS 的状态查询和 CSS 样式查询有点类似，我们主要使用 `state()` 函数来区分 CSS 容器查询中的尺寸查询和样式查询。例如：


`1@container state(dir: rtl) { 2    _/* RTL 布局 */_ 3}`

不过大家需要知道的是，到目前为止，CSS 的状态查询还仅是 Chromium 团队正在试验的一种新的查询类型。

### 更新媒体查询

借助 `update` 媒体查询，你可以使界面适应设备的刷新率。该功能可以报告 `fast`、`slow` 或 `none` 值，这些值与不同设备的功能相关。

你设计的大多数设备都可能具有较快的刷新率。这包括桌面设备和大多数移动设备。电子阅读器以及低能耗付款系统等设备的刷新率可能会较慢。了解设备无法处理动画或频繁更新，意味着你可以节省电池电量或减少错误的视图更新。

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/c11bc20174c14821869c876fd4e74f9e~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/web-dot-dev…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fweb-dot-dev%2Ffull%2FwvNrVNa)

在制作动画时，如果你想针对网络慢的用户减少运动，这个媒体查询就非常有用。另外，它常和 `prefers-reduced-motion: reduce` 媒体查询一起使用，旨在为开启减少运动偏好的用户提供不同的动画效果：

`1@media (prefers-reduced-motion: reduce), (update: slow)  { 2    *, 3    ::before, 4    ::after { 5        animation-delay: -1ms !important; 6        animation-duration: 1ms !important; 7        animation-iteration-count: 1 !important; 8        background-attachment: initial !important; 9        scroll-behavior: auto !important; 10        transition-duration: 0s !important; 11        transition-delay: 0s !important; 12    } 13 }`

> 如果你对这方面感兴趣，尤其是如何制作可访问 Web 动画方面感兴趣，可以移步阅读《[Web 动画之旅](https://s.juejin.cn/ds/i8KtM3B6/)》的《[提升可访问性动画的关键技巧](https://juejin.cn/book/7288940354408022074/section/7308623518789763083)》！

### 脚本媒体查询

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/5c7b81c62e3f4fec8fcf58ef5ad82544~tplv-k3u1fbpfcp-j.webp)

脚本媒体查询（`scripting`）可用于检查 JavaScript 是否可用。这对于渐进式增强非常有用。在此媒体查询推出之前，一个用于检测 JavaScript 是否可用的策略是在 HTML 中放置一个 `nojs` 类，然后使用 JavaScript 将其移除。这些脚本可以移除，因为 CSS 现在可以检测 JavaScript 并进行相应调整。


`1.steam { 2    transition: opacity .2s ease; 3} 4 5@media (scripting: none) { 6    .steam { 7        opacity: 0; 8    } 9} 10 11@media (scripting: enabled) { 12    .steam { 13        opacity: 1; 14    } 15}`

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/393b21b8c0304ebdb511a55fc597017b~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/web-dot-dev…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fweb-dot-dev%2Ffull%2FExrwqrQ)

假设有一个网站上的主题切换，由于没有 JavaScript 可用，脚本媒体查询有助于使切换符合系统偏好设置。或者考虑使用 switch 组件 —— 如果 JavaScript 可用，那么只需通过手势来滑动开关，而不必打开和关闭。如果脚本可用，就可以有大量升级用户体验的机会；如果停用脚本，则可以提供有意义的基础体验。

### ️ 降低透明度的媒体查询

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/78910c5900dc49a3b6c01eeda0b26881~tplv-k3u1fbpfcp-j.webp)

非透明界面可能会导致头痛，或因各种类型的视觉缺陷而产生视觉上的视觉疲劳。因此，[Windows、macOS 和 iOS 具有系统偏好设置](https://link.juejin.cn/?target=https%3A%2F%2Fpsdtohtml.dev%2Fideas%2Faccessibility-transparencies-css%2F%23%3A%257E%3Atext%3DHow%2520to%2520activate%2520transparency%2520reduction)，可降低或移除界面的透明度。这个针对 `prefers-reduced-transparency` 的媒体查询非常适合使用其他偏好设置媒体查询，这让您可以既能发挥创意，又能为用户做出调整。

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/e5329089e8b2461ebc13bbd6453e8e7f~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/web-dot-dev…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fweb-dot-dev%2Ffull%2FRwvLXvO)

在某些情况下，你可以提供一种不会将内容叠加在其他内容上的备用布局。在其他情况下，可以将颜色的不透明度调整为不透明或几乎不透明。[@Adam Argyle 的博文中提供了更多鼓舞人心的演示，可根据用户偏好进行调整](https://link.juejin.cn/?target=https%3A%2F%2Fdeveloper.chrome.com%2Fblog%2Fcss-prefers-reduced-transparency)。

### 媒体查询范围

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/035d02755ce04f128a0487d618cf4ca0~tplv-k3u1fbpfcp-j.webp)

在媒体查询中，`min-width` （或 `min-height`）和 `max-width` （或 `max-height`）等称为查询范围。只是使用 `min-` 和 `max-` 时常令人感到困惑，至少我自己有这种困惑：“使用 `min-width` 和 `max-width` 很多时候傻傻分不清楚他们的范围”。为此，我总是喜欢使用下图来做判断：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/4cd79297c7ab44298316cc21d8fc1c1a~tplv-k3u1fbpfcp-j.webp)

但是 [Media Queries Level 4 规范引入了一种新的语法](https://link.juejin.cn/?target=https%3A%2F%2Fwww.w3.org%2FTR%2Fmediaqueries-4%2F)，它使用常见的数学比较运算符(如 `<`、`>` 和 `=` )来确定视窗宽度的范围，这在语法上更有意义，同时编写的代码更少，更易于理解代码。


`1_/* 老方式的查询范围语法 * /_  2@media ( min-width : 375px ) { 3    /* 视窗宽度大于或等于 375px */  4} 5 6@media ( max-width : 768px ) { 7    _/* 视窗宽度小于或等于 768px */_ 8} 9 10@media ( min-width : 375px ) and ( max-width : 768px ) { 11    _/* 视窗宽度在 375px ~ 768px 之间 */_  12} 13 14_/* 新式的查询范围语法 */_  15@media (width >= 375px) { 16    _/* 视窗宽度大于或等于 375px */_  17} 18 19@media (width <= 768px) {  20    _/* 视窗宽度小于或等于 768px */_ 21}   22 23@media (375px <= width <= 768px) {  24    _/* 视窗宽度在 375px ~ 768px 之间 */_  25}` 

Media Queries Level 4 规范中最大的变化是我们有了比较值而不是组合值的新操作符：

		**`<`** ：计算一个值是否小于另一个值
	

		**`>`** ：计算一个值是否大于另一个值
	
		**`=`** ：计算一个值是否等于另一个值
	
		**`>=`** ：计算一个值是否大于或等于另一个值
	
		**`<=`** ：计算一个值是否小于或等于另一个值
	

有了这些新的操作符之后，CSS 媒体查询的语法规则也相应的变成下图这样：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/b5206cc08e6e4b3aab379c4167b29c3c~tplv-k3u1fbpfcp-j.webp)

通常，当我们编写 CSS 媒体查询时，我们会创建一个所谓的断点，即一个设计“中断”的条件，并应用一组样式来修复它。一个设计可以有一堆断点！它们通常基于两个宽度之间的视窗：断点开始的地方和断点结束的地方。

新语法除了语法的视觉差异之外，它们的工作方式也略有不同。使用 `min-` 和 `max-` 相当于使用数学比较运算符：

		`max-width` 相当于 `<=` 运算符，例如，`(max-width: 320px)` 与 `(width <= 320px)` 相同
	

		`min-width` 相当于 `>=` 运算符，例如，`(min-width: 320px)` 与 `(width >= 320px)` 相同
	

注意，两者都不等同于 `>` 或 `<` 操作符。

> 有关于 CSS 媒体查询更详细的介绍，请移步阅读《[现代 CSS](https://s.juejin.cn/ds/i8KWSYp2/)》中的《[CSS 媒体查询新特性：@media](https://juejin.cn/book/7223230325122400288/section/7257368158451793935) 》！

## 交互动画

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/5e4370a4336a49568d26764761761ba8~tplv-k3u1fbpfcp-j.webp)

交互动画是数字体验的基石。它帮助用户获取他们点击的内容以及他们在虚拟空间中的位置的反馈。2023 年，有许多令人兴奋的功能陆续推出，使得交互动画更容易组织和实施，实现了平滑的用户体验和更精致的网络体验。

> 我自己正在编写一本与 Web 动画相关的小册，如果你对 Web 动画感兴趣的话，可以关注《[Web 动画之旅](https://s.juejin.cn/ds/i8KWwxUk/)》！

### ️ 视图过渡

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/eba8dad9ef394b8fae936912963e2d42~tplv-k3u1fbpfcp-j.webp)

视图过渡会对 Web 的用户体验产生巨大影响。借助 CSS View Transitions API，你可以在单页应用的两个页面状态之间创建视觉过渡。这些转换可以是整页转换，也可以是网页上某些较小的转换，例如向列表中添加或移除新项。

CSS View Transitions API 的核心是 `document.startViewTranstion` 函数。传入将 DOM 更新为新状态的函数，此 API 会为你处理所有工作。为此，它会拍摄前后快照，然后在两者之间转换。使用 CSS，你可以控制捕获的内容，并视需要自定义这些快照的动画呈现方式。


`1:root { 2    view-transition-name: none; 3} 4::view-transition-group(*) { 5    animation-duration: 0.5s; 6}`

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/c8229ecb25344d79b316f11eed38b549~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/web-dot-dev…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fweb-dot-dev%2Ffull%2FExrLGJx)

有关于视图过渡更详细的介绍，请移步阅读《[Web 动画之旅](https://s.juejin.cn/ds/i8KWwxUk/)》的《[使用 CSS 视图过渡创造流畅的界面动效](https://juejin.cn/book/7288940354408022074/section/7308623298618163212)》；或者参阅《[现代 CSS](https://s.juejin.cn/ds/i8KWSYp2/)》中的《[解锁 CSS View Transitions API 的魔力](https://juejin.cn/book/7223230325122400288/section/7259669097242329145)》！

### ️ 滚动驱动动效

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/3360261c9fbe477d93237d06d477a3a6~tplv-k3u1fbpfcp-j.webp)

滚动驱动的动画是从 Chrome 115 开始提供的一项令人兴奋的功能。它们允许你将现有的 [CSS 动画](https://juejin.cn/book/7288940354408022074/section/7292735608995184678)或使用 [Web Animations API](https://juejin.cn/book/7288940354408022074/section/7308623717105008652) 构建的动画与滚动器的滚动偏移关联起来。当你上下滚动，或者在水平滚动器中左右滚动时，关联的动画将直接响应地前后倒播。

使用 `ScrollTimeline`，你可以跟踪滚动器的整体进度，正如以下演示所示。当你滚动到页面末尾时，文本会逐个字符地显示出来。

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/24f92f611061424fb88959a7bf61ac4c~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/web-dot-dev…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fweb-dot-dev%2Ffull%2FJjxvwqG)

使用 `ViewTimeline`，你可以跟踪元素在滚动视口中的移动。这类似于 `IntersectionObserver` 跟踪元素的方式。在下面的演示中，每个图像在进入滚动视口的瞬间开始逐渐显现，直到位于中心位置。

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/6fd8d50ba0554eebb21f1283f9f3f354~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/web-dot-dev…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fweb-dot-dev%2Ffull%2FXWOqovr)

由于滚动驱动的动画与 CSS 动画和 Web Animations API 一起工作，你可以从这些 API 带来的所有优势中受益。这包括能够使这些动画脱离主线程运行。现在，您只需添加几行额外的代码，即可拥有丝滑顺滑的动画、由滚动操作驱动、在主线程之外运行，还有什么不喜欢呢？

通过 CSS 应用滚动驱动的动画时，查找控制滚动条的查询机制始终向上遍历 DOM 树，因而仅限于滚动祖先实体。但通常情况下，需要添加动画效果的元素不是滚动条的子元素，而是位于完全不同的子树中的元素。

若要允许动画元素查找非祖先实体的已命名滚动时间轴，请对共享父项使用 `timeline-scope` 属性。这样一来，就可以将具有该名称的已定义 `scroll-timeline` 或 `view-timeline` 附加到其中，从而赋予其更广泛的范围。这样，该共享父级的任何子级都可以使用具有该名称的时间轴。

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/90753aa9202944d792e15716b08a82be~tplv-k3u1fbpfcp-j.webp)

在共享父级上声明 `timeline-scope` 后，滚动条上声明的 `scroll-timeline` 可供使用该滚动条作为 `animation-timeline` 的元素找到。

现如今天，我们只需要使用纯 CSS 就可以实现。将 [CSS 的滚动捕捉](https://juejin.cn/book/7199571709102391328/section/7199846103007625227)、[自定义属性](https://juejin.cn/book/7223230325122400288/section/7258870477462962236)和滚动驱动动效相结合，就可以实现一个视差滚动的动画效果：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/45920d57442b45e39336c085a42878a8~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/airen/full/…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fairen%2Ffull%2FYzBMgQB)

上面这个示例还带有响应式功能，当你将浏览器屏幕缩小到小于 `768px` 时，页面也可以整屏幕滚动，带视差效果更明显：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/53a576cf7cf8471b85626590f473715b~tplv-k3u1fbpfcp-j.webp)

> 有关于 CSS 滚动驱动动效更详细的介绍，请移步阅读《[Web 动画之旅](https://s.juejin.cn/ds/i8KWwxUk/)》的《[CSS 滚动驱动动效的艺术](https://juejin.cn/book/7288940354408022074/section/7307223031717724172)》；或者参阅《[现代 CSS](https://s.juejin.cn/ds/i8KWSYp2/)》中的《[CSS 滚动驱动动效](https://juejin.cn/book/7223230325122400288/section/7259272255786450981)》！

### ️ 离散属性动画

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/d71658ef383b435d96ce9d46c41b7733~tplv-k3u1fbpfcp-j.webp)

2023 年的另一个新功能是能够对离散属性进行动画处理，例如在 `display: none` 和 `display: block` 之间进行动画处理。从 Chrome 116 开始，你可以在关键帧规则中使用 `display` 和 `content-visibility`。你还可以在 `50%` 的位置而不是 `0%` 的位置上过渡任何离散属性。这是通过使用 `transition-behavior` 属性的 `allow-discrete` 值，或在 `transition` 属性中作为速记方式来实现的。

`transition-behavior` 属性值 `allow-discrete` ，允许对离散属性进行一些平滑的过渡。这使得在离散属性上应用过渡变得更加灵活。这意味着，使用 `allow-discrete` 模式，你可以实现对离散属性的平滑过渡，而不是突然切换。这对于一些需要在离散属性上应用过渡的情况非常有用，使得在这些属性上创建更加流畅的动画效果成为可能。


`1@layer transition { 2    .card { 3        transition: opacity 0.25s, display 0.25s; 4        transition-behavior: allow-discrete; 5    } 6 7    .fade-out { 8        opacity: 0; 9        display: none; 10    } 11}`

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/ac77627fd92c42bca6ca9053f951625c~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/airen/full/…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fairen%2Ffull%2FxxMxrgy)

有关于离散属性动画更详细的介绍，可以在阅《[Web 动画之旅](https://s.juejin.cn/ds/i8EaLoRb/)》的《[帧动画与过渡动画：谁更适合你的业务场景](https://juejin.cn/book/7288940354408022074/section/7292735608995184678#heading-5)》！

### ️ @starting-style

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/cf6099c595da43b698c4724d4027bb8c~tplv-k3u1fbpfcp-j.webp)

> 上图来源于 [@XboxYan](https://link.juejin.cn/?target=https%3A%2F%2Fsegmentfault.com%2Fa%2F1190000044401764)

`@starting-style` 是 CSS 新增的一个 `@` 规则，该规则借助新的 Web 功能，用于实现对 `display: none` 的元素进行入场和出场的动画。该规则提供了一种在元素在页面上打开之前，浏览器可以查找的“打开之前（before-open）”样式的方式。这对于入场动画以及对弹出窗口或对话框等元素进行动画处理非常有用。它还可用于在创建元素并希望赋予其动画效果时使用。以下示例将 `popover` 属性以动画形式呈现，使其从视口外平滑进入视图并进入顶层。


`1_/*   IS-OPEN STATE   */_ 2dialog[open] { 3    translate: 0 0; 4} 5 6_/*   EXIT STATE   */_ 7dialog { 8    transition:  9        translate 0.7s ease-out,  10        overlay 0.7s ease-out,  11        display 0.7s ease-out allow-discrete; 12    translate: 0 100vh; 13} 14 15_/*   0. BEFORE-OPEN STATE   */_ 16@starting-style { 17    dialog[open] { 18        translate: 0 100vh; 19    } 20}`

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/10e67a0dbef94032a2ed4f498aa5e449~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/web-dot-dev…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fweb-dot-dev%2Ffull%2FOJdjjdX)

有关于 `@starting-style` 更详细的介绍，可以参阅《[Web 动画之旅](https://s.juejin.cn/ds/i8EaLoRb/)》的《[帧动画与过渡动画：谁更适合你的业务场景](https://juejin.cn/book/7288940354408022074/section/7292735608995184678#heading-5)》！

### ️ overlay

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/3a64291e79f54234bebe6200994e7db7~tplv-k3u1fbpfcp-j.webp)

新的CSS `overlay` 属性可以添加到你的过渡中，让具有顶层样式（例如 `popover 和 dialog`）的元素平滑地从顶层动画移出。如果你没有使用 `overlay` 过渡，你的元素将立即返回到被裁剪、变换和覆盖的状态，你将看不到过渡发生。类似地，将 `overlay` 添加到顶层元素时，`::backdrop` 也可以平滑地动画移出。

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/984a3bd5f3144fb48d81a4c391d938ad~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/web-dot-dev…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fweb-dot-dev%2Ffull%2FzYeJbgw)

如果你对进场和退场动画感兴趣，或者说想制作一个流畅的进场和退场动画，请参阅 @Una Kravets 和 @Joey Arhar 的教程《[四个新的 CSS 功能，可实现流畅的进入和退出动画](https://link.juejin.cn/?target=https%3A%2F%2Fdeveloper.chrome.com%2Fblog%2Fentry-exit-animations)》。

### ️ 锚点定位

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/ff9d8564c00c48e2807cc93492649ae8~tplv-k3u1fbpfcp-j.webp)

CSS 锚点定位（CSS Anchor Positioning）是一种用于在 Web 页面上定位元素的新方法，它是 CSS 的一个新特性。[W3C 规范是这样描述](https://link.juejin.cn/?target=https%3A%2F%2Fwww.w3.org%2FTR%2Fcss-anchor-position-1%2F%23intro)的：“通过锚点定位（通过锚定位函数 `anchor()` 和 `anchor-size()`）可以将一个绝对定位的元素与页面上的一个或多个其他元素锚定在一起，同时还允许他们尝试多种可能的位置，以找到避免重叠和溢出的最佳位置”。

简单地说，CSS 锚点定位提高了元素绝对定位的能力，Web 开发者可以使用一种更简单、更自然的方式来定位元素之间的关系，使得页面元素能够根据其包含块内的其他元素的位置和大小进行定位和调整。该功能的出现为 Web 开发人员提供了更多的控制权和灵活性，同时减少了对 JavaScript 依赖，使页面的性能更加优化。

CSS 锚点定位通过引入一组属性和值，使元素能够与彼此连接，为 Web 布局中的定位提供了一种全新的范式：

		首先，使用 `anchor-name` 来定义一个锚点，经过标记的元素会作为绝对定位的基准目标
	

		其次，将 `anchor()` 或 `anchor-size()` 函数用作被定位元素的内嵌属性（`top` 、`right` 、`bottom` 、`left` 或它们的逻辑等效属性）的值
	
		最后，使用 `@position-fallback` 规则为锚点定位提供回退机制，即设置多套不同的锚点定位规则，以适应更为复杂的 Web 布局
	

以往要实现熔岩灯菜单效果，我们不得不依赖 JavaScript 脚本来完成。现在，我们可以使用 CSS 锚点定位来实现它。例如：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/ca62e86d1e4340c7ad19c4be6098fbf8~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/airen/full/…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fairen%2Ffull%2FRwEpMxM)

如果你想了解 CSS 锚点定位更多的内容，可以移步阅读《[现代 CSS](https://s.juejin.cn/ds/i8E923hC/)》中的《[CSS 锚点定位：探索下一代 Web 布局](https://juejin.cn/book/7223230325122400288/section/7259669151743279159)》！

### ️ 动画合成

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/ac54e4e582c945b8b90cd3fcee2b227b~tplv-k3u1fbpfcp-j.webp)

[W3C 规范是这样描述 CSS 合成动画的](https://link.juejin.cn/?target=https%3A%2F%2Fdrafts.csswg.org%2Fcss-animations-2%2F%23animation-composition)：

> The `animation-composition` property defines the composite operation used when multiple animations affect the same property simultaneously.

大致的意思是说：“`animation-composition` 属性定义了在多个动画同时影响同一属性时所使用的复合操作”。

换句话说，CSS 动画合成（`animation-composition`）是指同时使用多个 CSS 动画效果来影响同一属性时，通过一些属性和方法来控制这些动画如何组合影响动画元素的属性值。这使得在多个动画效果同时作用于元素时，可以更加灵活地控制动画的表现方式，包括属性值的叠加、替换等。这为 Web 开发人员提供了更多的控制权，以创建复杂的动画效果，而不必依赖于单一的动画规则。

有关于 `animation-composition` 更详细的介绍，可以参阅《[Web 动画之旅](https://s.juejin.cn/ds/i8EaLoRb/)》的《[多个 CSS 动画与动画合成：创造更复杂的动画效果](https://juejin.cn/book/7288940354408022074/section/7308623246604599307)》，也可以移步阅读 《[现代 CSS](https://s.juejin.cn/ds/i8E923hC/)》中的《[CSS 动画合成：animation-composition](https://juejin.cn/book/7223230325122400288/section/7259316083402735674)》！

### ️ 缓动函数 linear()

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/6dac19f25fcf49f8a8bfbceea7e89535~tplv-k3u1fbpfcp-j.webp)

不要让这个函数的名字误导你。`linear()` 函数（不要与 `linear` 关键字混淆）允许你以简单的方式创建复杂的缓动函数，以牺牲一些精度为代价。

在引入 `linear()` 之前（在 Chrome 113 中发布），在 CSS 中创建弹跳或弹簧效果是不可能的。由于有了 `linear()`，可以通过将这些缓动函数简化为一系列点，然后在这些点之间进行线性插值来近似这些缓动效果。


这些缓动曲线会使你的动画更具动力感、重量感等，它们使动画与现实生活中的物体运动又更近了一层。

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/f8478e8da0be496eaa081527216f619d~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/web-dot-dev…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fweb-dot-dev%2Ffull%2FbGzMOJM)

有关于 `linear()` 函数更详细的介绍，可以参阅《[Web 动画之旅](https://s.juejin.cn/ds/i8EaLoRb/)》的《[使用 linear() 函数创建令人惊叹的动画曲线](https://juejin.cn/book/7288940354408022074/section/7301665456824254515)》！

### ️ Scrollend 事件

许多界面包含滚动互动，有时界面需要同步与当前滚动位置相关的信息，或根据当前状态提取数据。在 `scrollend` 事件之前，你必须使用不准确的超时方法，该方法可以在用户的手指仍在屏幕上时触发。借助 `scrollend` 事件，你可以实现精确计时的 `scrollend` 事件，了解用户是否仍在进行手势操作。

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/83ac847d31b64d11a2a58e517e63ddb9~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/web-dot-dev…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fweb-dot-dev%2Ffull%2FOJdxKqJ)

这对浏览器拥有非常重要，因为在滚动过程中，JavaScript 无法跟踪手指在屏幕上的存在，而相关信息就是无法获得。现在可以删除大量不准确的滚动结束尝试代码，并将其替换为浏览器拥有的高精确度事件。

> 有关于 `scrollend` 事件更详细的介绍，可以参阅 @Adam Argyle 的《[Scrollend（一种新的 JavaScript 事件）](https://link.juejin.cn/?target=https%3A%2F%2Fdeveloper.chrome.com%2Fblog%2Fscrollend-a-new-javascript-event)》！

### 滚动捕捉

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/b723e2a5cf1946bc8b1345b7c660c3d2~tplv-k3u1fbpfcp-j.webp)

其实[滚动捕捉](https://juejin.cn/book/7199571709102391328/section/7199846103007625227)并不是 2023 年刚得到支持的特性，但我还是将这个特性列入到这篇文章，主要原因之一，它的的确确可以帮助我们改善用户的体验，是一个非常不错，而且易用的特性。

CSS 滚动捕捉为我们提供了一种方法，**可以在用户滚动浏览文档时，将其滚动到特定的点（位置）** 。这对于在移动设备上，甚至在桌面端上为某些类型的应用程序（比如 `<Carousel>` 件）创造一个更类似于应用程序（原生客户端）的体验是很有帮助的。 简而言之，CSS 滚动捕捉可以：

		防止滚动时出现尴尬的滚动位置 ；
	

		创建更好的滚动体验 。
	

CSS 滚动捕捉相关的属性和 CSS 的 Flexbox、Grid 属性类似，分为**作用于容器（滚动容器）属性**和**作用于定位子项（滚动容器子元素）属性**。其中作用于滚动容器的属性主要有 `scroll-snap-type` 、 `scroll-padding` 和 `scroll-snap-stop` ；作用于定位子项的属性主要有 `scroll-margin` 和 `scroll-snap-align`。

现在，你可以将滚动捕捉和滚动驱动动画以及自定义滚动条相结合起来，就可以不依赖任何 JavaScript 实现下图这样的 3D 封面效果：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/ec80ae60efb541668da04beb8edab8f7~tplv-k3u1fbpfcp-j.webp)

> Demo 地址：[codepen.io/airen/full/…](https://link.juejin.cn/?target=https%3A%2F%2Fcodepen.io%2Fairen%2Ffull%2FyLZWJog)

大家需要知道的是，除了[滚动捕捉](https://juejin.cn/book/7199571709102391328/section/7199846103007625227)之外，还有其他的方式也可以提高用户的滚动体验。更详细的可以参阅《[防御式 CSS 精讲](https://s.juejin.cn/ds/i8EgL3qe/)》中的《[CSS 如何改善滚动体验](https://juejin.cn/book/7199571709102391328/section/7199845609447096358)》、《[美化滚动条 UI：自定义滚动条 UI](https://juejin.cn/book/7199571709102391328/section/7199846155080400899)》和《[CSS 的滚动捕捉](https://juejin.cn/book/7199571709102391328/section/7199846103007625227)》！

## 往期回顾

首先我要声明的是，前面所介绍的内容是我自己觉得 2023 年 CSS 特性发展最快的部分！另外，上面内容有些是摘取 Chrome 团队刚发布的《[CSS Wrapped: 2023!](https://link.juejin.cn/?target=https%3A%2F%2Fdeveloper.chrome.com%2Fblog%2Fcss-wrapped-2023)》，但我舍弃了组件部分的介绍，主要原因这部分内容更多的是与 HTML 有关。

其实，自 2020 年，我个人基本上有一个惯例，那就是每年都会发一篇有关于 CSS 新特性相关的总结性文章。如果你对往期内容感兴趣，可以阅读下面这些文章：

		[2020 年 CSS 有哪些新特性](https://link.juejin.cn/?target=https%3A%2F%2Fwww.w3cplus.com%2Fcss%2Fwhat-is-new-css-2020.html)
	

		[应用于下一代 Web 的样式](https://link.juejin.cn/?target=https%3A%2F%2Fwww.w3cplus.com%2Fcss%2Fnext-generation-web-styling.html)
	
		[2021 年你可能不知道的 CSS 特性](https://link.juejin.cn/?target=https%3A%2F%2Fwww.w3cplus.com%2Fcss%2Fwhat-is-new-css-in-2021.html)
	
		[2022 年的 CSS](https://link.juejin.cn/?target=https%3A%2F%2Fwww.w3cplus.com%2Fcss%2Fwhat-is-new-css-in-2022.html)
	
		[CSS In 2023](https://juejin.cn/post/7232187022399586362)
	

如果你也对 CSS 感兴趣，也可以关注我的小册：

![](./_resources/2023_年开始写_CSS_会与众不同CSS_的发展速度比以往任何时候都要快。近几年，CSS_已经新增了许多新功能可用，_-_掘金/074f646b36054cb8b795204b1c0820ba~tplv-k3u1fbpfcp-j.webp)

		《[现代 Web 布局](https://s.juejin.cn/ds/i8EpT1B3/)》：主要讲述可用于 Web 布局的现代 CSS 特性
	

		《[现代 CSS](https://s.juejin.cn/ds/i8Epcmfe/)》：主要讲述 CSS 领域最新特性，前面所介绍的特性，基本上在该小册中能找到
	
		《[Web 动画之旅](https://s.juejin.cn/ds/i8EpQB3s/)》：主要讲述如何制作 Web 动画，从理论、设计原则到实战，如果你喜欢动画的话，那这本小册的内容你肯定会喜欢
	
		《[防御式 CSS 精讲](https://s.juejin.cn/ds/i8EgL3qe/)》：主要讲述我们在编写 CSS 的时候，应该以“万一”的心理来编写。该小册也称得上是 CSS 技巧集锦，可以实实大大的帮助你解决很多生产中碰到的 CSS 问题
	

## 写在最后

CSS 在过去几年内（尤其是在 2023 年）大获成功。如果你对 CSS 感兴趣，或者想提高这方面的技能以及想最及时获得 CSS 最新特性。那么请关注我！我将带你领略不一样的 CSS!

	

标签：
[w3cplus](https://juejin.cn/tag/w3cplus)[前端](https://juejin.cn/tag/%E5%89%8D%E7%AB%AF)[CSS](https://juejin.cn/tag/CSS)

话题：
[2023 年度技术盘点](https://juejin.cn/theme/detail/7312709102609088512?contentType=1)
