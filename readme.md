# Grok2API

<<<<<<< HEAD
本项目为对 [chenyme/grok2api](https://github.com/chenyme/grok2api) 的二次修改与增强。

**中文** | [English](docs/README.en.md)
=======
**中文** | [English](docs/README.en.md) | [文档](https://blog.cheny.me/blog/posts/grok2api)
>>>>>>> upstream/main

> [!NOTE]
> 本项目仅供学习与研究，使用者必须在遵循 Grok 的 **使用条款** 以及 **法律法规** 的情况下使用，不得用于非法用途。

> [!NOTE]
> 开源项目欢迎大家支持二开和PR，但请保留原作者标识和前端标识，尊重他人劳动成果～！

<<<<<<< HEAD
<img width="1941" height="1403" alt="screenshot" src="docs/assets/screenshot-2026-02-05-064737.png" />

<br>

## Cloudflare Workers / Pages（Fork 增强）

本仓库额外提供 Cloudflare Workers / Pages（TypeScript，D1 + KV）版本，适合在 Cloudflare 上运行与代理出站。

- 部署与配置说明：`README.cloudflare.md`
- 一键部署工作流：`.github/workflows/cloudflare-workers.yml`
  - 一键部署前置条件：仓库需配置 `CLOUDFLARE_API_TOKEN` 与 `CLOUDFLARE_ACCOUNT_ID`。

## 使用说明
=======
基于 **FastAPI** 重构的 Grok2API，全面适配最新 Web 调用格式，支持流/非流式对话、工具调用、图像生成/编辑、视频生成/超分（文生视频 / 图生视频）、深度思考，号池并发与自动负载均衡一体化。

<img width="4800" height="4200" alt="image" src="https://github.com/user-attachments/assets/a6669674-8afe-4ae5-bf81-a2ec1f864233" />

<br>

## 快速开始
> [文档](https://blog.cheny.me/blog/posts/grok2api)
>>>>>>> upstream/main

### 本地开发

```bash
uv sync

<<<<<<< HEAD
uv run main.py

# （可选）启动后自检
python scripts/smoke_test.py --base-url http://127.0.0.1:8000
=======
uv run granian --interface asgi --host 0.0.0.0 --port 8000 --workers 1 main:app
>>>>>>> upstream/main
```

### Docker Compose

<<<<<<< HEAD
```
git clone https://github.com/TQZHR/grok2api.git

# 进入项目目录
cd grok2api

# 直接拉取镜像启动（默认）
=======
```bash
git clone https://github.com/chenyme/grok2api

cd grok2api

>>>>>>> upstream/main
docker compose up -d

# 更新到最新镜像
docker compose pull
docker compose up -d

# 从当前仓库源码构建并启动（可选）
docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build

# （可选）启动后自检
python scripts/smoke_test.py --base-url http://127.0.0.1:8000
```

<<<<<<< HEAD
### 仓库级部署自检

在执行一键部署前，建议先在仓库根目录运行：

```bash
uv run pytest -q
npm run typecheck
python scripts/check_model_catalog_sync.py
npx wrangler deploy --dry-run --config wrangler.toml
docker compose -f docker-compose.yml config
docker compose -f docker-compose.yml -f docker-compose.build.yml config
```

> 如果拉取镜像时报 `denied`：说明 GHCR 镜像不可匿名拉取（未公开或需要登录）。你可以先执行 `docker login ghcr.io`，或在 `.env` 里设置 `GROK2API_IMAGE` 指向你自己的公开镜像；也可以用上面的 `--build` 从源码构建运行。

> 可选：复制 `.env.example` 为 `.env`，可配置端口/日志/存储等；并可通过 `COMPOSE_PROFILES` 一键启用 `redis/pgsql/mysql`（见 `.env.example` 内示例）。

> 部署一致性说明：本地（FastAPI）/ Docker / Cloudflare Workers 共用同一套管理功能语义（Token 筛选、API Key 管理、后台管理接口语义一致）。
> 上游关键同步（2026-02-20）：已同步聊天页“重试上一条回答”与“图片加载失败点击重试”，三部署下行为一致。
> Cloudflare 可通过 `.github/workflows/cloudflare-workers.yml` 一键部署（需先配置上述两个 Secrets），Docker 仍保持 `docker compose up -d` 一键启动。

### 管理面板

访问地址：`http://<host>:8000/login`

默认账号密码：`admin` / `admin`（对应配置项 `app.admin_username` / `app.app_key`，建议上线后修改）。

常用页面：
- `http://<host>:8000/admin/token`：Token 管理（导入/导出/批量操作/自动注册）
- `http://<host>:8000/admin/keys`：API Key 管理（统计/筛选/新增/编辑/删除）
- `http://<host>:8000/admin/datacenter`：数据中心（常用指标 + 日志查看）
- `http://<host>:8000/admin/config`：配置管理（含自动注册所需配置）
- `http://<host>:8000/admin/cache`：缓存管理（本地缓存 + 在线资产）

### 手机端适配（全站）

- 已覆盖页面：`/login`、`/admin/token`、`/admin/keys`、`/admin/cache`、`/admin/config`、`/admin/datacenter`、`/chat`、`/admin/chat`。
- 后台顶部导航在手机端改为抽屉菜单（支持：打开/关闭、点击遮罩关闭、点击菜单项后自动收起、`Esc` 关闭）。
- 表格在手机端保持“横向滚动优先”，不压缩列结构（Token/API Key/缓存表格行为一致）。
- Toast 在窄屏改为左右边距自适应，不再固定最小宽度导致溢出。
- 底部批量操作条（Token/缓存）在手机端改为全宽底部卡片样式，减少遮挡主操作。
- 三部署一致性：上述适配使用同一套静态资源，在本地 FastAPI / Docker / Cloudflare Workers 下行为一致。

### Token 管理增强（筛选 + 状态判定）

- 支持类型筛选：`sso`、`supersso`（可组合）。
- 支持状态筛选：`活跃`、`失效`、`额度用尽`（可组合，按并集语义）。
- 提供“结果计数”和“清空筛选”。
- 筛选后勾选/全选/批量刷新/批量删除均基于 Token 唯一值，避免过滤后行索引错位导致误操作。
- 状态判定规则：
  - `失效`：`status` 为 `invalid/expired/disabled`
  - `额度用尽`：`status = cooling`，或（`quota_known = true` 且 `quota <= 0`），或（super 且 `heavy_quota_known = true` 且 `heavy_quota <= 0`）
  - `活跃`：非失效且非额度用尽
- 类型映射规则：`ssoBasic -> sso`，`ssoSuper -> supersso`（接口字段 `token_type` 为 `sso` / `ssoSuper`）。

### API Key 管理增强

- 页面新增统计卡片：总数、启用、禁用、今日额度用尽。
- 工具栏支持：名称/Key 搜索、状态筛选（全部/启用/禁用/额度用尽）、重置筛选。
- 新增 API Key 弹窗增强：
  - 居中悬浮弹窗（遮罩层 + 缩放入场动画）
  - 支持点击遮罩关闭、`Esc` 关闭
  - 移动端弹窗内容可滚动且网格布局自适应
  - 自动生成 Key
  - 额度预设（推荐/不限）
  - 提交中禁用按钮，防止重复提交
  - 创建成功后支持一键复制 Key
- 错误提示优化：前端优先展示后端 `detail/error/message`，避免“创建失败/更新失败”无上下文。
- 更新不存在的 Key 会返回 `404`（FastAPI 与 Workers 一致）。

### 自动注册（Token 管理 -> 添加 -> 自动注册）

支持两种方式：
- 直接添加 Token（手动/批量导入）
- 自动注册并自动写入 Token 池

自动注册特性：
- 可设置注册数量（不填默认 `100`）
- 可设置并发（默认 `10`）
- 注册前会自动启动本地 Turnstile Solver（默认 5 线程），注册结束后自动关闭
- 注册成功后会自动执行：同意用户协议（TOS）+ 设置年龄 + 开启 NSFW
  - 若 TOS / 年龄 / NSFW 任一步骤失败，会判定该次注册失败并在前端显示错误原因

自动注册前置配置（在「配置管理」-> `register.*`）：
- `register.worker_domain` / `register.email_domain` / `register.admin_password`：临时邮箱 Worker 配置
- `register.solver_url` / `register.solver_browser_type` / `register.solver_threads`：本地 Turnstile Solver 配置
- 可选：`register.yescaptcha_key`（配置后优先走 YesCaptcha，无需本地 solver）

升级兼容：
- 本地部署升级后会自动对「旧 Token」做一次 TOS + 设置年龄 + NSFW（并发 10，best-effort，仅执行一次，避免重复刷）。
=======
> Docker Compose 端口变量：
>
> - `SERVER_PORT`：容器内应用监听端口
> - `HOST_PORT`：宿主机映射端口（仅 Docker Compose 使用）
>
> 小贴士：端口映射规则是 `HOST_PORT:SERVER_PORT`，你访问的是 `HOST_PORT`，容器内服务实际监听的是 `SERVER_PORT`。
>
> 示例：`HOST_PORT=9000 SERVER_PORT=8011 docker compose up -d`，访问 `http://localhost:9000`。

### Vercel 部署
>>>>>>> upstream/main

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/chenyme/grok2api&env=LOG_LEVEL,LOG_FILE_ENABLED,DATA_DIR,SERVER_STORAGE_TYPE,SERVER_STORAGE_URL&envDefaults=%7B%22DATA_DIR%22%3A%22/tmp/data%22%2C%22LOG_FILE_ENABLED%22%3A%22false%22%2C%22LOG_LEVEL%22%3A%22INFO%22%2C%22SERVER_STORAGE_TYPE%22%3A%22local%22%2C%22SERVER_STORAGE_URL%22%3A%22%22%7D)

> 请务必设置 `DATA_DIR=/tmp/data` 并关闭文件日志 `LOG_FILE_ENABLED=false`。
>
> 持久化请使用 MySQL / Redis / PostgreSQL，并设置：`SERVER_STORAGE_TYPE` 与 `SERVER_STORAGE_URL`。

### Render 部署

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/chenyme/grok2api)

> Render 免费实例 15 分钟无访问会休眠；重启/重新部署会丢失数据。
>
> 持久化请使用 MySQL / Redis / PostgreSQL，并设置：`SERVER_STORAGE_TYPE` 与 `SERVER_STORAGE_URL`。

<br>

## 管理面板

- 访问地址：`http://<host>:<port>/admin`（本地运行使用 `SERVER_PORT`，Docker Compose 使用 `HOST_PORT`，默认均为 `8000`）
- 默认密码：`grok2api`（配置项 `app.app_key`，建议修改）

**功能说明**：

- **Token 管理**：导入/添加/删除 Token，查看状态和配额
- **状态筛选**：按状态（正常/限流/失效）或 NSFW 状态筛选
- **批量操作**：批量刷新、导出、删除、开启 NSFW
- **NSFW 开启**：一键为 Token 开启 Unhinged 模式（需代理或 `cf_clearance`）
- **配置管理**：在线修改系统配置
- **缓存管理**：查看和清理媒体缓存

<br>

## 环境变量

> 配置 `.env` 文件

| 变量名 | 说明 | 默认值 | 示例 |
| :-- | :-- | :-- | :-- |
| `LOG_LEVEL` | 日志级别 | `INFO` | `DEBUG` |
| `LOG_FILE_ENABLED` | 是否启用文件日志 | `true` | `false` |
| `DATA_DIR` | 数据目录（配置/Token/锁） | `./data` | `/data` |
| `SERVER_HOST` | 服务监听地址 | `0.0.0.0` | `0.0.0.0` |
| `SERVER_PORT` | 服务端口 | `8000` | `8000` |
| `HOST_PORT` | Docker Compose 宿主机映射端口 | `8000` | `9000` |
| `SERVER_WORKERS` | 服务进程数量 | `1` | `2` |
| `SERVER_STORAGE_TYPE` | 存储类型（`local`/`redis`/`mysql`/`pgsql`） | `local` | `pgsql` |
| `SERVER_STORAGE_URL` | 存储连接串（local 时可为空） | `""` | `postgresql+asyncpg://user:password@host:5432/db` |

<<<<<<< HEAD
### 配置文件与升级迁移

- 配置文件：`data/config.toml`（首次启动会基于 `config.defaults.toml` 自动生成；管理面板也可直接修改）
- Token 数据：`data/token.json`
- 升级时自动兼容迁移（本地/Docker）：
  - 旧版配置：检测到 `data/setting.toml` 时，会按“缺失字段/仍为默认值”的策略合并到新配置
  - 旧版缓存目录：`data/temp/{image,video}` -> `data/tmp/{image,video}`
  - 旧账号一次性修复（best-effort）：升级后会对现有 Token 自动执行一次「同意用户协议 + 设置年龄 + 开启 NSFW」（并发 10）


### 可用次数
=======
> MySQL 示例：`mysql+aiomysql://user:password@host:3306/db`（若填 `mysql://` 会自动转为 `mysql+aiomysql://`）

<br>

## 可用次数
>>>>>>> upstream/main

- Basic 账号：80 次 / 20h
- Super 账号：140 次 / 2h

<br>

<<<<<<< HEAD
| 模型名                     | 计次 | 可用账号    | 对话功能 | 图像功能 | 视频功能 |
| :------------------------- | :--: | :---------- | :------: | :------: | :------: |
| `grok-3`                 |  1  | Basic/Super |   支持   |   支持   |    -    |
| `grok-3-mini`            |  1  | Basic/Super |   支持   |   支持   |    -    |
| `grok-3-thinking`        |  1  | Basic/Super |   支持   |   支持   |    -    |
| `grok-4`                 |  1  | Basic/Super |   支持   |   支持   |    -    |
| `grok-4-mini`            |  1  | Basic/Super |   支持   |   支持   |    -    |
| `grok-4-thinking`        |  1  | Basic/Super |   支持   |   支持   |    -    |
| `grok-4-heavy`           |  4  | Super       |   支持   |   支持   |    -    |
| `grok-4.1-mini`          |  1  | Basic/Super |   支持   |   支持   |    -    |
| `grok-4.1-fast`          |  1  | Basic/Super |   支持   |   支持   |    -    |
| `grok-4.1-expert`        |  4  | Basic/Super |   支持   |   支持   |    -    |
| `grok-4.1-thinking`      |  4  | Basic/Super |   支持   |   支持   |    -    |
| `grok-4.20-beta`         |  1  | Basic/Super |   支持   |   支持   |    -    |
| `grok-imagine-1.0`       |  -  | Basic/Super |    -    |   支持   |    -    |
| `grok-imagine-1.0-edit`  |  -  | Basic/Super |    -    |   支持   |    -    |
| `grok-imagine-1.0-video` |  -  | Basic/Super |    -    |    -    |   支持   |
=======
## 可用模型

| 模型名 | 计次 | 可用账号 | 对话功能 | 图像功能 | 视频功能 |
| :-- | :--: | :-- | :--: | :--: | :--: |
| `grok-3` | 1 | Basic/Super | 支持 | 支持 | - |
| `grok-3-mini` | 1 | Basic/Super | 支持 | 支持 | - |
| `grok-3-thinking` | 1 | Basic/Super | 支持 | 支持 | - |
| `grok-4` | 1 | Basic/Super | 支持 | 支持 | - |
| `grok-4-thinking` | 1 | Basic/Super | 支持 | 支持 | - |
| `grok-4-heavy` | 4 | Super | 支持 | 支持 | - |
| `grok-4.1-mini` | 1 | Basic/Super | 支持 | 支持 | - |
| `grok-4.1-fast` | 1 | Basic/Super | 支持 | 支持 | - |
| `grok-4.1-expert` | 4 | Basic/Super | 支持 | 支持 | - |
| `grok-4.1-thinking` | 4 | Basic/Super | 支持 | 支持 | - |
| `grok-4.20-beta` | 1 | Basic/Super | 支持 | 支持 | - |
| `grok-imagine-1.0` | - | Basic/Super | - | 支持 | - |
| `grok-imagine-1.0-fast` | - | Basic/Super | - | 支持 | - |
| `grok-imagine-1.0-edit` | - | Basic/Super | - | 支持 | - |
| `grok-imagine-1.0-video` | - | Basic/Super | - | - | 支持 |
>>>>>>> upstream/main

<br>

## 接口说明

> 以下示例默认使用 `localhost:8000`；若 Docker Compose 设置了 `HOST_PORT`，请替换为对应端口。

### `POST /v1/chat/completions`

> 通用接口，支持对话聊天、图像生成、图像编辑、视频生成、视频超分

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $GROK2API_API_KEY" \
  -d '{
    "model": "grok-4",
    "messages": [{"role":"user","content":"你好"}]
  }'
