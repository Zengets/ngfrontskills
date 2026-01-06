# IoT v5.x Frontend Skills (ngfrontskills)

这是一套专为 IoT v5.x 前端项目设计的 AI 辅助开发技能包，旨在帮助 AI 代理快速理解并遵循项目的开发规范、最佳实践与技术架构。

## 📦 技能包结构

本 Skill 遵循标准结构，核心逻辑由 `SKILL.md` 定义，详细知识分布在 `references/` 目录中。

```text
ngfrontskills/
├── README.md                   # [本文档] 使用说明
└── ngfront/                    # [技能包] Skill 根目录
    ├── SKILL.md                # [核心] 技能入口与指令定义
    └── references/             # [知识库] 详细规范文档
        ├── project_overview.md     # 项目概览与技术栈
        ├── component_guide.md      # 组件开发规范 (AutoTable, Form等)
        ├── business_components.md  # [新增] 业务组件库 (DeviceCard等)
        ├── chart_guide.md          # [新增] 图表开发规范
        ├── api_integration.md      # 接口请求与路径规范
        ├── style_guide.md          # 样式与主题适配规范
        ├── data_handling.md        # 数据处理与时间格式规范
        ├── framework_guide.md      # [新增] Umi Max 框架高级指南
        ├── best_practices.md       # 性能优化与代码风格
        ├── debugging.md            # [新增] 调试与故障排查
        ├── git_workflow.md         # [新增] Git 工作流与 Commit 规范
        └── faq.md                  # 常见问题速查
```

## 🚀 如何使用

### 在 AI 辅助开发中引用

在支持挂载上下文的 AI 编辑器（如 Cursor, Windsurf）或 Agent 环境中，直接引用本目录：

> "请帮我实现一个故障报警列表页面，需要支持按时间筛选。 **@[ngfrontskills]**"

**Agent 的行为逻辑**：
1.  **解析意图**：识别到用户需要"列表页面"和"筛选"。
2.  **路由知识**：根据 `SKILL.md`，导航至 `references/component_guide.md` 和 `references/data_handling.md`。
3.  **生成代码**：
    *   使用 `AutoTable` 组件。
    *   自动添加 `method="GET"` (遵循 API 规范)。
    *   使用 `dayjs` 处理时间筛选 (遵循数据规范)。
    *   使用 CSS 变量定义颜色 (遵循样式规范)。

## ✨ 核心规范摘要

*   **API 交互**: 统一使用 `@/utils/doFetch`。查询接口必须显式声明 `method="GET"`。
*   **样式主题**: 禁止硬编码 HEX 颜色。必须使用 `var(--ant-color-text)` 等变量。
*   **数据处理**: 表格 `dataIndex` 必须与后端字段严格匹配；时间展示统一用 `dayjs` 格式化。
*   **表单联动**: 下拉框数据源使用 `options` 属性配置，禁止直接编写 `request` 函数。

## 🛠️ 维护指南

### 添加新技能
1.  在 `references/` 中编写新的 Markdown 文档（例如 `git_workflow.md`）。
2.  编辑 `SKILL.md`，在相应章节添加对新文档的引用和触发指令。

### 更新现有规范
直接修改 `references/` 下对应的 `.md` 文件即可。AI 下次加载时会自动获取最新内容。
