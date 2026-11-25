---
source: http://techbrood.com/threejs/docs/manual/introduction/Creating-a-scene.html
---
* 初始化WebGL绘图上下文
* 初始化着色器程序
* 建立模型和数据缓存
* 完成绘制和动画

包含3个基本对象： 场景（scene）, 相机（camera）, 以及一个渲染器（renderer）。 
构建基本对象
```
var scene = new THREE.Scene();
var camera = new THREE.PerspectiveCamera( 75, window.innerWidth / window.innerHeight, 0.1, 1000 );
var renderer = new THREE.WebGLRenderer();
renderer.setSize( window.innerWidth, window.innerHeight );
document.body.appendChild( renderer.domElement );
```
远景相机：perspectiveCamera(视角,长宽比,近裁剪面,远裁剪面)
        超过视椎体的部分会被裁剪

![](./_resources/初始化WebGL绘图上下文/1464141326848754.png)
保持渲染空间尺寸，但使用较低分辨率
        可以调用setSize时设置参数updateStyle为false
        比如    setSize(window.innerWidth/2, window.innerHeight/2, false)
创建几何模型->添加材料->创建网孔，承载几何模型
渲染场景：渲染循环：持续按帧绘制场景    requestAnimationFrame()可以用来替代setInterval
使用matrices编码3D变换：1.位置平移translations、2.旋转rotations、3.缩放scaling。每个对象有一个matrix保存因子
有两个方法来完成对象的矩阵变换：

1. 修改对象的 位置（position）, 四元数（quaternion）, 和缩放（scale） 属性。
2. 直接修改对象的矩阵。Matrix4 类有多个方法用来修改矩阵：