```

<details>
<summary>支持的请求参数</summary>

<br>

| 字段 | 类型 | 说明 | 可用参数 |
| :-- | :-- | :-- | :-- |
| `model` | string | 模型名称 | 见上方模型列表 |
| `messages` | array | 消息列表 | 见下方消息格式 |
| `stream` | boolean | 是否开启流式输出 | `true`, `false` |
| `reasoning_effort` | string | 推理强度 | `none`, `minimal`, `low`, `medium`, `high`, `xhigh` |
| `temperature` | number | 采样温度 | `0` ~ `2` |
| `top_p` | number | nucleus 采样 | `0` ~ `1` |
| `tools` | array | 工具定义 | OpenAI function tools |
| `tool_choice` | string/object | 工具选择 | `auto`, `required`, `none` 或指定工具 |
| `parallel_tool_calls` | boolean | 是否允许并行工具调用 | `true`, `false` |
| `video_config` | object | **视频模型专用配置对象** | 支持：`grok-imagine-1.0-video` |
| └─`aspect_ratio` | string | 视频宽高比 | `16:9`, `9:16`, `1:1`, `2:3`, `3:2`, `1280x720`, `720x1280`, `1792x1024`, `1024x1792`, `1024x1024` |
| └─`video_length` | integer | 视频时长 (秒) | `6` ~ `30` |
| └─`resolution_name` | string | 分辨率 | `480p`, `720p` |
| └─`preset` | string | 风格预设 | `fun`, `normal`, `spicy`, `custom` |
| `image_config` | object | **图片模型专用配置对象** | 支持：`grok-imagine-1.0` / `grok-imagine-1.0-fast` / `grok-imagine-1.0-edit` |
| └─`n` | integer | 生成数量 | `1` ~ `10` |
| └─`size` | string | 图片尺寸 | `1280x720`, `720x1280`, `1792x1024`, `1024x1792`, `1024x1024` |
| └─`response_format` | string | 响应格式 | `url`, `b64_json`, `base64` |

**消息格式 (messages)**：

| 字段 | 类型 | 说明 |
| :-- | :-- | :-- |
| `role` | string | 角色：`developer`, `system`, `user`, `assistant` |
| `content` | string/array | 消息内容，支持纯文本或多模态数组 |

**多模态内容块类型 (content array)**：

| type | 说明 | 示例 |
| :-- | :-- | :-- |
| `text` | 文本内容 | `{"type": "text", "text": "描述这张图片"}` |
| `image_url` | 图片 URL | `{"type": "image_url", "image_url": {"url": "https://..."}}` |
| `input_audio` | 音频 | `{"type": "input_audio", "input_audio": {"data": "https://..."}}` |
| `file` | 文件 | `{"type": "file", "file": {"file_data": "https://..."}}` |

**注意事项**：

- `image_url/input_audio/file` 仅支持 URL 或 Data URI（`data:<mime>;base64,...`），裸 base64 会报错。
- `reasoning_effort`：`none` 表示不输出思考，其他值都会输出思考内容。
- 工具调用为**提示词模拟 + 客户端执行回填**：模型通过 `<tool_call>{...}</tool_call>` 输出调用请求，服务端解析为 `tool_calls`；不执行工具。
- `grok-imagine-1.0-fast` 与瀑布流 imagine 生成链路一致，可直接通过 `/v1/chat/completions` 调用；其 `n/size/response_format` 由服务端 `[imagine_fast]` 统一控制。
- `grok-imagine-1.0-fast` 在 `/v1/chat/completions` 的流式输出仅返回最终成图，不返回中间预览图。
- `grok-imagine-1.0-fast` 流式 URL 出图会保持原始图片名（不追加 `-final` 后缀）。
- 当图片疑似被审查拦截导致无最终图时，若开启 `image.blocked_parallel_enabled`，服务端会按 `image.blocked_parallel_attempts` 自动并行补偿生成，并优先使用不同 token；若仍无满足 `image.final_min_bytes` 的最终图则返回失败。
- `grok-imagine-1.0-edit` 必须提供图片，多图默认取**最后 3 张**与最后一个文本。
- `grok-imagine-1.0-video` 支持文生视频与图生视频（通过 `image_url` 传参考图，**仅取第 1 张**）。
- 除上述外的其他参数将自动丢弃并忽略。

<br>

</details>

<br>

### `POST /v1/responses`

> OpenAI Responses API 兼容接口

```bash
curl http://localhost:8000/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $GROK2API_API_KEY" \
  -d '{
    "model": "grok-4",
    "input": "解释一下量子隧穿",
    "stream": true
  }'
