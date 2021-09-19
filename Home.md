## Ant Design 组件封装

1. 树结构数据处理之函数总汇

   (1) [代码展示](https://github.com/zptime/blog/issues/1)

   (2) [实例演示](https://github.com/zptime/blog/issues/8)

   (3) [文档说明](https://github.com/zptime/blog/wiki/%E7%A9%BF%E6%A2%AD%E6%A1%86%E6%95%B0%E6%8D%AE%E5%A4%84%E7%90%86%E6%80%BB%E6%B1%87)

2. 单树穿梭框

   基础介绍：基于`Ant Transfer`稍加改造而成，左侧是省市列表，右侧仅展示城市数据

   (1) [代码展示](https://github.com/zptime/blog/issues/4)

   (2) [实例演示](https://github.com/zptime/blog/issues/5)

   (3) [文档说明](https://github.com/zptime/blog/wiki/Ant-Design-Transfer-%E7%9C%81%E5%B8%82%E7%A9%BF%E6%A2%AD%E6%A1%86)

3. [省市]双树穿梭框

   基础介绍：仿造原组件“造轮子”，左右侧均是省市列表数据。仅支持二级的省市穿梭框：已选数据不在源数据框显示

   (1) [代码展示](https://github.com/zptime/blog/issues/6)

   (2) [实例演示](https://github.com/zptime/blog/issues/7)

   (3) [文档说明](https://github.com/zptime/blog/wiki/Ant-Design-Transfer-%E5%8F%8C%E6%A0%91%E7%A9%BF%E6%A2%AD%E6%A1%86%E2%80%9C%E9%80%A0%E8%BD%AE%E5%AD%90%E2%80%9D)
 
4. [部门]双树穿梭框：支持部门 n 级的部门穿梭框：已选数据仍在源数据框显示，但是禁止操作，而且显示已配置

5. 列表穿梭框

   基础介绍：“造轮子”，新版 UI 穿梭框，用于职级列表。去除了中间的左右移动，直接选中右移，删除左移动；已选数据显示已配置，禁止操作；支持关键词过滤。

   (1) [代码展示](https://github.com/zptime/blog/issues/2)

   (2) [实例演示](https://github.com/zptime/blog/issues/3)

   (3) [文档说明](https://github.com/zptime/blog/wiki/Ant-Design-Transfer-%E7%A9%BF%E6%A2%AD%E6%A1%86%E7%BB%84%E4%BB%B6%E2%80%9C%E9%80%A0%E8%BD%AE%E5%AD%90%E2%80%9D)

6. [organizeTransfer]组织架构穿梭框：与接口配合，实现层级查询；与接口配合，实现过滤；支持部门和成员同时选择，当前页展示直接子部门和部门成员；查询关键词高亮；操作长度省略号。
7. [compose]组织架构列表：
   (1) 部门树：添加操作栏
   (2)职级列表：操作栏
   (3)搜索列表：部门+职级+成员；分别分页查询；操作栏功能
8. [PaginationSelect]select 单选选择框：支持分页，前端分页，解决卡顿问题；过滤
9. [MultiPaginationSelect]select 多选选择框：支持分页，前端分页，解决卡顿问题；过滤
10. [[MTextarea]textarea 文本框添加字数计数功能](https://github.com/zptime/blog/wiki/Ant-Design-Vue-Textarea-%E2%80%9C%E5%AD%97%E6%95%B0%E7%BB%9F%E8%AE%A1%E2%80%9D)
11. [RangeTimePicker]自定义时间选择器
12. [TimePicker]自定义时间选择器
13. [MultiSwitch]switch 组件
14. [treeSelect]：部门树支持异步加载数据，结合接口；过滤查询，也要配合接口


## 组件使用

1. [Ant Design FormModel 表单校验](https://github.com/zptime/blog/wiki/Ant-Design-FormModel-%E8%A1%A8%E5%8D%95%E6%A0%A1%E9%AA%8C)
2. [实用的 Vue.Draggable 拖拽插件](https://github.com/zptime/blog/wiki/%E5%AE%9E%E7%94%A8%E7%9A%84-Vue.Draggable-%E6%8B%96%E6%8B%BD%E6%8F%92%E4%BB%B6)
3. [实用的 vue dragging（awe dnd） 拖拽插件](https://github.com/zptime/blog/wiki/%E5%AE%9E%E7%94%A8%E7%9A%84-vue-dragging%EF%BC%88awe-dnd%EF%BC%89-%E6%8B%96%E6%8B%BD%E6%8F%92%E4%BB%B6)

## 前端性能优化及重构

可能刚开始是某个组件单独使用，但随着项目的迭代，类似的东西越来越多。而我们开发时可能为了赶进度，没那么多时间考虑代码质量，也没法考虑的那么全面。最终还是需要进行适度的代码优化及重构，但是重构也不是说必须一下全部搞完，也需要考虑重构的代价，特别是一些运行很久的代码，里面肯定有很多踩坑的过程。对于自己完全熟悉的代码，可以一步一步来，免得影响正常的项目迭代。

### 前端重构之 CSS 优化

1. 公共样式代码抽取
2. scss/sass 函数及其他属性的合理使用，目前只用到了变量和嵌套，还有其他好的属性可以用于项目开发中，提升性能。
3. scoped 的合理使用

### 前端重构之模块化

1. 公共代码提取
2. 页面代码太长，一般不会超过 300 行吧，进行合理的模块化
3. 通用组件提取封装：如 loading 加载中，empty 空组件等
4. 组件数据请求方式更改：像哪个成员选择框，基本都是一样的，数据源请求可以直接封装在组件内，免得每处都要写一遍，本来就是定制化组件。

### 前端重构之代码重构

1. if/else 改造
2. 一个函数只干一件事，函数重构
3. 余露以前重构考虑的那些，找一下

### 前端性能优化实战，减少包大小，提高打包速度

1. quasar 去除
2. ant design vue 按需引入
3. 组件，页面按需引入
4. gzip 压缩配置

## 权限控制（自定义指令实现）

1. 菜单路由：页面级别权限控制
2. 按钮禁用：按钮级别权限控制
3. title 内容是否显示

## 基础知识

1. CSS
2. JS
3. HTML
4. 网络
5. vue
6. nodejs
7. 打包工具，webpack，gulp
8. react
