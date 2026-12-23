# BiliNote · 个人增强版

**手机上粘贴分享文案，电脑上接着读笔记，遇到关键步骤再跳回原片。**

我是 [@yxxy195940](https://github.com/yxxy195940)。我在 [BiliNote](https://github.com/JefferyHcool/BiliNote) 的视频转写、Markdown 笔记和 AI 问答基础上，改进了手机操作、跨设备同步和原片截图。我的改动集中在 [`dev` 分支](https://github.com/yxxy195940/BiliNote/tree/dev)。

**当前浏览的是 `master` 分支。** 下方功能和运行命令对应 `dev`。如需使用当前分支，请查看 [`master` v2.4.0 原版说明](https://github.com/yxxy195940/BiliNote/blob/f5bfb43619d001a0f0fe03b3830068cb719db5e8/README.md)。

[部署与排错](https://github.com/yxxy195940/BiliNote/blob/dev/docs/getting-started.md) · [服务管理](https://github.com/yxxy195940/BiliNote/blob/dev/%E6%9C%8D%E5%8A%A1%E5%90%AF%E5%8A%A8%E4%B8%8E%E5%85%B3%E9%97%AD%E5%91%BD%E4%BB%A4.md) · [开发与 API](https://github.com/yxxy195940/BiliNote/blob/dev/docs/development.md) · [前端](https://github.com/yxxy195940/BiliNote/blob/dev/BillNote_frontend/README.md) · [浏览器扩展](https://github.com/yxxy195940/BiliNote/blob/dev/BillNote_extension/README.md)

## 我做了哪些改进

| 场景 | 使用体验 | 实现 |
| --- | --- | --- |
| 从手机分享视频 | 整段粘贴带标题的分享文案，自动识别平台、提取链接，保留分 P 和起播时间等参数。 | [链接解析](https://github.com/yxxy195940/BiliNote/blob/dev/BillNote_frontend/src/utils/videoUrl.ts) |
| 在小屏幕上看笔记 | 「输入」「历史」「笔记」分成三个页签。切换时保留已填内容，提交后自动打开笔记页。 | [移动布局](https://github.com/yxxy195940/BiliNote/blob/dev/BillNote_frontend/src/layouts/HomeLayout.tsx) |
| 换设备继续读 | 手机和电脑按用户 ID 合并历史。同一视频的不同版本归在一起，重复同步时按版本和内容去重。 | [同步接口](https://github.com/yxxy195940/BiliNote/blob/dev/backend/app/routers/sync.py) |
| 看教程时核对画面 | 模型根据原文选出时间点，FFmpeg 按点截取原片。图片带时间戳，普通文本模型也能生成图文笔记。 | [截图流程](https://github.com/yxxy195940/BiliNote/blob/dev/backend/app/services/note.py) |
| 重新生成旧笔记 | 同步记录缺少原链接时，尝试从视频元数据或平台与视频 ID 恢复地址。无法恢复时可手动补填。 | [链接回填](https://github.com/yxxy195940/BiliNote/blob/dev/BillNote_frontend/src/utils/videoSource.ts) |
| 定位失败原因 | 历史记录展示失败阶段和报错。临时网络中断时继续轮询，避免把还在运行的任务判为失败。 | [任务轮询](https://github.com/yxxy195940/BiliNote/blob/dev/BillNote_frontend/src/hooks/useTaskPolling.ts) |

### 一条手机分享文案会变成什么

以 B 站分 P 链接为例，下面的标题仅用于演示。粘贴整行后，表单会选中哔哩哔哩并填入第二行的地址。

```text
【咖啡拉花入门】https://m.bilibili.com/video/BV1xx411c7mD/?p=2&share_source=copy_web
https://www.bilibili.com/video/BV1xx411c7mD/?p=2
```

### 本地转写性能

我为 faster-whisper 增加了 [NVIDIA 运行库检测和预加载](https://github.com/yxxy195940/BiliNote/blob/dev/backend/app/utils/nvidia_libs.py)。加速库不可用时，转写器可以回退到 CPU。

| 转写环境 | 模型 | 340 秒中文音频的转写耗时 |
| --- | --- | ---: |
| CPU | `small` | 122 秒 |
| RTX 5070 Ti | `small` | 16–18 秒（首次 23.5 秒） |
| RTX 5070 Ti | `large-v3-turbo` | **10.8 秒** |

以上为 2026 年 9 月在 WSL2 上的单机实测，仅统计转写阶段。下载、模型准备和 AI 总结会影响整篇笔记的生成时间。

## 运行个人增强版

安装 Docker 和 Compose v2 后，在 Bash 中执行以下命令。

```bash
git clone --branch dev https://github.com/yxxy195940/BiliNote.git
cd BiliNote
cp -n .env.example .env
docker compose up -d --build
docker compose ps
```

打开 [http://localhost:3015](http://localhost:3015)，在 **设置 → AI 模型设置** 中配置提供商并启用模型，在 **音频转写配置** 中选择引擎。回到首页，粘贴视频链接或上传本地视频，选好风格后点击 **生成笔记**。

> 跨设备同步按用户 ID 归档笔记，未提供身份验证。请在可信网络内使用，并限制后端访问。

[查看跨设备同步、教程截图和原文提取的使用建议](https://github.com/yxxy195940/BiliNote/blob/dev/README.md#使用建议)

## 本地开发进展

以下功能已在本地开发，尚未合入公开的 `dev` 分支。

- **B 站视频总结助手** 支持在评论或转发动态中 @ 账号，也可以私信发送视频链接。助手回复摘要，并把完整笔记存入同步记录。
- **B 站扫码登录** 由后端定期检查登录状态，按需续期。
- **核心导读** 把结论和关键依据放在开头，为正文各节标注原片时间。

## 来源与许可

本项目基于 Jeffery Huang 的 [BiliNote](https://github.com/JefferyHcool/BiliNote)，遵循 [MIT 许可证](LICENSE)。抖音下载功能部分参考 [Douyin_TikTok_Download_API](https://github.com/Evil0ctal/Douyin_TikTok_Download_API)。
