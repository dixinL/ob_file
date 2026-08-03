---
title: "[Vue warn]: Failed to resolve component vue3中引入element报错_failed to resolve component: el-row-CSDN博客"
source: "https://blog.csdn.net/yiself/article/details/119421773"
created: 2026-01-26
description: "在 Vue3 项目中尝试引入 ElementUI 出现错误，问题在于引用和挂载的顺序。修正方法是先使用 `use` 或 `component` 添加引用，然后进行全局挂载。通过调整引入顺序，成功解决了报错问题，确保了 ElementUI 在 Vue3 环境下正常工作。"
tags:
  - "#vue3"
  - "#elementui"
  - "#报错"
---
## 报错

在vue3项目中引入[elementUI](https://so.csdn.net/so/search?q=elementUI&spm=1001.2101.3001.7020)出错  
![](./_resources/Vue_warn_Failed_to_resolve_component_vue3中引入element报错_failed_to_resolve_component_el-row-CSDN博客/14362a720ca672a39de72f149e217488_MD5.png)

## 原因

需要先添加引用(use/[component](https://so.csdn.net/so/search?q=component&spm=1001.2101.3001.7020))再挂载

##### 修改前

![](./_resources/Vue_warn_Failed_to_resolve_component_vue3中引入element报错_failed_to_resolve_component_el-row-CSDN博客/1eb200dae31033005fd8a0711bf7832a_MD5.png)

##### 修改后

报错解决  
![](./_resources/Vue_warn_Failed_to_resolve_component_vue3中引入element报错_failed_to_resolve_component_el-row-CSDN博客/a73ea2e5bacb6a457cfb48dd69f8171c_MD5.png)

![](./_resources/Vue_warn_Failed_to_resolve_component_vue3中引入element报错_failed_to_resolve_component_el-row-CSDN博客/da108ae6f24f758c885f79a82b26b020_MD5.png)
