# BiliNote 浏览器扩展

[项目首页](../README.md) · [启动后端](../docs/getting-started.md) · [接口与数据](../docs/development.md)

扩展使用 Vue 3、Vite 和 Manifest V3，可在哔哩哔哩、YouTube、抖音和快手的视频页提交笔记任务。生成、转写和问答由 BiliNote 后端处理。

## 在 Chrome 或 Edge 中加载

1. 启动 BiliNote 后端。使用 Node.js 20 或更高版本和 pnpm 9，在仓库根目录执行以下命令。

   ```bash
   cd BillNote_extension
   pnpm install
   pnpm build
   ```

2. 打开 `chrome://extensions/` 或 `edge://extensions/`，启用开发者模式，点击「加载已解压的扩展程序」，选择 `BillNote_extension/extension/`。
3. 打开扩展设置，在「通用」中填写后端地址。源码模式默认填 `http://localhost:8483`，Compose 默认填 `http://localhost:3015`。地址末尾无需加 `/api`。
4. 在「模型供应商」中配置模型，回到「通用」选择默认供应商和模型。可在「音频转写配置」「下载配置」与「部署监控」中检查后端状态。

## 提交和查看笔记

- 在视频页点击工具栏图标，确认当前链接和笔记选项后提交。也可以使用页面悬浮按钮或右键菜单「用 BiliNote 总结此视频」。
- 在支持侧边栏的浏览器中，可边看视频边读 Markdown、查看思维导图或使用 AI 问答。弹窗支持复制和下载 Markdown。
- 扩展本地保存设置与最近 30 个任务。B 站视频可尝试从当前浏览器获取字幕，成功后随任务提交。

[扩展清单](src/manifest.ts)申请了标签页、站点访问和 Cookie 等权限。请确认后端地址属于可信服务，再使用「下载配置」中的 Cookie 同步。同步会将登录凭据发送给该后端。

## 开发与打包

在 `BillNote_extension/` 目录按需运行以下命令。

| 命令 | 作用 |
| --- | --- |
| `pnpm dev` | 启动 Chromium 开发构建，保持终端运行 |
| `pnpm dev-firefox` | 使用 Firefox 开发配置 |
| `pnpm typecheck` | 运行 TypeScript 检查 |
| `pnpm build` | 构建到 `extension/`，完成后在扩展管理页重新加载 |
| `pnpm pack:zip` | 将已构建的扩展打包为 `extension.zip` |

[弹窗](src/popup/)和[侧边栏](src/sidepanel/)负责交互。[后台脚本](src/background/main.ts)处理右键菜单等事件。[API 客户端](src/logic/api.ts)负责请求后端，[本地存储](src/logic/storage.ts)管理设置与任务记录。

项目骨架基于 [vitesse-webext](https://github.com/antfu-collective/vitesse-webext)。
