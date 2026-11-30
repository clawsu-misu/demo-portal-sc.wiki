# demo-portal-sc

这是一份按源码写成的中文说明。核对范围是公开仓库 [clawsu-misu/demo-portal-sc](https://github.com/clawsu-misu/demo-portal-sc) 的提交 `3f3f07693744d75e5d57f2132e743286a7ae4d0b`（分支 `main`）。下文路径都相对该提交。

本 Wiki 只描述这份检出里已经存在的前端行为。它不包含 NocoBase 服务端、集合定义或权限策略的实现。计划、README 里和源码不一致的说法，以源码为准，并在 [[已知限制]] 里单独列出。

本次没有执行 `pnpm install`、`pnpm dev`、构建、测试或部署。文档里的命令只来自 `package.json` 的 `scripts` 和对应入口文件，不表示这些命令已经跑通。

## 这是什么

`package.json` 的包名是 `@nocobase/portal-template-default`，`version` 为 `2.0.1`，`displayName` 为 `Default Template`，`nocobase.defaultTemplateVersion` 为 `3.1.1`。应用入口把 Refine 接到 `@nocobase/portal-sdk` 的认证、数据和 ACL 上，业务页面是库存：工作台、商品、分类、供应商、采购订单、出入库、库存预警和盘点。

浏览器标题在 [`index.html`](https://github.com/clawsu-misu/demo-portal-sc/blob/3f3f07693744d75e5d57f2132e743286a7ae4d0b/index.html) 写成 `Stock Count`，描述为 `Stock count and inventory management`。Refine 的 `title.text` 和文档标题应用名在 [`src/App.tsx`](https://github.com/clawsu-misu/demo-portal-sc/blob/3f3f07693744d75e5d57f2132e743286a7ae4d0b/src/App.tsx) 写成 `NocoBase`。

## 页面

- [[项目概览]]
- [[目录与模块]]
- [[本地运行]]
- [[配置]]
- [[路由与页面]]
- [[数据流]]
- [[库存过账与盘点]]
- [[浏览器存储]]
- [[扩展]]
- [[测试与工作流]]
- [[已知限制]]

## 阅读范围

已读并作为结论依据的部分：`package.json`、`pnpm-workspace.yaml`、`pnpm-lock.yaml` 开头、`portal.config.json`、`vite.config.ts`、`vitest.config.ts`、`playwright.config.ts`、`Dockerfile`、`index.html`、`components.json`、`.env.example`、`.env.e2e.example`、`.github/workflows/`、`src/index.tsx`、`src/App.tsx`、`src/routes.tsx`、`src/app/`、`src/providers/`、`src/lib/inventory/`、各业务页的资源名与过账调用，以及 `src/extensions/*/extension.tsx` 的注册方式。

检出中不存在 `sdk/` 和 `registry/`。`@nocobase/portal-sdk` 的函数体不在本仓库，文档只写本仓库的调用点和注释，不推测 SDK 内部实现。
