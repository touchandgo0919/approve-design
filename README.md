# 通用审批流

独立的轻量级审批模块：可视化申请表单与节点表单、用户和角色目录、模板发起权限、行政/人事/财务/项目分类审批列表、数字阈值与多选条件、线性节点条件跳过、发起时快照、或签/会签，以及无需登录的手机快捷审批页。审批流不依赖钉钉、企业微信等第三方 IM，钉钉网页登录为可选接入。

本仓库通过 Git submodule 组合两个独立项目：

**交接入口：**[技术与使用交接 HTML](docs/handoff.html)。可直接在浏览器打开，包含管理端操作、权限边界、完整部署顺序、钉钉配置和验收清单。

Oracle AMD-2 上的独立测试部署使用 `https://approve.zhaojianing.com`。`/approval/list` 是分类审批列表；管理员可在 `/admin/templates`、`/admin/users`、`/admin/roles` 配置表单、流程和审批人目录。从“发起审批”页面填写、预览和提交，再在实例时间轴复制审批链接；[部署说明](https://github.com/touchandgo0919/approve-backend/blob/main/deploy/README.md)记录服务器目录、证书和回滚方式。
可选钉钉网页登录使用独立 HTML 跳转页和回调页。钉钉应用配置、用户绑定与安全流程见[后端说明](https://github.com/touchandgo0919/approve-backend#钉钉网页登录)。

| 目录 | 仓库 | 内容 |
| --- | --- | --- |
| `approve-backend` | [approve-backend](https://github.com/touchandgo0919/approve-backend) | Go API、PostgreSQL 迁移、状态机与测试 |
| `approve-frontend` | [approve-frontend](https://github.com/touchandgo0919/approve-frontend) | Vue 3、Element Plus、Vite 页面与组件 |

## 获取代码

```sh
git clone --recurse-submodules https://github.com/touchandgo0919/approve-design.git
cd approve-design
```

已有父仓库检出可运行 `git submodule update --init --recursive`。两个子仓库各自提交和发布；更新父仓库中的 submodule 指针后，其他人才能获取新版本。

## 本地运行

1. 在 PostgreSQL 数据库依次执行 [`001_approval.sql`](https://github.com/touchandgo0919/approve-backend/blob/main/migrations/001_approval.sql)、[`002_form_design.sql`](https://github.com/touchandgo0919/approve-backend/blob/main/migrations/002_form_design.sql)、[`003_directory_and_node_forms.sql`](https://github.com/touchandgo0919/approve-backend/blob/main/migrations/003_directory_and_node_forms.sql)、[`004_dingtalk_identity.sql`](https://github.com/touchandgo0919/approve-backend/blob/main/migrations/004_dingtalk_identity.sql) 和 [`005_template_permissions.sql`](https://github.com/touchandgo0919/approve-backend/blob/main/migrations/005_template_permissions.sql)。
2. 设置 `DATABASE_URL`、长度至少 32 字节的 `APP_AUTH_SECRET`，以及前端的 `PUBLIC_BASE_URL`，然后运行 `cd approve-backend && go run ./cmd/server`。
3. 另开终端运行 `cd approve-frontend && npm ci && npm run dev`，打开 `http://localhost:5173`。开发服务器将 `/api` 转发到 `http://localhost:8080`。

生产环境需使用 HTTPS，并在同一站点提供前端及 `/api/approval/*`；前端路由 `/approve/quick/*` 要回退到 `index.html`。快捷链接相当于一次性审批凭证，不应出现在日志、外部分析工具或第三方资源的 Referer 中。

## 接入业务系统

1. 在管理端维护用户、角色与成员关系，再配置模板的分类、申请表单、节点审批人和节点表单。角色审批人优先从数据库目录解析；`APP_ROLES_JSON` 可作为未入库角色的兼容映射。`APP_FIELDS_JSON`、`FieldRegistry` 只用于未配置自定义表单的旧模板。
2. 将主系统登录态接入 `Authenticator`。示例服务支持主系统签发的 HS256 JWT；审批人使用快捷链接时无需登录。模板管理仅管理员可操作。
3. 业务单据提交前调用 `POST /api/approval/preview`，提交后调用 `POST /api/approval/start`。传入模板 ID、业务类型、业务 ID、标题和可供审批人查看的表单数据。分类、实际节点、审批人、申请表单与节点表单结构会在发起时固化。节点表单由审批人在同意时填写，记录在待办的 `action_data`。
4. 将 [`ApprovalTimeline.vue`](https://github.com/touchandgo0919/approve-frontend/blob/main/src/components/ApprovalTimeline.vue) 嵌入业务详情页，传入实例 ID、当前用户 ID 和可选发起人姓名。发起人可一键刷新并复制审批链接。
5. 实现 `ApprovalCallback.OnStatusChange(ctx, tx, instance)`，在同一数据库事务内更新业务单据状态。`Notifier.Pending` 可扩展邮件或 Webhook；如需可靠送达，应接入持久化 outbox。

接口、环境变量、状态机和示例请求详见[后端文档](https://github.com/touchandgo0919/approve-backend#readme)；页面路由及嵌入方式详见[前端文档](https://github.com/touchandgo0919/approve-frontend#readme)。

## 验证

```sh
cd approve-backend && go test ./... && go vet ./...
cd approve-frontend && npm ci && npm run build
```

提供 `TEST_DATABASE_URL` 后，后端集成测试还会在独立 schema 中执行迁移并验证完整审批流。
