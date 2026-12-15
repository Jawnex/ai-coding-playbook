# M-D2 · Three-Layer AI Responsibility（三层 AI 职责模型）

> **One-line:** For AI applications with business consequences, split the work into three layers — LLM for understanding, deterministic code for adjudication, guardrails + human review for interception — and let the severity of business consequences decide what the model is never allowed to decide.
>
> Maturity: M1（跨 3 项目验证） | Principles: P03, P04 | Naming note: descriptive name for a recurring pattern; related industry concepts (AI guardrails, human-in-the-loop) exist and are acknowledged.

## Overview

让 LLM 直接输出业务决策（商品匹配、库存确认、合规承诺），错误成本是商业性的。本模型用**三层职责划分**让 AI 应用享受语义理解红利的同时，业务结果达到确定性系统的可靠度。

## Problem

LLM 的能力分布是不对称的：它擅长**语义理解**（把自由文本变成结构化字段），不可靠于**事实裁决**（等级是否达标？库存够不够？）。直接让它做后者，会产生"自信的错误"——而且错误发生在商业承诺层面。

## Core Definition

```mermaid
flowchart LR
    IN["自由文本输入"] --> L1["Layer 1 · LLM Understanding<br/>语义理解 · 意图识别 · 结构化提取"]
    L1 --> V["白名单校验<br/>拒绝未知字段"]
    V -->|合法| L2["Layer 2 · Deterministic Execution<br/>业务规则 · 确定性计算 · 状态流转"]
    V -->|非法| CL["转澄清 / 人工"]
    L2 -->|"确认匹配"| G["Layer 3 · Guardrails & Human Review<br/>输出校验 · 风险拦截 · 异常回退"]
    L2 -->|"其他业务分支"| T["确定性模板回复"]
    G -->|通过| OUT["最终输出"]
    G -->|拦截| T
```

| 层 | 职责 | 输入→输出 | 明确不做 |
|---|---|---|---|
| **Layer 1 LLM Understanding** | 语义理解、意图识别、结构化需求提取、范围内的语言润色 | 自由文本 → 候选结构化字段 | 业务裁决；回复阶段访问工具 |
| **Layer 2 Deterministic Execution** | 字段校验、精确匹配、业务规则裁决、状态流转、单位/标准检查 | 候选字段 → 裁决结果（含"需澄清/无匹配/转人工"） | 调用 LLM；跨体系换算（有意设计） |
| **Layer 3 Guardrails & Human Review** | 输出白名单校验、风险拦截、异常回退、人工介入触发 | 草稿+裁决结果 → 最终输出/人工单 | 静默修正；不可追溯的承诺 |

**设计依据**：三层划分的边界由**业务后果严重性**决定——错误会产生商业/合规后果的判断（防滑等级、库存、医疗/金融建议），必须移入 Layer 2。

## How to Apply — 七个关键问题

**1. 哪些任务适合由大模型完成？**
自由文本→结构化字段的转换；规则确认结果范围内的语言表达；格式归一化建议。

**2. 哪些业务决策应由确定性程序完成？**
一切"是否满足某标准"的判断：精确匹配、阈值比较、单位换算、权限检查、库存判定。判断式：**写得出确定性测试用例的，就不该让模型裁决。**

**3. 哪些情况需要输出门禁？**
模型输出中的"可验证声明"（具体 SKU/数字/等级/标准/可用性）与程序裁决结果可能不一致的场景。校验方式：从草稿中提取全部此类声明，逐项与裁决结果比对。

**4. 哪些情况需要人工介入？**
在**规则层预定义**（不是运行时让模型判断）：数据不可验证、标准不可比、单位缺失、条件冲突、置信度低于阈值、高风险类别。每种情形给出原因码，供人工快速分诊。

**5. 如何处理工具调用失败？**
区分两类：**协议级失败**（消息历史已损坏）→ 直接终止；**业务级失败**（参数非法/查无结果）→ 结构化错误回传模型修正，受轮次上限保护。

