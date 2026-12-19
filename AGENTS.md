# 阮喵喵 10wms

本仓用 pnpm workspace 和 Turbo 将原 WMS 后台迁移到 Vue 3、Element Plus 和 Pure-Admin。Node.js 要求 `>=24.24.0`，pnpm 版本以根 [package.json](package.json) 的 `packageManager` 为准。

- [main](main/) 是主项目和迁移目标，基于 Pure-Admin。`本项目` 在迁移语境中也指主项目。
- [origin](origin/) 是原项目或旧项目，用于核对原 WMS 行为。`origin/` 表示目录，Git 的 `origin` 表示远端。
- [examples](examples/) 存放框架参考示例。业务页面由 `origin/` 迁到 `main/`，框架示例留在各自目录。

## 常用命令

- 根目录安装 `pnpm install`，构建主项目和旧项目 `pnpm build`，测试 `pnpm test` 启动 Vitest UI（端口 4000），格式化 `pnpm format`（先 `rumdl` MD089，再 Oxfmt）。保存时由工作区 Oxc 格式化，Markdown 另由 rumdl 补中英文和数字间距。
- 主项目用 `pnpm -C main serve` 开发，`pnpm -C main build` 构建，`pnpm -C main lint` 检查并修复，`pnpm -C main typecheck` 检查类型。
- 原项目用 `pnpm -C origin dev` 开发，`pnpm -C origin build` 构建，`pnpm -C origin test` 测试。根目录 `pnpm build:docs` 构建原项目文档。
- `pnpm deploy-vercel` 有云端副作用，执行前须有本次目标和部署操作的授权。

## 路由与侧边栏

- [business](main/src/router/modules/business/) 放迁移后的 WMS 业务路由，默认侧边栏为 `wmsBusinessPage`。
- [pure-admin](main/src/router/modules/pure-admin/) 放框架功能和示例路由，默认侧边栏为 `pureAdminExamplePage`。特殊路由 `remaining.ts` 单独加载，不参与菜单。
- 新路由按来源放上述目录，文件名用 kebab-case。[路由入口](main/src/router/index.ts) 自动加载，无需手工引入，也不要在 `modules/` 根目录建路由文件。
- 业务路由设置 `meta.title`、`icon`、`rank` 等字段，标题参照现有路由用 `$t`。新增业务模块时同步更新相关文档。可参考 [人员配置路由](main/src/router/modules/business/personnel.ts)。
- [RouteConfigsTable](main/types/router.d.ts) 为全局类型，直接使用。显式 `meta.sidebarType` 优先于目录默认值。切换侧边栏用 [useSidebarType](main/src/composables/use-sidebar-type/index.md) 的 `switchSidebarType`。

## 规范和报告

- Kiro 的 `.kiro/specs/<任务名>/` 只放 `requirements.md`、`design.md`、`tasks.md`。
- 所有报告存 [main/src/docs/reports](main/src/docs/reports/)。受命编写时用 `YYYY-MM-DD-英文短横线名.md`，中文标题含日期，开头记 Agent 与模型，日志代码块标记 `log`。
- [OpenSpec](openspec/) 更新规范后执行 `openspec validate <任务名> --strict`，实施中同步维护对应的 `tasks.md`。恢复会话时复读对应规范和任务记录。
