---
source: https://segmentfault.com/a/1190000012673854
---

# [19 个 JavaScript 有用的简写技术](https://segmentfault.com/a/1190000012673854)

<https://www.sitepoint.com/shorthand-javascript-techniques/>[翻译自 sitepoint.com/shorthand-javascript-techniques/](https://www.sitepoint.com/shorthand-javascript-techniques/) [javascript](https://segmentfault.com/t/javascript/blogs) 7.8k 次阅读  ·  读完需要 25 分钟

## 1.三元操作符

当想写if...else语句时，使用三元操作符来代替。

**const** x = 20;
**let** answer;
**if** (x > 10) {
answer = 'is greater';
} **else** {
answer = 'is lesser';
}

简写：
const answer = x > 10 ? 'is greater' : 'is lesser';

也可以嵌套if语句：
const big = x > 10 ? " greater 10" : x

## 2.短路求值简写方式

当给一个变量分配另一个值时，想确定源始值不是null，undefined或空值。可以写撰写一个多重条件的if语句。

**if** (variable1 !== null || variable1 !== undefined || variable1 !== '') {
**let** variable2 = variable1;
}

或者可以使用短路求值方法：
const variable2 = variable1 || 'new';

## 3.声明变量简写方法

**let** x;
**let** y;
**let** z = 3;

简写方法：
let x, y, z=3;

## 4.if存在条件简写方法

if (likeJavaScript === true)

简写：
if (likeJavaScript)

只有likeJavaScript是真值时，二者语句才相等
如果判断值不是真值，则可以这样：

**let** a;
**if** ( a !== true ) {
`_// do something..._`
}

简写：

**let** a;
**if** ( !a ) {
`_// do something..._`
}

## 5.JavaScript循环简写方法

for (let i = 0; i < allImgs.length; i++)

简写：
for (let index in allImgs)
也可以使用Array.forEach：

**function** **logArrayElements**(element, index, array) {
console.log("a\[" \+ index + "\] = " \+ element);
}
\[2, 5, 9\].forEach(logArrayElements);
`_// logs:_`
`_// a[0] = 2_`
`_// a[1] = 5_`
`_// a[2] = 9_`

## 6.短路评价

给一个变量分配的值是通过判断其值是否为null或undefined，则可以：

**let** dbHost;
**if** (process.env.DB\_HOST) {
dbHost = process.env.DB\_HOST;
} **else** {
dbHost = 'localhost';
}

简写：
const dbHost = process.env.DB\_HOST || 'localhost';

## 7.十进制指数

当需要写数字带有很多零时（如10000000），可以采用指数（1e7）来代替这个数字：
for (let i = 0; i < 10000; i++) {}
简写：

**for** (**let** i = 0; i < 1e7; i++) {}

`_// 下面都是返回true_`
1e0 \=== 1;
1e1 \=== 10;
1e2 \=== 100;
1e3 \=== 1000;
1e4 \=== 10000;
1e5 \=== 100000;

## 8.对象属性简写

如果属性名与key名相同，则可以采用ES6的方法：
const obj = { x:x, y:y };

简写：
const obj = { x, y };

## 9.箭头函数简写

传统函数编写方法很容易让人理解和编写，但是当嵌套在另一个函数中，则这些优势就荡然无存。

**function** **sayHello**(name) {
console.log('Hello', name);
}

setTimeout(**function**() {
console.log('Loaded')
}, 2000);

list.forEach(**function**(item) {
console.log(item);
});

简写：

sayHello = name => console.log('Hello', name);

setTimeout(() => console.log('Loaded'), 2000);

list.forEach(item => console.log(item));

## 10.隐式返回值简写

经常使用return语句来返回函数最终结果，一个单独语句的箭头函数能隐式返回其值（函数必须省略{}为了省略return关键字）
为返回多行语句（例如对象字面表达式），则需要使用()包围函数体。

**function** **calcCircumference**(diameter) {
**return** Math.PI \* diameter
}

**var** func = **function** **func**() {
**return** { foo: 1 };
};

简写：

calcCircumference = diameter => (
Math.PI \* diameter;
)

**var** func = () => ({ foo: 1 });

## 11.默认参数值

为了给函数中参数传递默认值，通常使用if语句来编写，但是使用ES6定义默认值，则会很简洁：

**function** **volume**(l, w, h) {
**if** (w === undefined)
w = 3;
**if** (h === undefined)
h = 4;
**return** l \* w \* h;
}

简写：

volume = (l, w = 3, h = 4 ) => (l \* w \* h);

volume(2) _//output: 24_

