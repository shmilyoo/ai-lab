# YY Skills

面向 Claude Code、Codex 和 DeepSeek Harness 的 Agent Skills 仓库。

所有 skill 都放在 [`skills/`](./skills) 下，每个直接子目录包含一个
`SKILL.md`，可附带 `references/`、`scripts/`、`assets/` 等资源。

## 仓库内容

### Agent Skills

| Skill | 用途 |
|---|---|
| [`do-not-disturb`](./skills/do-not-disturb/SKILL.md) | 在完全权限会话中无人值守执行任务，不询问用户，并优先汇报自主决策。 |
| [`do-not-modify`](./skills/do-not-modify/SKILL.md) | 禁止在未获明确授权时修改代码、文件或配置。 |
| [`spec-handoff`](./skills/spec-handoff/SKILL.md) | 把已收敛的设计讨论整理成可独立消费的交接物。 |
| [`specs-writer`](./skills/specs-writer/SKILL.md) | 将确认后的需求转换为可执行的 design、plan 和 progress 规格。 |
| [`teach-me`](./skills/teach-me/SKILL.md) | 按用户背景和期望深度讲解代码、项目或目录。 |
| [`update-ai-lab`](./skills/update-ai-lab/SKILL.md) | 更新已安装的 `yy-skills`，支持 Claude Code、Codex 和 DeepSeek Harness。 |

### DSH 插件

| 插件 | 用途 |
|---|---|
| [`menu-example`](./dsh/plugins/menu-example/README.md) | 演示如何在 DeepSeek Harness 侧栏注册入口并在主栏渲染面板。 |

### 插件市场与仓库工具

| 路径 | 用途 |
|---|---|
| [`dsh/plugin-market`](./dsh/plugin-market/README.md) | 生成并校验自托管 DSH 插件市场索引和静态站点。 |
| [`scripts/link-skills.mjs`](./scripts/link-skills.mjs) | 把仓库 `skills/` 链接到本机 Agent 的 skills 目录。 |
| [`scripts/check-manifests.mjs`](./scripts/check-manifests.mjs) | 校验包、插件市场与发布清单的版本一致性。 |

## 安装

### Claude Code

```bash
claude plugin marketplace add shmilyoo/ai-lab
claude plugin install yy-skills@ai-lab
```

安装后重启 Claude Code，或新开一个会话。

### Codex

```bash
codex plugin marketplace add shmilyoo/ai-lab
codex plugin add yy-skills@ai-lab
```

安装后新开一个 Codex 会话。

### DeepSeek Harness

桌面端默认使用 `web` profile：

```bash
dsh plugin --profile web add github:shmilyoo/ai-lab
```

如果使用其他 profile，把 `web` 替换成对应的 profile 名称。安装后重启
DeepSeek Harness。

## 更新

三个客户端都直接使用同一个 GitHub 仓库作为来源。更新仓库并重新运行对应
客户端的更新或安装命令后，重启目标客户端即可。

可使用仓库内的 `update-ai-lab` skill 自动更新；DSH 会更新所有已安装 `ai-lab` 的 profile。

该仓库不会生成或保存第二份 skill 副本，`skills/` 始终是唯一事实源。

## 版本

当前插件版本是 `0.9.0`，由以下三个文件共同定义：

- `package.json`
- `.claude-plugin/plugin.json`
- `.claude-plugin/marketplace.json`

发布新版本时三者必须同步修改，`pnpm check` 会校验版本一致性。Git tag 使用
`yy-skills--v<version>`。各版本变化摘要见 [`CHANGELOG.md`](./CHANGELOG.md)。
