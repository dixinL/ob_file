---
source: https://zhuanlan.zhihu.com/p/59648772
---

_[Window.open()](https://link.zhihu.com/?target=https%3A//developer.mozilla.org/en-US/docs/Web/API/Window/open)_ 方法用于在浏览器中命令式地开启新页面，其用法为：

    var window = window.open(url, windowName, [windowFeatures])
    

其中 _[windowFeatures](https://link.zhihu.com/?target=https%3A//developer.mozilla.org/en-US/docs/Web/API/Window/open%23Window_features)_ 为可选字符串，用于额外的行为配置。

当涉及到跨站点页面时，_[Window.opener](https://link.zhihu.com/?target=https%3A//developer.mozilla.org/en-US/docs/Web/API/Window/opener)_ 与 _[Document.referrer](https://link.zhihu.com/?target=https%3A//developer.mozilla.org/en-US/docs/Web/API/Document/referrer)_ 的存在可能会造成一些安全隐患，因此往往将其隐藏。

之前_，[noopener](https://link.zhihu.com/?target=https%3A//developer.mozilla.org/en-US/docs/Web/API/Window/open%23noopener)_ 已经在 _windowFeatures_ 中得到支持，最近，[noreferrer 的支持也被引入](https://link.zhihu.com/?target=https%3A//github.com/whatwg/html/pull/4331)，从而能够更加安全地开启外部站点：

    window.open('http://external.site', 'foo', 'noopener=yes,noreferrer=yes')
    

## 相关链接

* • window.open() 增加 noreferrer 支持的 PR：[Support "noreferrer" for window.open() by annevk · Pull Request #4331 · whatwg/html](https://link.zhihu.com/?target=https%3A//github.com/whatwg/html/pull/4331)

发布于 2019-03-18
