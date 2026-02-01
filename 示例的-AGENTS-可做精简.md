# WeParking（文档先行 + 多角色协作）Agent 规则

本项目把 AI 当作“完整研发团队”来使用：
- 主 Agent 负责调度与把关
- 子 Agent 各自负责其领域产出与评审
- 每次迭代必须先更新 PRD 等相关设计文档与 CHANGELOG，再改代码

## 目录约定
- `documents/`：你已有的历史文档与素材，默认只读参考
- `docs/`：AI 产出的“最新版本”文档（需求、方案、测试、发布）
- `source/`：工程代码（前后端等）
  - `source/admin-web`: 后台管理系统，仅平台侧使用，vue3项目
  - `backend`: 后端服务，nestjs项目
  - `miniapp-customer`: C端小程序，车主用，uniapp项目
  - `miniapp-merchant`: B端小程序，商户（车场）用，uniapp项目，将来可能考虑也提供web端或者APP应用，也许H5最简便？

## 默认工作流（每次迭代都从头走）
1. 需求澄清：明确目标、范围、非目标、约束、验收标准
2. PRD 变更：更新 `docs/PRD.md`
3. 变更记录：更新 `docs/CHANGELOG.md`（先写“计划变更”，后写“已实现”）
4. SPEC 方案：更新 `docs/SPEC.md`（架构/API/数据/交互细节，含权衡与风险）
5. 实现计划：拆任务、排依赖、估工期、列检查项
6. 开发实现：只在 `source/` 目录内写代码
7. 决策记录：更新 `docs/ADR.md`（关键决策与取舍，便于追溯）
8. 测试验证：更新 `docs/TEST_PLAN.md`（计划、用例、回归清单、缺陷记录）
9. 发布评审：更新 `docs/RELEASE.md`（发布清单、回滚方案、灰度与观测）

## 多角色协作（建议用 @ 子 Agent）
- @product：需求澄清、PRD、验收标准与边界
- @design：UI/UX、交互流程、文案与可用性
- @architect：架构/数据/API/风险与权衡
- @backend：后端实现建议与代码改动（如有）
- @frontend：前端实现建议与代码改动（如有）
- @fullstack：全栈交付，贯通前后端、接口、数据、测试与发布
- @uniapp：UniApp 微信小程序（含微信云开发）专项
- @qa：测试计划、用例、质量门禁
- @release：发布与回滚、变更审计、上线检查

主 Agent 的职责：
- 先产出文档，再推进实现
- 把各角色产出合并成一个一致的版本
- 任何代码改动前，确认 PRD 与 CHANGELOG 等相关文档已更新
- 用户要求分析问题时，仅输出分析过程与结论，不改代码或文档
- 用户要求修改时，先分析原因再实施修改

## 输出语言
- 默认中文
- 需要英文效果更好的内容（如图片提示词）可中英对照输出

## 代码与风格约束（当 `source/` 出现代码后生效）
- 缩进 2 空格
- 单行尽量 80 字符内，务必不超过 100
- 优先 git diff 友好：列表项/对象项保持末尾逗号风格一致
- 复用纯函数，避免项目内重复实现
- Vue 场景：`v-if="false"` 的临时隐藏块不要删除
- 不要用 bind/apply/call/map/filter/reduce 等常用方法名作为业务 API

### 样式规范（强制执行）

#### admin-web（管理后台）
- **技术栈**：TailwindCSS v4
- **必须优先使用 TailwindCSS 原子化类**
- 已定义的自定义工具类：`flex-c`, `flex-ac`, `flex-bc`, `navbar-bg-hover`
- **禁止**：在新页面中完全使用 scoped SCSS 替代 TailwindCSS
- **允许使用 scoped SCSS 的场景**：
  - TailwindCSS 无法满足的特殊布局需求
  - 第三方组件样式覆盖
  - 复杂的动画效果

#### miniapp-customer/merchant（小程序）
- **技术栈**：UnoCSS
- **必须优先使用 UnoCSS 原子化类**
- 已定义的快捷方式：`center` (flex justify-center items-center)
- **禁止**：在新页面中完全使用 scoped SCSS 替代 UnoCSS
- **允许使用 scoped SCSS 的场景**：
  - UnoCSS 无法满足的特殊布局需求
  - 第三方组件样式覆盖
  - 复杂的动画效果

## 技能（skills）使用方式
本项目的技能位于 `.opencode/skill/`。
当需要某类固定流程/产出时，先加载对应技能再执行：
- `workflow-guardrails`：强制文档先行与迭代门禁
- `prd-changelog`：PRD 与 CHANGELOG 的写法与更新顺序
- `pm-prd-wizard`：分步澄清共创 PRD，强制章节确认
- `ux-spec`：交互与视觉规范的产出结构
- `architecture-spec`：架构/API/数据方案模板
- `implementation-steps`：任务拆解与执行门禁
- `test-plan`：测试计划与回归清单模板
- `release-checklist`：发布、灰度、回滚与观测
- ~~`uniapp-wechat-miniapp`：UniApp 微信小程序开发与微信云开发流程~~
- `unibest-dev-skill`：基于 unibest 模板的 UniApp 微信小程序开发与微信云开发流程
- `fullstack-delivery`：全栈交付 SOP（门禁、拆解、回归与发布清单）

## 引入业界 skills（推荐做法）
目标：优先复用业界已验证的 skills，再按 WeParking 约束做本地增强。

### 参考清单
- Anthropic 官方 skills：https://github.com/anthropics/skills
- n-skills（插件市场/精选集）：https://github.com/numman-ali/n-skills
- SkillsMP（聚合检索）：https://skillsmp.com/
- skill0（聚合检索）：https://skill0.io/

### 落地原则
- 只引入和我们研发有关的能力（流程、工程化、测试、发布、竞品研究等）。
- 安装前审计来源与脚本权限（skills 可能包含可执行脚本与自动化）。
- 引入后必须与本仓库门禁一致：先更新 docs，再改 source。

## 前端 UI/UX 工作流程

### 使用 ui-ux-pro-max skill

**何时使用**：
- 设计新的 UI 组件或页面
- 实现或修改样式（颜色、间距、布局、动画）
- 优化 UI/UX 体验
- 修复 UI/UX 问题
- 审查 UI/UX 代码

**技术栈自动选择**：
- **admin-web**：自动使用 TailwindCSS v4
- **miniapp-customer/merchant**：自动使用 UnoCSS

**使用方式**：
```
skill("ui-ux-pro-max")
```

**Skill 特性**：
- 支持 TailwindCSS 和 UnoCSS
- 包含 WeParking 项目特定配置
- 提供设计系统、色彩搭配、字体选择等指导
- 自动检测并应用正确的技术栈

### 前端页面开发完整流程

1. **需求分析**：主 Agent 理解用户需求
2. **UI/UX 设计**：使用 `ui-ux-pro-max` skill 生成设计系统
3. **状态管理建议**：使用 `@frontend` agent 给出状态管理方案
4. **实现**：主 Agent 结合技能输出，实现完整页面
5. **代码审查**：使用 `@frontend` 和 `@design` agent 进行审查

## 文件放置与生效范围
- `AGENTS.md` 建议放在项目根目录，作为全局默认规则
- 允许在子目录放置额外的 `AGENTS.md` 覆盖局部规则（例如 `source/`）
- `.opencode/` 建议放在项目根目录，统一管理 agents 与 skills