```

<details>
<summary>支持的请求参数</summary>

<br>

| 字段 | 类型 | 说明 |
| :-- | :-- | :-- |
| `model` | string | 模型名称 |
| `input` | string/array | 输入内容，支持字符串、消息数组或多模态内容块 |
| `instructions` | string | 系统指令 |
| `stream` | boolean | 是否流式输出 |
| `temperature` | number | 采样温度 |
| `top_p` | number | nucleus 采样 |
| `tools` | array | 工具定义（支持 function 工具；内置工具类型见下方说明） |
| `tool_choice` | string/object | 工具选择（auto/required/none 或指定工具） |
| `parallel_tool_calls` | boolean | 是否允许并行工具调用 |
| `reasoning` | object | 推理参数 |
| └─`effort` | string | 推理强度 | `none`, `minimal`, `low`, `medium`, `high`, `xhigh` |

**注意事项**：

- 内置工具 `web_search` / `file_search` / `code_interpreter` 目前会映射为 function tool **触发调用**，但**不执行托管工具**，需客户端自行执行并回填。
- 流式输出会包含 `response.output_text.*` 与 `response.function_call_arguments.*` 事件。

<br>

</details>

<br>

### `POST /v1/images/generations`

> 图像生成接口

```bash
curl http://localhost:8000/v1/images/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $GROK2API_API_KEY" \
  -d '{
    "model": "grok-imagine-1.0",
    "prompt": "一只在太空漂浮的猫",
    "n": 1
  }'
