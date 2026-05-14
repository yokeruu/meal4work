# 家庭点餐

一个 Vue 3 + Vite 的家庭点餐网页原型，当前数据保存在浏览器 `localStorage` 中，适合先部署成静态页面试用。

## 功能

- 首次访问登记家庭成员名称
- 选择预约日期、早餐/午餐/晚餐餐段
- 早餐、午餐、晚餐使用不同中式菜单
- 菜品带图片、分类、标签和外卖式已选状态
- 菜单配置入口支持按餐段新增、编辑、删除菜品，并上传菜品图片
- 生成对应日期和餐段的预约单
- 查看预约单列表与详情
- 删除预约单

## 本地运行

```bash
npm install
npm run dev
```

## 打包部署

```bash
npm run build
```

打包产物会生成到 `dist` 目录，可部署到常见静态托管服务或你自己的域名环境。

## 菜单维护

当前菜品配置在 `src/App.vue` 的 `dishMenus` 对象里，按餐段拆分，后续可以直接增删：

```js
{
  id: 'l1',
  name: '油焖大虾',
  category: '鲁菜',
  desc: '咸甜鲜香，适合中午做主菜',
  tag: '推荐',
  image: 'https://commons.wikimedia.org/wiki/Special:FilePath/Shandong-Style_Braised_Prawns.jpg',
}
```
