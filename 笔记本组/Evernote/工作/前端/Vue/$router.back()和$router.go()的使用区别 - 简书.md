---
source: https://www.jianshu.com/p/d8c8fb652605
---
# $router.back()和$router.go()的使用区别

开发中遇到返回上一页的需求，有两个方法可选：

1.$router.back()

2.$router.go()

在使用中发现，使用$router.back()和$router.go(-1)作用相同，都是返回原页面。但如果原页面路由携带参数，使用以上两个方法返回的原页面路由参数消失，此时使用$router.back(-1)返回原页面路由参数仍存在。
