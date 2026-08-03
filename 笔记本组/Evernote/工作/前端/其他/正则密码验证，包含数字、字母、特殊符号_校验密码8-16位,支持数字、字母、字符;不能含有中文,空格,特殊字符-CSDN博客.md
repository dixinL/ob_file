---
title: "正则密码验证，包含数字、字母、特殊符号_校验密码8-16位,支持数字、字母、字符;不能含有中文,空格,特殊字符-CSDN博客"
source: "https://blog.csdn.net/anythingcool/article/details/74331921"
created: 2026-01-28
description: "本文介绍两种用于设置密码复杂度的正则表达式，包括至少包含数字、字母及特殊字符的要求，并确保密码长度在8到16位之间。"
tags:
---
由于系统上线测试，密码复杂度验证未通过，需要设置密码复杂度，通过百度等途径找到一个合适的正则。

  

1，长度8-16位，必须包含数字字母特殊符号

/(?=.\*\[a-z\])(?=.\*\\d)(?=.\*\[#@!~%^&\*\])\[a-z\\d#@!~%^&\*\]{8,16}/i

特殊 字符 为~!@#$%^&\*其中之一。

  

2，正则表达式验证（数字+字母）或者（数字+[特殊字符](https://www.baidu.com/s?wd=%E7%89%B9%E6%AE%8A%E5%AD%97%E7%AC%A6&tn=44039180_cpr&fenlei=mv6quAkxTZn0IZRqIHckPjm4nH00T1YvrHbkuW63P1N9PjKbnHmY0ZwV5Hcvrjm3rH6sPfKWUMw85HfYnjn4nH6sgvPsT6KdThsqpZwYTjCEQLGCpyw9Uz4Bmy-bIi4WUvYETgN-TLwGUv3EnWD1rjm3nWnznHcLnjRsrHRYr0)）或者（字母+[特殊字符](https://www.baidu.com/s?wd=%E7%89%B9%E6%AE%8A%E5%AD%97%E7%AC%A6&tn=44039180_cpr&fenlei=mv6quAkxTZn0IZRqIHckPjm4nH00T1YvrHbkuW63P1N9PjKbnHmY0ZwV5Hcvrjm3rH6sPfKWUMw85HfYnjn4nH6sgvPsT6KdThsqpZwYTjCEQLGCpyw9Uz4Bmy-bIi4WUvYETgN-TLwGUv3EnWD1rjm3nWnznHcLnjRsrHRYr0)），不能是纯数字、纯字母、纯特殊字符，即只要符合这3个组合其中之一都为true  

/((?=.\*\[a-z\])(?=.\*\\d)|(?=\[a-z\])(?=.\*\[#@!~%^&\*\])|(?=.\*\\d)(?=.\*\[#@!~%^&\*\]))\[a-z\\d#@!~%^&\*\]{8,16}/i

  

第一个已经通过测试，第二个未放入系统进行测试。
