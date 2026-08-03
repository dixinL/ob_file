---
title: "antd 日期 moment 各种获取 月份，年份，日期，星期等方法_antd moment-CSDN博客"
source: "https://blog.csdn.net/weixin_41883384/article/details/113586915"
created: 2026-01-20
description: "本文详细介绍了Antd时间选择器中disabledDate方法的应用，包括如何限制不可选日期范围，如禁止选择过去及今天的日期。同时深入探讨了moment.js在时间处理上的多种功能，例如时间的获取、设置、格式化等。"
tags:
---
## [antd时间选择器](https://antdv.com/components/date-picker-cn/)

1. `disabledDate(current) {`
2. `// Can not select days before today and today`
3. `return current < moment().subtract(1, "day") ;//当前以前`
4. `// return current && current < moment().endOf('day');//包含当前天以前`
5. `},`

> 大于当前日期不能选 time > moment()  
> 小于当前日期不能选 time < moment().subtract(1, “days”)  
> 只能选前7后7 time < moment().subtract(7, “days”) || time > moment().add(7, ‘d’)  
> return time < moment().subtract(7, “days”) || time > moment().add(7, ‘d’)

## moment

> moment获取天的23时59分59秒可以用moment().endOf(String)，以及获取天的0时0分0秒可以用moment().startOf(‘day‘)

- 获取今天0时0分0秒
	```
	moment().startOf(‘day‘)
	```
- 获取本周第一天(周日)0时0分0秒
	```
	moment().startOf(‘week‘)
	```
- 获取本周周一0时0分0秒
	```
	moment().startOf(‘isoWeek‘)
	```
- 获取当前月第一天0时0分0秒
	```
	moment().startOf(‘month‘)
	```
