# 性能优化与最佳实践

## 1. 性能优化

### 1.1 使用 useMemo
对于依赖计算的数据，尤其是表格列定义（Columns）等，应使用 `useMemo` 缓存，避免不必要的重渲染。

```javascript
const columns = useMemo(() => {
  return getColumns(props);
}, [props]);
```

### 1.2 异步请求管理 (ahooks)
使用 `useRequest` 管理手动触发的异步操作（如点击按钮后的请求），它能自动处理 `loading` 状态。

```javascript
import { useRequest } from 'ahooks';

const { run, loading } = useRequest(doFetch, {
  manual: true,
  onSuccess: (res) => {
    if (res?.code === '0000') {
      message.success('操作成功');
    }
  },
});
```

## 2. 代码风格

### 2.1 模块引入顺序
保持清晰的引用结构：

1.  React 核心 (`react`)
2.  第三方库 (`ahooks`, `antd`, `dayjs`)
3.  项目公共组件 (`@/components/...`)
4.  工具函数 (`@/utils/...`)
5.  同级/本地文件 (`./...`, `less`)

### 2.2 配置对象提取
将静态的配置数据（如状态映射字典）提取到组件外部，避免每次渲染都重新创建对象。

```javascript
// ✅ 推荐
const statusMap = { 0: '停用', 1: '启用' };

function Component() { ... }
```
