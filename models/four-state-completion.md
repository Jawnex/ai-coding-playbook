# M-D3 · Four-State Completion（四态完成模型）

> **One-line:** Engineering status is judged by four independent states — Implemented ≠ Tested ≠ Accepted ≠ Delivered — each requiring its own evidence; AI completion claims never substitute for any of them.
>
> Maturity: M1（两域实战） | Principles: P03 | Related: M-D5（证据）、TPL-04 Acceptance Checklist

## Overview

人机协作最常见的失实是**把"代码写完"说成"做完了"**。四态完成模型把完成度拆成四个互相独立的状态，每个状态有进入条件与证据要求——AI 的完成汇报是生成出来的文本，与它生成的代码一样需要验证。

## Problem

三种高频失实：①实现完成被说成"已完成"；②测试通过被当"验收通过"；③本地能跑被说成"已交付"。另外一个隐性失实：多目标交付（GitHub+Gitee）被合并表述为"已发布"。

## Core Definition — 四态

| 状态 | 定义 | 进入条件（全部满足） | 证据要求 |
|---|---|---|---|
| **Implemented** | 目标功能已实现 | 代码存在；可启动/导入；无缺失模块 | 源码+可运行记录 |
| **Tested** | 约定测试已通过 | **本轮**实际执行（禁复用历史数字）；约定边界用例覆盖 | 测试输出+日期+环境 |
| **Accepted** | 约定验收已通过 | 验收清单逐项 ✅；人工/授权方确认；未满足项显式标记 | 清单+验收记录 |
| **Delivered** | 目标环境交付并验证 | 部署/推送完成；目标环境验证通过 | 发布记录+远程验证 |

## 状态机

```mermaid
stateDiagram-v2
    [*] --> NotStarted
    NotStarted --> InProgress
    InProgress --> Implemented: 代码完成
    InProgress --> Blocked: 依赖/权限阻塞
    InProgress --> Failed: 不可修复失败
    Implemented --> Tested: 本轮测试通过
    Tested --> Failed: 测试失败回退
    Tested --> Accepted: 人工验收通过
    Accepted --> Delivered: 发布+目标环境验证
    Delivered --> Accepted: 变更触发重新验证
    Blocked --> InProgress: 阻塞解除
```

**执行状态 vs 完成状态**：Not Started / In Progress / **Blocked** / **Failed** 是任务执行状态——真实工程中阻塞与失败是常态，必须显式存在而非藏在"完成度百分比"里。两组状态分立管理。

## How to Apply — 关键规则

1. **逐态取证**：每个状态独立记录证据（数字带日期与环境：`95 passed, 2026-12-15, Python 3.13.12`）
2. **回退规则**：验收失败→回退 Tested；功能变更→全部完成态失效，重新验证
3. **重新验证触发**：代码变更、依赖变更、环境变更——三者任一发生，下游状态失效
4. **部分交付**：多目标环境各自独立判定，交付声明逐环境列出
5. **阶段完成 ≠ 项目完成**：Phase 报告全绿 ≠ 项目 Delivered——需全部阶段闭环+发布验证

## Practical Example（真实案例，标注证据时间）

HomeFlow AI 的发布记录（2026-12-15）：

| 目标 | 状态 | 证据 |
|---|---|---|
| GitHub 主仓 | **Delivered** | 公开仓+Release v0.1.0+匿名克隆验证（独立环境 95 passed）+匿名访问 4×HTTP 200 |
| Gitee 镜像 | **Not Started**（待授权） | 认证缺失，未推送 |

交付声明写为"GitHub Delivered / Gitee Not Started"——**不合并为"已发布"**。若未来 Gitee 推送完成，其状态独立升级，且当时记录即为此后复核的取证时点（**历史状态记录不代表当前状态**，读报告先看日期）。

## Verification

验收清单（TPL-04）从任务契约的验收标准生成，逐项执行留证；"未满足项显式标记，不得默认通过"为强制条款。

## Failure Modes

- **验证深度错配**：演示项目做了生产级验证（浪费），公开项目只做离线测试（不足）——验证深度与风险、成本匹配
- **覆盖充分性错觉**：测试通过只证明约定范围内的行为，不代表无缺陷、不代表用户接受
- **状态合并**：为汇报方便合并多环境状态——后果是某个环境的失败被平均掉

## Applicability & Limitations

**适用**：一切需要对外声明工程状态的场景（发布/简历/汇报/案例）。
**不适用**：无交付语义的探索试验。
**诚实声明**：四态判定体系的"覆盖充分性"依赖验收标准本身的质量——模型不解决"验收标准写得不好"的问题。

## Related Methods

Evidence-Driven Engineering（证据分级）、Task Contract（验收标准来源）、Acceptance Checklist（判定载体）。

## Evidence & Practice Status

[EVD-HF-006/007/008] 发布与验证记录；[EVD-OP-002/004] 审计与验收清单体系。Maturity: M1。

## English Summary

Judge completion with four independent, evidence-backed states — Implemented, Tested, Accepted, Delivered — plus separate execution states (Not Started / In Progress / Blocked / Failed). Each state transition requires its own evidence with date and environment; partial delivery across targets is declared per-target and never merged. Real case: HomeFlow shipped GitHub-Delivered while Gitee remained Not Started, recorded as such. Testing passing means the agreed scope passed — it neither proves absence of defects nor user acceptance.
