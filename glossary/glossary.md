# Glossary — 术语表

> 双语术语表；同一概念全文唯一名称。区分【通用】业界通用术语与【本 Playbook】特定定义。

| Term | 中文 | 定义 | 归属 |
|---|---|---|---|
| AI Coding | AI 编码协作 | 以 AI 为主要实现方式、人负责需求/方案/审查/验收的开发模式 | 【通用】 |
| AI Agent | AI 智能体 | 受指令约束、可使用工具、按阶段执行工程任务的 AI 系统 | 【通用】 |
| Context Engineering | 上下文工程 | 为 AI 组织项目背景、规范、状态与知识，使其跨会话保持行为一致性 | 【通用】（本 Playbook 有三层 AGENTS 实践定义） |
| Structured Task Contract | 结构化任务契约 | 替代自然语言指令的书面契约：目标/边界/交付/验收/权限/停止条件 | 【本 Playbook】M-D1 |
| Task Contract Levels | 契约三级 | Lite（3 段）/ Standard（7 段）/ Advanced（12 段），按风险与可逆性选择 | 【本 Playbook】 |
| Deterministic Execution | 确定性裁决 | 由程序而非模型执行的业务判断（匹配/阈值/单位/权限检查） | 【通用概念，M-D2 特定分层】 |
| Guardrails | 输出门禁（护栏） | 对模型输出中可验证声明的白名单校验与拦截回退机制 | 【通用】 |
| Human Review | 人工审核 | 预定义触发条件（数据不可验证/标准不可比/单位缺失/条件冲突）下的人工介入 | 【通用】 |
| Human-in-the-Loop (HITL) | 人机协同 | 业界通用概念：人保留在决策回路中 | 【通用】 |
| Three-Layer AI Responsibility | 三层 AI 职责模型 | LLM 理解 / 确定性裁决 / 护栏与人工审核的职责划分 | 【本 Playbook】描述性命名 |
| Four-State Completion | 四态完成模型 | Implemented / Tested / Accepted / Delivered 四个独立取证状态 | 【本 Playbook】M-D3 |
| Execution States | 执行状态 | Not Started / In Progress / Blocked / Failed（与四态分立） | 【本 Playbook】 |
| Partial Delivery | 部分交付 | 多目标环境各自独立判定，交付声明逐环境列出 | 【本 Playbook】 |
| Four-Level Execution Authority | 四层执行权限模型 | L1 自主 / L2 确认 / L3 本人 / L4 停止 | 【本 Playbook】M-D4 |
| Graceful Stop（停损即沉淀） | 停损即沉淀 | 阻塞后一次合规替换→停止→三件套（阻塞/已完成/恢复路径）→人工介入→恢复 | 【本 Playbook】M-D4 子机制 |
| Evidence-Driven Engineering | 证据驱动工程 | 工程状态由证据决定；结论与证据能力匹配 | 【本 Playbook】M-D5 |
| Evidence Stairs | 证据四阶梯 | 存在 → 执行 → 结果 → 有效性（当前有效性级普遍缺位） | 【本 Playbook】 |
| Object-First Adjudication | 实物优先裁决 | 按问题类型选择证据；实物与文档冲突时按裁决规则判定 | 【本 Playbook】M-D5 子机制 |
| Quality Gate | 质量门禁 | 阶段产物进入下一阶段的强制检查 | 【通用】 |
| Acceptance | 验收 | 约定验收标准逐项通过的人工/授权确认（四态之一） | 【通用】 |
| Delivery | 交付 | 目标环境部署完成并通过验证（四态之一） | 【通用】 |
| Scope Freeze | 范围冻结 | 概念 PRD 确认后禁止未评审的范围变更 | 【通用】 |
| Project Context | 项目上下文 | AI 工作所需的项目信息集合（定位/边界/栈/状态/决策） | 【通用】 |
| AGENTS.md | Agent 协作规范文件 | 项目级行为约束文件（边界矩阵/负面清单/启动协议/门禁） | 【通用惯例，结构为个人实践】 |
| Anti-pattern | 反模式 | 真实发生过的错误工作方式及其纠正方法 | 【通用】 |
| Engineering Evidence | 工程实证 | 支撑方法论结论的真实案例、测试记录与交付证据 | 【本 Playbook】L5 |
| Maturity Level | 成熟度等级 | M1 已验证成熟 / M2 单项目 / M3 已尝试 / M4 规划 / M5 新提炼 | 【本 Playbook】 |
| Attribution | 贡献归属 | C1 独立 / C2 设计+AI 协作 / C3 参与 / C4 协同 / C5 团队 | 【本 Playbook】 |

> 新增术语流程：提议 → 查重 → 双语定义 → 注册 → 全文替换。区分标注：【通用】不得包装为个人首创；【本 Playbook】为本人实践的组织框架命名。