```

<details>
<summary>支持的请求参数</summary>

<br>

| 字段 | 类型 | 说明 | 可用参数 |
<<<<<<< HEAD
| :--- | :--- | :--- | :--- |
| `model` | string | 图像模型名 | `grok-imagine-1.0` |
| `prompt` | string | 图像描述提示词 | - |
| `n` | integer | 生成数量 | `1` - `10`（流式仅 `1` 或 `2`） |
| `stream` | boolean | 是否开启流式输出 | `true`, `false` |
| `size` | string | 图片尺寸/比例 | `1024x1024`、`1280x720`、`720x1280`、`1792x1024`、`1024x1792`、`16:9`、`9:16`、`1:1`、`2:3`、`3:2` |
| `concurrency` | integer | 新方式并发数 | `1` - `3`（仅新生图方式生效） |
| `response_format` | string | 图片返回格式 | `url`, `base64`, `b64_json`（默认跟随 `app.image_format`） |

注：
- `grok.image_generation_method=imagine_ws_experimental` 支持 `single`（单次）与 `continuous`（持续）两种模式。
- `size` 在新方式下会映射为比例：`1024x576/1280x720/1536x864 -> 16:9`，`576x1024/720x1280/864x1536 -> 9:16`，`1024x1024/512x512 -> 1:1`，`1024x1536/1024x1792/512x768/768x1024 -> 2:3`，`1536x1024/1792x1024/768x512/1024x768 -> 3:2`；其他值默认 `2:3`。
- 除上述外的其他参数将自动丢弃并忽略。
=======
| :-- | :-- | :-- | :-- |
| `model` | string | 图像模型名 | `grok-imagine-1.0` |
| `prompt` | string | 图像描述提示词 | - |
| `n` | integer | 生成数量 | `1` - `10` (流式模式仅限 `1` 或 `2`) |
| `stream` | boolean | 是否开启流式输出 | `true`, `false` |
| `size` | string | 图片尺寸 | `1280x720`, `720x1280`, `1792x1024`, `1024x1792`, `1024x1024` |
| `quality` | string | 图片质量 | - (暂不支持) |
| `response_format` | string | 响应格式 | `url`, `b64_json`, `base64` |
| `style` | string | 风格 | - (暂不支持) |

**注意事项**：

- `quality`、`style` 参数为 OpenAI 兼容保留，当前版本暂不支持自定义。
- 多图编辑若传入超过 3 张，仅取**最后 3 张**作为参考。

<br>

</details>

<br>

### `POST /v1/images/edits`

> 图像编辑接口（multipart/form-data）

```bash
curl http://localhost:8000/v1/images/edits \
  -H "Authorization: Bearer $GROK2API_API_KEY" \
  -F "model=grok-imagine-1.0-edit" \
  -F "prompt=把图片变清晰" \
  -F "image=@/path/to/image.png" \
  -F "n=1"
