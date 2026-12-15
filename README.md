# JawneX AI Coding Playbook

**Business-driven Human × AI Engineering Methodology**
**业务驱动的人机协作软件工程方法论**

> AI Coding 不只是让 AI 生成代码——而是让人类与 AI 在明确的业务目标、工程规范、验证机制和风险边界下，共同完成可靠的软件交付。

![Status](https://img.shields.io/badge/status-V1.0_Development_Candidate-orange)
![License](https://img.shields.io/badge/license-CC_BY_4.0_%2B_MIT-blue)

中文 | [English](./README.en.md)

**作者与维护**：JawneX（项目发起、研究方向、产品定位、关键决策、最终审阅）× AI Agent（资产审计、方法提炼、架构设计、文档编写、工程建设）。方法来源为**基于真实工程实践提炼、并结合通用软件工程原则形成的方法框架**——见下文 Practice / Pattern / Framework 口径说明。

---

## Why This Playbook Exists

随着 AI 降低代码生成的边际成本，软件工程仍需要处理业务定义、上下文管理、人工审查、质量验证、风险控制与可靠交付等关键问题：

1. **方向错误**——需求模糊时，AI 会自信地发明功能，生成越快偏得越远
2. **幻觉进入业务结果**——LLM 直接输出业务决策（匹配/库存/合规承诺）会产生"自信的错误"
3. **状态失实**——"AI 说完成了" ≠ 做完了；跨会话之后连人自己都不知道做到哪了
4. **交付断层**——"我本机能跑"和"任何人按文档能复现"之间隔着四道坑

这些问题的解法不是更好的 Prompt，而是**工程机制**：业务定义先于生成、规范约束行为、证据判定状态、权限分层控制风险、可复现的交付、持续的知识沉淀。

**方法来源口径**（区分三类，全文一致使用）：

| 类型 | 含义 | 举例 |
|---|---|---|
| **Practice** | 实际执行过的工程行为 | 用 AGENTS.md 约束 AI、发布前敏感扫描 |
| **Pattern** | 从实践中归纳出的工程模式 | 任务书 12 段结构（多个项目反复出现后归纳） |
| **Framework** | 对工程经验进行组织后形成的方法框架 | 四层执行权限模型的完整 L1–L4 表述——底层实践真实存在（确认执行/确认后执行/转人工/停止），但完整框架是后期研究归纳成果，不代表实践当时已有此理论 |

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

## Engineering Toolkit — 工程工具箱

五套可直接复制填写的模板，是上述模型的落地形态；配套**[Starter Kit](./starter-kit/)**轻量启动包（复制五个文件即可开始）：

| 模板 | 回答的问题 | 使用时机 | 模板 / 示例 |
|---|---|---|---|
| T01 Project Context | 这个项目是什么？ | 项目建立时，持续更新 | [模板](./templates/project-context/template.md) / [示例](./templates/project-context/example.md) |
| T02 AGENTS | AI 应当如何参与这个项目？ | 项目建立时，规则变更时更新 | [模板](./templates/agents/template.md) / [示例](./templates/agents/example.md) |
| T03 Task Contract | 本次任务需要完成什么？ | **每次任务**前按风险选级 | [Lite](./templates/task-contract/lite.md) · [Standard](./templates/task-contract/standard.md) · [Advanced](./templates/task-contract/advanced.md) / [示例](./templates/task-contract/example.md) |
| T04 Acceptance Checklist | 任务是否满足约定的验收条件？ | 实现完成后、验收判定前 | [模板](./templates/acceptance/template.md) / [示例](./templates/acceptance/example.md) |
| T05 Release Checklist | 工程是否满足目标环境交付条件？ | 发布前 / 发布后复验 | [模板](./templates/release/template.md) / [示例](./templates/release/example.md) |

```mermaid
flowchart LR
    A[T01 Project Context<br>项目事实] --> C[T03 Task Contract<br>本次任务]
    B[T02 AGENTS<br>行为规则] --> C
    C -->|验收标准逐条导入| D[T04 Acceptance<br>验收判定]
    D -->|引用最近验收结果| E[T05 Release<br>交付检查]
```

信息只填一次：项目背景只在 T01、行为规则只在 T02、验收标准在 T03 定义并导入 T04。完整说明：[templates/README.md](./templates/README.md)。

## Engineering Lifecycle — 工程生命周期

九阶段：问题识别 → 产品定义 → 方案设计 → 上下文准备 → 任务编排 → 实现 → 测试验收 → 交付 → 复盘沉淀。
三种场景适配：**A** 从零建设（全流程）/ **B** 增量开发（变更申请+回归）/ **C** 问题维护（轻量契约）。
最小强制集（任何任务）：契约含验收标准 + 规范约束实现 + 验收判定 + 复盘触发。

详见 [methodology/engineering-lifecycle.md](./methodology/engineering-lifecycle.md)。

## How to Use — 快速开始

**最快路径**：把 [Starter Kit](./starter-kit/) 五个文件复制到项目根目录（⚠️ 不要复制其 README，会覆盖你的），按说明填空即可开始。

不复制 Starter Kit 的最小流程：

1. 读 [结构化任务契约](./models/structured-task-contract.md)，按任务风险选 **Lite / Standard / Advanced**，直接用 [对应模板](./templates/task-contract/lite.md) 填写
2. 为项目建立 [Project Context](./templates/project-context/template.md) 与 [AGENTS 规范](./templates/agents/template.md)（一次性投入，长期复用）
3. 按 [四层执行权限模型](./models/four-level-execution-authority.md) 确认执行权限（哪些 AI 直接做、哪些需确认、哪些必须本人）
4. 执行后用 [验收清单](./templates/acceptance/template.md) 判定——**用证据，不用 AI 汇报**
5. 交付判定用 [发布检查清单](./templates/release/template.md)：他人按文档可独立复现
6. 把第二次出现的坑沉淀为规范/模板/Skill（P06）

## Real-world Evidence — 真实工程依据

本 Playbook 的方法来自本人真实项目实践，首个完整交付案例：

**[HomeFlow AI](https://github.com/Jawnex/homeflow-ai)**（v0.1.0）——业务驱动 AI 销售助手：三层职责划分 + 输出门禁 + 标准化开源交付。该工程的验证记录（限定口径）：95 项离线测试通过；匿名克隆后的独立环境复现通过；发布时公开访问检查通过。发布记录：[Release v0.1.0](https://github.com/Jawnex/homeflow-ai/releases/tag/v0.1.0)。完整旗舰案例（从业务定义到发布验证的阶段叙事）按 [Roadmap](./ROADMAP.md) 于后续版本建设。

**诚实声明（两层区分）**：

- 工程层面：HomeFlow 的交付结果（测试/复现/访问验证）是**该工程**的验证记录，真实可查
- 方法层面：HomeFlow 交付成功**不等同于**本 Playbook 整体方法有效性已获验证——本 Playbook 没有有效性对照实验，不声称效率提升百分比；它说明的是"方法解决过什么问题"

其他边界：方法来自个人及小规模项目实践；尚未覆盖大规模团队治理与多 Agent 编排。

## Recommended Reading Paths — 阅读路径

| 读者 | 路径 |
|---|---|
| **AI Coding 初学者** | 六原则 → [Starter Kit 上手](./starter-kit/) → Lite 契约起步 → 生命周期 |
| **软件开发工程师** | 五模型（按痛点跳读）→ [工具箱模板](./templates/README.md) → 术语表 |
| **产品经理/解决方案** | P01 → 三层职责模型 → 生命周期 → [HomeFlow 公开工程](https://github.com/Jawnex/homeflow-ai) 的业务规则设计 |
| **招聘方/技术评估者** | 五模型 → 生命周期 → Human × AI 协作 → [HomeFlow 公开工程](https://github.com/Jawnex/homeflow-ai)（含发布验证记录） |

## Human × AI Contribution — 贡献与审阅状态

- 本人负责：项目发起、研究方向、产品定位、关键决策、最终审阅
- AI Agent 参与：资产审计、方法提炼、架构设计、文档编写、工程建设；全部产出经人工审查与质量门禁
- **当前审阅状态**：README 与首轮核心内容经本人审阅并提出修正意见（已落实）；五套模板与 Starter Kit 为本轮新增，**尚待本人审阅验收**；正式发布尚未开始

## Project Status & Roadmap

- ✅ 已完成：六原则正文 / 五模型正文 / 生命周期 / 人机协作 / 内容与证据规范 / 术语表 / **五套工程模板与示例 / Starter Kit**
- 🔨 建设中：HomeFlow 旗舰案例正文 / 首批反模式
- 📋 计划中：十章主线完整正文 / 辅助案例 / 模板扩展 / 英文内容扩展
- 详细：[ROADMAP.md](./ROADMAP.md)

## License

双许可：方法论文档/规范/模板/案例 → **CC BY 4.0**；独立代码/脚本示例 → **MIT**。第三方内容循原许可。详见 [LICENSE](./LICENSE)。
