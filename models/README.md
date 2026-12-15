# Core Method Models — 核心方法模型

> 五项核心方法模型是本 Playbook 机制层的正式方法。每个模型独立成文，可单独阅读与应用。

## 使用链（一次工程任务中按时间被依次调用）

```text
Project Context（项目背景）
   ↓
Task Contract（M-D1：做什么 + 权限边界）
   ↓
AGENTS 规范约束（项目级行为边界）
   ↓
工程实现
   ↓
Four-State Completion（M-D3：做到什么程度了）
   ↓
Execution Authority 事件（M-D4：遇到阻塞/确认/授权时）
   ↓
Evidence 归档（M-D5：结论与证据）
```

## 模型导航

| 模型 | 工程问题 | 核心方法 | 适用场景 | 正文 |
|---|---|---|---|---|
| **M-D1 Structured Task Contract** | 自然语言指令含糊、范围蔓延、中断难恢复 | 12 段契约 + Lite/Standard/Advanced 三级 | 一切非平凡任务 | [structured-task-contract.md](./structured-task-contract.md) |
| **M-D2 Three-Layer AI Responsibility** | LLM 幻觉进入业务结果 | 三层职责划分（理解/裁决/护栏）+ 按业务后果定边界 | 有业务规则与风险约束的 AI 应用 | [three-layer-ai-responsibility.md](./three-layer-ai-responsibility.md) |
| **M-D3 Four-State Completion** | 实现被说成交付 | 四态独立取证 + 执行状态分立 + 部分交付显式标记 | 一切需要声明工程状态的场景 | [four-state-completion.md](./four-state-completion.md) |
| **M-D4 Four-Level Execution Authority** | AI 越权、不可逆误操作、阻塞后乱试 | L1–L4 分层 + 停损即沉淀 | 一切人机协作工程（治理框架非系统权限） | [four-level-execution-authority.md](./four-level-execution-authority.md) |
| **M-D5 Evidence-Driven Engineering** | AI 汇报被当成事实 | E×C×L 匹配框架 + 四级证据阶梯 + 按问题类型裁决 | 一切需要"不失实"的场景 | [evidence-driven-engineering.md](./evidence-driven-engineering.md) |

## 阅读建议

- 顺序阅读：M-D1 → M-D5 大致对应一次任务的执行顺序
- 按需查阅：被某个具体问题困扰时直接跳对应模型
- 每个模型正文含 Problem / Definition / How to Apply / Practical Example / Failure Modes / Limitations / English Summary

## 成熟度声明

五模型全部来自本人真实项目实践（M-D2/M-D3/M-D5 为 M1 跨项目验证；M-D1 为 M1 多任务验证；M-D4 的实例为 M1、框架显式化为 V1.0 新增归纳）。**有效性对照证据缺位**——模型声称解决过什么问题，但不声称效率提升百分比。
