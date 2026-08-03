---
title: "element-ui的分页,添加首页、尾页,跳转按钮_element分页首页-CSDN博客"
source: "https://blog.csdn.net/hong521520/article/details/118546557"
created: 2026-01-21
description: "本文介绍如何使用HTML和Element-UI库创建分页效果，包括基本代码展示、首页和尾页的自定义跳转方法，以及样式定制。同时，探讨了如何在前端开发中管理分页组件和处理当前页变化事件。"
tags:
---
**要实现这要一个分页的效果**  
![](./_resources/element-ui的分页,添加首页、尾页,跳转按钮_element分页首页-CSDN博客/cf252f8b44101d638e944bcd7c005311_MD5.png)  
**HTML分页代码**

```
<div class="user-pagination">
     <el-button type="button" @click="jumpFirstPage" class="my-btn">首页</el-button>
     <el-pagination ref="pagination"
        background prev-text="上一页" next-text="下一页"
        layout="prev, pager, next, slot"
        @current-change="handleCurrentChange"
        :current-page="currentPage"
        :total="total"
        :page-size="searchForm.pageSize"
        style="display: inline-block;padding-left: 0px;">
     </el-pagination>
     <el-button type="button" @click="jumpLastPage" class="my-btn" style="margin: 0px 5px">尾页</el-button>
   </div>
```

**element-ui默认跳转方法**

```
handleCurrentChange(cpage) {
    this.currentPage= cpage;
},
```

**添加首页、尾页跳转方法`直接复制即可用:`**

```
jumpFirstPage () {
    this.$refs.pagination.handleCurrentChange(1);
    this.$emit('handleCurrentChange', 1);
},
jumpLastPage () {
    let font = this.$refs.pagination
    let cpage = Math.ceil(font.total / font.pageSize);
    font.handleCurrentChange(cpage);
}
```

具体的样式问题根据自己的需求进行改写就可以了  

