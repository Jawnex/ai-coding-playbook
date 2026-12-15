# JawneX AI Coding Playbook

**Business-driven Human × AI Engineering Methodology**
**业务驱动的人机协作软件工程方法论**

> AI Coding 不只是让 AI 生成代码——而是让人类与 AI 在明确的业务目标、工程规范、验证机制和风险边界下，共同完成可靠的软件交付。

![Status](https://img.shields.io/badge/status-V1.0_Development_Candidate-orange)
![License](https://img.shields.io/badge/license-CC_BY_4.0_%2B_MIT-blue)

中文 | [English](./README.en.md)

**作者与维护**：JawneX（项目发起、研究方向、产品定位、关键决策、最终审阅）× AI Agent（资产审计、方法提炼、架构设计、文档编写、工程建设）——全部方法来自本人真实工程实践，本文档由 AI Coding 协作生成并经人工审阅。

---

## Why This Playbook Exists

AI 把代码生成成本降到接近零之后，工程真正的瓶颈转移到了别处：

1. **方向错误**——需求模糊时，AI 会自信地发明功能，生成越快偏得越远
2. **幻觉进入业务结果**——LLM 直接输出业务决策（匹配/库存/合规承诺）会产生"自信的错误"
3. **状态失实**——"AI 说完成了" ≠ 做完了；跨会话之后连人自己都不知道做到哪了
4. **交付断层**——"我本机能跑"和"任何人按文档能复现"之间隔着四道坑

这些问题的解法不是更好的 Prompt，而是**工程机制**：业务定义先于生成、规范约束行为、证据判定状态、权限分层控制风险、可复现的交付、持续的知识沉淀。本 Playbook 就是这套机制的实践归纳——**每一条都来自真实项目，每一条都标注证据与适用边界**。

## Six Engineering Principles — 六项顶层原则

| # | 原则 | 一句话 |
|---|---|---|
| P01 | **Build the Right Thing** | 业务定义先于工程实现——先冻结范围与验收，再生成代码 |
| P02 | **Build It Right** | 以书面规范（AGENTS/任务契约）约束 AI 行为，而非依赖对话默契 |
| P03 | **Verify Everything** | 工程状态由实际证据决定，不由 AI 的完成汇报决定 |
| P04 | **Control the Risk** | 权限分层、隔离设计与停损机制嵌入全过程 |
| P05 | **Deliver Reliably** | 交付的判定标准是"他人按文档可独立复现" |
| P06 | **Accumulate Knowledge** | 同一个坑第二次出现时，必须沉淀为规范/模板/Skill |

P03 与 P04 **贯穿**整个生命周期，不是后期检查项。完整原则卡（问题/动机/行为要求/证据/边界）：[principles/engineering-principles.md](./principles/engineering-principles.md)

## Five Core Models — 五项核心方法模型

| 模型 | 解决的工程问题 | 适用场景 | 正文 |
|---|---|---|---|
| **Structured Task Contract** 结构化任务契约 | 自然语言指令含糊、范围蔓延、中断难恢复 | 一切非平凡任务（Lite/Standard/Advanced 三级） | [models/structured-task-contract.md](./models/structured-task-contract.md) |
| **Three-Layer AI Responsibility** 三层 AI 职责模型 | LLM 幻觉进入业务结果 | 有业务规则与风险约束的 AI 应用 | [models/three-layer-ai-responsibility.md](./models/three-layer-ai-responsibility.md) |
| **Four-State Completion** 四态完成模型 | 实现≠测试≠验收≠交付被混为一谈 | 一切需要声明工程状态的场景 | [models/four-state-completion.md](./models/four-state-completion.md) |
| **Four-Level Execution Authority** 四层执行权限模型 | AI 越权、不可逆误操作、阻塞后乱试 | 一切人机协作工程 | [models/four-level-execution-authority.md](./models/four-level-execution-authority.md) |
| **Evidence-Driven Engineering** 证据驱动工程 | AI 汇报被当成事实；文档与实物冲突 | 一切需要"不失实"的场景 | [models/evidence-driven-engineering.md](./models/evidence-driven-engineering.md) |

## Engineering Lifecycle — 工程生命周期

九阶段：问题识别 → 产品定义 → 方案设计 → 上下文准备 → 任务编排 → 实现 → 测试验收 → 交付 → 复盘沉淀。
三种场景适配：**A** 从零建设（全流程）/ **B** 增量开发（变更申请+回归）/ **C** 问题维护（轻量契约）。
最小强制集（任何任务）：契约含验收标准 + 规范约束实现 + 验收判定 + 复盘触发。

详见 [methodology/engineering-lifecycle.md](./methodology/engineering-lifecycle.md)。

## How to Use — 快速开始

不必读完全仓即可开始。最小可用流程：

1. 读 [结构化任务契约](./models/structured-task-contract.md)，按任务风险选 **Lite / Standard / Advanced**
2. 明确任务目标、执行边界（可写/只读/禁触）与**验收标准**
3. 按 [四层执行权限模型](./models/four-level-execution-authority.md) 确认执行权限（哪些 AI 直接做、哪些需确认、哪些必须本人）
4. 执行后按 [四态完成模型](./models/four-state-completion.md) 判定状态——**用证据，不用 AI 汇报**
5. 交付判定按 [Delivered 标准](./models/four-state-completion.md)：他人按文档可独立复现
6. 把第二次出现的坑沉淀为规范/模板/Skill（P06）

> 正式的五套工程模板（Project Context / AGENTS / Task Contract / Acceptance / Release Checklist）在下一阶段建设——本版本先提供模型与用法。

## Real-world Evidence — 真实工程依据

本 Playbook 的方法全部来自本人真实项目实践，首个完整验证案例：

**[HomeFlow AI](https://github.com/Jawnex/homeflow-ai)**（v0.1.0）——业务驱动 AI 销售助手：三层职责划分 + 输出门禁 + 95 项离线测试 + 标准化开源交付。发布记录：[Release v0.1.0](https://github.com/Jawnex/homeflow-ai/releases/tag/v0.1.0)；交付验证：匿名克隆独立环境 **95 passed**、匿名访问全 200。完整旗舰案例（从业务定义到发布验证的 21 阶段叙事）按 Roadmap 于后续版本建设。

**诚实声明**：方法来自个人及小规模项目实践；尚未覆盖大规模团队治理与多 Agent 编排；**没有有效性对照实验**——本 Playbook 说明"方法解决过什么问题"，不声称效率提升百分比。

## Recommended Reading Paths — 阅读路径

| 读者 | 路径 |
|---|---|
| **AI Coding 初学者** | 六原则 → 生命周期 → HomeFlow 案例（外部）→ Lite 契约起步 |
| **软件开发工程师** | 五模型（按痛点跳读）→ 检查清单 → 各章正文 |
| **产品经理/解决方案** | P01 → 三层职责模型 → 生命周期 → 案例中的业务规则设计 |
| **招聘方/技术评估者** | 五模型 → 生命周期 → Human × AI 协作 → [HomeFlow 公开工程](https://github.com/Jawnex/homeflow-ai) → 反模式（后续版本） |

## Project Status & Roadmap

- ✅ 已完成：六原则正文 / 五模型正文 / 生命周期 / 人机协作 / 内容与证据规范 / 术语表
- 🔨 建设中：五套 P0 工程模板（下阶段） / HomeFlow 旗舰案例正文 / 首批反模式
- 📋 计划中：十章主线完整正文 / 辅助案例 / 模板扩展 / 英文内容扩展
- 详细：[ROADMAP.md](./ROADMAP.md)

## License

双许可：方法论文档/规范/模板/案例 → **CC BY 4.0**；独立代码/脚本示例 → **MIT**。第三方内容循原许可。详见 [LICENSE](./LICENSE)。
