# 常见问题索引 (FAQ)

本文档汇总了开发指南中提到的常见问题，方便快速检索。

## 组件类

### Q: AutoTable 请求失败, 返回 405 错误?
**A**: AutoTable 默认使用 **POST** 请求。如果后端接口是 GET 类型，必须在组件上显式添加 `method="GET"` 属性。

### Q: 列表状态切换如何实现?
**A**:
1.  在 columns 定义中保留回调入口；
2.  在父组件定义处理函数；
3.  使用 Antd `<Switch />` 组件并在 `onChange` 事件中调用接口。

### Q: 表单中复杂的交互组件显示为空或不更新?
**A**: `ProForm` 的 `valueType: 'dependency'` 可能存在兼容性问题。建议使用 `renderFormItem` 配合 `<Form.Item noStyle shouldUpdate>` 实现精细控制。

### Q: 表单中下拉框联动、数据源如何配置？
**A**: **禁止**直接使用 `request` 属性。
*   非联动：`options: { path: '/api/...' }`
*   联动：`options: { path: '/api/...', linkParams: { paramName: '' } }`
*   空字符串值表示从表单同名字段取值。

## 样式类

### Q: 主题切换后样式错乱 (如深色模式下背景仍为白色)?
**A**: 代码中使用了**硬编码**的颜色值 (如 `#ffffff`, `#000000`)。
*   **解决**: 将硬编码颜色替换为 Antd 的 CSS 变量，如 `var(--ant-color-bg-container)`, `var(--ant-color-text)`。

## 数据类

### Q: 时间显示为一串数字 (时间戳)?
**A**: 需要使用 `dayjs` 格式化。
*   `dayjs(timestamp).format('YYYY-MM-DD HH:mm:ss')`

## 路径类

### Q: 接口请求报 404?
**A**: 检查接口前缀。例如健康管理模块接口必须以 `/basics/jkgl/` 开头。
