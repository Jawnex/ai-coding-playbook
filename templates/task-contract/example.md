# T03 Example — 教学示例 | Teaching Example

> **标注：教学示例**（为演示模板用法构造，不对应真实项目；但结构与真实任务书一致）。

---

## 示例 1｜Lite：修复文档链接失效

### Goal
README 中 3 处指向已改名文件的相对链接失效。

### Scope
- 允许修改：`README.md`、`docs/setup.md`
- 禁止触碰：`src/` 全部源码

### Constraints
遵循 AGENTS.md；不改动链接以外的内容。

### Acceptance Criteria
全仓相对链接检查脚本通过（0 断链）；预览渲染正常。

---

## 示例 2｜Standard：新增导出 CSV 功能

### Background
用户需要将列表数据导出为 CSV（见 PROJECT_CONTEXT.md §Confirmed Decisions D-03）。

### Goal
列表页新增"导出 CSV"按钮，生成与当前筛选一致的文件。

### Inputs
| 资料 | 位置 |
|---|---|
| 列表数据接口 | `src/api/list.ts` |
| CSV 编码要求 | `docs/conventions.md` §文件编码 |

### Scope
- 允许修改：`src/components/List.vue`、`src/utils/`（新增 csv.ts）
- 非建设范围：不做 Excel 格式、不做服务端导出、不做权限校验变更

### Execution Steps
1. 实现 `utils/csv.ts`（UTF-8 BOM，转义逗号/引号/换行）
2. List.vue 接入按钮与当前筛选参数
3. 补充 csv.ts 单元测试

### Acceptance Criteria
| # | 标准 | 验证方式 |
|---|---|---|
| AC-1 | 含逗号/引号/换行的字段正确转义 | 单元测试 |
| AC-2 | 导出内容与当前筛选一致 | 手动核对 3 种筛选组合 |
| AC-3 | 既有 42 项测试不回归 | `npm test` 全绿 |

### Authority
- L1：全部编码与测试
- L2：无（不新增依赖）

### Stop Conditions
需要新增第三方依赖时停止并确认。

---

## 示例 3｜Advanced（节选）：开源仓库首次公开发布

（完整 12 段任务书见各节模板；此处节选 Advanced 特有段）

### 05 Pre-flight Checks
- Git 工作区干净，HEAD 为验收通过的提交
- 敏感信息扫描零命中（密钥/绝对路径/内网地址）
- 测试在独立新环境复跑通过

### 06 Phased Tasks
| 阶段 | 内容 | 门禁 |
|---|---|---|
| Phase 1 | 发布材料定稿（README/Release Notes） | 与工程事实一致，无夸大表述 |
| Phase 2 | 创建远程仓库并推送 | 匿名访问验证 200 |

### 10 Red Lines
不虚构测试结果与功能状态；不提交内部资料；不执行强制推送；未获明确授权不创建远程仓库。

### 11 Human Gates
- **创建远程仓库与首次推送：L3，需本人明确授权**
- 发布后删除或改写历史：禁止

### 12 Final Report
四态逐项声明 + 披露条款（如：某目标环境待授权，明确标记 Pending 而非 Delivered）。

### Multi-target Delivery
| 目标 | 判定 | 状态 |
|---|---|---|
| GitHub | 匿名克隆独立环境测试通过 | Delivered |
| Gitee 镜像 | 待平台授权 | Pending |
