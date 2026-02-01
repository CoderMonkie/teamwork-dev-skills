# 在 Claude Code 中安装与使用

Claude Code 支持通过插件机制加载符合 Agent Skills 规范的技能仓库：每个 skill 是一个文件夹，包含 `SKILL.md`（带 YAML frontmatter 的指令文件）与可选资源文件。

## 0) 一个真实例子：anthropics/skills 是怎么装的

在 Claude Code 中：

```text
/plugin marketplace add anthropics/skills
```

然后安装“一个技能集插件”，一次装入一批 skills，例如：

```text
/plugin install document-skills@anthropic-agent-skills
```

这不是“安装单个 skill 文件夹”，而是安装一个插件/技能集（里面包含多个 skills）。安装后可以直接提到其中某个 skill 来使用，例如：

- “Use the PDF skill to extract the form fields from path/to/some-file.pdf”

## 1) 安装方式（公共 GitHub 仓库）

把一个 GitHub 仓库加入 Claude Code 的插件市场后，可以在 Claude Code 里浏览并安装该仓库提供的 skills。

在 Claude Code 中执行：

```text
/plugin marketplace add CoderMonkie/teamwork-devkit-skills
```

说明：

- 这里用的是 `owner/repo` 形式，不是 `git@github.com:...` 这种 SSH 地址
- 前提是仓库对 Claude Code 可访问（公开仓库最简单；私有仓库需要相应的访问方式/权限）

然后通过 “Browse and install plugins” 选择该 marketplace 并安装对应插件/技能集。

如果你偏向命令行直装（具体插件/技能集名称以 Claude Code UI 显示为准）：

```text
/plugin install teamwork-devkit-skills@teamwork-devkit-skills
```

说明：

- marketplace 通常是你 `marketplace add` 时起的名字或 UI 中显示的 marketplace 名称
- `plugin-or-skillset` 不是仓库名的硬编码：它是 Claude Code 暴露出来的“可安装单元”（可能是一个技能集，也可能是整个仓库的一个插件入口）
- 一般情况下，安装一个插件/技能集会把该插件包含的多个 skills 一并装进来；安装完成后，总入口 skill 会在同一插件内路由到其他 skills，不需要逐个单独安装

## 2) 使用方式（推荐）

安装后直接用自然语言触发：

- “使用 teamwork-dev-entry 初始化项目，并生成 AGENTS.md 和 docs 骨架”
- “按阶段推进：先写 PRD，再出 SPEC，再实现，再测试”

## 3) 这个仓库提供的技能

- 总入口：skills/teamwork-dev-entry
- 初始化：skills/teamwork-project-init（生成/更新项目根目录的 AGENTS.md，并创建 docs 骨架）
- 产品：skills/teamwork-product
- 架构：skills/teamwork-architect
- UI/UX：skills/teamwork-uiux-design
- 全栈：skills/teamwork-fullstack
- 测试：skills/teamwork-qa

## 5) 关于“一次安装是否能用到全部 skills”

- 能不能“一次安装搞定”，取决于 Claude Code 在该 marketplace 下暴露了哪些“可安装单元”
- 你安装的是一个插件/技能集，它通常会把包含的多个 skills 一并安装
- 本仓库的预期用法是：安装包含全部 skills 的一个插件/技能集；使用时从 teamwork-dev-entry 作为入口路由到其他 skills

## 4) 使用前提与注意事项

- 确保在“项目根目录”执行初始化，避免把骨架生成到错误目录
- 本仓库采用单一标准：只使用 AGENTS.md（不再生成 AGENT.md）
