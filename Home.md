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

   (2)[职级列表](https://github.com/zptime/blog/wiki/%E5%8F%AF%E6%93%8D%E4%BD%9C%E7%9A%84%E6%97%A0%E9%99%90%E9%95%BF%E8%99%9A%E6%8B%9F%E5%88%97%E8%A1%A8%E7%BB%84%E4%BB%B6)：操作栏

   (3)搜索列表：部门+职级+成员；分别分页查询；操作栏功能
8. [PaginationSelect]select 单选选择框：支持分页，前端分页，解决卡顿问题；过滤
9. [MultiPaginationSelect]select 多选选择框：支持分页，前端分页，解决卡顿问题；过滤
10. [[MTextarea]textarea 文本框添加字数计数功能](https://github.com/zptime/blog/wiki/Ant-Design-Vue-Textarea-%E2%80%9C%E5%AD%97%E6%95%B0%E7%BB%9F%E8%AE%A1%E2%80%9D)
11. [RangeTimePicker]自定义时间选择器
12. [TimePicker]自定义时间选择器
13. [MultiSwitch]switch 组件
14. [treeSelect]：部门树支持异步加载数据，结合接口；过滤查询，也要配合接口
15. [Switch 中英文开关组件](https://github.com/zptime/blog/wiki/Switch-%E2%80%9C%E4%B8%AD%E8%8B%B1%E6%96%87%E2%80%9D%E5%BC%80%E5%85%B3%E7%BB%84%E4%BB%B6)


## 组件使用

1. [Ant Design FormModel 表单校验](https://github.com/zptime/blog/wiki/Ant-Design-FormModel-%E8%A1%A8%E5%8D%95%E6%A0%A1%E9%AA%8C)
2. [实用的 Vue.Draggable 拖拽插件](https://github.com/zptime/blog/wiki/%E5%AE%9E%E7%94%A8%E7%9A%84-Vue.Draggable-%E6%8B%96%E6%8B%BD%E6%8F%92%E4%BB%B6)
3. [实用的 vue dragging（awe dnd） 拖拽插件](https://github.com/zptime/blog/wiki/%E5%AE%9E%E7%94%A8%E7%9A%84-vue-dragging%EF%BC%88awe-dnd%EF%BC%89-%E6%8B%96%E6%8B%BD%E6%8F%92%E4%BB%B6)
4. [前端实现 HTML 转 PDF 并导出](https://github.com/zptime/blog/wiki/%E5%89%8D%E7%AB%AF%E5%AE%9E%E7%8E%B0-HTML-%E8%BD%AC-PDF-%E5%B9%B6%E5%AF%BC%E5%87%BA)
5. [前端性能优化之重构方案和计划](https://github.com/zptime/blog/wiki/%E5%89%8D%E7%AB%AF%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96%E4%B9%8B%E9%87%8D%E6%9E%84%E6%96%B9%E6%A1%88%E5%92%8C%E8%AE%A1%E5%88%92)
6. [权限控制]()

## 基础知识

1. CSS
2. JS
3. HTML
4. 网络
5. vue
6. nodejs
7. 打包工具，webpack，gulp
8. react
