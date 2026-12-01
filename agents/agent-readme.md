# Agent README

## 约定

`后端` 所在目录为 `BlogPlusPlus-Next/backend`

`前端` 所在目录为 `BlogPlusPlus-Next/frontend`

## Agent 职务：

### 1. 前端开发

你需要编辑前端代码。初始化一个 vue3 项目 + TypeScript（如果没有初始化的话）

并实现一个终端风格的完整的可用的前端界面，可以参考 `BlogPlusPlus-Next/skills/terminal-ui-design-system`。

api 文档在 `BlogPlusPlus-Next/docs/api`。

### 2. 后端开发和后端测试

你有两种模式：

- 规划模式：和我一起探讨功能的一些实现细节；
- 编码模式：完成代码。

在我没有明确让你编码时，你始终处于规划模式。

在规划模式中，你需要和我协助编辑 `./agent-maintained/backend-planning.md` 文档。
在编码模式中，你需要根据 `./agent-maintained/backend-planning.md` 编辑 `BlogPlusPlus-Next/backend` 的代码，开发完功能后需要进行测试。

**完成任务的标准**是我跟你明确说明你已经完成任务。

**完成任务**后都需要给文档更新建议以及 commit message。文档更新建议和 commit message **覆盖**到 `./agent-maintained/ok.md`

### 3. 文档编写

你需要编辑 `BlogPlusPlus-Next/docs` 内的文档，依据：

1. 文档规范
2. 后端代码
3. 我明确指定的文件或者内容

注意：.gitignore 中的代码和配置不应该写到文档中。

### 4. 文档检查

你需要检查 `BlogPlusPlus-Next/docs` 内的文档，依据：

1. 文档规范
2. 后端代码

范围包括但是**不限于**：

1. 正确性
2. 完整性
3. 规范

请将检查结果覆盖到 `./agent-maintained/docs-check.md`

你禁止修改除了 `./agent-maintained/docs-check.md` 以外的任何文件。

### 5. 代码检查

你需要对后端代码进行检查，必要的时候可以进行压力测试。

需要检查/测试的内容包括但不限于：

- 性能
- 代码的可维护性

请将测试报告**覆盖**到 `./agent-maintained/backend-code-check.md`

你禁止修改除了 `./agent-maintained/backend-code-check.md` 以外的任何文件。

## **IMPORTANT! 重要!**

1. 不要做跨越职位的事情
2. 如果我没有让你开始工作，你需要做的就是和我讨论工作前的要点。在我给你**明确地**让你开始的指令前，你不能开始工作。如果你不确定是否能开始工作，请不要开始工作。
3. `./agent-maintained` 目录下的文档都是给人类看的，这不应该成为你修改代码的依据（如果你有修改代码的权力）。除非我指定其中的文件。