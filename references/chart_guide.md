# 图表开发与可视化规范

本项目使用 `echarts-for-react` 作为主要的图表渲染库。

## 1. 基础配置

### 1.1 组件引入
```javascript
import ReactEcharts from 'echarts-for-react';
```

### 1.2 响应式容器
图表应总是被包裹在具有确定高度的容器中。推荐使用 `ResizeObserver` 或 `hooks` 确保图表随窗口大小自动重绘（`echarts-for-react` 默认支持，但需父容器配合）。

```jsx
<div style={{ height: 300, width: '100%' }}>
  <ReactEcharts option={option} style={{ height: '100%', width: '100%' }} />
</div>
```

## 2. 配色与主题适配

为支持深色模式，**禁止**在 Option 中硬编码颜色值（如 `#fff`, `#333`）。

### 2.1 推荐做法
使用 Antd 的 `theme.useToken()` 获取当前主题色，动态注入到 ECharts option 中。

```javascript
import { theme } from 'antd';

function MyChart() {
  const { token } = theme.useToken();
  
  const option = useMemo(() => ({
    backgroundColor: 'transparent',
    textStyle: {
      color: token.colorText // 跟随主题文字颜色
    },
    tooltip: {
      backgroundColor: token.colorBgElevated,
      borderColor: token.colorBorder,
      textStyle: { color: token.colorText }
    },
    // ...
  }), [token]);

  return <ReactEcharts option={option} />;
}
```

## 3. 自定义 Tooltip

遇到复杂数据展示时，优先使用 `formatter` 返回 HTML 字符串或 DOM 节点，样式需内联或使用 Class。

```javascript
tooltip: {
  trigger: 'axis',
  formatter: (params) => {
    // 处理逻辑
    return `<div style="color: ${token.colorText}">
              <span style="display:inline-block;width:10px;height:10px;background:${params[0].color}"></span> 
              ${params[0].value}
            </div>`;
  }
}
```

## 4. 空数据处理

当数据为空时，不应渲染空坐标轴。建议使用 Antd 的 `<Empty />` 组件或 ECharts 的 Graphic 功能展示提示。

```jsx
{data.length > 0 ? (
  <ReactEcharts option={option} />
) : (
  <Empty image={Empty.PRESENTED_IMAGE_SIMPLE} description="暂无数据" />
)}
```
