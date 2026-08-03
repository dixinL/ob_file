---
source: https://blog.csdn.net/ithanmang/article/details/82588856
---
原

# 75 - three.js 笔记 - 通过透明渲染设置背景图片

2018年09月10日 14:10:59 [ithanmang](https://me.csdn.net/ithanmang) 阅读数：1005

![](./_resources/75_-_three.js_笔记_-_通过透明渲染设置背景图片_-_学无止境_-_CSDN博客/embedded.svg)

#### 1、示例

示例
<https://ithanmang.gitee.io/threejs/home/201809/20180910/01-canvas-background-image.html>
效果
![](./_resources/75_-_three.js_笔记_-_通过透明渲染设置背景图片_-_学无止境_-_CSDN博客/70.png)

#### 2、实现步骤

2.1、背景图
![](./_resources/75_-_three.js_笔记_-_通过透明渲染设置背景图片_-_学无止境_-_CSDN博客/70.1.png)
2.2、设置背景
此处是给body元素设置了背景图

body {
margin: 0;
overflow: hidden; _/\* 溢出隐藏 \*/_
background: url("../../images/bgc-map.jpg") center no\-repeat;
}

设置背景图自适应，否则使用手机打开的时候不会撑满整个屏幕

body {
margin: 0;
overflow: hidden; _/\* 溢出隐藏 \*/_
background: url("../../images/bgc-map.jpg") center no\-repeat;
\-webkit\-background\-size: cover;
background\-size: cover;
}

设置setClearAlpha值，为背景透明度

_/\*_ [渲染器](https://www.baidu.com/s?wd=%E6%B8%B2%E6%9F%93%E5%99%A8&tn=24004469_oem_dg&rsv_dl=gh_pl_sl_csd) _\*/_
function initRender() {

renderer \= new THREE.WebGLRenderer({antialias: true, alpha: true});
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setClearAlpha(0.8);
document.body.appendChild(renderer.domElement);

}

setClearAlpha ( alpha : Float ) : null
设置alpha的值，范围在0 - 1.0之间

#### 3、示例代码

<!DOCTYPE html\>
<html lang\="en"\>
<head\>
<meta charset\="UTF-8"\>
<meta name\="viewport" content\="width=device-width, user-scalable=no, minimum-scale=1.0, maximum-scale=1.0"\>
<link rel\="icon" href\="../../../three.png"\>
<title\>设置渲染背景</title\>
<style\>
body {
margin: 0;
overflow: hidden; _/\* 溢出隐藏 \*/_
background: url("../../images/bgc-map.jpg") center no\-repeat;
\-webkit\-background\-size: cover;
background\-size: cover;
}
#loading {
position: fixed;
top: 50%;
left: 50%;
color: #FFFFFF;
font\-size: 20px;
margin\-top: \-30px;
margin\-left: \-40px;
}
</style\>
<script src\="../../libs/build/three-r93.js"\></script\>
<script src\="../../libs/examples/js/Detector.js"\></script\>
<script src\="../../libs/examples/js/libs/dat.gui.min.js"\></script\>
<script src\="../../libs/examples/js/libs/stats.min.js"\></script\>
<script src\="../../libs/examples/js/controls/OrbitControls.js"\></script\>
</head\>
<body\>
<p id\="loading"\>loading......</p\>
<script\>

let scene, camera, renderer, controls, guiControls;
let stats \= initStats();

_/\* 场景 \*/_
function initScene() {

scene \= new THREE.Scene();

}

_/\* 相机 \*/_
function initCamera() {

camera \= new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, [10000](https://www.baidu.com/s?wd=10000&tn=24004469_oem_dg&rsv_dl=gh_pl_sl_csd));
camera.position.set(0, 10, 120);
camera.lookAt(new THREE.Vector3(0, 0, 0));

}

_/\* 渲染器 \*/_
function initRender() {

renderer \= new THREE.WebGLRenderer({antialias: true, alpha: true});
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setClearAlpha(0.8);
document.body.appendChild(renderer.domElement);

}

_/\* 灯光 \*/_
function initLight() {

scene.add(new THREE.AmbientLight(0x0c0c0c));

let spotLight1 \= new THREE.SpotLight(0xffffff);
spotLight1.position.set(\-400, \-400, \-400);

let spotLight2 \= new THREE.SpotLight(0xffffff);
spotLight2.position.set(400, 400, 400);

_// scene.add(spotLight1);_
scene.add(spotLight2);

}

_/\* 控制器 \*/_
function initControls() {

_/\* 地图控件 \*/_
controls \= new THREE.OrbitControls(camera, renderer.domElement);

_/\* 属性参数 \*/_

}

_/\* 调试插件 \*/_
function initGui() {

guiControls \= new function () {

this.specular \= sphere.material.specular.getStyle();
this.shininess \= sphere.material.shininess;
this.clearAlpha \= renderer.getClearAlpha();
this.clearColor \= renderer.getClearColor().getStyle();

};

let gui \= new dat.GUI();
gui.addColor(guiControls, 'specular').onChange(function (e) {

sphere.material.specular.setStyle(e);

});
gui.add(guiControls,'shininess', 0, 100).onChange(function (e) {
sphere.material.shininess \= e;
});

gui.add(guiControls, 'clearAlpha', 0, 1).onChange(function (e) {
renderer.setClearAlpha(e);
});
gui.addColor(guiControls, 'clearColor').onChange(function (e) {
renderer.setClearColor(new THREE.Color(e), renderer.getClearAlpha());
});
}

_/\* 场景中的内容 \*/_
let sphere;
function initContent() {

let material \= new THREE.MeshPhongMaterial();
material.map \= new THREE.TextureLoader().load('../../textures/planets/Earth.png');
material.normalMap \= new THREE.TextureLoader().load('../../textures/planets/EarthNormal.png');
material.specularMap \= new THREE.TextureLoader().load('../../textures/planets/EarthSpec.png', function () {
removeLoading();
});
material.specular \= new THREE.Color(0x3366ff);
material.shininess \= 2;
let sphereGeometry \= new THREE.SphereGeometry(40, 50, 50);

sphere \= new THREE.Mesh(sphereGeometry, material);

scene.add(sphere);

}

_/\* 移除加载元素 \*/_
function removeLoading() {

document.getElementById('loading').style.display \= 'none';

}

_/\* 性能插件 \*/_
function initStats() {

let stats \= new Stats();

document.body.appendChild(stats.domElement);

return stats;

}

_/\* 窗口变动触发 \*/_
function onWindowResize() {

camera.aspect \= window.innerWidth / window.innerHeight;
camera.updateProjectionMatrix();
renderer.setSize(window.innerWidth, window.innerHeight);

}

_/\* 数据更新 \*/_
function update() {

stats.update();
controls.update();

if (sphere) {

sphere.rotateY(0.001);

}

}

_/\* 初始化 \*/_
function init() {

if (!Detector.webgl) Detector.addGetWebGLMessage();

initScene();
initCamera();
initRender();
initLight();
initControls();
initContent();
initGui();

_/\* 监听事件 \*/_
window.addEventListener('resize', onWindowResize, false);

}

_/\* 循环渲染 \*/_
function animate() {

requestAnimationFrame(animate);
renderer.render(scene, camera);
update();

}

_/\* 初始加载 \*/_
(function () {
console.log("three init start...");

init();
animate();

console.log("three init end...");
})();

</script\>
</body\>
</html\>
