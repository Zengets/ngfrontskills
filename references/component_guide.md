# 组件开发规范

## 1. AutoTable 组件

`AutoTable` 是项目中处理表格列表的核心组件。

### 1.1 接口请求方法

**⚠️ 重要**: `AutoTable` 默认使用 **POST** 方法。如果接口是 GET 请求，**必须显式指定**。

*   **查询接口 (GET)**: 必须传递 `method="GET"`
*   **增删改接口 (POST)**: 默认行为，可省略 `method`

```jsx
// ✅ 正确示例 - GET 请求
<AutoTable
  path="/basics/jkgl/faultDiagnosis/page"
  method="GET"
  columns={columns}
/>
```

### 1.2 筛选字段配置

`AutoTable` 会根据 `columns` 中的配置自动生成搜索表单。

*   **文本输入**: 默认 `valueType` 为 `text`，可省略。
*   **Placeholder**: 在 `fieldProps` 中配置。

```jsx
{
  title: '关键词',
  dataIndex: 'keyword',
  fieldProps: {
    placeholder: '请输入关键词'
  }
}
```

### 1.3 常见问题 (AutoTable)

*   **Q: 请求返回 405 错误？**
    *   A: 检查是否忘记加 `method="GET"`。

## 2. 列表状态切换

对于列表中的状态切换（如启用/禁用），推荐使用 `<Switch />` 组件。

**实现步骤**:
1.  在 `columns` 定义中预留回调函数参数（如 `onToggle`）。
2.  在 `index.jsx` 中实现 `handleToggle` 函数（调用接口）。
3.  渲染列时使用 `<Switch onChange={(checked) => onToggle(row.id, checked)} />`。

## 3. 复杂表单交互

在 `ProForm` 或 `ModalPro` 中，如果遇到依赖字段更新不及时的问题 (`valueType: 'dependency'`)，建议使用 `renderFormItem` 配合 `noStyle` 的 `Form.Item`。

```jsx
{
    title: '依赖项',
    renderFormItem: () => (
        <Form.Item noStyle shouldUpdate={(prev, curr) => prev.fieldA !== curr.fieldA}>
            {(form) => {
                // 使用 form.getFieldValue('fieldA') 获取最新值并渲染自定义组件
                return <CustomComponent />;
            }}
        </Form.Item>
    )
}
```

## 4. 表单下拉框联动配置

**禁止**在表单配置中直接使用 `request` 属性获取数据。必须使用封装好的 `options` 属性，以确保 `InitForm` 组件能正确处理联动逻辑。

### 4.1 普通下拉框
```javascript
options: {
  path: "/basics/equip/equipment/selection",
}
```

### 4.2 联动下拉框
```javascript
options: {
  path: "/basics/equip/metric/selection",
  linkParams: {
    equipmentId: '' // key: 接口参数名; value: 空字符串表示从表单同名字段自动获取
  }
}
```
