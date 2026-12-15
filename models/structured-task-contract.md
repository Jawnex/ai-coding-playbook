# M-D1 · Structured Task Contract（结构化任务契约）

> **One-line:** Replace free-form instructions with a structured contract that pins down goal, boundary, deliverables, acceptance criteria, authority level and stop conditions — so scope, verification and recovery are all explicit.
>
> Maturity: M1（跨 5+ 任务实测） | Principles: P02, P04 | Models related: M-D3（验收判定）、M-D4（授权标注）

## Overview

人与 AI 协作中最贵的错误不是"代码写错了"，而是**一开始就没说清楚要做什么**。结构化任务契约用书面契约替代自然语言指令，把目标、范围、依据、交付、验收、红线、停止条件全部显式化——使人机协作从"默契"升级为"契约"。

## Problem

自然语言指令的四种典型失效（均来自本人真实项目）：

| 失效 | 表现 | 后果 |
|---|---|---|
| 需求含糊 | AI 自行发明功能、臆测业务规则 | 返工 |
| 范围无界 | "顺便把 XX 也改了" | 波及面失控 |
| 无验收基准 | "AI 说完成了" | 状态失实 |
| 中断难恢复 | 会话结束后不知道做到哪 | 从零重做 |

## Core Definition — 12 段契约结构（Advanced 全量）

| # | 段 | 工程价值 | 必填 |
|---|---|---|---|
| 01 | Task Background 任务背景 | 免追问历史；直接复用前序成果 | ✅ |
| 02 | Task Goal（含反定义） | 明确做什么+**明确不做什么**——防蔓延 | ✅ |
| 03 | Working Boundary 工作边界 | 可写/只读/禁触目录——实测零越界 | ✅ |
| 04 | Inputs 输入资料 | 复用已有审计，禁止重复扫描 | Standard+ |
| 05 | Pre-execution Checks 执行前检查 | 前置条件逐项核对 | Advanced |
| 06 | Phased Tasks 阶段化任务 | 每阶段可核对的检查项 | ✅（Light 单段） |
| 07 | Constraints 工程约束 | 规范引用（标注"参考不强制"） | Standard+ |
| 08 | Deliverables 交付物 | 精确到文件路径 | ✅ |
| 09 | Acceptance Criteria 验收标准 | "未满足必须标记，不得默认通过" | ✅ |
| 10 | Red Lines 执行红线 | 编号禁令清单 | Advanced |
| 11 | Stop Conditions 停止条件 | 阶段产出即停，等人工验收 | ✅ |
| 12 | Exception Disclosure 例外披露 | "权限/失败/缺失必须如实披露" | ✅ |

## How to Apply — 三级复杂度

**契约的价值不是让指令越来越长，而是让目标、范围、验收与风险边界更加明确。** 按风险与可逆性选择等级：

| 级 | 结构 | 适用 | 编写成本 | 判定规则 |
|---|---|---|---|---|
| **Lite** | 3 段（Goal+Boundary+Acceptance） | 小范围、低风险、易回退 | ~5 分钟 | 错误成本 < 契约成本 |
| **Standard** | 7 段（+Inputs/Stages/Deliverables/Redlines+Disclosure 合并） | 普通功能开发、修复、维护 | ~15 分钟 | 涉及多文件或业务逻辑 |
| **Advanced** | 12 段全量 | 复杂项目、跨模块、部署发布、公开等高风险 | 30–60 分钟 | 涉及不可逆/对外/凭证操作 |

### 三个精简示例（教学示例，来自真实结构）

**Lite — Bug 修复**：
```markdown
## Goal: 修复导出 CSV 中文乱码（列分隔符错误）
## Boundary: 仅修改 src/export.ts；不得改动 schema 定义
## Acceptance: 新增单测覆盖中文列名场景且全量测试通过
```

**Standard — 功能增量**：
```markdown
## Goal: 新增任务导出 API 端点（POST /tasks/export）
## Boundary: 仅新增 api/export.ts 与对应测试；schema 只读
## Inputs: 遵守 AGENTS.md；参考现有 api/ 目录模式
## Stages: ①接口+校验 ②测试 ③文档更新
## Deliverables: api/export.ts、tests/export.test.ts、README API 节更新
## Acceptance: 全量测试通过；新端点有 3 个用例（正常/空数据/越权）
## Redlines: 不引入新依赖；不改现有端点行为
## Disclosure: 依赖安装失败或测试阻塞必须如实报告
```

**Advanced**：复杂工程建设或正式发布任务——见公开仓库 `examples/`（后续版本提供，来源于真实发布任务结构的脱敏教学版）。

## Verification

契约的验收标准段就是 TPL-04 验收清单的输入——**逐项执行并留证**（测试数字带日期与环境）。契约状态（四态+执行状态）写入项目记忆，实现中断恢复。

## Failure Modes

- 契约过度：轻任务写 12 段 = 流程税。判断式：**任务错误成本 < 契约成本 → 用 Lite**
- 契约僵化：范围冻结后发现需求真错了——契约含"变更记录"节（改了什么/谁确认），冻结≠不可变更
- 契约幻觉：验收标准写得含糊（"做好一点"）等于没写——标准必须可核对

## Applicability & Limitations

- **适用**：跨会话/多阶段/涉发布或不可逆操作的任务
- **不适用**：探索性试验（契约成本>收益）——但探索结果要回填记忆
- **诚实声明**：契约结构提升了范围控制与状态恢复的一致性（5+ 任务实测零越界、零虚构），但**没有做过使用/不使用的对照实验**——不主张效率提升百分比

## Related Methods

AGENTS.md 体系（项目级上位约束）、四态完成模型（验收判定）、四层权限模型（契约中的 Authority 标注）。

## Evidence & Practice Status

5 份真实任务书（12 段结构 5/5 一致）；执行结果：零越界操作、四次权限阻塞全部如实停损。证据等级：E2/E4/E6。来源：内部工程实践记录，原始任务书未公开（本页示例为脱敏教学版）。

## English Summary

Replace free-form AI instructions with a structured contract: 12 sections (Advanced) covering goal, boundary, inputs, phased tasks, deliverables, acceptance criteria, red lines, stop conditions and disclosure duties. Three complexity levels — Lite (3 sections, ~5 min), Standard (7), Advanced (12, ~1 h) — selected by reversibility and blast radius, not by habit. The contract feeds the Acceptance Checklist and carries an explicit Authority Level tied to the Four-Level Execution Authority model. Real-world usage (5+ tasks): zero out-of-boundary operations, zero fabricated completion claims, four graceful stops fully recoverable.
