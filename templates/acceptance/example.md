# T04 Example — 已脱敏真实实践示例（节选重整） | Desensitized Real-practice Example

> 来源：HomeFlow AI 公开候选版本 Phase 2.1 验收记录，节选重整（原 15 项，此处节选代表性 6 项）。可对照[公开仓库](https://github.com/Jawnex/homeflow-ai)验证最终交付物。

## Task Reference | 任务引用

- 任务契约：HomeFlow 公开工程候选版本建设任务书（Advanced）
- 对应版本：本地候选提交（发布前）

## Acceptance Results | 验收判定（节选）

| # | 预期结果 | 实际结果 | 证据 | 状态 |
|---|---|---|---|---|
| AC-01 | 原始工程未被修改 | ✅ rsync 只读复制，原始工程 diff 为零 | 复制前后校验 | Passed |
| AC-05 | 中英文 README 完成 | ✅ 各 15 节，启动命令与实测一致 | 文件 + 通读 | Passed |
| AC-08 | 自动化测试实际执行 | ✅ 独立 venv 实测 | pytest 输出 | Passed |
| AC-11 | 第三方资产授权检查 | ✅ 依赖均为主流许可；无第三方素材 | 依赖清单审查 | Passed |
| AC-12 | 本地 Git 初始版本建立 | ⚠️ 沙盒删除守卫拦截 `.git` 写入 | 阻塞记录 | **Failed → 转人工** |
| AC-15 | 未执行任何远程发布 | ✅ 无 remote、无 push | `git remote -v` | Passed |

> 注意 AC-12：**Failed 项如实标记并转人工**，未被"基本完成"掩盖——这是本示例最有价值的部分。后续由人工在授权环境执行命令序列收尾。

## Test Scope | 测试范围

| 项目 | 结果 | 环境 | 日期 |
|---|---|---|---|
| 自动化测试 | 90 passed in 3.11s（本轮实测） | Python 3.13.12 独立 venv | 2026-12-15 |
| 敏感信息扫描 | 10 项矩阵零命中 | 候选目录全量 grep | 2026-12-15 |

## Evidence Validity | 证据有效性

- 验证后相关变更：无（测试后未改源码）→ 无需重新验证
- 未覆盖：真实模型 API 演示路径（红线禁调用付费接口）→ **显式声明未覆盖**，README 按此口径描述

## Known Issues | 已知问题

1. `.git` 初始化受沙盒限制（已转人工）

## Deferred Checks | 延后验证

| 事项 | 延后原因 | 计划时点 |
|---|---|---|
| 测试历史全 commit 逐条扫描 | 成本高、风险低（工作区扫描已零命中） | 发布前 |

## Completion Status | 四态判定

| 状态 | 判定 | 依据 |
|---|---|---|
| Implemented | ✅ | 交付物清单核对 |
| Tested | ✅ | 本轮 90 passed + 扫描 |
| Accepted | ⏳ | **待本人验收**（AI 不得代标） |
| Delivered | ⏸ | 待发布后判定 |
