---
source: https://segmentfault.com/q/1010000007441436
---

**曦岩**](https://segmentfault.com/u/yan_5821cbeb49317)

# [请问怎么给echarts 圆环图绿色部分设置渐变色呀。](https://segmentfault.com/q/1010000007441436)

[echarts](https://segmentfault.com/t/echarts)

![](./_resources/(1)_请问怎么给echarts_圆环图绿色部分设置渐变色呀。_-_SegmentFault_思否/bVFn0Y.png)

阅读 10.4k

[评论](#) 更新于 2017-01-13

[操作](#)

* [**Mrlonely**](https://segmentfault.com/u/mrlonely_59fc08172933b)：
	
	你好，请问你这个绿色部分怎么实现渐变色的
	
	 [(1) 请问怎么给echarts 圆环图绿色部分设置渐变色呀。 - SegmentFault 思否]((1)%20请问怎么给echarts%20圆环图绿色部分设置渐变色呀。%20-%20SegmentFault%20思否.md#)[回复](#) 2018-04-08
	[举报](#)
	

2 个回答

data:\[

                {value:35, name:'直接访问',itemStyle:{
                    color: {
                        type: 'linear',
                        x: 0,
                        y: 0,
                        x2: 1,
                        y2: 1,
                        colorStops: [//{
                        //     offset: 0, color: 'red' // 0% 处的颜色
                        // }, 
                         {offset: 0.2, color: '#000' // 0% 处的颜色
                          }, 
                        //  {offset: 0.5, color: 'green' // 0% 处的颜色
                        //  }, 
                        {
                            offset: 1, color: 'blue' // 100% 处的颜色
                        }],
                        globalCoord: true // 缺省为 false
                    }
                },
                },
                {value:350, name:'邮件营销'},

![](./_resources/(1)_请问怎么给echarts_圆环图绿色部分设置渐变色呀。_-_SegmentFault_思否/bVbdDdi.png)

[评论](#) [赞赏](#) 2018-07-11


饼状图就可以实现啊~ 官网有很多例子~ 一共两部分 一部分17% 另一部分83% 中间的内容可以通过title居中显示...

[评论](#) [赞赏](#) 2017-01-13


##### 撰写回答

你正在回答问题

如果你是要询问细节或提出修改意见时，请使用内容下方的“评论”功能

	同步到微博 [请先绑定](https://segmentfault.com/user/oauth/weibo)

想更快解决问题？你还可以 [邀请回答](#)