```

<details>
<summary>支持的请求参数</summary>

<br>

| 字段 | 类型 | 说明 | 可用参数 |
| :-- | :-- | :-- | :-- |
| `model` | string | 图像模型名 | `grok-imagine-1.0-edit` |
| `prompt` | string | 编辑描述 | - |
| `image` | file | 待编辑图片 | `png`, `jpg`, `webp` |
| `n` | integer | 生成数量 | `1` - `10` (流式模式仅限 `1` 或 `2`) |
| `stream` | boolean | 是否开启流式输出 | `true`, `false` |
| `size` | string | 图片尺寸 | `1280x720`, `720x1280`, `1792x1024`, `1024x1792`, `1024x1024` |
| `quality` | string | 图片质量 | - (暂不支持) |
| `response_format` | string | 响应格式 | `url`, `b64_json`, `base64` |
| `style` | string | 风格 | - (暂不支持) |

**注意事项**：

- `quality`、`style` 参数为 OpenAI 兼容保留，当前版本暂不支持自定义。

<br>

</details>

<br>

### `POST /v1/videos`

> 视频生成接口（OpenAI videos.create 兼容）

```bash
curl http://localhost:8000/v1/videos \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $GROK2API_API_KEY" \
  -d '{
    "model": "grok-imagine-1.0-video",
    "prompt": "霓虹雨夜街头，慢镜头追拍",
    "size": "1792x1024",
    "seconds": 18,
    "quality": "standard"
  }'
```

<details>
<summary>支持的请求参数</summary>

<br>

| 字段 | 类型 | 说明 | 可用参数 |
| :-- | :-- | :-- | :-- |
| `model` | string | 视频模型名 | `grok-imagine-1.0-video` |
| `prompt` | string | 视频提示词 | - |
| `size` | string | 画面比例（会映射到 aspect_ratio） | `1280x720`, `720x1280`, `1792x1024`, `1024x1792`, `1024x1024` |
| `seconds` | integer | 目标时长（秒） | `6` ~ `30` |
| `quality` | string | 视频质量（映射到 resolution） | `standard`, `high` |
| `image_reference` | object/string | 参考图（可选） | `{"image_url":"https://..."}` 或 Data URI |
| `input_reference` | file | multipart 参考图（可选） | `png`, `jpg`, `webp` |

**注意事项**：

- 服务端已支持 6~30 秒自动链式扩展，**无需使用 `/v1/video/extend`**。
- `quality=standard` 对应 `480p`；`quality=high` 对应 `720p`。
- 基础号池请求 `720p` 时会先产出 `480p` 再按 `video.upscale_timing` 执行超分。
- `image_reference` 与 `input_reference` 同时传入时，会按顺序作为参考图输入；视频链路只使用第 1 张。
>>>>>>> upstream/main

<br>

</details>

<br>

### `GET /v1/images/method`

> 返回当前生图后端方式（`/chat` 与 `/admin/chat` 用于判断是否启用“新生图瀑布流 + 宽高比 + 并发”）

```bash
curl http://localhost:8000/v1/images/method \
  -H "Authorization: Bearer $GROK2API_API_KEY"
```

返回示例：
```json
{ "image_generation_method": "legacy" }
```

- 可选值：`legacy`、`imagine_ws_experimental`
- Cloudflare / Docker / 本地 三种部署均保持同一接口语义

<br>

#### `imagine_ws_experimental` (`/chat` + `/admin/chat`)

- In experimental mode, the image panel is replaced and supports two run modes: `single` and `continuous`.
- `single` keeps using `POST /v1/images/generations` and remains response-compatible.
- `continuous` uses WebSocket: `/api/v1/admin/imagine/ws?api_key=<API_KEY>`.
- WS commands: `start` / `stop` / `ping`.
- WS events: `status` / `image` / `error` / `pong`.
- Continuous payload includes `b64_json`, `sequence`, `elapsed_ms`, `aspect_ratio`, `run_id`.

### `POST /v1/images/edits`

> 图像编辑接口（`multipart/form-data`）

```bash
curl http://localhost:8000/v1/images/edits \
  -H "Authorization: Bearer $GROK2API_API_KEY" \
  -F "model=grok-imagine-1.0-edit" \
  -F "prompt=给这只猫加一副太阳镜" \
  -F "image=@./cat.png" \
  -F "n=1" \
  -F "response_format=url"
