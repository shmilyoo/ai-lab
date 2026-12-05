# Changelog

本文件记录 `yy-skills` 各版本的主要变化。

## 0.9.0 - 2026-12-05

### Added

- 新增 `do-not-disturb` skill，在会话具备完全权限时无人值守执行任务，不询问用户，并在结果前列出自主决策与原因。

## 0.8.0 - 2026-12-03

### Added

- `specs-writer` 新增决策账本，要求记录稳定决策 ID、执行落点和被替代决定。
- 新增长会话决策审计、Task 与 Gate 决策引用闭合检查，以及 `Qxx` 问答编号泄漏检查。
- 新增决策账本结构、顺序、重复 ID、悬空引用和消费关系测试。

### Changed

- `specs-writer` 的 design 模板、契约、评审规则和校验器统一按决策账本组织。
- 高风险计划评审增加决策遗漏、未确认建议、替代方案复活和孤立决策检查。

## 0.7.0 - 2026-12-02

### Added

- 新增 `spec-handoff` skill，用于把已收敛的讨论冻结为可独立消费的交接物。

## 0.6.0 - 2026-11-24

### Fixed

- `update-ai-lab` 优先使用 HTTPS 获取仓库来源，避免依赖 SSH 配置。

## 0.5.0 - 2026-11-19

### Added

- 新增 `specs-writer` skill，支持设计、执行计划、进度、依赖调度和评审闭环。

## 0.4.0 - 2026-11-19

### Added

- 新增 `do-not-modify` skill，约束未经明确授权的代码、文件和配置修改。

## 0.3.0 - 2026-11-19

### Changed

- 调整 `teach-me` 的讲解深度推断和输出校准。

## 0.2.0 - 2026-11-15

### Added

- 新增 `update-ai-lab` skill，用于更新已安装的 AI Lab skills。

## 0.1.0 - 2026-11-15

### Added

- 首次发布 `yy-skills`，支持 Claude Code、Codex 和 DeepSeek Harness。
