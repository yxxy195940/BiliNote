# 部署与排错

[返回首页](../README.md) · [服务管理](../服务启动与关闭命令.md) · [接口与数据](development.md)

以下命令以 Linux 或 WSL 的 Bash 为例。首次运行请选择一种方式，Compose 和 Vite 默认都会占用 3015 端口。

## 准备源码

```bash
git clone --branch dev https://github.com/yxxy195940/BiliNote.git
cd BiliNote
cp -n .env.example .env
```

已有工作副本时进入仓库根目录即可。保留已有的 `.env`，按需对照 [示例配置](../.env.example) 补充缺少的变量。LLM 提供商、密钥和模型在 Web 设置页配置。

## 方式一 · Docker Compose

从当前分支构建前后端。标准配置使用 [docker-compose.yml](../docker-compose.yml)，由 Nginx 统一提供网页、API 和静态文件。

```bash
docker compose config --quiet
docker compose up -d --build
docker compose ps
```

若宿主机已配置 NVIDIA 容器运行环境，改用 [GPU 配置](../docker-compose.gpu.yml)。后续查看日志、停止、重建时也使用同一个 `-f` 参数。

```bash
docker compose -f docker-compose.gpu.yml config --quiet
docker compose -f docker-compose.gpu.yml up -d --build
docker compose -f docker-compose.gpu.yml ps
```

- 默认入口为 [http://localhost:3015](http://localhost:3015)。要更换宿主机端口，在根目录 `.env` 中修改 `APP_PORT`。容器内后端端口保持 8483，与 [Nginx 转发配置](../nginx/default.conf) 一致。
- 后端挂载宿主机 `./backend` 到容器 `/app`。建议在干净的工作副本中构建，避免把已有配置、凭据或个人笔记打进镜像。
- 上游预构建镜像的代码随上游版本变化。要运行这个分支的修改，请使用上述本地构建命令。

## 方式二 · 从源码开发

准备 Python 3.11 或 3.12、Node.js 22、pnpm 9、FFmpeg 和 ffprobe。先确认终端能找到这些程序。Python 命令以 `python3` 为例，可替换成对应版本的解释器。

**终端一** 从仓库根目录启动后端。已有 `backend/myvenv` 时可跳过创建步骤。

```bash
cd backend
python3 -m venv myvenv
myvenv/bin/python -m pip install -r requirements.txt
ffmpeg -version
ffprobe -version
myvenv/bin/python main.py
```

**终端二** 从仓库根目录启动前端。

```bash
cd BillNote_frontend
pnpm install
pnpm dev
```

打开 Vite 输出的页面地址，默认为 [http://localhost:3015](http://localhost:3015)。后端默认在 8483 端口运行，可访问 [FastAPI 交互文档](http://127.0.0.1:8483/docs)。

## 检查是否可用

从浏览器使用的入口检查代理链路。以下命令使用默认端口。

```bash
curl -fsS http://127.0.0.1:3015/api/sys_check
curl -fsS http://127.0.0.1:3015/api/sys_health
curl -fsS http://127.0.0.1:3015/api/deploy_status
```

| 检查 | 如何判断 |
| --- | --- |
| `sys_check` | 返回 JSON 且 `code` 为 0，说明请求已到达后端。 |
| `sys_health` | `code` 为 0 表示后端能执行 FFmpeg。即使 HTTP 为 200，也应查看业务状态码和 `msg`。 |
| `deploy_status` | 查看设备、转写器和 FFmpeg 状态。需要 GPU 时再检查 CUDA 是否可用。 |

源码模式可把端口换成 8483 直连后端。Compose 默认仅向宿主机发布 Nginx 端口。检查通过后，按[首页步骤](../README.md)生成一篇短视频笔记，确认下载、转写和模型配置。

## 常见问题

| 现象 | 先检查什么 |
| --- | --- |
| 网页能打开，接口返回 404 或 502 | 确认请求路径包含 `/api`。源码模式检查 [Vite 代理](../BillNote_frontend/README.md)，Compose 模式检查 `docker compose ps` 和后端日志。 |
| 模型列表为空 | 在「AI 模型设置」中检查供应商地址、连接测试和已启用的模型。 |
| 首次转写等待时间长 | 无可用字幕时可能需要下载模型。示例配置指定 `medium`，可在「音频转写配置」中先选 `tiny`。界面保存的配置优先于环境变量。 |
| FFmpeg 检查失败 | 在启动后端的同一环境运行 `ffmpeg -version`。可将 `FFMPEG_BIN_PATH` 设置为可执行文件所在目录，重启后端后复查。 |
| 视频无法下载 | 确认链接可访问，账号有观看权限。需要登录时到「下载配置」更新对应平台的 Cookie，再重启后端并新建任务。 |
| 生成完成但没有截图 | 检查是否勾选「原片截图」、原视频能否下载，以及模型是否给出了有效时间点。过于密集或过小的截图会被过滤。 |

排查时可按[服务管理说明](../服务启动与关闭命令.md)查看日志。分享报错前请遮盖 Cookie、令牌、签名链接和个人内容。
