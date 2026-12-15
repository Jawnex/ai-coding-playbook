# M-D5 · Evidence-Driven Engineering（证据驱动工程）

> **One-line:** Engineering conclusions must match their evidence capability — status is decided by verifiable records, never by AI completion reports; and when records conflict, the evidence type that answers the question wins.
>
> Maturity: M1（两轮审计+发布实战） | Principles: P03 | Related: M-D3（四态判定载体）

## Overview

人机协作最大的认知风险：**把 AI 的流畅汇报当成事实**。证据驱动工程要求每个重要工程结论可追溯至编号证据，并声明结论边界——包括诚实声明"哪些结论还没有证据"。

## Problem

三种失实链条：①文件存在 → 被说成"功能已实现"（存在≠执行）；②测试通过 → 被说成"质量有保证"（执行≠有效）；③AI 汇报流畅 → 被当成已完成（汇报≠事实）。另有贡献失实：团队成果被写成个人成果，AI 生成被写成手工编写。

## Core Definition — E×C×L 三维体系

一条对外表述必须同时匹配三个独立维度：

### E — Evidence Type（证据类型/等级，E1–E8）

| 级 | 名称 | 定义 |
|---|---|---|
| E1 | Engineering File | 工程文件实物直接存在且与结论一致 |
| E2 | Task Instruction | 实际下达的任务/指令记录 |
| E3 | Code & Config | 运行配置、脚本直接证明行为 |
| E4 | Test & Acceptance Record | 实际执行结果记录（含日期与环境） |
| E5 | Version & Release Record | git/Release/远程仓库状态 |
| E6 | Incident & Fix Record | 失败/阻塞的处理痕迹 |
| E7 | Owner Confirmation | 本人明确确认（有来源） |
| E8 | Archived Collaboration Record | 已合法保存的历史协作资料（限项目资料） |

### C — Contribution（贡献归属，C1–C5）

C1 本人独立 / C2 本人设计+AI 协作实现 / C3 本人参与 / C4 本人方案与研发协同 / C5 团队实现 / C0 待确认。
**C 与 E 相互独立**：同一份 E1 证据可能支撑 C1 也可能支撑 C5（取决于提交归属与确认记录）。

### L — Statement Strength（表述强度，L0–L3）

L3 可正面表述 / L2 须限定表述 / L1 谨慎表述 / L0 不写入。判定综合 E 等级 × C 归属 × 跨项目广度。

### 三维关系

**E×C×L 是结论匹配框架，不是数学乘法评分公式**。用法：一条声称=它需要的 E 级别 + 明确的 C 归属 + 与之匹配的 L 强度。例：`"95 tests passing"`= E4（实测记录）→ 可正面表述；`"this method improves delivery speed"`= 无对照证据 → 不得表述。

## 证据能力的四级阶梯（关键认知）

| 阶梯 | 定义 | 当前状态 |
|---|---|---|
| 1 存在证据 | 文件/规范存在 | ✅ 覆盖广泛 |
| 2 执行证据 | 有实际执行痕迹 | ✅ 覆盖核心方法 |
| 3 结果证据 | 有可核实的产出 | ✅ 覆盖交付物 |
| 4 有效性证据 | 证明方法因果性地提升了结果 | ❌ **零覆盖** |

**因此本 Playbook 全文不声称**："已证明提升开发效率"、"已证明优于其他方法"、"已降低 X% 错误率"、"经过行业级验证"。
**可以声称**："已在真实项目中使用"、"有可核实的执行记录"、"某次交付有真实测试与发布结果"、"有明确的工程设计动机"。

## How to Apply — 证据冲突裁决规则

**不存在脱离问题类型的绝对优先级**——按待判断的问题类型选择证据：

| 待判断问题 | 优先核实 | 不可作为依据 |
|---|---|---|
| 实际实现 | 代码、配置、运行结果 | 宣传性 README |
| 预期需求 | 已冻结需求+决策记录 | 倒推的设计文档 |
| 测试结果 | 本轮真实测试记录 | 历史记录、AI 汇报 |
| 发布状态 | 目标环境+远程仓库实际状态 | 推送命令输出 |
| 授权范围 | 有效授权记录 | 口头约定、推定同意 |
| 个人贡献 | 可核实的协作与交付记录 | 单方陈述 |

**实物优先裁决实例**：某项目文档记载"6 处人工审核关卡"，与工作流文件实物核对为 4 处 → 以实物为准，全部表述统一为 4。另一例：某 README 宣称的测试指标与历史执行记录冲突 → 标记 Conflicting，**复跑前不得引用**。

## Verification

- 每个结论标注 EVD 编号（公开版链接至可访问源；仅内部可核实的注明"来源于内部工程实践记录，原始资料未公开"）
- 结论边界声明：报告末尾列明哪些结论是实测级、哪些是存在级、哪些 Unconfirmed

## Failure Modes

- **证据能力越界**：用存在证据支撑有效性结论——最常见失实
- **组合泄露**：多条无害信息组合起来暴露敏感事实——脱敏后以读者视角通读
- **证据过期**：环境变化后旧证据失效——数字必须带日期与环境

## Applicability & Limitations

**适用**：一切需要"不失实"的场景——简历、案例、发布说明、验收报告、AI 汇报的复核。
**不适用**：头脑风暴与创意探索（强制取证是负担）。
**诚实声明**：本体系本身解决"不失实"，不解决"证据标准应该多严"——标准由场景风险决定。

## Related Methods

Four-State Completion（四态判定即证据应用）、Task Contract（验收标准=证据采集计划）、Graceful Stop（停损记录=E6 证据）。

## Evidence & Practice Status

两轮资产审计+一次公开发布全程执行（E1/E4/E5 证据 48+ 条）；裁决实例两起。Maturity: M1。"按问题类型裁决规则"的结构化表述为 V1.0 新增归纳 [新增建议]。

## English Summary

Match every engineering conclusion to its evidence capability: E (evidence type E1–E8) × C (contribution attribution C1–C5) × L (statement strength L0–L3) — a matching framework, not a scoring formula. Evidence capability climbs four stairs: existence → execution → results → effectiveness; effectiveness-level proof is currently absent, so claims are capped accordingly. When records conflict, choose evidence by question type: code for what was built, frozen requirements for what was intended, live test records for test results, the target environment for release status. Unconfirmed is a legal conclusion — never fill evidence gaps with plausible narrative.