**6. 如何处理业务无匹配结果？**
这**不是异常，是正常业务分支**——用确定性模板明确回复"无匹配"，并禁止任何正面表述（"可能适合""或许可以"）。让模板层保证：候选永远不会被说成匹配。

**7. 如何区分技术异常与正常业务分支？**
技术异常（API 超时/连接失败）→ 转换为不含响应正文的安全错误，触发回退；业务分支（无匹配/需澄清）→ 正常输出路径，模板措辞承担业务语义。**混在一起会导致"用异常处理逃避业务语义设计"。**

## Practical Example（来自公开工程 HomeFlow AI）

场景：客户英文瓷砖询盘 → 英文销售回复。

| 环节 | 实际行为 |
|---|---|
| 需求提取 | LLM 输出 JSON → Python 拒绝 13 字段白名单外的任何字段（模型编造的 SKU/库存字段直接报错） |
| 规格匹配 | `600×600` 归一化后精确比较；不匹配产品逐条记录拒绝原因 |
| 防滑标准比较 | 客户要求 DIN 51130 R10、产品按 ASTM 标注 → **不做跨标准换算**（斜坡法 R 值与摩擦系数分属不同测试方法），标记 `anti_slip_standards_are_not_comparable` 转人工 |
| 库存单位缺失 | 客户按平米询价、库存无单位 → `unconfirmed` + 人工审核，**不做件数↔平米换算** |
| 未授权 SKU 拦截 | 模型草稿出现规则未确认的 SKU → 白名单校验拦截，回退确定性模板 |
| 无匹配保护 | no_match 状态下草稿出现"this product matches"即拦截 |

全部行为有测试覆盖（95 项离线测试，公开仓库可复现）。

## Verification

- 白名单拦截测试矩阵：每一种越界方式（未授权 SKU/等级/标准/尺寸/库存声明）至少一个用例
- 规则引擎边界测试：跨标准、跨单位、目录异常、条件冲突
- 异常回退测试：API 异常→模板回退路径断言

## Failure Modes

- **门禁的边界**：白名单校验拦截"可验证声明与裁决结果不一致"，**不能保证任意自然语言无语义幻觉**——这一限制写入文档而非藏起来
- **提取错误传导**：L1 提取错→L2 全错。对策：Schema 校验严格化，宁可中断不静默修正
- **过度分层**：纯创意生成任务（文案/头脑风暴）套三层是过度设计

## Applicability & Limitations

**适用**：有明确业务规则、工具执行、风险控制要求的 AI 应用（销售、分诊、审核、工单）。
**不适用**：无业务规则约束的纯生成任务；规则本身不稳定的探索期产品（先稳定规则，再分层）。
**企业场景提示**：分层思想同样适用于 FAQ 问答（固定 FAQ→检索→转人工的三层兜底）——模式相同，实现各异。

## Related Methods

结构化任务契约（约束 Layer 2 的规则修改流程）、四态完成模型（验证判定）、证据驱动工程（门禁拦截的取证）。

## Evidence & Practice Status

[EVD-HF-001~004] 源码与 95 项离线测试（公开仓库 github.com/Jawnex/homeflow-ai，v0.1.0）；同构实践：工单台"AI 建议与安全门槛解耦"、FAQ 分层兜底（内部实践记录，原始资料未公开）。Maturity: M1。

## English Summary

Split AI-application work into three layers: the LLM only performs semantic understanding and in-scope language polish; deterministic code makes every business decision (matching, compliance, inventory) with explicit four-state outcomes; guardrails validate every verifiable claim in model drafts and fall back to deterministic templates on violation. Layer boundaries are set by business-consequence severity, and human-intervention triggers are predefined in the rule layer — never delegated to the model at runtime. Verified in a public repo with 95 offline tests covering each escalation path. Not applicable to pure generative tasks without business rules.
