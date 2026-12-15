# T02 AGENTS Template | AI 协作规范模板

> 回答：**AI 应当如何参与这个项目？** 用法：复制到项目根目录命名 `AGENTS.md`（或 `CLAUDE.md` 等工具约定名），按项目实际裁剪。
> 边界：只放**行为规则**。项目事实放 [T01 Project Context](../project-context/template.md)——两模板零重叠，AGENTS 中不重复描述项目背景。
> 工具兼容性说明见文末。

---

## 版本选择

- **Minimal**（下方第一版，≤60 行）：新项目、个人项目、小型工程
- **Full**（Minimal 之后的扩展节）：多模块、多人协作、高风险工程

---

# Minimal Version | 精简版

## Startup Protocol | 启动协议 `必填`

1. 先读本文件与 `PROJECT_CONTEXT.md`（不自动扫描全仓）
2. 核对 Git 状态与工作区，报告与任务描述不符的差异
3. 声明本次任务的阶段计划与验收标准，再开始执行

## Working Boundaries | 工作边界 `必填`

| 模块/目录 | 允许 | 禁止 |
|---|---|---|
| `src/` | 修改 | — |
| `docs/` | 按任务要求更新 | — |
| 其他 | 只读 | 修改、删除、移动 |

## Coding Standards | 编码规范 `必填`

（写 3–5 条硬规则，示例）

1. 保持既有代码风格与注释语言
2. 不做任务范围外的重构
3. 新增依赖须先说明理由并经确认

## Protected Rules | 业务规则保护清单 `必填`

（列出"AI 擅动必须先确认"的规则，示例）

- 核心业务判定逻辑：只读，修改需人工确认
- 既有测试预期：不得为通过而修改

## Execution Authority | 执行权限 `必填`

按[四层执行权限模型](../../models/four-level-execution-authority.md)具体化：

- **L1 直接执行**：代码编写、测试编写、文档更新
- **L2 确认后执行**：依赖变更、工程结构调整
- **L3 必须本人完成**：凭证管理、对外发布、不可逆删除
- **L4 停止执行**：安全守卫拒绝的操作；不尝试绕过

## Test & Commit Gates | 测试与提交门禁 `必填`

- 测试命令：`________`（提交前必须通过）
- 提交前：`git status` 核对暂存清单，禁止夹带无关文件

## Prohibited Actions | 禁止行为 `必填`

（4–6 条，示例）

1. 不虚构测试结果与功能状态
2. 不提交真实凭证（`.env` 永不入库）
3. 不读取或输出认证缓存
4. 权限受限时停止并报告，不绕行

## Reporting | 汇报要求 `必填`

完成后按[四态完成模型](../../models/four-state-completion.md)报告：Implemented / Tested / Accepted / Delivered 分开声明，未完成事项强制披露。

---

# Full Version Extensions | 完整版扩展节

（Minimal 之上追加；小型项目可跳过）

## Context References | 上下文引用

- 上下文效率规则：优先读 `PROJECT_CONTEXT.md` 与任务相关文件；定向检索优先于递归遍历；不读生成产物与二进制；已读过的未变更文档不重复读
- 事实来源优先级：当前实现 > 当前文档 > 历史材料（历史材料不得悄悄覆盖现行决策）

## Dependency & Env Policy | 依赖与环境纪律

- 依赖清单与版本锁定方式：`________`
- 环境变量：`.env.example` 维护占位值；真实 `.env` 永不入库、不进暂存区

## Stop Conditions | 停止条件

出现以下任一情况立即停止并请求人工介入：安全守卫拒绝 / 需要真实凭证 / 发现疑似敏感信息 / 任务与现状冲突无法调和 / 连续两次修复失败。

## Knowledge Maintenance | 知识维护

- 决策记录追加至 `PROJECT_CONTEXT.md` 的 Confirmed Decisions
- 第二次出现的坑沉淀为规范/模板条目（P06）

---

## 工具兼容性说明 | Tool Compatibility

不同 AI Coding 工具对 `AGENTS.md` / `CLAUDE.md` / rules 文件的**文件名、读取时机与优先级支持不同，且随版本变化**。本模板不做"所有工具都会自动读取"的宣称。

**工具无关用法**：如果所用工具不会自动读取，在任务指令第一条明确要求：

> 先完整读取 AGENTS.md 与 PROJECT_CONTEXT.md，确认边界后再执行任务。

验证方式：观察 AI 是否按启动协议先报告边界与计划——没有就说明文件未被读取。
