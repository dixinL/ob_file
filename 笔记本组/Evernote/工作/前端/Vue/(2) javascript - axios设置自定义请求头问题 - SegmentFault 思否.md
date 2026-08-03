---
source: https://segmentfault.com/q/1010000009530504
---


# [axios设置自定义请求头问题](https://segmentfault.com/q/1010000009530504)

[javascript](https://segmentfault.com/t/javascript) [node.js](https://segmentfault.com/t/node.js)

先别喷我，文档我已经看了，也谷歌了，按着文档或者搜索到的答案设置出来的结果都不是我要的，main.js代码如下

    axios.interceptors.request.use(
        config => {
              // 判断是否存在token，如果存在的话，则每个http header都加上token
            // config.withCredentials = true
            config.headers['X-Token'] = 'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9hcGkuamlhamlh'
            
            return config
        },
        err => {
            return Promise.reject(err)
    })

浏览器输出的结果如下
![](./_resources/(2)_javascript_-_axios设置自定义请求头问题_-_SegmentFault_思否/bVN9s4.png)

只是多了一个Access-Control-Request-Headers:x-token
连x-token得值都没有，不应该是在头信息里多一个X-Token，与"Host"等同级的属性吗？
不应该是
X-Token: eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9hcGkuamlhamlh
这样的吗？
求解

阅读 12.7k

[评论](#) 2017-05-23 提问

[操作](#)

* [**梦想不只是梦与想**](https://segmentfault.com/u/mengxiangbuzhishimengyuxiang)：
	
	请问这个问题解决了嘛
	
	 [(2) javascript - axios设置自定义请求头问题 - SegmentFault 思否]((2)%20javascript%20-%20axios设置自定义请求头问题%20-%20SegmentFault%20思否.md#)[回复](#) 2019-06-18
	[举报](#)
	
* [**guoliping717**](https://segmentfault.com/u/guoliping717)：
	
	我也遇到了 是怎么解决的了
	
	 [(2) javascript - axios设置自定义请求头问题 - SegmentFault 思否]((2)%20javascript%20-%20axios设置自定义请求头问题%20-%20SegmentFault%20思否.md#)[回复](#) 2018-05-08
	[举报](#)
	
[展开显示更多](#)
