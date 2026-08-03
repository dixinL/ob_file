---
source: https://blog.csdn.net/qq_30100043/article/details/76177338
---
原

# 15 Three.js实现阴影效果

2017年07月27日 11:21:50 [专注前端30年](https://me.csdn.net/qq_30100043) 阅读数：2509

 版权声明：本文为博主原创文章，未经博主允许不得转载。 https://blog.csdn.net/qq\_30100043/article/details/76177338

案例查看地址：<http://www.wjceo.com/blog/threejs/2018-02-12/17.html>

作为webgl的插件，three.js肯定没有原生webgl那样，添加一个阴影这么费劲。所以，经过博主一小时的研究（笨人不聪明，已经是极限速度了）。终于将阴影效果做了出来，并且还发现一些容易犯错的地方。先上张图避避邪：

![](./_resources/15_Three.js实现阴影效果_-_现在学习也不晚_-_CSDN博客/Center.png)

实现这个效果其实很简单，只需要设置几个属性就可以实现当前的效果。而上面的材质问题我将放到下一节：

（1）首先需要告诉渲染器我需要阴影，你给我生成阴影：

    renderer.shadowMap.enabled = true;

（2）然后告诉灯光，我需要阴影：

     light.castShadow = true;

（3）告诉模型哪些需要投射阴影：

    1//告诉球需要投射阴影2        sphere.castShadow = true;3//告诉立方体需要投射阴影4        cube.castShadow = true;

（4）最后告诉最底下的平面长方形你要接受阴影：

    plane.receiveShadow = true;

上面四步只要设置好了，就可以实现阴影的效果了。

注意事项：你的模型的材质一定要选择对灯光有反应的材质，要不然不会出现效果，博主就是因为这个问题导致好长时间没有整出来阴影。

案例全部代码：

    1<!DOCTYPE html>2<html lang="en">3<head>4    <meta charset="UTF-8">5    <title>Title</title>6    <style type="text/css">7        html, body {8            margin: 0;9            height: 100%;10        }11 12        canvas {13            display: block;14        }15 16    </style>17</head>18<body onload="draw();">19 20</body>21<script src="build/three.js"></script>22<script src="examples/js/controls/TrackballControls.js"></script>23<script src="examples/js/libs/stats.min.js"></script>24<script>25    var renderer;26    function initRender() {27        renderer = new THREE.WebGLRenderer({antialias:true});28        renderer.setSize(window.innerWidth, window.innerHeight);29        //告诉渲染器需要阴影效果30        renderer.shadowMap.enabled = true;31        renderer.shadowMap.type = THREE.PCFSoftShadowMap; // 默认的是，没有设置的这个清晰 THREE.PCFShadowMap32        document.body.appendChild(renderer.domElement);33    }34 35    var camera;36    function initCamera() {37        camera = new THREE.PerspectiveCamera(45, window.innerWidth/window.innerHeight, 0.1, 1000);38        camera.position.set(0, 40, 100);39        camera.lookAt(new THREE.Vector3(0,0,0));40    }41 42    var scene;43    function initScene() {44        scene = new THREE.Scene();45    }46 47    var light;48    function initLight() {49        scene.add(new THREE.AmbientLight(0x444444));50 51        light = new THREE.SpotLight(0xffffff);52        light.position.set(60,30,0);53 54        //告诉平行光需要开启阴影投射55        light.castShadow = true;56 57        scene.add(light);58    }59 60    function initModel() {61        //上面的球62        var sphereGeometry = new THREE.SphereGeometry(5,20,20);63        var sphereMaterial = new THREE.MeshStandardMaterial({color:0x7777ff});64 65        var sphere = new THREE.Mesh(sphereGeometry, sphereMaterial);66        sphere.position.y = 5;67 68        //告诉球需要投射阴影69        sphere.castShadow = true;70 71        scene.add(sphere);72 73        //辅助工具74        var helper = new THREE.AxisHelper(10);75        scene.add(helper);76 77        //立方体78        var cubeGeometry = new THREE.CubeGeometry(10,10,8);79        var cubeMaterial = new THREE.MeshLambertMaterial({color:0x00ffff});80 81        var cube = new THREE.Mesh(cubeGeometry, cubeMaterial);82        cube.position.x = 25;83        cube.position.y = 5;84        cube.position.z = -5;85 86        //告诉立方体需要投射阴影87        cube.castShadow = true;88 89        scene.add(cube);90 91        //底部平面92        var planeGeometry = new THREE.PlaneGeometry(100,100);93        var planeMaterial = new THREE.MeshStandardMaterial({color:0xaaaaaa});94 95        var plane = new THREE.Mesh(planeGeometry, planeMaterial);96        plane.rotation.x = - 0.5 * Math.PI;97        plane.position.y = -0;98 99        //告诉底部平面需要接收阴影100        plane.receiveShadow = true;101 102        scene.add(plane);103 104    }105 106    //初始化性能插件107    var stats;108    function initStats() {109        stats = new Stats();110        document.body.appendChild(stats.dom);111    }112 113    //用户交互插件 鼠标左键按住旋转，右键按住平移，滚轮缩放114    var controls;115    function initControls() {116        controls = new THREE.TrackballControls( camera );117        //旋转速度118        controls.rotateSpeed = 5;119        //变焦速度120        controls.zoomSpeed = 3;121        //平移速度122        controls.panSpeed = 0.8;123        //是否不变焦124        controls.noZoom = false;125        //是否不平移126        controls.noPan = false;127        //是否开启移动惯性128        controls.staticMoving = false;129        //动态阻尼系数 就是灵敏度130        controls.dynamicDampingFactor = 0.3;131        //未知，占时先保留132        //controls.keys = [ 65, 83, 68 ];133        controls.addEventListener( 'change', render );134    }135 136    function render() {137        renderer.render( scene, camera );138    }139 140    //窗口变动触发的函数141    function onWindowResize() {142 143        camera.aspect = window.innerWidth / window.innerHeight;144        camera.updateProjectionMatrix();145        controls.handleResize();146        render();147        renderer.setSize( window.innerWidth, window.innerHeight );148 149    }150 151    function animate() {152        //更新控制器153        render();154 155        //更新性能插件156        stats.update();157 158        controls.update();159 160        requestAnimationFrame(animate);161    }162 163    function draw() {164        initRender();165        initScene();166        initCamera();167        initLight();168        initModel();169        initControls();170        initStats();171 172        animate();173        window.onresize = onWindowResize;174    }175</script>176</html>