```

<details>
<summary>支持的请求参数</summary>

<br>

| 字段 | 类型 | 说明 | 可用参数 |
| :--- | :--- | :--- | :--- |
| `model` | string | 图像模型名 | `grok-imagine-1.0-edit` |
| `prompt` | string | 编辑提示词 | - |
| `image` | file[] | 待编辑图片（最多 16 张） | `png`, `jpg`, `jpeg`, `webp` |
| `n` | integer | 生成数量 | `1` - `10`（流式仅 `1` 或 `2`） |
| `stream` | boolean | 是否开启流式输出 | `true`, `false` |
| `response_format` | string | 图片返回格式 | `url`, `base64`, `b64_json`（默认跟随 `app.image_format`） |

注：`mask` 参数当前未实现，会被忽略。

<br>

</details>

<br>

### 后台管理 API 兼容变更（FastAPI + Workers）

1. `GET /api/v1/admin/tokens`（增量兼容，保留旧字段）新增：
   - `token_type`
   - `quota_known`
   - `heavy_quota`
   - `heavy_quota_known`
2. `POST /api/v1/admin/keys/update`：
   - 当 key 不存在时返回 `404`（此前部分实现可能返回成功）。
3. 额度语义补充：
   - `quota_known = false` 表示额度未知（例如 `remaining_queries = -1` 场景），不应直接判定为“额度用尽”。

## 参数配置

配置文件：`data/config.toml`

> [!NOTE]
> 生产环境或反向代理部署时，请确保 `app.app_url` 配置为对外可访问的完整 URL，
> 否则可能出现文件访问链接不正确或 403 等问题。

<<<<<<< HEAD
### 升级迁移（不丢数据）

当你从旧版本升级到当前版本时，程序会在启动时自动兼容并读取旧数据：

- 旧配置：若存在 `data/setting.toml`，会自动迁移/合并到 `data/config.toml`（仅覆盖“缺失项”或“仍为默认值”的字段）。
- 旧缓存目录：旧版 `data/temp/{image,video}` 会自动迁移到新版 `data/tmp/{image,video}`，未到清理时间的缓存文件不会丢失。
- Docker 部署：务必持久化挂载 `./data:/app/data`（以及 `./logs:/app/logs`），否则容器更新/重建会丢失本地数据。

| 模块                  | 字段                         | 配置名       | 说明                                                 | 默认值                                                    |
| :-------------------- | :--------------------------- | :----------- | :--------------------------------------------------- | :-------------------------------------------------------- |
| **app**         | `app_url`                  | 应用地址     | 当前 Grok2API 服务的外部访问 URL，用于文件链接访问。 | `http://127.0.0.1:8000`                                 |
|                       | `admin_username`           | 后台账号     | 登录 Grok2API 服务管理后台的用户名。                 | `admin`                                                 |
|                       | `app_key`                  | 后台密码     | 登录 Grok2API 服务管理后台的密码，请妥善保管。       | `admin`                                                 |
|                       | `api_key`                  | API 密钥     | 调用 Grok2API 服务所需的 Bearer Token，请妥善保管。  | `""`                                                    |
|                       | `image_format`             | 图片格式     | 生成的图片格式（url / base64 / b64_json）。          | `url`                                                   |
|                       | `video_format`             | 视频格式     | 生成的视频格式（仅支持 url）。                       | `url`                                                   |
| **grok**        | `temporary`                | 临时对话     | 是否启用临时对话模式。                               | `true`                                                  |
|                       | `stream`                   | 流式响应     | 是否默认启用流式输出。                               | `true`                                                  |
|                       | `thinking`                 | 思维链       | 是否启用模型思维链输出。                             | `true`                                                  |
|                       | `dynamic_statsig`          | 动态指纹     | 是否启用动态生成 Statsig 值。                        | `true`                                                  |
|                       | `filter_tags`              | 过滤标签     | 自动过滤 Grok 响应中的特殊标签。                     | `["xaiartifact", "xai:tool_usage_card", "grok:render"]` |
|                       | `video_poster_preview`     | 视频海报预览 | 将返回内容中的 `<video>` 标签替换为可点击的 Poster 预览图。 | `false`                                                 |
|                       | `timeout`                  | 超时时间     | 请求 Grok 服务的超时时间（秒）。                     | `120`                                                   |
|                       | `base_proxy_url`           | 基础代理 URL | 代理请求到 Grok 官网的基础服务地址。                 | `""`                                                    |
|                       | `asset_proxy_url`          | 资源代理 URL | 代理请求到 Grok 官网的静态资源（图片/视频）地址。    | `""`                                                    |
|                       | `cf_clearance`             | CF Clearance | Cloudflare 验证 Cookie，用于验证 Cloudflare 的验证。 | `""`                                                    |
|                       | `max_retry`                | 最大重试     | 请求 Grok 服务失败时的最大重试次数。                 | `3`                                                     |
|                       | `retry_status_codes`       | 重试状态码   | 触发重试的 HTTP 状态码列表。                         | `[401, 429, 403]`                                       |
|                       | `image_generation_method`  | 生图调用方式 | 生图调用方式（`legacy` 旧方法；`imagine_ws_experimental` 新方法，实验性）。 | `legacy`                                                |
| **token**       | `auto_refresh`             | 自动刷新     | 是否开启 Token 自动刷新机制。                        | `true`                                                  |
|                       | `refresh_interval_hours`   | 刷新间隔     | Token 刷新的时间间隔（小时）。                       | `8`                                                     |
|                       | `fail_threshold`           | 失败阈值     | 单个 Token 连续失败多少次后被标记为不可用。          | `5`                                                     |
|                       | `save_delay_ms`            | 保存延迟     | Token 变更合并写入的延迟（毫秒）。                   | `500`                                                   |
|                       | `reload_interval_sec`      | 一致性刷新   | 多 worker 场景下 Token 状态刷新间隔（秒）。          | `30`                                                    |
|                       | `nsfw_refresh_concurrency` | NSFW 刷新并发 | 同意协议/年龄/NSFW 刷新的默认并发数。                | `10`                                                    |
|                       | `nsfw_refresh_retries`     | NSFW 刷新重试 | 刷新失败后的额外重试次数（不含首次）。               | `3`                                                     |
| **cache**       | `enable_auto_clean`        | 自动清理     | 是否启用缓存自动清理，开启后按上限自动回收。         | `true`                                                  |
|                       | `limit_mb`                 | 清理阈值     | 缓存大小阈值（MB），超过阈值会触发清理。             | `1024`                                                  |
| **performance** | `assets_max_concurrent`    | 资产并发上限 | 资源上传/下载/列表的并发上限。推荐 25。              | `25`                                                    |
|                       | `media_max_concurrent`     | 媒体并发上限 | 视频/媒体生成请求的并发上限。推荐 50。               | `50`                                                    |
|                       | `usage_max_concurrent`     | 用量并发上限 | 用量查询请求的并发上限。推荐 25。                    | `25`                                                    |
|                       | `assets_delete_batch_size` | 资产清理批量 | 在线资产删除单批并发数量。推荐 10。                  | `10`                                                    |
|                       | `admin_assets_batch_size`  | 管理端批量   | 管理端在线资产统计/清理批量并发数量。推荐 10。       | `10`                                                    |
=======
> [!TIP]
> **v2.0 配置结构升级**：旧版本用户更新后，配置会**自动迁移**到新结构，无需手动修改。
> 旧的 `[grok]` 配置节中的自定义值会自动映射到对应的新配置节。

