# BiliNote Web 前端

[项目首页](../README.md) · [启动后端](../docs/getting-started.md) · [接口与数据](../docs/development.md)

Web 界面使用 React 19、TypeScript、Vite 和 Tailwind CSS v4。同一份界面也用于 Tauri 桌面端。

## 本地开发

准备 Node.js 22 和 pnpm 9。后端启动后，在仓库根目录另开终端执行以下命令。

```bash
cd BillNote_frontend
pnpm install
pnpm dev
```

打开 [http://localhost:3015](http://localhost:3015)。Vite 开发模式支持热更新。修改代理配置或环境变量后需要重启 Vite。

## 端口与请求路径

[Vite 配置](vite.config.ts) 从仓库根目录读取开发端口和代理目标。客户端的 [Axios 实例](src/utils/request.ts) 默认使用 `/api`，服务层调用时只写 `/generate_note` 等相对路径。

| 配置 | 作用 |
| --- | --- |
| `VITE_FRONTEND_PORT` | Vite 端口，默认 3015 |
| `VITE_API_BACKEND_URL` | 开发代理目标，默认 `http://127.0.0.1:8483`。`/api` 和 `/static` 都转发到这里。 |
| `VITE_API_BASE_URL` | 浏览器端 Axios 的请求前缀。使用同源代理时保留 `/api` 或使用默认值。 |

例如，后端改为 9000 端口时，在根目录 `.env` 中同步配置 `BACKEND_PORT=9000` 和 `VITE_API_BACKEND_URL=http://127.0.0.1:9000`，然后重启两个进程。打开 [代理检查接口](http://localhost:3015/api/sys_check) 确认 JSON 中的 `code` 为 0。

## 改动入口

| 需求 | 源码 |
| --- | --- |
| 视频输入、生成表单与笔记预览 | [HomePage](src/pages/HomePage/) |
| 模型、转写、下载和监控设置 | [SettingPage](src/pages/SettingPage/) |
| 任务轮询与本地记录 | [useTaskPolling](src/hooks/useTaskPolling.ts) · [taskStore](src/store/taskStore/) |
| 跨设备同步 | [syncStore](src/store/syncStore/) · [同步接口](src/services/sync.ts) |
| 移动端布局 | [useIsMobile](src/hooks/useIsMobile.ts)，同时检查组件中的移动端渲染分支 |
| 通用组件和样式 | [UI 组件](src/components/ui/) · [全局样式](src/index.css) |

路径别名 `@` 指向 `src/`。Tailwind v4 通过 Vite 插件加载。

## 检查与构建

在 `BillNote_frontend/` 目录运行以下命令。

```bash
pnpm lint
pnpm exec tsc --noEmit -p tsconfig.app.json
pnpm build
```

`pnpm build` 将 Web 产物写入 `dist/`。`pnpm preview` 用于检查构建产物，开发代理仅配置在 Vite 的 `server` 下。联调后端时使用 `pnpm dev` 或完整的 Compose 环境。
