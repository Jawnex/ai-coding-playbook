# Engineering Lifecycle — 工程生命周期

> **一句话**：九个阶段覆盖从"值不值得做"到"沉淀为资产"的完整人机协作工程；三个场景适配让小任务不被大流程拖垮。
>
> Principles: 全部（时间轴映射见下） | Models related: 全部

## Overview

AI 把"生成"变快之后，工程瓶颈转移到了**阶段之间的交接质量**：需求没冻结就开始写、写完没验证就发布、发布没复盘就遗忘。九阶段生命周期把这些交接点显式化，并用三类场景适配避免"每个小任务都跑全流程"。

## 生命周期总图

```mermaid
flowchart LR
    S0["S0 Problem Discovery<br/>业务问题识别"] --> S1["S1 Product Definition<br/>产品定义"]
    S1 --> S2["S2 Solution Design<br/>技术方案"]
    S2 --> S3["S3 Context Preparation<br/>上下文准备"]
    S3 --> S4["S4 Task Planning<br/>任务编排与授权"]
    S4 --> S5["S5 Implementation<br/>工程实现"]
    S5 --> S6["S6 Verification<br/>测试与验收"]
    S6 --> S7["S7 Delivery<br/>部署与发布"]
    S7 --> S8["S8 Retrospective<br/>复盘与沉淀"]
    S6 -.->|"失败回退"| S5
    S8 -.->|"知识反哺"| S0
```

## 阶段定义

### S0 Problem Discovery｜业务问题识别

- **目标**：明确"值不值得做"
- **Human**：问题定义、价值判断；**AI**：资料调研、竞品分析
- **输出**：问题陈述+可行性初判
- **门禁**：本人确认值得投入（P01 起点）
- **关联**：M-D5（可行性判断的证据口径）

### S1 Product Definition｜产品定义

- **目标**：冻结范围与验收基准
- **Human**：PRD 决策、范围冻结、红线；**AI**：PRD 起草、一致性检查
- **输出**：概念 PRD → 实施 PRD → Spec
- **门禁**：范围冻结门控 + 四文档一致性
- **进入条件**：本人确认冻结
- **关联**：两阶段 PRD + Spec 驱动（P01 核心）

### S2 Solution Design｜技术方案设计

- **目标**：确定架构与职责边界
- **Human**：架构决策、职责划分、选型；**AI**：方案草拟、风险列举
- **输出**：方案文档（职责矩阵/数据流/异常设计）
- **门禁**：LLM-程序分工明确 + 异常设计覆盖（M-D2 应用）
- **关联**：M-D2 三层职责模型（P03/P04 应用）

### S3 Context Preparation｜上下文准备

- **目标**：AI 具备正确工作上下文
- **Human**：审定 AGENTS 内容；**AI**：AGENTS/记忆/文档地图生成
- **输出**：AGENTS.md + 项目记忆初始化
- **门禁**：边界矩阵覆盖 + 负面清单在位（P02 核心）

### S4 Task Planning｜任务编排与授权

- **目标**：任务可执行且授权清晰
- **Human**：任务书撰写、授权分级；**AI**：任务拆解建议
- **输出**：任务契约（Lite/Standard/Advanced）+ Authority 标注
- **门禁**：红线 + 验收标准在位（M-D1/M-D4 应用）

### S5 Implementation｜工程实现

- **目标**：规范约束下的生成
- **Human**：审查、约束答疑；**AI**：代码生成（主要执行者）
- **输出**：代码+注释
- **门禁**：提交双检；越界=0；**关联**：AGENTS 规范

### S6 Verification｜测试与验收

- **目标**：判定四态状态
- **Human**：人工验收、最终判定；**AI**：测试编写执行、自检
- **输出**：测试报告+四态状态标注
- **门禁**：验收清单逐项过（M-D3 应用；P03 核心）

### S7 Delivery｜部署与发布

- **目标**：可复现交付
- **Human**：发布授权、账号凭证；**AI**：发布执行、验证
- **输出**：发布仓+Release+验证记录
- **门禁**：发布验收清单 A–F 组（P05 核心；M-D3 Delivered 判定）

### S8 Retrospective｜复盘与沉淀

- **目标**：转化为能力资产
- **Human**：根因确认、经验取舍；**AI**：复盘起草、模板/skill 沉淀
- **输出**：SOP 更新/记忆更新/反模式登记
- **门禁**：沉淀物可复用（P06 核心；触发条件"第二次出现"）

## 三类场景适配

### Scenario A｜从零建设新产品

全 9 阶段完整执行。例：从零开始的一个 AI 应用项目。

### Scenario B｜已有工程增量开发

保留 S2(轻)→S4(Standard)→S5→S6→S8(轻)；S0/S1 用变更申请替代；S3 只更新 AGENTS 差异。**重点**：变更范围、影响分析、回归测试。

### Scenario C｜问题修复与工程维护

S4(Lite)→S5→S6→S8(Light)；S1/S2/S3 合并为"定位+影响评估"。例：一次漏洞修复——定位→修复→测试→归档，单变更闭环。

## 可裁剪机制

| 问题 | 答案 |
|---|---|
| 哪些阶段可合并？ | Scenario B：S0/S1→变更申请；Scenario C：S1/S2/S3→定位评估 |
| 哪些可复用已有资产？ | S2/S3 大部分内容（架构与 AGENTS 通常稳定） |
| 哪些门禁不可省？ | **任何场景**：任务契约含验收标准、实现规范约束、验收判定、复盘触发判断——四项最小集 |
| 如何选择流程？ | 风险（不可逆/对外）+复杂度（跨模块/跨会话）决定适配档位 |

**防形式化**：九阶段是完整项目参考框架，实际执行的载体是任务契约——小任务契约三段起步。

## 横向治理机制（贯穿八条）

| 机制 | 主导阶段 | 承载方法 |
|---|---|---|
| 上下文管理 | S3 起 | AGENTS/记忆/信息三态（→03 章） |
| 证据管理 | 全程 | M-D5（→models） |
| 权限管理 | 全程 | M-D4（→models） |
| 安全管理 | 全程 | 敏感隔离/预检/停损（→07 章） |
| 人工决策 | S0/S1/S2/S4/S7 节点 | 决策权限模型（→09 章） |
| 版本管理 | S4 起 | 快照/Tag/双平台（→08 章） |
| 质量门禁 | S5–S7 | 双检/验收清单/发布门禁（→06 章） |
| 知识沉淀 | S8+随时 | 沉淀三路径（→10 章） |

（完整十章正文按 ROADMAP 分批建设；当前版本生命周期与协作两篇正文+五模型即核心。）

## English Summary

A nine-stage lifecycle — Problem Discovery, Product Definition, Solution Design, Context Preparation, Task Planning, Implementation, Verification, Delivery, Retrospective — with explicit Human/AI duties, gates and entry conditions per stage. Three scenario adaptations (greenfield / incremental / maintenance) keep small tasks from being crushed by process; a minimal invariants set (contract with acceptance criteria, standards-bound implementation, acceptance judgment, retrospective trigger) applies to every scenario. Eight cross-cutting mechanisms (context, evidence, authority, security, decisions, versioning, quality gates, knowledge) run through all stages.
