# Umi Max 框架深度实践指南

本项目基于 Umi Max 构建，以下是项目内约定的关键特性使用指南。

## 1. 全局数据流 (useModel)

使用 `src/models` 目录下的 Hook 定义全局状态。

### 1.1 定义 Model
```javascript
// src/models/global.js
import { useState } from 'react';

export default () => {
  const [user, setUser] = useState(null);
  return { user, setUser };
};
```

### 1.2 消费 Model
```javascript
import { useModel } from '@umijs/max';

export default () => {
  const { user, setUser } = useModel('global');
  // ...
};
```

## 2. 权限控制 (Access)

### 2.1 定义权限
在 `src/access.js` 中定义权限集合。

```javascript
export default (initialState) => {
  const { role } = initialState?.currentUser ?? {};
  return {
    canAdmin: role === 'admin',
    canEdit: role === 'editor' || role === 'admin',
  };
};
```

### 2.2 使用权限
在组件或路由中使用：

```javascript
import { Access, useAccess } from '@umijs/max';

// 组件内
const access = useAccess();
if (access.canAdmin) { ... }

// JSX
<Access accessible={access.canEdit} fallback={<div>无权查看</div>}>
  <Button>编辑</Button>
</Access>
```

## 3. 运行时配置 (app.ts)

`src/app.ts` 是项目的运行时配置文件，主要处理：
*   **getInitialState**: 初始化全局数据（如用户信息）。
*   **request**: 配置 Axios 拦截器（Token 注入、错误统一处理）。
*   **layout**: 配置 ProLayout 的运行时属性（菜单、标题等）。

**注意**: 修改 `app.ts` 后通常需要重启开发服务器生效。

## 4. 路由配置

路由配置位于 `config/routes.ts` (或 `routes.js`).
*   添加新页面时，记得同步更新路由表。
*   利用 `wrappers` 属性实现路由级的鉴权或布局包裹。
