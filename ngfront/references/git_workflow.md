# Git 工作流与版本控制规范

## 1. 分支管理策略

*   **main / master**: 生产分支，永远保持可部署状态。
*   **dev**: 开发主分支，所有特性分支合并至此。
*   **feature/xxx**: 新功能分支，从 `dev` 检出。
*   **fix/xxx**: Bug 修复分支。

**流程**:
1.  `git checkout -b feature/login-page dev`
2.  开发...
3.  `git commit`
4.  `git push origin feature/login-page`
5.  提交 Pull Request (PR) 到 `dev`。

## 2. Commit Message 规范

遵循 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/) 规范。

格式：`<type>(<scope>): <subject>`

### 2.1 Type 类型
*   **feat**: 新功能 (feature)
*   **fix**: 修复 Bug
*   **docs**: 文档修改
*   **style**: 代码格式修改（不影响逻辑，如空格、分号）
*   **refactor**: 代码重构（既不修 Bug 也不加功能）
*   **perf**: 性能优化
*   **chore**: 构建过程或辅助工具变动

### 2.2 示例
*   `feat(user): add login page layout`
*   `fix(table): solve autotable sort issue`
*   `docs(readme): update installation guide`

## 3. Code Review (CR) 标准

在合并代码前，Reviewer 应检查：
1.  **功能性**: 是否满足需求？边界情况是否处理？
2.  **规范性**: 是否遵循了 `ngfrontskills` 中的组件、样式、API 规范？
3.  **可读性**: 变量命名是否清晰？是否添加了必要的注释？
4.  **安全性**: 是否有 XSS 风险？是否有敏感信息硬编码？
