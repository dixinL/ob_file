---
title: "Zent - 源自有赞微商城的 React 组件库"
source: "https://segmentfault.com/a/1190000011947689"
published: 2017-11-10
created: 2026-01-20
description: "Zent ( ˈzent ) 是有赞 PC 端 Web UI 规范的 React 实现版本，提供了一整套基础的 UI 组件以及常用的__业务组件__。通过 Zent，可以快速搭建出风格统一的页面..."
tags:
  - "clippings"
---
[Zent ( ˈzent )](https://link.segmentfault.com/?enc=bfXNydjo1ea%2F6DDj9F0bwg%3D%3D.RRFWzaQfhlsyuhl%2FHqIcHBfbbY4WdD8zdFjw4rLI2KO8CO0%2FHWoawkhIgetdbW1S) 是有赞 PC 端 Web UI 规范的 React 实现版本，提供了一整套基础的 UI 组件以及常用的\_\_业务组件\_\_。通过 Zent，可以快速搭建出风格统一的页面，提升开发效率。目前我们有 45+ 组件，其中包括 [`Design`](https://link.segmentfault.com/?enc=a%2Fo16x%2BuJ%2FtbvW%2FBorxpGw%3D%3D.RsBD34t2kec8kvd3UYhNw5qqXE0RD%2FWS%2BYD07WthECpX%2BGo1ONj4ewFbiJw%2FeHwP8uezYe6IYb5bHgJW9PkfVg%3D%3D) 以及 [`SKU`](https://link.segmentfault.com/?enc=PufrB%2FR1k1JYIjIFJZHLiA%3D%3D.1f1SkPMHZrvqhB3yrKZ8fje4GL7IqtJtvGjTJvIOt5WedsuTG%2FmCssdyZ917DFSOiXBZpvSC2EzIsMT7zkMRxA%3D%3D) 等实用的业务组件。这些组件都已经在有赞的各类 PC 业务中广泛使用，我们会在此基础上，持续开发更多实用的新组件。

我们的目标是做东半球最好的 React 组件库，让 React 开发更快、更简单。

## 一、特性

- 一套完整的 UI 组件库，组件都经过有赞的业务检验，实用又靠谱。
- 完善的中英文文档，每个组件都有详细的 API 说明以及可以运行的示例。
- 内置了 TypeScript 类型定义文件。
- Zent 支持 [自定义主题](https://link.segmentfault.com/?enc=aVPDiXS9ZaIO0s7G8N2tsA%3D%3D.70g%2FLBJxSbtyeKrsA1OFHXSH1S9dNkrOUsIlM2VDl7hTt9FYGWWCkT4AqFdhdxkI1ATEHQWdwJ5GnEZiPpNuEQ%3D%3D) ，通过我们提供的工具你可以在不修改代码的情况下将组件库的整体色调改成你想要的任何颜色。

![](./_resources/Zent_-_源自有赞微商城的_React_组件库/99be396145307807a822a45b16f220bd_MD5.png)

- 一套有赞设计师绘制的图标库。
- 单测覆盖率在 90% 以上。
- 提供了一个 [babel 插件](https://link.segmentfault.com/?enc=ILSBKhI5U0yj9VhpnB6hNA%3D%3D.Qon3lc8uboKIhdRui2NEjKrFznFXT09JxukG%2BLzVzcEM%2FPJPwX8zGMBgKIHwcRY57VFglzPxKQv4DKrPyWnBAJWW1%2FFSmJoegv1I56meQ%2BE%3D) 自动化按需加载代码，只引入使用到的 JavaScript 以及 CSS 文件，减小 bundle 体积。

## 二、我们的优势: 丰富实用的组件

![](./_resources/Zent_-_源自有赞微商城的_React_组件库/5b181770ecd3fdbb95b8ea3b75a2e0ae_MD5.png)

下面是一些组件的简单展示，另外我们也提供了一些 [项目示例](https://link.segmentfault.com/?enc=ATx2cu102iFW6eg4oT%2FK1w%3D%3D.FeJCLGuVffF3JqaePS7UYgMBSOrJDkKq5tXLA6HqxgXflS1e5aBvwvQ%2FN4quAs0qH6HgbWCfuLDzzDGx4SgTDw%3D%3D) ，可以帮助你快速使用 Zent 搭建一个页面。

### 时间选择

做过 Web 开发的都知道浏览器原生的时间选择组件不仅不好用，还有各种兼容性问题。为了解决这些问题，Zent 提供了一套自己的时间选择组件，包括日期选择、周选择组件、月选择以及时间区间选择。为了适应不同场景的需求，时间区间选择还提供了两种不同的交互模式。

![](./_resources/Zent_-_源自有赞微商城的_React_组件库/2971ca5a8e3c533a50a3ae68a1a7efba_MD5.png)

### 颜色选择器

和时间选择一样，颜色选择在 Web 上也是一个问题，Zent 同样提供了一个功能强大又方便的颜色选择组件。

![](./_resources/Zent_-_源自有赞微商城的_React_组件库/edf146d4f4ff4d4c58f368c95dbb5305_MD5.png)

除了常用的基础组件，Zent 还提供了丰富的\_\_业务组件\_\_，开发者可以使用这些组件快速实现业务功能。

### 微页面编辑

我们还开源了有赞的微页面编辑组件，支持自定义微页面内的组件，让你轻轻松松写出一个WebApp，让普通用户也可以搭建含动态数据的页面的。

![](./_resources/Zent_-_源自有赞微商城的_React_组件库/d5bc6b39e68428510a481c5b122993d6_MD5.png)

### SKU 选择

商品规格是商品很重要的一个属性，Zent 的 SKU 选择组件封装了商品规格选择的逻辑，让你从复杂的交互中解放出来，有更多精力去优化业务的实现。

![](./_resources/Zent_-_源自有赞微商城的_React_组件库/4b0670a46ea721bdcfcc14fe54da82f3_MD5.gif)

### 省市区选择

Zent 也提供了地址输入中常用的省市区选择组件，这个功能是由级联选择组件实现的。级联选择组件不仅仅可以用来实现省市区选择，很多有层次关系的内容选择都可以通过这个交互实现，例如店铺的主营业务类目选择等。

![](./_resources/Zent_-_源自有赞微商城的_React_组件库/393256cc85bd76e11d376b044dc87f1d_MD5.gif)

我们会继续开放更多基于 Zent 的实用业务组件，敬请期待。

## 三、展望

Zent 还有不少功能没有完善，例如还没有 [动画基础设施](https://link.segmentfault.com/?enc=4ycHf8M1ZMsGs6wk%2F0nEHg%3D%3D.Ndrj6sbiNYdU4U1zmWcMlJ3N4dsyvzxPJPJbuiqZUx%2B8HQyhAmWEpk6bCdDxS2Xv) ，很期待得到大家的批评和帮助，一起打造一个更完善、更好用的 Zent。

完整代码请移步 [Github](https://link.segmentfault.com/?enc=NC%2BUqv9wcTp1JPCp%2BVr0xw%3D%3D.hHiwruGm6%2BU4N%2BQ70cJWiU508e6OvrMMtQ%2FY7ajiLqc%3D) ，使用指南请移步 [文档网站](https://link.segmentfault.com/?enc=4RzMYvclLoPg9CzkHBouoA%3D%3D.FWms490uEIHN0jMzH9OVqk7sz0SYAjm2Uhb0vKrMwx9XjevOKU8QKrNcIIKtbGjJ) 。

> 本文首发于 [有赞技术博客](https://link.segmentfault.com/?enc=ObdSSsDA6b0Tv9U0Gowkcg%3D%3D.EYc6GhvO7kUapSV73KvjBMx0Y9WmzqVMtSHeO1f8chivwj16NakaZuvdtVu006cjp7nrgZjCgL9oZNV9SGYtcQ%3D%3D) 。