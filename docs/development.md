# 开发与接口

[返回首页](../README.md) · [部署与排错](getting-started.md) · [前端开发](../BillNote_frontend/README.md) · [扩展开发](../BillNote_extension/README.md)

## 一次生成任务经过哪些模块

1. Web 的 [NoteForm](../BillNote_frontend/src/pages/HomePage/components/NoteForm.tsx) 或[浏览器扩展](../BillNote_extension/src/logic/api.ts) 提交任务。[生成路由](../backend/app/routers/note.py) 分配 `task_id`、写入 `PENDING`，再启动后台任务。
2. [任务执行器](../backend/app/services/task_serial_executor.py) 使用进程内线程池，`TASK_MAX_WORKERS` 默认值为 3。重启进程会中断运行中的任务，队列不会自动恢复。
3. [NoteGenerator](../backend/app/services/note.py) 先检查转写缓存，再尝试平台字幕。缺少字幕时，由[下载器](../backend/app/downloaders/)获取音频，交给[转写引擎](../backend/app/transcriber/)处理。扩展预取的字幕也可以复用。
4. [GPT 模块](../backend/app/gpt/) 按风格和格式组织提示词，对长文本分块、归并。开启截图时，模型给出时间点，后端解析标记后调用 FFmpeg 截帧。默认跳过前 8 秒，间隔至少 20 秒，最多保留 20 张，过滤小于 10 KiB 的文件。
5. Web [默认每 3 秒查询一次](../BillNote_frontend/src/hooks/useTaskPolling.ts)任务状态。成功后显示 Markdown 和思维导图。[问答服务](../backend/app/services/chat_service.py)可检索转写原文和视频元数据。

## 用 API 提交任务

源码模式的接口定义见 [FastAPI 文档](http://127.0.0.1:8483/docs)。Compose 和 Vite 默认都能通过 `http://127.0.0.1:3015/api` 访问业务接口。下表路径相对于 `/api`。

| 方法与路径 | 用途 |
| --- | --- |
| `GET /sys_check`、`GET /sys_health`、`GET /deploy_status` | 检查接口连通性、FFmpeg 和部署状态 |
| `POST /upload` | 上传本地文件，返回 `data.url` |
| `POST /generate_note` | 提交视频，返回 `data.task_id` |
| `POST /generate_text_note` | 直接提交 `text_content` 和模型信息 |
| `GET /task_status/{task_id}` | 查看任务进度、结果或失败原因 |
| `POST /chat/index`、`POST /chat/ask` | 创建问答索引、提问 |
| `POST /sync/upload`、`POST /sync/pull` | 上传和拉取同一用户 ID 下的笔记版本 |

下面的 Bash 示例只提取原文。把 `video_url` 换成可访问的 B 站视频地址。`transcript_only` 会跳过大模型总结，当前请求结构仍要求提供 `model_name` 和 `provider_id` 两个字符串字段。没有字幕时仍可能调用配置的转写服务。

```bash
api=http://127.0.0.1:3015/api
curl -fsS "$api/generate_note" \
  -H 'Content-Type: application/json' \
  -d '{
    "platform": "bilibili",
    "video_url": "https://www.bilibili.com/video/替换为视频BV号",
    "quality": "medium",
    "model_name": "",
    "provider_id": "",
    "transcript_only": true
  }'
```

将返回的 `data.task_id` 填入下一条命令。在同一终端中执行，可重复查询。

```bash
task_id='替换为任务ID'
curl -fsS "$api/task_status/$task_id"
```

业务响应通常包含 `code`、`msg` 和 `data`。提交成功只说明任务已受理。轮询时检查 `data.status`，`SUCCESS` 时读取 `data.result`，`FAILED` 时查看 `msg` 和 `data.phase_desc`。如需总结，将 `transcript_only` 改为 `false`，填写已配置的模型名与提供商 ID，并指定风格和格式，例如 `"style": "minimal"`、`"format": ["toc", "link"]`。

## 数据与备份

以下路径以从 `backend/` 启动且使用默认配置为准。Compose 也会把该目录挂载到后端容器。相对路径取决于后端的工作目录。

| 位置 | 内容 |
| --- | --- |
| 浏览器 IndexedDB | Web 任务记录与版本。更换浏览器、域名或端口后，本地记录可能不可见。 |
| `backend/bili_note.db` | SQLite 数据库，含模型、提供商、视频任务和同步笔记。可用 `DATABASE_URL` 更改。 |
| `backend/config/` | 下载配置、平台 Cookie 和转写设置 |
| `backend/note_results/` | 任务状态、转写缓存和结果文件。可用 `NOTE_OUTPUT_DIR` 更改。 |
| `backend/uploads/`、`backend/data/`、`backend/static/` | 上传文件、下载素材、封面和截图 |
| `backend/vector_db/`、`backend/models/` | 问答索引和本地模型 |

[同步接口](../backend/app/routers/sync.py)按用户 ID、平台和视频 ID 合并版本。删除同步笔记还可能清理结果文件、素材和截图。迁移前先确认本地笔记已同步或导出，停止写入后再备份数据库和相关文件。配置与数据库可能含明文凭据，请勿随代码提交。

## 离线检查

从仓库根目录执行以下两组单元测试，检查长文本分块和截图时间标记解析。

```bash
cd backend
myvenv/bin/python -m unittest tests.test_request_chunker tests.test_screenshot_marker
```

涉及生成流程时，再用一段有权处理的短视频核对任务状态、正文和原片时间。调用外部转写或总结服务可能产生费用。
