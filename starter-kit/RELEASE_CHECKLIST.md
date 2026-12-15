# RELEASE_CHECKLIST — 发布检查

> 派生自 [T05 Release Checklist](../templates/release/template.md)（默认单目标环境版；多环境交付用完整版）。

## Release Scope | 发布范围

- 内容与版本：
- 包含 / 不包含：

## Pre-release | 发布前（任一 ❌ 中止）

| 组 | 检查项 | 状态 |
|---|---|---|
| A 授权 | 发布授权已获确认（L3） | ☐ |
| A 授权 | 无未授权第三方资产/资料；许可证就位 | ☐ |
| B 安全 | 敏感信息扫描零命中（密钥/路径/凭证） | ☐ |
| B 安全 | `.env` 等真实配置未入库（含历史） | ☐ |
| C 内容 | README 与工程一致；未实现≠已实现声明在位 | ☐ |
| D 可运行 | 依赖检查 + 全量测试本轮实测通过 | ☐ |
| D 可运行 | 干净环境（新 clone/venv）复现通过 | ☐ |

## Publish | 发布执行

- 目标仓库/地址核对无误：☐
- 推送成功（无 force）：☐
- Tag/Release 指向正确提交：☐

## Post-release | 发布后验证

| 验证项 | 结果 | 状态 |
|---|---|---|
| 匿名访问（未登录）可访问 | | Delivered / Pending / Blocked |
| 匿名 clone → 独立环境 → 测试/运行通过 | | |

## Known Limitations | 已知限制（随发布披露）

## Final Status

- **发布前不得勾选 Delivered**——Delivered 的依据是发布后的实际验证。
