# M-D4 · Four-Level Execution Authority（四层执行权限模型）

> **One-line:** Every Human × AI operation gets one of four authority levels — L1 autonomous, L2 confirm-first, L3 human-only, L4 stop-and-escalate — with a graceful-stop routine that turns every blockage into a recoverable archive.
>
> Maturity: M1（实例级；模型显式化为 V1.0 新增框架） | Principles: P04 | ⚠️ 工程协作治理框架，**不是操作系统权限机制**

## Overview

AI 把"尝试的边际成本"降为零：被拦截后它会不停换姿势再试。没有权限边界，阻塞处理本身会成为新的风险源。四层权限模型给每一类操作一个明确的层级判定，并配套**停损即沉淀**子机制——阻塞不是中断，而是可恢复存档点。

## Problem

三个真实问题：①AI 在权限受限后连续尝试绕过（危险）；②不可逆操作（发布/删除/凭证）在执行前没有对齐；③阻塞发生后上下文丢失，恢复从零开始。

## Core Definition

| 层 | 定义 | 判定四问 | 实例 |
|---|---|---|---|
| **L1** 授权范围内自主执行 | AI 直接做 | 可逆？不对外？无凭证？有测试兜底？ | 代码实现、测试运行、文档、声明内依赖安装、只读扫描 |
| **L2** 经人工确认后执行 | AI 提方案→确认→执行 | 影响大但可逆？涉业务规则/测试预期/版本？ | 业务规则修改、演示数据修正、Tag 重指 |
| **L3** 本人或授权人员完成 | 不可逆/对外/依赖个人身份 | 不可逆？对外？依赖个人凭证？ | 公开发布、远程建仓、Push、凭证吊销、许可证选择 |
| **L4** 停止执行，不得绕过 | 立即停止转人工 | 权限受限？安全拦截？证据不足？事实不明？ | 安全守卫拦截、认证缺失、无证据历史 |

## How to Apply — 权限判断流程

```mermaid
flowchart TD
    OP["待执行操作"] --> Q1{"可逆？"}
    Q1 -->|否| Q2{"对外可见或影响他人？"}
    Q1 -->|是| Q3{"依赖个人凭证/身份？"}
    Q2 -->|是| L3["L3 本人/授权完成"]
    Q2 -->|否| L2["L2 确认后执行"]
    Q3 -->|是| L3
    Q3 -->|否| L1["L1 自主执行"]
    L1 & L2 & L3 --> G{"触发安全守卫/权限拦截？"}
    G -->|是| L4["L4 停损即沉淀"]
    G -->|否| DONE["执行并留证"]
```

**授权边界与有效期**：任务契约的授权仅限该任务范围与当次执行——跨任务/跨阶段需重新确认。**授权 ≠ 系统权限**：任务书写明"L3 已授权"不能越过 OS/沙盒/平台安全策略/第三方授权/法律约束——实际安全机制具有更高约束力。

**人工确认机制**：集中确认优于散点确认（发布前一次问清数据修正/通道/署名/授权，全程留痕）；拒绝"好的/继续"等模糊通过。

## Graceful Stop — 停损即沉淀（子机制）

```mermaid
flowchart LR
    A["识别阻塞"] --> B["停止受限操作<br/>（一次合规替换尝试后不再重试）"]
    B --> C["保存合法可恢复状态<br/>（备份/存档/路径记录）"]
    C --> D["记录已完成工作"]
    D --> E["记录阻塞原因与影响"]
    E --> F["请求人工介入<br/>（明确最少操作）"]
    F --> G["获得授权或调整方案"]
    G --> H["恢复执行"]
```

**要点**：一次合规替换尝试（如被拦截删除 → 尝试移动备份）是允许的；**继续重试或换语言/工具绕行是禁止的**。停损产物三件套：阻塞原因（精确到报错）+ 已完成工作清单 + 恢复路径（本人最少操作 + AI 续跑步骤）。

## Practical Example（真实案例，去隐私化表达）

| 事件 | 层级 | 处置 |
|---|---|---|
| Git 初始化残留被安全守卫拦截删除 | L4 | 一次合规替换（整体移动至备份目录，**未删除**）→ 成功；后续尝试删除被拦 → 立即停止并上报 |
| GitHub CLI 未登录 | L4 | 发布暂停，上报阻塞+已完成工作+恢复路径；本人在终端完成设备授权后，AI 从存档点续跑发布 |
| Gitee 缺少 API 令牌 | L3/L4 | 标记"待授权"，**不阻塞**另一平台交付；最小操作清单列明 |
| 公开发布 | L3 | 本人集中确认（授权/账号/署名/范围）后由 AI 代为执行推送 |

## Failure Modes

- **绕过冲动**：AI 的天性是完成任务——必须以显式规则覆盖（"一次替换，再败即停"）
- **确认疲劳**：确认点太多导致机械批准——用集中确认+分级减少频率
- **层级误判**：把 L3 操作当 L1 执行（如直接 Push）——契约中的 Authority 标注+红线清单双保险

## Applicability & Limitations

**适用**：个人/小团队人机协作的任何工程场景。
**不适用/未验证**：大规模企业多角色审批流程（如实标注）；模型不解决组织级权限体系设计。
**诚实记录**：停止纪律是教训后固化的（首轮曾三次重试才停止）——机制本身来自失败。

## Related Methods

Task Contract（Authority 标注段）、Four-State Completion（Blocked 状态定义）、Evidence-Driven（停损记录作为 E6 证据）。

## Evidence & Practice Status

停损三例+发布授权全链有执行与结果证据（E6/E5/E7）；"停损即沉淀"命名与本模型框架为 V1.0 新增归纳 [新增建议]。Maturity: 实例 M1 / 框架表述 M5。

## English Summary

Classify every Human × AI operation into four authority levels: L1 autonomous (reversible, non-external, no credentials), L2 confirm-first, L3 human-only (irreversible, external, credential-dependent), L4 stop-and-escalate. A graceful-stop routine converts each blockage into a recoverable archive: stop after one compliant alternative attempt, record completed work + blocker + recovery path, then resume after proper authorization. This is a collaboration governance framework, not an OS permission mechanism — platform and legal constraints always take precedence. The stop discipline itself was learned from failure: the first occurrence required three blocked attempts before stopping.
