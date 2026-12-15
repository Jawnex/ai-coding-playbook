# HomeFlow AI — From Business Problem to Reliable AI Agent Delivery

> 中文：从业务问题到可靠的 AI Agent 交付。本文是本 Playbook 的旗舰案例：不是介绍 HomeFlow 的功能，而是展示**工程方法如何关联真实实践**——包括哪些是当时执行的工程行为、哪些是事后提炼的方法框架。
>
> 公开工程：https://github.com/Jawnex/homeflow-ai · Release：[v0.1.0](https://github.com/Jawnex/homeflow-ai/releases/tag/v0.1.0)

## 1. Background | 背景与业务问题

家居建材（瓷砖）外贸销售每天面对大量非结构化询盘邮件：客户用自然语言描述需求（规格、防滑等级、颜色、数量），销售需要在商品目录中找到匹配产品并给出可靠回复。痛点不在"生成文本"，而在**可靠性**：匹配错了、承诺了不存在的库存、把不同防滑标准混为一谈——任何一种都会造成真实的业务损失。

这决定了工程目标：不是做一个"会说话的 AI"，而是做一个**业务裁决可信**的询盘处理流程。

## 2. Product Goal & Boundary | 产品目标与业务边界

- 目标：从非结构化询盘 → 结构化需求 → 商品匹配 → 业务规则裁决 → 可靠的英文销售回复
- 边界（当时的明确决定）：不接入真实库存/CRM/ERP/IM；不做中文询盘；不做多 Agent 与记忆；商品数据全部为模拟数据（`is_simulated: true`）
- 负面清单在开发期就写入项目上下文——这是防止"AI 发明功能"最有效的一段（后来被提炼为 [T01 Project Context](../templates/project-context/template.md) 的核心字段）

## 3. Agent Architecture | Agent 架构与关键技术决策

Agent 工具调用循环 + 原生 Function Calling：

- **工具白名单**：模型只能调用已注册工具（商品检索等），不能指定任意函数——工具名经校验，参数经四层校验，`tool_call_id` 全程关联，3 轮上限防循环
- **回复模型无工具**：生成最终回复的模型只接收规则确认后的产品白名单上下文，且没有任何工具调用能力——**结构上消除了"模型顺手发明结果"的可能**
- 结构化需求提取：严格 JSON 解析、13 字段白名单（未知字段直接拒绝）、数量与单位成对校验

## 4. Responsibility Split | LLM、确定性程序与输出门禁的职责划分

这是本案例最重要的架构决策，也是 [Three-Layer AI Responsibility 模型](../models/three-layer-ai-responsibility.md)的实践来源：

| 层 | 职责 | 当时是否已有此概念 |
|---|---|---|
| LLM Understanding | 语义理解、需求提取、语言表达 | ✅ 当时的设计决策 |
| Deterministic Execution | 商品匹配、防滑标准比较、库存校验、四态裁决（matched / needs_clarification / no_match / human_review）——**全程零 LLM 调用** | ✅ 当时的设计决策 |
| Guardrails & Human Review | 输出门禁逐项校验模型草稿（SKU/颜色/等级/库存声明），越界即回退确定性模板，回复来源可审计 | 机制当时存在；"三层模型"是后期归纳的表述 |

典型场景：客户要求"R10 的砖"并引用 "DCOF 0.42"——规则引擎**不做跨标准换算**（R 值、SCOF、DCOF 分属不同测试体系，自动换算等于替客户做合规判断），直接标记不可比并转人工。

## 5. Human × AI Collaboration | 实际协作方式

- Human（JawneX）：业务场景选择、Agent 架构学习与设计、业务规则建模（哪些判断绝不能交给模型）、可靠性机制设计、代码审查、测试验证、发布决策
- AI Agent：代码实现、测试用例编写、工程文档、公开版本建设
- 分工实例（发布阶段）：AI 完成审计、标准化、测试复跑与发布执行；Human 完成四项发布决策（数据修正、发布通道、署名、授权）——权限细节见 [Four-Level Execution Authority](../models/four-level-execution-authority.md)

## 6. Implementation & Verification | 工程实现与验证

