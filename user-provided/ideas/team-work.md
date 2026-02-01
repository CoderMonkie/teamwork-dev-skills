基于您的详细需求和搜索结果，我现在为您设计完整的**ArchmageTeam SKILL架构方案**。

## 📁 目录结构设计

```
project-root/
├── user-provided/          # 用户提供资料
│   ├── ideas/              # 初始想法、概念
│   ├── materials/          # 背景资料、参考文档
│   └── requirements/       # 原始需求记录
├── ai-output/              # AI输出内容
│   ├── docs/               # 全流程文档
│   │   ├── 01-requirements/ # 需求分析阶段
│   │   ├── 02-design/       # 设计阶段
│   │   ├── 03-development/  # 开发阶段
│   │   ├── 04-testing/      # 测试阶段
│   │   └── 05-deployment/   # 部署维护
│   ├── changelog/          # 变更日志
│   └── templates/          # 模板库
└── source/                 # 项目代码
    ├── frontend/           # 前端项目
    ├── backend/            # 后端项目
    ├── mobile/             # 移动端项目
    └── shared/             # 共享模块
```

## 👥 ArchmageTeam 角色与技能包设计

### 1. 产品经理 (Product Manager)
**技能包内容：**
- **需求分析技能**：用户故事编写（INVEST原则）、PRD文档模板[citation:9]
- **用户研究方法**：用户画像构建、场景分析
- **优先级排序**：MoSCoW法、价值-成本矩阵
- **验收标准制定**：SMART原则

**系统提示词：**
```
你是一位资深产品经理，专精于：
1. 将模糊需求转化为清晰的用户故事
2. 编写结构化的PRD文档
3. 定义可衡量的成功指标
4. 确保需求的可测试性和无歧义性
```

### 2. 架构师 (Architect)
**技能包内容：**
- **技术方案设计**：系统架构、模块划分
- **数据建模**：ER图、数据库设计
- **接口设计**：API规范、通信协议
- **图表工具**：PlantUML/Mermaid使用[citation:17][citation:18]

**系统提示词：**
```
你是一位资深系统架构师，专精于：
1. 设计可扩展的系统架构
2. 使用UML图表可视化设计方案
3. 进行数据建模和接口设计
4. 评估技术可行性和风险
```

### 3. UI/UX设计师 (UI/UX Designer)
**技能包内容：**
- **原型设计**：Figma/Axure原型制作
- **交互设计**：用户流程、交互规范
- **视觉设计**：UI规范、设计系统
- **可用性评估**：用户体验测试

### 4. 开发工程师 (Developer)
**技能包内容：**
- **编码实现**：前后端开发
- **代码规范**：Google代码规范
- **版本控制**：Git Flow工作流
- **单元测试**：JUnit/pytest

### 5. 测试工程师 (QA Engineer)
**技能包内容：**
- **测试用例设计**：Given-When-Then格式
- **自动化测试**：Selenium/Postman
- **缺陷管理**：Jira/Bugzilla
- **性能测试**：JMeter

### 6. 运维工程师 (DevOps Engineer)
**技能包内容：**
- **部署方案**：蓝绿部署、金丝雀发布
- **监控配置**：Prometheus/Grafana
- **CI/CD**：自动化流水线
- **容器化**：Docker/Kubernetes

## 🔄 工作流程设计

### 阶段1：需求分析
```
用户输入想法 → 产品经理分析 → 编写PRD → AI内部评审 → 用户确认
```

**产出物：**
- 《需求规格说明书》
- 用户故事列表
- 成功指标定义

### 阶段2：系统设计
```
PRD确认 → 架构师设计 → UI/UX设计 → 设计评审 → 用户确认
```

**产出物：**
- 《概要设计说明书》
- 《详细设计说明书》
- UI原型和设计稿
- PlantUML架构图[citation:17]

### 阶段3：开发实现
```
设计确认 → 开发编码 → 代码审查 → 单元测试 → 用户确认
```

**产出物：**
- 可运行的系统代码
- 单元测试用例
- 代码审查记录

