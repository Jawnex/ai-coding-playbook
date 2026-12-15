# T01 Project Context Template | 项目上下文模板

> 回答：**这个项目是什么？** 目标：让 AI（或新加入的人）3 分钟理解项目并接续工作，不重复扫描。
> 用法：复制本文件到项目根目录（建议命名 `PROJECT_CONTEXT.md`），按字段填写；此后在关键节点持续更新。
> 边界：只放**项目事实与背景**。AI 行为规则放 [T02 AGENTS](../agents/template.md)，单次任务目标放 [T03 Task Contract](../task-contract/standard.md)。≤100 行为宜，超出说明项目需要拆分上下文。

---

## Project Overview | 项目概述 `必填`

- 一句话定位：
- 业务背景（解决谁的问题）：

## System Boundary | 系统边界 `必填`

- 系统包含：
- **项目不是什么**（负面清单，防止 AI 发明功能）：
  - 不包含 X
  - 不包含 Y

## Technology Stack | 技术栈 `必填`

| 层 | 技术 | 关键版本 |
|---|---|---|
| | | |

## Repository Structure | 工程结构 `必填`

```
目录树
```
每目录一句话说明。

## Current State | 当前状态 `必填 · 持续更新`

- 当前阶段：
- 已完成：
- 进行中：
- 下一步：

## Confirmed Decisions | 关键决策 `必填 · 追加式`

> 只追加不修改；推翻旧决策时新增一条并注明取代关系。

| # | 日期 | 决策 | 理由 |
|---|---|---|---|
| D-01 | | | |

## Key Constraints | 关键约束 `必填`

- 业务规则保护清单（改动需人工确认的规则）：
- 硬性红线（不可协商）：
- 完整行为规则见 [AGENTS.md](../agents/template.md)（引用，不复制）

## Known Risks | 已知风险与未完成 `必填`

| 风险/未完成项 | 影响 | 缓解 |
|---|---|---|
| | | |

## References | 资料索引 `按需`

| 文档 | 路径 | 说明 |
|---|---|---|
| | | |

---

### 填写提示 | Filling Tips

1. **先写负面清单**（System Boundary 的"不是什么"）——这是防止 AI 范围蔓延最有效的一段
2. Current State 与 Confirmed Decisions 是唯二需要**持续维护**的节，其余建立后基本稳定
3. 小型项目：必填 8 节即可；References/Doc Index 仅大项目启用
4. 填完后自查：新会话的 AI 只读这份文件，能否不扫描就回答"项目是什么、现在做到哪、什么不能碰"？
