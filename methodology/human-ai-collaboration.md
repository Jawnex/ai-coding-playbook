# Human × AI Collaboration — 人机协作

> **一句话**：Human 与 AI 的职责因项目而异，但**决策权、审查责任、最终验收与风险承担始终在人**；AI 是主要执行者，不是决策者，更不是责任承担者。
>
> Principles: P02, P04 | Models related: M-D1（授权标注）、M-D4（权限模型）、M-D5（贡献归属）

## Overview

"AI 写代码、人签字"的流行说法掩盖了真正的复杂性：不同项目里分工差异极大。本页给出一个**六维角色模型**替代简单的"谁写代码"二分法，并用真实项目说明分工如何因项目而异。

## 六维角色模型

| 维度 | 定义 | 典型模式 |
|---|---|---|
| 任务执行主体 | 谁动手做 | 代码/测试/文档：AI 为主；Human 也可直接实现 |
| 方案建议主体 | 谁提出选项 | AI 辅助提出，Human 筛选 |
| 决策权归属 | 谁拍板 | **Human**（业务/范围/风险/发布）——AI 无决策权 |
| 审查责任 | 谁把关 | Human 审查 AI 产出 + 自动化测试独立把关（双关） |
| 最终验收责任 | 谁签字 | Human |
| 风险承担主体 | 谁担后果 | Human（项目 Owner） |

**关键修正**（对流行说法的纠偏）：AI 不是代码的"独占"执行者——本人项目中既有"全部代码由 Claude Code 生成"的应用，也有"两端页面本人直接开发"的应用。**分工按项目与技能定，不按意识形态站队。**

## 协作原则

1. Human 可以（且经常需要）直接参与实现——特别是在 AI 产出审查成本高于自己写的时候
2. AI 可以辅助产品分析与方案设计——但产出是"选项与草拟"，不是决策
3. AI 不自动获得关键业务决策权——业务规则语义由人确认（"防滑标准不跨体系换算"是人定的业务决策，AI 只负责实现）
4. 自动化测试不能代替所有人工验收——测试证明"约定范围内正确"，不证明"约对了范围"
5. 人工确认不能覆盖实际系统安全限制——任务书授权 ≠ OS/平台权限
6. 不同项目允许不同职责划分——按项目逐一核实，不统一宣称

## 代表性分工（公开可验证案例）

**HomeFlow AI**（github.com/Jawnex/homeflow-ai，v0.1.0）：

| 维度 | 实际分工 |
|---|---|
| 业务场景与需求 | 本人定义（询盘场景、三层职责的业务依据） |
| 架构与规则 | 本人设计（"模型理解/程序裁决/门禁兜底"、防滑标准不跨体系换算——业务决策） |
| 代码实现 | AI 协作生成（主要执行者） |
| 审查 | 本人逐模块审查，聚焦异常路径；提出两项门禁修正要求 |
| 测试验收 | 本人定覆盖矩阵；95 项离线测试 + 远程克隆验证执行 |
| 交付 | 发布授权、账号认证由本人完成；推送执行由 AI 完成 |

**诚实披露**：本 Playbook 自身的建设分工同样适用此模型——本人负责项目发起、研究方向、产品定位、关键决策与最终审阅；AI Agent 参与资产审计、方法提炼、架构设计、文档编写与工程建设。各项方法来源于真实实践与本轮分析整理；不将 AI 生成内容描述为本人独立原创研究，也不将通用工程知识包装为个人首创。

## 决策与权限

详见 [四层执行权限模型](../models/four-level-execution-authority.md)（L1 自主/L2 确认/L3 本人/L4 停止）与任务契约的 Authority 标注段。要点：

- 集中确认优于散点确认（发布前一次问清，全程留痕）
- 拒绝模糊通过（"好的/继续"不构成验收依据）
- 权限受限 → 停损三件套，不绕行

## English Summary

Human × AI roles vary project by project, so this playbook uses a six-dimension role model instead of a binary "who writes code": execution主体, proposal, decision authority (always Human), review (Human + automated tests as two independent gates), final acceptance (Human), and risk ownership (Human). AI is typically the main implementer — but not exclusively; humans also implement directly when review cost exceeds writing cost. Real-project evidence: an AI application where all application code was AI-generated under Human-defined architecture and rules, shipped as v1.0.0 with reproducible delivery verification. The Playbook itself is built with the same disclosed division of labor.