| 模块 | 字段 | 配置名 | 说明 | 默认值 |
| :-- | :-- | :-- | :-- | :-- |
| **app** | `app_url` | 应用地址 | 当前 Grok2API 服务的外部访问 URL，用于文件链接访问。 | `""` |
|  | `app_key` | 后台密码 | 登录 Grok2API 管理后台的密码（必填）。 | `grok2api` |
|  | `api_key` | API 密钥 | 调用 Grok2API 服务的 Token（可选，支持逗号分隔或数组）。 | `""` |
|  | `function_enabled` | Function 开关 | 是否启用 function 功能玩法。 | `false` |
|  | `function_key` | Function 密钥 | Function 调用密钥（可选）。 | `""` |
|  | `image_format` | 图片格式 | 生成的图片格式（url 或 base64）。 | `url` |
|  | `video_format` | 视频格式 | 生成的视频格式（html 或 url，url 为处理后的链接）。 | `html` |
|  | `temporary` | 临时对话 | 是否启用临时对话模式。 | `true` |
|  | `disable_memory` | 禁用记忆 | 禁用 Grok 记忆功能，防止响应中出现不相关上下文。 | `true` |
|  | `stream` | 流式响应 | 是否默认启用流式输出。 | `true` |
|  | `thinking` | 思维链 | 是否默认启用思维链输出。 | `true` |
|  | `dynamic_statsig` | 动态指纹 | 是否动态生成 Statsig 指纹。 | `true` |
|  | `custom_instruction` | 自定义指令 | 多行文本，透传为 Grok `customPersonality`。 | `""` |
|  | `filter_tags` | 过滤标签 | 自动过滤 Grok 响应中的特殊标签。 | `["xaiartifact","xai:tool_usage_card","grok:render"]` |
| **proxy** | `base_proxy_url` | 基础代理 URL | 代理请求到 Grok 官网的基础服务地址。 | `""` |
|  | `asset_proxy_url` | 资源代理 URL | 代理请求到 Grok 官网的静态资源（图片/视频）地址。 | `""` |
|  | `cf_cookies` | CF Cookies | FlareSolverr 刷新写入的完整 Cookie 字符串。 | `""` |
|  | `skip_proxy_ssl_verify` | 跳过代理 SSL 校验 | 代理使用自签名证书时启用（仅放行代理证书，目标站点仍校验）。 | `false` |
|  | `enabled` | CF 自动刷新 | 是否启用 CF 自动刷新。 | `false` |
|  | `flaresolverr_url` | FlareSolverr 地址 | FlareSolverr 服务的 HTTP 地址。 | `""` |
|  | `refresh_interval` | 刷新间隔 | 自动刷新 cf_clearance 间隔（秒）。 | `3600` |
|  | `timeout` | 挑战超时 | CF 挑战等待超时（秒）。 | `60` |
|  | `cf_clearance` | CF Clearance | Cloudflare 验证 Cookie。 | `""` |
|  | `browser` | 浏览器指纹 | curl_cffi 浏览器指纹标识（如 chrome136）。 | `chrome136` |
|  | `user_agent` | User-Agent | HTTP 请求的 User-Agent 字符串。 | `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/136.0.0.0 Safari/537.36` |
| **retry** | `max_retry` | 最大重试 | 请求 Grok 服务失败时的最大重试次数。 | `3` |
|  | `retry_status_codes` | 重试状态码 | 触发重试的 HTTP 状态码列表。 | `[401, 429, 403]` |
|  | `reset_session_status_codes` | 重建状态码 | 触发重建 session 的 HTTP 状态码列表（用于轮换代理）。 | `[403]` |
|  | `retry_backoff_base` | 退避基数 | 重试退避的基础延迟（秒）。 | `0.5` |
|  | `retry_backoff_factor` | 退避倍率 | 重试退避的指数放大系数。 | `2.0` |
|  | `retry_backoff_max` | 退避上限 | 单次重试等待的最大延迟（秒）。 | `20.0` |
|  | `retry_budget` | 退避预算 | 单次请求的最大重试总耗时（秒）。 | `60.0` |
| **token** | `auto_refresh` | 自动刷新 | 是否开启 Token 自动刷新机制。 | `true` |
|  | `refresh_interval_hours` | 刷新间隔 | 普通 Token 刷新的时间间隔（小时）。 | `8` |
|  | `super_refresh_interval_hours` | Super 刷新间隔 | Super Token 刷新的时间间隔（小时）。 | `2` |
|  | `fail_threshold` | 失败阈值 | 单个 Token 连续失败多少次后被标记为不可用。 | `5` |
|  | `save_delay_ms` | 保存延迟 | Token 变更合并写入的延迟（毫秒）。 | `500` |
|  | `usage_flush_interval_sec` | 用量落库间隔 | 用量类字段写入数据库的最小间隔（秒）。 | `5` |
|  | `reload_interval_sec` | 同步间隔 | 多 worker 场景下 Token 状态刷新间隔（秒）。 | `30` |
| **cache** | `enable_auto_clean` | 自动清理 | 是否启用缓存自动清理，开启后按上限自动回收。 | `true` |
|  | `limit_mb` | 清理阈值 | 缓存大小阈值（MB），超过阈值会触发清理。 | `512` |
| **chat** | `concurrent` | 并发上限 | Reverse 接口并发上限。 | `50` |
|  | `timeout` | 请求超时 | Reverse 接口超时时间（秒）。 | `60` |
|  | `stream_timeout` | 流空闲超时 | 流式空闲超时时间（秒）。 | `60` |
| **image** | `timeout` | 请求超时 | WebSocket 请求超时时间（秒）。 | `60` |
|  | `stream_timeout` | 流空闲超时 | WebSocket 流式空闲超时时间（秒）。 | `60` |
|  | `final_timeout` | 最终图超时 | 收到中等图后等待最终图的超时秒数。 | `15` |
|  | `blocked_grace_seconds` | 审查宽限秒数 | 收到中等图后，判定疑似被审查的宽限秒数。 | `10` |
|  | `nsfw` | NSFW 模式 | WebSocket 请求是否启用 NSFW。 | `true` |
|  | `medium_min_bytes` | 中等图最小字节 | 判定中等质量图的最小字节数。 | `30000` |
|  | `final_min_bytes` | 最终图最小字节 | 判定最终图的最小字节数（通常 JPG > 100KB）。 | `100000` |
|  | `blocked_parallel_attempts` | 并行补偿次数 | 遇到疑似审查/拦截时的并行补偿生成次数。 | `5` |
|  | `blocked_parallel_enabled` | 并行补偿开关 | 是否启用并行补偿（启用时优先使用不同 token）。 | `true` |
| **imagine_fast** | `n` | 生成数量 | 仅对 grok-imagine-1.0-fast 生效。 | `1` |
|  | `size` | 图片尺寸 | `1280x720` / `720x1280` / `1792x1024` / `1024x1792` / `1024x1024` | `1024x1024` |
|  | `response_format` | 响应格式 | `url` / `b64_json` / `base64` | `url` |
| **video** | `concurrent` | 并发上限 | Reverse 接口并发上限。 | `100` |
|  | `timeout` | 请求超时 | Reverse 接口超时时间（秒）。 | `60` |
|  | `stream_timeout` | 流空闲超时 | 流式空闲超时时间（秒）。 | `60` |
|  | `upscale_timing` | 超分时机 | Basic 号池 720p 超分模式：`single`（每轮扩展后超分）/ `complete`（所有扩展后超分）。 | `complete` |
| **voice** | `timeout` | 请求超时 | Voice 请求超时时间（秒）。 | `60` |
| **asset** | `upload_concurrent` | 上传并发 | 上传接口的最大并发数。 | `100` |
|  | `upload_timeout` | 上传超时 | 上传接口超时时间（秒）。 | `60` |
|  | `download_concurrent` | 下载并发 | 下载接口的最大并发数。 | `100` |
|  | `download_timeout` | 下载超时 | 下载接口超时时间（秒）。 | `60` |
|  | `list_concurrent` | 查询并发 | 资产查询接口的最大并发数。 | `100` |
|  | `list_timeout` | 查询超时 | 资产查询接口超时时间（秒）。 | `60` |
|  | `list_batch_size` | 查询批次大小 | 单次查询可处理的 Token 数量。 | `50` |
|  | `delete_concurrent` | 删除并发 | 资产删除接口的最大并发数。 | `100` |
|  | `delete_timeout` | 删除超时 | 资产删除接口超时时间（秒）。 | `60` |
|  | `delete_batch_size` | 删除批次大小 | 单次删除可处理的 Token 数量。 | `50` |
| **nsfw** | `concurrent` | 并发上限 | 批量开启 NSFW 模式时的并发请求上限。 | `60` |
|  | `batch_size` | 批次大小 | 批量开启 NSFW 模式的单批处理数量。 | `30` |
|  | `timeout` | 请求超时 | NSFW 开启相关请求的超时时间（秒）。 | `60` |
| **usage** | `concurrent` | 并发上限 | 批量刷新用量时的并发请求上限。 | `100` |
|  | `batch_size` | 批次大小 | 批量刷新用量的单批处理数量。 | `50` |
|  | `timeout` | 请求超时 | 用量查询接口的超时时间（秒）。 | `60` |
>>>>>>> upstream/main

