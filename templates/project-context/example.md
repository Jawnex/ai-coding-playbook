# T01 Example — 已脱敏真实实践示例 | Desensitized Real-practice Example

> 来源：[HomeFlow AI](https://github.com/Jawnex/homeflow-ai)（v0.1.0，公开仓库）项目上下文，节选重整并脱敏。可对照公开仓库验证。

## Project Overview | 项目概述

- 一句话定位：面向家居建材（瓷砖）外贸询盘场景的业务驱动型 AI 销售助手
- 业务背景：外贸销售需要从客户的非结构化询盘邮件中提取需求、匹配商品、给出可靠回复；LLM 直接裁决会产生"自信的业务错误"

## System Boundary | 系统边界

- 系统包含：询盘需求提取 → 商品目录检索 → 确定性规则裁决 → 回复生成 → 输出门禁
- **项目不是什么**：
  - 不是通用聊天机器人
  - 不接入真实库存 / CRM / ERP / IM 系统
  - 不做多 Agent 协作、记忆或 Planning
  - 不做中文询盘（V0.1 范围外）
  - 不提供真实销售或合规决策服务

## Technology Stack | 技术栈

| 层 | 技术 | 关键版本 |
|---|---|---|
| 语言 | Python | 3.10+（实测 3.13/3.14） |
| LLM 接入 | openai SDK（OpenAI 兼容接口） | 1.x |
| 配置 | python-dotenv | 1.x |
| 测试 | pytest | 8.x |

## Repository Structure | 工程结构

```
src/homeflow/       # 核心源码：agent / rules / schemas / tools / llm_client
tests/              # 9 个测试文件，95 项离线测试
examples/           # 演示脚本（含无需 API Key 的 offline_demo.py）
data/               # 模拟商品目录
docs/               # 架构与业务文档
```

## Current State | 当前状态

- 当前阶段：v0.1.0 已正式发布（GitHub）
- 已完成：95 项测试、离线演示、双语 README、开源治理文件
- 进行中：无
- 下一步：Gitee 镜像同步；后续可选 CI

## Confirmed Decisions | 关键决策

| # | 日期 | 决策 | 理由 |
|---|---|---|---|
| D-01 | 建设期 | 业务裁决全部由确定性规则引擎完成，LLM 零裁决权 | LLM 直接输出业务决策会产生无法审计的错误 |
| D-02 | 建设期 | 演示数据全部标记 `is_simulated: true` 并使用虚构 SKU | 防止演示数据被误认为真实商品 |
| D-03 | 发布前 | 防滑标准跨体系（R 值 / SCOF / DCOF）不做自动换算 | 自动换算 = 替客户做合规判断，风险不可接受 |

## Key Constraints | 关键约束

- 业务规则保护清单：防滑等级比较、库存单位配对校验、四态裁决逻辑——擅改需人工确认
- 硬性红线：不提交真实凭证；输出门禁不可绕过
- 完整行为规则见仓库 AGENTS.md

## Known Risks | 已知风险与未完成

| 风险/未完成项 | 影响 | 缓解 |
|---|---|---|
| 无 CI（GitHub Actions 未配置） | 贡献者需本地跑测试 | README 提供一条命令验证 |
| GitHub License 识别为 NOASSERTION | 双许可说明不够醒目 | LICENSE 首段已声明；后续维护 |
