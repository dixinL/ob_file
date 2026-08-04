---
source: https://blog.csdn.net/weixin_43586120/article/details/89456183
---

#### 1、概念

**闭包函数：**声明在一个函数中的函数，叫做[闭包](https://so.csdn.net/so/search?q=%E9%97%AD%E5%8C%85&spm=1001.2101.3001.7020)函数。

**闭包：**内部函数总是可以访问其所在的外部函数中声明的参数和变量，即使在其外部函数被返回（寿命终结）了之后。

#### 2、特点

  让外部访问函数内部变量成为可能；

  局部变量会常驻在内存中；

  可以避免使用全局变量，防止全局变量污染；

  会造成内存泄漏（有一块内存空间被长期占用，而不被释放）

#### 3、**闭包的创建：**­­­

闭包就是可以创建一个独立的环境，每个闭包里面的环境都是独立的，互不干扰。闭包会发生内存泄漏，**每次外部函数执行的时 候，外部函数的引用地址不同，都会重新创建一个新的地址。**但凡是当前活动对象中有被内部子集引用的数据，那么这个时候，这个数据不删除，保留一根指针给内部活动对象。

闭包内存泄漏为： key = value，key 被删除了 value 常驻内存中; 局部变量闭包升级版（中间引用的变量） => 自由变量；

上面的都是什么鬼，是人话么，能看懂早就看懂了，生气······

不过，答应我，看完例子再回看上面的概念，会理解的更！透！彻！

#### \---------------------------------------------我是容易看懂的分界线-----------------------------------------------

#### **4、闭包的应用场景**

## **结论：****闭包找到的是同一地址中父级函数中对应变量最终的值**

**最终秘诀就这一句话，每个例子请自行带入这个结论！！！！！！！！！！！！！**

**/\* 例子1 \*/**

    1function funA(){2  var a = 10;  // funA的活动对象之中;3  return function(){   //匿名函数的活动对象;4        alert(a);5  }6}7var b = funA();8b();  //10

**/\* 例子2 \*/**

    1function outerFn(){2  var i = 0; 3  function innerFn(){4      i++;5      console.log(i);6  }7  return innerFn;8}9var inner = outerFn();  //每次外部函数执行的时候,都会开辟一块内存空间,外部函数的地址不同，都会重新创建一个新的地址10inner();11inner();12inner();13var inner2 = outerFn();14inner2();15inner2();16inner2();   //1 2 3 1 2 3

**/\* 例子3 \*/**

    1var i = 0;2function outerFn(){3  function innnerFn(){4       i++;5       console.log(i);6  }7  return innnerFn;8}9var inner1 = outerFn();10var inner2 = outerFn();11inner1();12inner2();13inner1();14inner2();     //1 2 3 4

**/\* 例子4 \*/**

    1function fn(){2	var a = 3;3	return function(){4		return  ++a;                                     5	}6}7alert(fn()());  //48alert(fn()());  //4    

**/\* 例子5 \*/**

    1function outerFn(){2var i = 0;3  function innnerFn(){4      i++;5      console.log(i);6  }7  return innnerFn;8}9var inner1 = outerFn();10var inner2 = outerFn();11inner1();12inner2();13inner1();14inner2();    //1 1 2 2

**/\* 例子6 \*/**

    1(function() { 2  var m = 0; 3  function getM() { return m; } 4  function seta(val) { m = val; } 5  window.g = getM; 6  window.f = seta; 7})(); 8f(100);9console.info(g());   //100  闭包找到的是同一地址中父级函数中对应变量最终的值

**/\* 例子7 \*/**

    1function a() { 2  var i = 0; 3  function b() { alert(++i); } 4  return b; 5} 6var c = a(); 7c();      //1 8c();      //2 

**/\* 例子8 \*/**

    1function f() { 2  var count = 0; 3  return  function() { 4      count++; 5      console.info(count); 6  } 7} 8var t1 = f();9t1();     //1 10t1();     //2 11t1();     //3 

**/\* 例子9 \*/**

    1var add = function(x) { 2  var sum = 1; 3  var tmp = function(x) { 4      sum = sum + x; 5      return tmp;    6  } 7  tmp.toString = function() { 8      return sum; 9  }10  return tmp; 11} 12alert(add(1)(2)(3));     //6

**/\* 例子10 \*/**

    1var lis = document.getElementsByTagName("li");2for(var i=0;i<lis.length;i++){3  (function(i){4      lis[i].onclick = function(){5           console.log(i);6      };7  })(i);       //事件处理函数中闭包的写法8}  

**/\* 例子11 \*/**

    1function m1(){2     var x = 1;3     return function(){4          console.log(++x);5     }6}7 8m1()();   //29m1()();   //210m1()();   //211 12var m2 = m1();13m2();   //214m2();   //315m2();   //4

**/\* 例子12 \*/**

    1var  fn=(function(){2   var  i=10;3   function  fn(){4      console.log(++i);5   }6   return   fn;7})() 8fn();   //119fn();   //12

**/\* 例子13 \*/**

    1function love1(){2     var num = 223;3     var me1 = function() {4           console.log(num);5     }6     num++;7     return me1;8}9var loveme1 = love1();10loveme1();   //输出224

**/\* 例子14 \*/**

    1function fun(n,o) {2    console.log(o);3    return {4         fun:function(m) {5               return fun(m,n);6         }7    };8}9var a = fun(0);  //undefined10a.fun(1);  //0  11a.fun(2);  //0  12a.fun(3);  //0  13var b = fun(0).fun(1).fun(2).fun(3);   //undefined  0  1  214var c = fun(0).fun(1);  15c.fun(2);  16c.fun(3);  //undefined  0  1  1

**/\* 例子15 \*/**

    1function fn(){2   var arr = [];3   for(var i = 0;i < 5;i ++){4	 arr[i] = function(){5		 return i;6	 }7   }8   return arr;9}10var list = fn();11for(var i = 0,len = list.length;i < len ; i ++){12   console.log(list[i]());13}  //5 5 5 5 5

**/\* 例子16 \*/**

    1function fn(){2  var arr = [];3  for(var i = 0;i < 5;i ++){4	arr[i] = (function(i){5		return function (){6			return i;7		};8	})(i);9  }10  return arr;11}12var list = fn();13for(var i = 0,len = list.length;i < len ; i ++){14  console.log(list[i]());15}  //0 1 2 3 4
