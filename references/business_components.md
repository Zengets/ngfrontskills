# 业务组件库

本项目封装了一系列高可用性的业务组件，开发时应优先复用，避免重复造轮子。

## 1. DeviceCard (设备卡片)

用于在监控或列表页展示单个设备的摘要信息，集成状态环图和关键指标。

### 1.1 Props 定义

| 属性名 | 类型 | 说明 |
| :--- | :--- | :--- |
| `item` | `Object` | 设备完整数据对象，需包含 `equipmentName`, `status`, `alarmingNum` 等 |
| `setModal` | `Function` | 点击卡片时的回调，通常用于打开详情弹窗 |

### 1.2 数据结构要求 (Item)

```javascript
{
  equipmentName: "设备A",
  status: 1, // 状态码，对应颜色映射
  alarmingNum: 0, // 报警数量
  statusDurationList: [ // 状态持续时间，用于绘制环形图
    { name: 1, value: 3600 },
    { name: 2, value: 1200 }
  ],
  image: [{ url: "/path/to/img.png" }]
}
```

## 2. XflowUsage (流程图组件)

基于 XFlow 封装的业务流程图组件，常用于车间与产线可视化。

> *注：具体 Props 与 Usage 请参考组件内 index.jsx 注释*

## 3. DraggableTree (可拖拽树)

用于组织架构或设备层级树调整。

*   **路径**: `src/components/DraggableTree`
*   **特性**: 支持节点拖拽排序、层级调整。

## 4. 通用图表组件

*   **StatusChart**: 简单的状态趋势图封装。
*   **Healthreport**:用于健康报告页面的专用图表组合。

## 5. 开发建议

1.  **复用优先**: 遇到类似 "列表+筛选" 场景首选 `AutoTable`，遇到 "设备展示" 场景首选 `DeviceCard`。
2.  **样式隔离**: 业务组件内部样式统一使用 CSS Modules (`.less` 文件)，避免全局污染。
3.  **主题适配**: 组件内涉及颜色的部分，如有必要，需使用 `useToken` 获取 Antd 全局 Design Token。
