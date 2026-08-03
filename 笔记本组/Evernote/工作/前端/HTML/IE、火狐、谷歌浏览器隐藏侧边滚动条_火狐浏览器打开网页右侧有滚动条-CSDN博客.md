---
title: "IE、火狐、谷歌浏览器隐藏侧边滚动条_火狐浏览器打开网页右侧有滚动条-CSDN博客"
source: "https://blog.csdn.net/qq_36289377/article/details/103531942"
created: 2026-01-19
description: "本文介绍了一种使用CSS来隐藏不同浏览器下滚动条的方法，包括IE、火狐、旧版火狐和谷歌浏览器的解决方案。"
tags:
  - "clippings"
---
```
.div-box {
    // ie隐藏滚动条
    -ms-overflow-style:none;
    // 火狐隐藏滚动条
    scrollbar-width: none;
    // 旧版火狐隐藏滚动条
    overflow:-moz-scrollbars-none;
  }
  // 谷歌隐藏滚动条
  .div-box::-webkit-scrollbar {
    display: none;
  }\`\`\`
```