- **95 项离线测试**：全部不依赖真实 API Key——LLM 调用被 Mock/隔离，规则引擎与门禁用确定性断言测试。测试体系与业务规则同步演进
- **离线演示**：`examples/offline_demo.py` 五类业务案例（正常询盘/复杂规格/防滑标准不可比/库存单位缺失/门禁拦截未授权承诺），输出全部来自真实程序运行
- 测试数字的准确口径：95 项通过仅代表**对应版本与测试范围**，不等于不存在缺陷

## 7. Open-source Standardization | 开源工程标准化

从原始工程到公开版本的标准动作：独立候选目录（原始工程零修改）→ 敏感排除（.env/缓存/日志）→ 结构标准化（scripts→examples）→ 中英 README → MIT 与治理文件 → **术语事实核验**（发现并修正一个真实技术错误：ASTM C1028 已被 ASTM 撤回、测的是 SCOF；DCOF 属于现行 ANSI A137.1/A326.3——演示数据经人工确认后修正）。这一流程后来沉淀为开源建设 SOP 与 [T05 Release Checklist](../templates/release/template.md)。

## 8. Publication & Reproduction | 正式发布与远程复现

- GitHub CLI 创建公开仓库（创建前同名检查）；普通推送 main + v0.1.0 Tag；Release Notes 与工程事实一致
- **多目标交付的典型实例**：GitHub 发布后匿名验证（repo/Release/raw README/clone probe 全部 200）；Gitee 镜像因平台凭证限制标记 **Pending（2026-12-15 时点状态，如已发布以仓库现状为准）**——整体状态如实呈现为部分交付，见 [Four-State Completion](../models/four-state-completion.md)
- **独立环境复现**：匿名克隆到临时目录 → 全新 venv → 95 passed → 演示运行通过——这是"Delivered"的判定依据，不是本地测试通过

## 9. Real Problems & Handling | 实际工程问题与处理

| 问题 | 处理 | 关联机制 |
|---|---|---|
| 演示数据存在技术标准错误（ASTM C1028+DCOF 组合） | 检索核验 → 人工确认 → 修正数据与文档；规则引擎零变更 | [Evidence-Driven Engineering](../models/evidence-driven-engineering.md)：实物优先裁决 |
| Git 初始化残留（沙盒删除守卫拦截） | 停止绕行尝试 → 残留整体移至备份目录 → 转人工执行 | 停损即沉淀（权限模型子机制） |
| README 曾出现实现与文档不一致 | 验收时逐条核对修正；此后"README 与工程一致"成为发布门禁固定项 | 四态完成：Accepted ≠ AI 汇报完成 |
| 术语绝对化表述风险 | "模型不能执行任意代码"改为"工具调用仅限白名单注册工具" | 证据表述强度分级 |

## 10. Method Mapping & Lessons | 方法映射、经验与适用限制

| 实际工程问题 | 工程决策 | 实践证据 | 关联原则/模型 |
|---|---|---|---|
| LLM 会编造匹配与库存结果 | 业务裁决全部由确定性规则引擎执行，LLM 零裁决权 | `src/homeflow/rules/`（公开仓） | P01 / Three-Layer Responsibility |
| 模型草稿可能引用未授权产品 | 输出门禁逐项校验 + 确定性模板回退 | 输出门禁模块 + 拦截案例测试 | P04 / Three-Layer |
| 指令含糊导致范围蔓延 | 结构化任务边界与验收前置 | 项目上下文文档 + 12 段任务书结构（后期归纳为 Pattern） | P01 / Task Contract |
| 历史测试通过被误当当前通过 | 每轮独立环境实测并记录版本/日期 | 发布验证报告 | P03 / Four-State |
| 本机通过 ≠ 他人可用 | 匿名克隆独立复现作为 Delivered 判据 | 远程克隆验证记录 | P05 / Release Checklist |
| 权限受限后乱试 | 停止→记录→转人工→恢复 | Git 残留处理实录 | P04 / Execution Authority |

**诚实边界**：

- HomeFlow 使用模拟产品数据；防滑等级为演示量表，不构成认证
- 尚未接入真实 ERP/CRM/库存系统；未处理真实生产流量
- 95 项测试仅代表对应版本与测试范围；匿名克隆复现证明**工程可复现性**，不证明商业效果
- HomeFlow 交付成功**不等同于**本 Playbook 方法有效性已获普遍验证（无对照实验）
- "三层模型""四层权限"等框架表述是后期对实践的归纳；开发当时执行的是具体工程决策，不是完整框架