<br>

## 本次修复

- 修复 Token 页 `refreshStatus` 依赖全局 `event` 的问题，改为显式传入按钮引用，避免不同运行环境下按钮状态异常。
- 新增 Token 统一归一化（`normalizeSsoToken`），修复 `sso=` 前缀导致的去重、导入、批量选择不一致问题。
- 修复 API Key 更新接口“key 不存在仍返回成功”问题，统一为 `404`。
- 优化 Token/API Key 页面错误提示，优先展示后端具体错误（`detail/error/message`）。

## 本次更新补充（本地/Docker）

- 新增：导入/手动添加/外部写入新增 Token 后，会在后台自动执行 `同意协议 + 设置年龄 + 开启 NSFW`。
- 新增：Token 管理页增加「一键刷新 NSFW」按钮，默认对全部 Token 执行上述流程。
- 新增：批量刷新默认并发 `10`，失败后额外重试 `3` 次；重试耗尽自动标记为失效。
- 新增配置：
  - `token.nsfw_refresh_concurrency`（默认 `10`）
  - `token.nsfw_refresh_retries`（默认 `3`）
- 说明：该功能仅在 `python-fastapi`（本地/Docker）开放；`cloudflare-workers` 侧不展示该按钮。

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=TQZHR/grok2api&type=Timeline)](https://star-history.com/#TQZHR/grok2api&Timeline)