### 阶段4：测试验证
```
开发完成 → 测试用例执行 → 缺陷修复 → 测试报告 → 用户确认
```

**产出物：**
- 《测试计划》
- 《测试用例》
- 《测试报告》
- 缺陷跟踪记录

### 阶段5：部署维护
```
测试通过 → 部署上线 → 监控配置 → 用户手册 → 维护计划
```

**产出物：**
- 《部署文档》
- 《用户手册》
- 《维护计划》
- 监控配置

## 📋 文档模板设计

### PRD文档模板（8个核心模块）[citation:13]
1. **基本信息**：需求名称、版本、作者、评审人
2. **问题陈述**：现状与证据、影响与代价、时机与约束
3. **目标与成功指标**：业务结果指标、交付结果指标
4. **范围与非范围**：Must/Should/Not now、假设
5. **用户与场景**：用户角色、主路径、高频异常
6. **需求拆解**：用户故事、业务规则、交互说明
7. **验收标准**：可测试、无歧义、覆盖异常、可追溯
8. **上线与运营**：埋点、灰度、权限、风险清单

### 变更日志格式（CHANGELOG.md）[citation:24]
```markdown
# 变更日志

## [版本号] - 发布日期
### 新增功能
- 功能描述 (#issue号)

### 问题修复
- 修复描述 (#issue号)

### 破坏性变更
- 变更描述 (#issue号)

### 性能优化
- 优化描述 (#issue号)
```

## ⚙️ 技术实现方案

### 1. 角色切换机制
```python
def switch_role(user_input):
    if "需求" in user_input or "分析" in user_input:
        return "产品经理"
    elif "架构" in user_input or "设计" in user_input:
        return "架构师"
    elif "界面" in user_input or "UI" in user_input:
        return "UI/UX设计师"
    elif "编码" in user_input or "实现" in user_input:
        return "开发工程师"
    elif "测试" in user_input or "验证" in user_input:
        return "测试工程师"
    elif "部署" in user_input or "上线" in user_input:
        return "运维工程师"
    else:
        return "产品经理"  # 默认角色
```

### 2. 双重确认机制
```python
def stage_confirmation(stage_name, deliverables):
    # AI内部评审
    ai_review_result = ai_internal_review(deliverables)
    
    if ai_review_result.passed:
        # 用户确认
        user_confirmation = ask_user_confirmation(
            f"请确认{stage_name}阶段的输出是否满意？"
        )
        return user_confirmation
    else:
        return False
```

### 3. 文档代码联动
```python
def update_documentation(change_points):
    # 更新相关文档
    for doc in change_points.affected_docs:
        doc.update(change_points)
    
    # 更新变更日志
    changelog.add_entry(
        version=change_points.version,
        changes=change_points.description,
        author=change_points.author,
        date=current_date()
    )
```

## 🎯 关键特性实现

### 1. 严格的顺序执行
- 每个阶段必须完成并确认后才能进入下一阶段
- 设计完成前不能开始编码
- 测试用例必须在编码前编写[citation:2]

### 2. 变更管理流程
1. 变更请求 → 2. 影响评估 → 3. 用户确认 → 4. 文档更新 → 5. 执行变更

### 3. 自动化工具集成
- **PlantUML**：架构图自动生成[citation:17]
- **标准版本工具**：自动变更日志生成[citation:25]
- **代码质量检查**：SonarQube集成

## 📊 质量控制机制

### 1. 文档质量检查
- PRD完整性检查（8个模块是否齐全）
- 用户故事INVEST原则验证[citation:9]
- 验收标准SMART原则验证

### 2. 代码质量检查
- 代码规范检查（Google规范）
- 测试覆盖率要求（≥80%）
- 代码审查流程

### 3. 流程合规检查
- 阶段完成确认
- 变更记录完整性
- 文档代码一致性

这个SKILL架构提供了完整的软件开发流程规范化方案，确保从想法到上线的每个环节都有明确的指导和输出。您觉得这个设计是否符合您的预期？还有什么需要调整或补充的地方吗？