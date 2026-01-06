# 项目架构与概览

## 1. 技术栈

本项目基于以下核心技术栈构建：

*   **框架**: `@umijs/max`
*   **UI 组件库**: `antd` (Ant Design)
*   **状态与请求管理**: `ahooks`
*   **时间处理**: `dayjs`
*   **图表库**: `echarts-for-react`

## 2. 项目目录结构

项目的基本目录结构如下，开发者需遵循此结构进行开发：

```
src/
├── components/          # 公共组件
│   ├── AutoTable/      # 自动表格组件 (核心)
│   ├── ModalPro/       # 高级弹窗组件
│   └── ...
├── pages/              # 页面文件
│   └── Jkgl/          # 示例：健康管理模块
│       └── Gzzd/      # 示例：故障诊断功能区
│           └── Gzzd/  # 具体页面目录
│               ├── index.jsx    # 页面主文件
│               ├── columns.js   # 表格列定义配置
│               └── design.md    # 页面设计文档
├── utils/              # 工具函数
│   ├── doFetch.js     # 统一请求封装
│   └── ...
└── global.less         # 全局样式文件
```

> **注意**: 页面目录建议包含 `design.md` 以记录设计思路。

## 3. 参考资源

*   [Umi Max 文档](https://umijs.org/docs/max/introduce)
*   [Ant Design 文档](https://ant.design/)
*   [ahooks 文档](https://ahooks.js.org/)
*   [ECharts 文档](https://echarts.apache.org/)
