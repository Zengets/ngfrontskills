# 样式与主题规范

## 1. CSS 变量使用

为支持深色模式切换，**所有样式必须使用 CSS 变量**，禁止硬编码十六进制颜色值。

### 1.1 常用变量速查

| 用途 | CSS 变量 | 对应 Antd Token |
| :--- | :--- | :--- |
| **文字颜色** | `var(--ant-color-text)` | `colorText` |
| 次要文字 | `var(--ant-color-text-secondary)` | `colorTextSecondary` |
| **背景色** | `var(--ant-color-bg-container)` | `colorBgContainer` |
| **边框色** | `var(--ant-color-border)` | `colorBorder` |
| 次要边框 | `var(--ant-color-border-secondary)` | `colorBorderSecondary` |
| **主题色** | `var(--ant-color-primary)` | `colorPrimary` |

### 1.2 错误与正确示例

```jsx
// ❌ 错误 - 硬编码
<div style={{ background: '#fff', color: '#000' }}>...</div>

// ✅ 正确 - CSS 变量
<div style={{ background: 'var(--ant-color-bg-container)', color: 'var(--ant-color-text)' }}>...</div>
```

## 2. 语义化颜色例外

对于具有特定语义的状态指示色（如红绿灯状态），**允许**使用硬编码值，但建议提取为配置对象。

```javascript
const severityConfig = {
  1: { text: '普通', color: '#8c8c8c' },   // 灰色
  2: { text: '重要', color: '#fa8c16' },   // 橙色
  3: { text: '紧急', color: '#f5222d' }    // 红色
};
```

## 3. 常见问题

*   **Q: 切换主题后样式错乱？**
    *   A: 检查自定义样式中是否写死了颜色值（如 `background: #fff`）。
