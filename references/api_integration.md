# 数据接口与网络请求

## 1. 请求工具函数

项目统一使用 `@/utils/doFetch` 提供的函数进行网络请求。

| 函数名 | 用途 | 备注 |
| :--- | :--- | :--- |
| `getFetch` | 发起 GET 请求 | 参数自动拼接为 query string |
| `doFetch` | 发起通用请求 | 需指定 `method`，默认为 POST |
| `postFetch` | 发起 POST 请求 | `doFetch` 的简化版 |

**使用示例**:

```javascript
import { doFetch, getFetch, postFetch } from '@/utils/doFetch';

// GET
const data = await getFetch({
  url: '/basics/jkgl/faultDiagnosis/page',
  params: { pageNo: 1 }
});

// POST
const res = await postFetch({
  url: '/basics/jkgl/faultDiagnosis/add',
  params: { id: 1, name: 'test' }
});
```

## 2. 接口路径规范

遵循业务规则 `BR-GT-002`:
*   **健康管理模块**: 接口路径必须以 `/basics/jkgl/` 开头。

## 3. 常见问题

*   **Q: AutoTable 默认请求方式是什么？**
    *   A: POST。如果是查询列表接口，务必配置 `method="GET"`。
