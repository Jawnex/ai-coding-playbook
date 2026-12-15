# T05 Example — 已脱敏真实实践示例（节选重整） | Desensitized Real-practice Example

> 来源：HomeFlow AI v0.1.0 真实发布过程（2026-12-15），节选重整。全部结论可对照[公开仓库](https://github.com/Jawnex/homeflow-ai)与 [Release](https://github.com/Jawnex/homeflow-ai/releases/tag/v0.1.0) 验证。

## Release Scope | 发布范围

- 内容：HomeFlow AI v0.1.0（首个公开工程版本）
- 包含：源码 + 95 测试 + 离线演示 + 双语文档；不包含：内部审计与建设报告

## A. Authority ✅

- 发布授权：本人经集中决策确认（仓库/署名/可见性/数据修正四项逐项批准）
- 归属：个人原创 + MIT；无第三方素材
- 许可证：MIT（含第三方不覆盖声明）

## B. Security ✅

- 敏感扫描：密钥/内网 IP/绝对路径/凭证全仓零命中（工作区 + 暂存区 + 提交历史）
- `.env` 未入库（历史检索确认）

## C. Content ✅

- README 启动命令与实测一致；防滑标准术语经检索核验修正（ASTM C1028 撤回事实）
- 功能边界声明：模拟数据/未实现清单显式披露

## D. Runnable ✅

- 依赖检查：pip check 通过
- 测试：95 passed（Python 3.13.12：2.22s；Python 3.14：2.78s——双版本实测）
- 干净环境：临时目录全新 clone + venv 复现通过

## E. Publish ✅

- 仓库：gh CLI 创建 Public（创建前同名仓库检查：不存在）
- 推送：main + v0.1.0（普通推送）；Tag 指向最终提交
- Release：Notes 与工程事实一致，无虚构能力声明

## F. Post-release Verification

| 目标环境 | 验证项 | 结果 | 状态 |
|---|---|---|---|
| GitHub | 匿名访问（repo 页/Release 页/raw README/clone probe） | 全部 HTTP 200 | **Delivered** |
| GitHub | 匿名 clone → 独立 venv → 95 passed in 3.92s → 演示 exit 0 | 全部通过 | （同上佐证） |
| Gitee 镜像 | 平台凭证为密码非 API token，建仓 API 不可用 | 未推送 | **Pending（待授权）** |

## Rollback Plan

单提交历史 + 未广泛分发：出错可删除仓库重建重推（无历史改写需求）。

## Known Limitations

1. GitHub License 自动识别为 NOASSERTION（LICENSE 含附加第三方声明段）——正文 MIT 完整，如实记录
2. Python 3.10–3.12 为声明兼容目标，未实测

## Final Status

| 状态 | 判定 |
|---|---|
| GitHub | **Delivered**（F 组验证通过） |
| Gitee | **Pending**（待平台授权，不阻塞 GitHub 交付） |
| **整体** | **部分交付**——如实呈现，不合并为"已交付" |

> 这个例子展示了本模板的核心价值：**多目标环境独立判定**——"GitHub 完成 + Gitee 待授权"被显式表达为部分交付，而非含糊的"已发布"。
