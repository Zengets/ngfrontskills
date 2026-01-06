# 调试与故障排查指南

## 1. 本地开发调试

### 1.1 Mock 数据
当后端接口尚未就绪时，可使用 Umi 自带的 Mock 功能。
*   在 `mock/` 目录下创建 `.js` 或 `.ts` 文件。
*   按以下格式编写 Mock 接口：
    ```javascript
    export default {
      'GET /api/users': { users: [1, 2] },
      'POST /api/users/create': (req, res) => {
        res.end('OK');
      },
    };
    ```

### 1.2 浏览器调试
*   **React DevTools**: 必装插件，用于检查组件 Props 与 State。
*   **Redux DevTools**: 即使未显式使用 Redux，Umi Max 底层可能也会用到，有助排查 Model 状态。
*   **Performance 标签页**: 遇到卡顿时，录制一段 Profile 查看长任务 (Long Task)。

## 2. 常见报错排查

### 2.1 "Rendered more hooks than during the previous render"
*   **原因**: Hook 调用顺序在不同渲染周期不一致。
*   **检查**: 确保 Hook **没有**放在 `if` 条件语句或循环中。所有 Hooks 必须在函数顶层按固定顺序执行。

### 2.2 "Objects are not valid as a React child"
*   **原因**: 尝试直接渲染了对象或数组 (如 `<div>{dateObj}</div>`)。
*   **解决**: 检查是否忘记格式化时间 (使用 `dayjs.format()`) 或提取对象属性。

### 2.3 样式丢失或错乱
*   **原因**: CSS 权重冲突或 CSS Modules 使用不当。
*   **解决**: 
    1. 确保使用 `.module.less`。
    2. 使用 `className={styles.myClass}` 而非字符串。
    3. 检查是否有全剧样式 (global.less) 污染了当前选择器。

## 3. 网络问题
如果遇到 API 跨域 (CORS) 或 404：
1.  检查 `config/proxy.ts` 代理配置是否正确指向了后端服务。
2.  确认 `doFetch` 中传入的路径是否以 `/api` 开头（如果代理配置依赖此的前缀）。