## 12.模板字符串

传统的JavaScript语言，输出模板通常是这样写的。

**const** welcome = 'You have logged in as ' \+ first + ' ' \+ last + '.'

**const** db = 'http://' \+ host + ':' \+ port + '/' \+ database;

ES6可以使用反引号和${}简写：

**const** welcome = \`You have logged in as ${first} ${last}\`;

**const** db = `http://${host}:${port}/${database}`;

## 13.解构赋值简写方法

在web框架中，经常需要从组件和API之间来回传递数组或对象字面形式的数据，然后需要解构它

**const** observable = require('mobx/observable');
**const** action = require('mobx/action');
**const** runInAction = require('mobx/runInAction');

**const** store = **this**.props.store;
**const** form = **this**.props.form;
**const** loading = **this**.props.loading;
**const** errors = **this**.props.errors;
**const** entity = **this**.props.entity;

简写：

**import** { observable, action, runInAction } **from** 'mobx';

**const** { store, form, loading, errors, entity } = **this**.props;

也可以分配变量名：

**const** { store, form, loading, errors, entity:contact } = **this**.props;
`_//最后一个变量名为contact_`

## 14.多行字符串简写

需要输出多行字符串，需要使用+来拼接：

**const** lorem = 'Lorem ipsum dolor sit amet, consectetur\\n\\t'
+ 'adipisicing elit, sed do eiusmod tempor incididunt\\n\\t'
+ 'ut labore et dolore magna aliqua. Ut enim ad minim\\n\\t'
+ 'veniam, quis nostrud exercitation ullamco laboris\\n\\t'
+ 'nisi ut aliquip ex ea commodo consequat. Duis aute\\n\\t'
+ 'irure dolor in reprehenderit in voluptate velit esse.\\n\\t'

使用反引号，则可以达到简写作用：

**const** lorem = \`Lorem ipsum dolor sit amet, consectetur
`adipisicing elit, sed do eiusmod tempor incididunt`
`ut labore et dolore magna aliqua. Ut enim ad minim`
`veniam, quis nostrud exercitation ullamco laboris`
`nisi ut aliquip ex ea commodo consequat. Duis aute`
`` irure dolor in reprehenderit in voluptate velit esse.` ``

## 15.扩展运算符简写

扩展运算符有几种用例让JavaScript代码更加有效使用，可以用来代替某个数组函数。

`_// joining arrays_`
**const** odd = \[1, 3, 5\];
**const** nums = \[2 ,4 , 6\].concat(odd);

`_// cloning arrays_`
**const** arr = \[1, 2, 3, 4\];
**const** arr2 = arr.slice()

简写：

`_// joining arrays_`
**const** odd = \[1, 3, 5 \];
**const** nums = \[2 ,4 , 6, ...odd\];
console.log(nums); _// \[ 2, 4, 6, 1, 3, 5 \]_

`_// cloning arrays_`
**const** arr = \[1, 2, 3, 4\];
**const** arr2 = \[...arr\];

不像concat()函数，可以使用扩展运算符来在一个数组中任意处插入另一个数组。

**const** odd = \[1, 3, 5 \];
**const** nums = \[2, ...odd, 4 , 6\];

也可以使用扩展运算符解构：

**const** { a, b, ...z } = { a: 1, b: 2, c: 3, d: 4 };
console.log(a) _// 1_
console.log(b) _// 2_
console.log(z) _// { c: 3, d: 4 }_

## 16.强制参数简写

JavaScript中如果没有向函数参数传递值，则参数为undefined。为了增强参数赋值，可以使用if语句来抛出异常，或使用强制参数简写方法。

**function** **foo**(bar) {
**if**(bar === undefined) {
**throw** **new** Error('Missing parameter!');
}
**return** bar;
}

简写：

mandatory = () => {
**throw** **new** Error('Missing parameter!');
}

foo = (bar = mandatory()) => {
**return** bar;
}

## 17.Array.find简写

想从数组中查找某个值，则需要循环。在ES6中，find()函数能实现同样效果。

**const** pets = \[
{ type: 'Dog', name: 'Max'},
{ type: 'Cat', name: 'Karl'},
{ type: 'Dog', name: 'Tommy'},
\]

**function** **findDog**(name) {
**for**(**let** i = 0; i<pets.length; ++i) {
**if**(pets\[i\].type === 'Dog' && pets\[i\].name === name) {
**return** pets\[i\];
}
}
}

简写：

pet = pets.find(pet => pet.type ==='Dog' && pet.name === 'Tommy');
console.log(pet); _// { type: 'Dog', name: 'Tommy' }_

