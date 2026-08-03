---
title: "ECharts实例销毁与重绘技巧-CSDN博客"
source: "https://blog.csdn.net/zk_1325572803/article/details/105218058"
created: 2026-01-29
description:
tags:
  - "#html"
---
很多时候需要销毁实例，再次重新创建  
比如：地图动态lines线条的时候，再次去加载会留下上次线条的痕迹。

// 在创建之前销毁  
echarts.init(document.getElementById(‘middleview’)).dispose(); // 销毁实例

var myChart1 = echarts.init(document.getElementById(‘middleview’)); // 再次创建实例
