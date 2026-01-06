---
name: ngfrontskills
description: IoT v5.x Frontend Development Guidelines and Best Practices
---

# IoT v5.x 开发技能指南

当用户要求进行前端功能开发、组件编写、样式调整或代码重构时，请严格遵循本指南及引用文档中的规范。

## 1. 了解项目架构
在开始任何任务前，或当用户询问项目结构相关问题时，请阅读：
- [Project Overview](references/project_overview.md): 包含技术栈 (Umi Max, Antd)、目录结构说明及核心资源链接。

## 2. 组件开发与使用
当用户要求创建新页面、表格 (AutoTable) 或表单时，必须参考：
- [Component Guide](references/component_guide.md): 
    - **AutoTable**: 必须明确 GET/POST 方法，正确配置筛选字段。
    - **列表状态切换**: 使用 `<Switch />` 组件。
    - **表单联动**: 遵循 `options` 配置规范，禁止直接使用 `request`。

## 3. 数据接口与网络请求
当编写 API 调用代码时，必须参考：
- [API Integration](references/api_integration.md):
    - 使用 `doFetch`, `getFetch`, `postFetch` 工具函数。
    - 遵循路径规范 (如 `/basics/jkgl/`)。

## 4. 数据处理规范
当处理时间显示、表格数据映射时，必须参考：
- [Data Handling](references/data_handling.md):
    - 时间格式化：统一使用 `dayjs`。
    - 字段映射：`dataIndex` 必须与后端字段完全一致。

## 5. 样式与主题
当编写 CSS 或 Less 文件时，必须参考：
- [Style Guide](references/style_guide.md):
    - **必须**使用 CSS 变量 (如 `var(--ant-color-text)`) 以支持深色模式。
    - 禁止硬编码颜色值（语义化状态色除外）。

## 6. 性能与最佳实践
在优化代码或编写复杂逻辑时，请参考：
- [Best Practices](references/best_practices.md):
    - 使用 `useMemo` 缓存计算结果。
    - 使用 `ahooks` 的 `useRequest` 管理异步状态。
    - 遵循推荐的模块引入顺序。

## 7. 常见问题与调试
遇到报错或异常行为时，请参考：
- [Debugging Guide](references/debugging.md): 包含 React Hooks 报错、样式丢失、网络跨域等排查步骤。
- [FAQ](references/faq.md): AutoTable 405、时间戳等特定问题速查。

## 8. 业务组件与图表
开发特定业务功能时，优先复用现有资源：
- [Business Components](references/business_components.md): 使用 `DeviceCard`、`XflowUsage` 等高频组件。
- [Chart Guide](references/chart_guide.md): 使用 ECharts 时的配色与响应式容器规范。

## 9. 框架与工作流
- [Framework Usage](references/framework_guide.md): 全局状态 `useModel`, 权限 `access` 使用指南。
- [Git Workflow](references/git_workflow.md): 分支管理与 Commit Message 规范。