## 18.Object\[key\]简写

考虑一个验证函数

**function** **validate**(values) {
**if**(!values.first)
**return** false;
**if**(!values.last)
**return** false;
**return** true;
}

console.log(validate({first:'Bruce',last:'Wayne'})); _// true_

假设当需要不同域和规则来验证，能否编写一个通用函数在运行时确认？

`_// 对象验证规则_`
**const** schema = {
first: {
required:true
},
last: {
required:true
}
}

`_// 通用验证函数_`
**const** validate = (schema, values) => {
**for**(field **in** schema) {
    **if**(schema\[field\].required) {
        **if**(!values\[field\]) {
            **return** false;
        }
    }
}
**return** true;
}

console.log(validate(schema, {first:'Bruce'})); _// false_
console.log(validate(schema, {first:'Bruce',last:'Wayne'})); _// true_

现在可以有适用于各种情况的验证函数，不需要为了每个而编写自定义验证函数了

## 19.双重非位运算简写

有一个有效用例用于双重非运算操作符。可以用来代替Math.floor()，其优势在于运行更快，可以阅读此文章了解更多位运算。
Math.floor(4.9) === 4 //true

简写：
~~4.9 === 4 //true

本文翻译于SitePoint：[https://www.sitepoint.com/sho...](https://www.sitepoint.com/shorthand-javascript-techniques/)


**[CarterLi](https://segmentfault.com/u/carterli)** · 2018年01月07日

给原文挑挑错
2、 少了 variable1 = 0 的情况
4、 if (likeJavaScript === true) 和 if (likeJavaScript) 只有保证 likeJavaScript 是布尔值时才等价
5、 真心不建议使用 for\_in 遍历数组：[https://segmentfault.com/a/11...](https://segmentfault.com/a/1190000012463583)
6、 好像和第2条重了？
7、 正规名词叫做科学计数法
14、 这个真不等价，至少后者最后没有换行符和制表符。。。
18、 真心的，千万不要用 !x 代替 x === undefined，两者是不同的东西，尤其是你在写一个公用库（组件）的时候
19、 ~~x 不能代替 Math.floor(x)。~~(-4.9) => 4；Math.floor(-4.9) => 5

__ 赞 +8 回复

0 __

19、 我觉得你可能想说的是 Math.trunc，但是也代替不了。~~8000000000 => -589934592；Math.trunc(8000000000) => 8000000000。~~有32位整数限制，Math.trunc没有



**[leezii](https://segmentfault.com/u/liergou_599282ca28805)** · 2018年01月04日

您用for in 遍历数组?


**[saigyouyou](https://segmentfault.com/u/saigyouyou)** · 2018年01月05日

很不严谨
而且。。。for in遍历数组不太好吧，箭头函数也要注意上下文的问题。有些es6才支持的地方也要标一下。


**[鱼肚](https://segmentfault.com/u/clarencec)** · 2018年01月04日

学习了,整理得不错,大大.


**[Songlairui](https://segmentfault.com/u/songlairui)** · 2018年01月04日

模板语法中，反斜杠的用法，我觉得也是要提的：
例，
let a=\`\\
123\\
456
789\\
\`
a==='123456n789'


**[aaron0101](https://segmentfault.com/u/aaron0101)** · 2018年01月04日

最后一个有问题， 和 Math.floor 并不一样。可以看做是取补码的补码。它们在处理负数的时候是不一样的，比如：~~-4.9 是 -4，Math.floor(-4.9) 是 -5。


**[淡然的回忆ゝ](https://segmentfault.com/u/_5a4ec995ec06e)** · 2018年01月05日

第三个 声明变量简写方法
let x, y, z=3; 好像没有这种写法把。
我试了，这种方法只能输出z=3


**[umusly](https://segmentfault.com/u/umusly_582ad50bc13a2)** · 2018年01月05日

第二个就不对，variable1 = 0 可以吗

__ 赞 回复

0 __

00，0000都不行，我觉得需要!(null || undefined)判断


**[Ahonn](https://segmentfault.com/u/ahonn)** · 2018年01月10日

感觉很多是没有必要的简写。


**[struggle](https://segmentfault.com/u/struggle_59f8541a0fccd)** · 2018年01月11日

大部分简写是不必要的



<https://segmentfault.com/a/1190000012673854#911>[](https://segmentfault.com/a/1190000012673854#911)
**[生半夏](https://segmentfault.com/u/shengbanxia)** · 2018年02月09日

值得一提的是， .find() 只返回符合条件的第一个元素

