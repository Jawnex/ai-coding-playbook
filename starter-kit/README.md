# AI Coding Starter Kit — 快速启动包

把本目录六个文件复制到你的项目根目录，填空即用。**不需要先读完 Playbook**——这是方法论的最小可用子集。

```
PROJECT_CONTEXT.md    # 这个项目是什么（填一次，持续更新）
AGENTS.md             # AI 应该怎么参与（规则边界）
TASK.md               # 本次任务做什么（每次任务填一份）
ACCEPTANCE.md         # 做完了吗（验收判定）
RELEASE_CHECKLIST.md  # 能交付吗（发布前检查）
```

## 使用流程（7 步）

1. **复制五个模板文件**到项目根目录（`PROJECT_CONTEXT.md` / `AGENTS.md` / `TASK.md` / `ACCEPTANCE.md` / `RELEASE_CHECKLIST.md`）——⚠️ **复制前先检查目标文件是否已存在**：
   - **不要复制本 README**——它会覆盖你项目已有的 README.md（演练实测发现的风险）
   - 同理：若你的项目已有 `AGENTS.md` / `TASK.md` 等同名文件，先备份或合并，不要直接覆盖
   - 安全复制命令（macOS/Linux，仅复制缺失文件）：`cp -n starter-kit/PROJECT_CONTEXT.md starter-kit/AGENTS.md starter-kit/TASK.md starter-kit/ACCEPTANCE.md starter-kit/RELEASE_CHECKLIST.md ./`
   - Windows PowerShell：`Copy-Item starter-kit\*.md -Destination . -Exclude README.md -NoClobber`
2. **填 `PROJECT_CONTEXT.md`**：至少完成"概述 / 边界（负面清单）/ 技术栈 / 当前状态"四节
3. **按需裁剪 `AGENTS.md`**：默认已是最小可用配置；删除不适用的条目，补充项目特有红线
4. **每次任务填一份 `TASK.md`**（已预填 Lite 级四段结构；复杂任务再升级，见下）
5. **让 AI 读取上下文**：任务指令第一句用下方启动指令
6. **完成后填 `ACCEPTANCE.md`**：逐条核对 TASK.md 的验收标准；最终人工验收自己确认，不要让 AI 代标
7. **要交付/发布时填 `RELEASE_CHECKLIST.md`**：发布前 A–D 组，发布后 F 组

## 通用启动指令（复制给 AI）

```text
请先读取 PROJECT_CONTEXT.md、AGENTS.md 和 TASK.md。
核实当前工程状态及任务范围（git status 与实际文件）。
如存在冲突、缺失信息或权限限制，先报告问题再执行。
仅执行 TASK.md 授权范围内的任务。
完成后按 ACCEPTANCE.md 记录实际验证结果及未完成事项。
```

## 何时升级到完整模板

| 信号 | 升级动作 |
|---|---|
| 任务涉及多模块重构、数据迁移、部署发布 | 用 [Task Contract Standard/Advanced](../templates/task-contract/standard.md) 替换 TASK.md |
| 团队协作或高安全要求 | 按 [AGENTS 完整版](../templates/agents/template.md) 扩展 |
| 需要正式验收留痕 | 用 [Acceptance 完整版](../templates/acceptance/template.md) 替换 ACCEPTANCE.md |
| 多目标环境交付（GitHub+Gitee 等） | 用 [Release 完整版](../templates/release/template.md) |

## 模板维护关系（防漂移）

本 Starter Kit 是正式模板的**轻量派生版本**，正式模板为唯一规范来源：

| Starter Kit 文件 | 派生自 | 字段关系 |
|---|---|---|
| PROJECT_CONTEXT.md | [T01 Project Context](../templates/project-context/template.md) | 保留全部必填节，删除按需节 |
| AGENTS.md | [T02 AGENTS Minimal](../templates/agents/template.md) | 同构，条目预填通用默认值 |
| TASK.md | [T03 Task Contract Lite](../templates/task-contract/lite.md) | 同构 + 底部附升级提示 |
| ACCEPTANCE.md | [T04 Acceptance](../templates/acceptance/template.md) | Lite 版三节：引用/判定表/四态 |
| RELEASE_CHECKLIST.md | [T05 Release](../templates/release/template.md) | 同构，默认单目标环境 |

正式模板更新时需同步检查本目录（字段映射见上表）。方法背景与完整字段说明见各正式模板。
