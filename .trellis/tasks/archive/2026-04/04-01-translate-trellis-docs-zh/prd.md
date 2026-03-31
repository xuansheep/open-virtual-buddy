# 将 Trellis 工作流与规范文档改为中文

## Goal
将 `.trellis/` 下对开发者和 AI 代理公开使用的工作流、规范与索引文档翻译为中文，降低日常使用门槛。

## Requirements
- 将 `.trellis/workflow.md` 翻译为中文。
- 将 `.trellis/spec/backend/` 与 `.trellis/spec/guides/` 下的规范文档翻译为中文。
- 将 `.trellis/workspace/` 下的通用索引文档翻译为中文。
- 保留原有文档结构、标题层级、代码块、命令示例与相对路径引用。
- 不修改任务归档、个人会话记录等非通用规范文档。

## Acceptance Criteria
- [ ] 目标文档的正文说明全部改为中文。
- [ ] 命令、路径、代码标识符保持原始语言，不被误翻。
- [ ] 文档结构与原用途保持一致，可继续被 Trellis 工作流引用。
- [ ] 非目标文档未被误修改。

## Technical Notes
- 这是文档本地化任务，不涉及业务代码逻辑变更。
- 优先保证术语统一，例如 workflow、guideline、workspace、task、session 等在全套文档中前后一致。
