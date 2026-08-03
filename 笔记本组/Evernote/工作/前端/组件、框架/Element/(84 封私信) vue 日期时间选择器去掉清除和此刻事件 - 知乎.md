---
source: https://zhuanlan.zhihu.com/p/677505909
---
![](./_resources/(84_封私信)_vue_日期时间选择器去掉清除和此刻事件_-_知乎/229536cad61c645de7437b8dcde39d9d_MD5.jpg)

清空按钮

![](./_resources/(84_封私信)_vue_日期时间选择器去掉清除和此刻事件_-_知乎/ed7670c20309508638712f20b420a0bc_MD5.jpg)

此刻按钮

**项目需求：**去除‘清空’，‘此刻’，‘取消’等按钮

**解决方法：**

一、在[el-date-picker](https://zhida.zhihu.com/search?content_id=238687064&content_type=Article&match_order=1&q=el-date-picker&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3NzIyNjQ3MjksInEiOiJlbC1kYXRlLXBpY2tlciIsInpoaWRhX3NvdXJjZSI6ImVudGl0eSIsImNvbnRlbnRfaWQiOjIzODY4NzA2NCwiY29udGVudF90eXBlIjoiQXJ0aWNsZSIsIm1hdGNoX29yZGVyIjoxLCJ6ZF90b2tlbiI6bnVsbH0.PpUTZgFDqBzcasOwctr8-OmiNcOgdU60JzyLJqnmQxs&zhida_source=entity)标签内加入‘[popper-class](https://zhida.zhihu.com/search?content_id=238687064&content_type=Article&match_order=1&q=popper-class&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3NzIyNjQ3MjksInEiOiJwb3BwZXItY2xhc3MiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyMzg2ODcwNjQsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.CpXi3RwbCAbaOpuDjE9V7plbOo95AhFA2yOMfWQDAkU&zhida_source=entity)="date_picker"’

```text
 <el-date-picker
      popper-class="date_picker"
      v-model="value1"
      type="datetime"
      placeholder="选择日期时间">
  </el-date-picker>
```

二、在使用的页面添加CSS样式

```text
<style lang="scss">
.el-picker-panel.date_picker{
  .el-picker-panel__link-btn.el-button--text{
    display: none;
  }
}
</style>
```

**注意：**不要添加‘scoped’作用域，可以在全局设置这个样式，组件需要去除按钮，在组件上添加‘popper-class="date_picker"’即可

**解决！！！**