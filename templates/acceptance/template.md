# T04 Acceptance Checklist Template | 验收清单模板

> 回答：**任务是否满足已约定的验收条件？** 用法：任务实现完成后，从 [T03 Task Contract](../task-contract/standard.md) 的 Acceptance Criteria **逐条导入**，逐项判定。
> 核心规则：**AI 不得自行代替人工完成最终验收**（Accepted 状态必须由验收主体确认）；Deferred 与 Not Verified **不计入**通过项。

## Task Reference | 任务引用 `必填`

- 任务契约：（链接或文件名）
- 对应版本/Commit：

## Acceptance Results | 验收判定 `必填`

> 从契约 AC-xx 逐条导入，不新增不删减（发现契约遗漏时先修订契约再验收）。

| # | 预期结果 | 实际结果 | 证据 | 状态 |
|---|---|---|---|---|
| AC-1 | | | | Passed / Failed / Not Verified / Deferred / N.A. |

## Test Scope | 测试范围 `必填`

| 项目 | 结果 | 环境 | 日期 | 对应版本 |
|---|---|---|---|---|
| 自动化测试 | （实测数字，不复制历史数字） | | | |
| 构建/编译检查 | | | | |
| 异常/边界用例 | | | | |
| 安全扫描（敏感信息） | | | | |

## Evidence Validity | 证据有效性 `必填`

- 验证时间与版本：上述表格已含；若验证后又有变更，列出：
- 验证后相关变更：______ → 是否需要重新验证：是/否
- 未覆盖的验证（明确声明，不假装覆盖）：______

## Known Issues | 已知问题 `必填`（无则写"无"）

## Deferred Checks | 延后验证 `必填`（无则写"无"）

| 事项 | 延后原因 | 计划时点 |
|---|---|---|
| | | |

## Human Review | 人工审阅 `必填`

- 审阅人：______（AI 不得代填）
- 审阅时间：
- 审阅结论：

## Completion Status | 四态判定 `必填`

| 状态 | 判定 | 依据 |
|---|---|---|
| Implemented | ✅/❌ | |
| Tested | ✅/❌ | 本轮实测结果 |
| **Accepted** | ✅/❌ | **仅验收主体可标记** |
| Delivered | ✅/❌ | 判定标准见 [T05](../release/template.md) |

---

### 使用提示 | Tips

1. 状态词汇定义见[四态完成模型](../../models/four-state-completion.md)——"测试通过"只是 Tested，不是 Accepted，更不是 Delivered
2. 全部 AC 为 Passed 且人工审阅通过 → Accepted；任何 Deferred/Not Verified 存在 → 不得标记 Accepted
3. 小任务可用 Lite 版：只保留 Task Reference + 判定表 + 四态三节