- - End of Time
		```
		moment().endOf(String)
		```
		- 获取今天23时59分59秒
			```
			moment().endOf(‘day‘)
			```
		- 获取本周最后一天(周六)23时59分59秒
			```
			moment().endOf(‘week‘)
			```
		- 获取本周周日23时59分59秒
			```
			moment().endOf(‘isoWeek‘)
			```
		- 获取当前月最后一天23时59分59秒
			```
			moment().endOf(‘month‘)
			```
	- Days in Month
		```
		moment().daysInMonth()
		```
		- 获取当前月的总天数
			```
			moment().daysInMonth()
			```
	- Timestamp
		- 获取时间戳(以秒为单位)
			1. `moment().format(‘X‘) // 返回值为字符串类型`
			2. `moment().unix() // 返回值为数值型`
		- 获取时间戳(以毫秒为单位)
			1. `moment().format(‘x‘) // 返回值为字符串类型`
			2. `moment().valueOf() // 返回值为数值型`
	- Get Time
		- 获取年份
			1. `moment().year()`
			2. `moment().get(‘year‘)`
		- 获取月份
			1. `moment().month() (0~11, 0: January, 11: December)`
			2. `moment().get(‘month‘)`
		- 获取一个月中的某一天
			1. `moment().date()`
			2. `moment().get(‘date‘)`
		- 获取一个星期中的某一天
			1. `moment().day() (0~6, 0: Sunday, 6: Saturday)`
			2. `moment().weekday() (0~6, 0: Sunday, 6: Saturday)`
			3. `moment().isoWeekday() (1~7, 1: Monday, 7: Sunday)`
			4. `moment().get(‘day‘)`
			5. `mment().get(‘weekday‘)`
			6. `moment().get(‘isoWeekday‘)`
		- 获取小时
			1. `moment().hours()`
			2. `moment().get(‘hours‘)`
		- 获取分钟
			1. `moment().minutes()`
			2. `moment().get(‘minutes‘)`
		- 获取秒数
			1. `moment().seconds()`
			2. `moment().get(‘seconds‘)`
		- 获取当前的年月日时分秒
			1. `moment().toArray() // [years, months, date, hours, minutes, seconds, milliseconds]`
			2. `moment().toObject() // {years: xxxx, months: x, date: xx ...}`
	#### 设置时间
	- Set Time
		1. `moment().year(Number), moment().month(Number)...`
		2. `moment().set(String, Int)`
		3. `moment().set(Object)`
		- 设置年份
			1. `moment().year(2019)`
			2. `moment().set(‘year‘, 2019)`
			3. `moment().set({year: 2019})`
		- 设置月份
			1. `moment().month(11) (0~11, 0: January, 11: December)`
			2. `moment().set(‘month‘, 11) `
		- 设置某个月中的某一天
			1. `moment().date(15)`
			2. `moment().set(‘date‘, 15)`
		- 设置某个星期中的某一天
			1. `moment().weekday(0) // 设置日期为本周第一天（周日）`
			2. `moment().isoWeekday(1) // 设置日期为本周周一`
			3. `moment().set(‘weekday‘, 0)`
			4. `moment().set(‘isoWeekday‘, 1)`
		- 设置小时
			1. `moment().hours(12)`
			2. `moment().set(‘hours‘, 12)`
		- 设置分钟
			1. `moment().minutes(30)`
			2. `moment().set(‘minutes‘, 30)`
		- 设置秒数
			1. `moment().seconds(30)`
			2. `moment().set(‘seconds‘, 30)`
	- Add Time
		1. `moment().add(Number, String)`
		2. `moment().add(Object)`
		- 设置年份
			1. `moment().add(1, ‘years‘)`
			2. `moment().add({years: 1})`
		- 设置月份
			```
			moment().add(1, ‘months‘)
			```
		- 设置日期
			```
			moment().add(1, ‘days‘)
			```
		- 设置星期
			```
			moment().add(1, ‘weeks‘)
			```
		- 设置小时
			```
			moment().add(1, ‘hours‘)
			```
		- 设置分钟
			```
			moment().add(1, ‘minutes‘)
			```
		- 设置秒数
			```
			moment().add(1, ‘seconds‘)
			```
	- Subtract Time
		1. `moment().subtract(Number, String)`
		2. `moment().subtract(Object)`
		- 设置年份
			1. `moment().subtract(1, ‘years‘)`
			2. `moment().subtract({years: 1})`
		- 设置月份
			```
			moment().subtract(1, ‘months‘)
			```
		- 设置日期
			```
			moment().subtract(1, ‘days‘)
			```
		- 设置星期
			```
			moment().subtract(1, ‘weeks‘)
			```
		- 设置小时
			```
			moment().subtract(1, ‘hours‘)
			```
		- 设置分钟
			```
			moment().subtract(1, ‘minutes‘)
			```
		- 设置秒数
			```
			moment().subtract(1, ‘seconds‘)
			```
	#### 格式化时间
	- Format Time
		1. `moment().format()`
		2. `moment().format(String)`
		- 格式化年月日： ‘xxxx年xx月xx日‘
			```
			moment().format(‘YYYY年MM月DD日‘)
			```
		- 格式化年月日： ‘xxxx-xx-xx‘
			```
			moment().format(‘YYYY-MM-DD‘)
			```
		- 格式化时分秒(24小时制)： ‘xx时xx分xx秒‘
			```
			moment().format(‘HH时mm分ss秒‘)
			```
		- 格式化时分秒(12小时制)：‘xx:xx:xx am/pm‘
			```
			moment().format(‘hh:mm:ss a‘)
			```
		- 格式化时间戳(以秒为单位)
			```
			moment().format(‘X‘) // 返回值为字符串类型
			```
		- 格式化时间戳(以毫秒为单位)
			```
			moment().format(‘x‘) // 返回值为字符串类型
			```
	#### 比较时间
	- Difference
		```
		moment().diff(Moment|String|Number|Date|Array)
		```
		- 获取两个日期之间的时间差
			1. `let start_date = moment().subtract(1, ‘weeks‘)`
			2. `let end_date = moment()`
			4. `end_date.diff(start_date) // 返回毫秒数`
			6. `end_date.diff(start_date, ‘months‘) // 0`
			7. `end_date.diff(start_date, ‘weeks‘) // 1`
			8. `end_date.diff(start_date, ‘days‘) // 7`
			9. `start_date.diff(end_date, ‘days‘) // -7`
	#### 转化为JavaScript原生Date对象
	1. `moment().toDate()`
	2. `new Date(moment())`
	- 将Moment时间转换为JavaScript原生Date对象
		1. `let m = moment()`
		2. `let nativeDate1 = m.toDate()`
		3. `let nativeDate2 = new Date(m)`
		5. `String(nativeDate1) === String(nativeDate2) // true`
