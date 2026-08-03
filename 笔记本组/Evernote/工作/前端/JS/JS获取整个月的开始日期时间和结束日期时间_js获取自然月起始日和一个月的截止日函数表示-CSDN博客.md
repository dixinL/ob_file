---
title: "JS获取整个月的开始日期时间和结束日期时间_js获取自然月起始日和一个月的截止日函数表示-CSDN博客"
source: "https://blog.csdn.net/weixin_43498992/article/details/118693488"
created: 2026-01-30
description: "这段代码定义了一个名为`getMonthTime`的函数，它接受一个日期参数，并返回该月份的第一天和最后一天的日期字符串。函数首先将输入的日期转换为年和月，然后计算出当月的第一天和最后一天。返回的JSON对象包含`startDateTime`和`endDateTime`两个属性，分别表示月份的开始和结束日期。"
tags:
---
```
// date格式 YYYY-MM或YYYY-MM-DD
export function getMonthTime(date){
  var tempDate = new Date(date);
  var year = tempDate.getFullYear();
  var month = tempDate.getMonth()+1;

  if(month>12) {
    month -=12;        //月份减
    year++;            //年份增
  }
  var d = new Date(year,month,1);                //取当年当月中的第一天
  var lastDay = new Date(d.getTime()-1000\*60\*60\*24).getDate();//获取当月最后一天日期
  if(d.getMonth() < 10){
    var mon = "0" + d.getMonth();
  }else{
    var mon = d.getMonth();
  }
  var firstDay=d.getFullYear() + '-' + mon + '-' + "0"+d.getDate();
  var lastDay=d.getFullYear() + '-' + mon + '-' + lastDay;

  var json = {};
  json.startDateTime = firstDay;
  json.endDateTime = lastDay;
  return json;
}
```
