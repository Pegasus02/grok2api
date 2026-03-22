# Grok2API

<<<<<<< HEAD
[中文](../readme.md) | **English**
=======
[中文](../readme.md) | **English** | [Docs](https://blog.cheny.me/blog/posts/grok2api)
>>>>>>> upstream/main

> [!NOTE]
> This project is for learning and research only. You must comply with Grok **Terms of Use** and **local laws and regulations**. Do not use for illegal purposes.

> [!NOTE]
> Open source projects welcome everyone's support for secondary development and pull requests, but please retain the original author's and frontend's logos to respect the work of others!

Grok2API rebuilt with **FastAPI**, fully aligned with the latest web call format. Supports streaming/non-streaming chat, tools call, image generation/editing, video generation/upscale (text-to-video and image-to-video), deep reasoning, token pool concurrency, and automatic load balancing.

<img width="4800" height="4200" alt="image" src="https://github.com/user-attachments/assets/a6669674-8afe-4ae5-bf81-a2ec1f864233" />

<br>

<<<<<<< HEAD
## Cloudflare Workers / Pages (Fork Enhancement)

This fork additionally provides a **Cloudflare Workers / Pages** deployment (TypeScript, D1 + KV) for running Grok2API on Cloudflare:

- Deployment guide: `README.cloudflare.md`
- One-click GitHub Actions workflow: `.github/workflows/cloudflare-workers.yml`
  - Prerequisite for one-click workflow: repository secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.

## Usage
=======
## Quick Start
> [Docs](https://blog.cheny.me/blog/posts/grok2api)
>>>>>>> upstream/main

### Local

```bash
uv sync

<<<<<<< HEAD
uv run main.py

# (Optional) Smoke check
python scripts/smoke_test.py --base-url http://127.0.0.1:8000
=======
uv run granian --interface asgi --host 0.0.0.0 --port 8000 --workers 1 main:app
>>>>>>> upstream/main
```

### Docker Compose

<<<<<<< HEAD
```
git clone https://github.com/TQZHR/grok2api.git

# Enter the project directory
cd grok2api

# Pull and run the prebuilt image (default)
=======
```bash
git clone https://github.com/chenyme/grok2api

cd grok2api

>>>>>>> upstream/main
docker compose up -d

# Update to the latest image
docker compose pull
docker compose up -d

# Build from current source and run (optional)
docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build

# (Optional) Smoke check
python scripts/smoke_test.py --base-url http://127.0.0.1:8000
```

<<<<<<< HEAD
### Repo-level deployment self-check

Run these checks before one-click deployment updates:

```bash
uv run pytest -q
npm run typecheck
python scripts/check_model_catalog_sync.py
npx wrangler deploy --dry-run --config wrangler.toml
docker compose -f docker-compose.yml config
docker compose -f docker-compose.yml -f docker-compose.build.yml config
```

> If `docker compose up -d` fails with `denied` while pulling: the GHCR image is not publicly pullable (private or requires auth). Run `docker login ghcr.io`, or set `GROK2API_IMAGE` in `.env` to your own public image; alternatively use `--build` to build from source.

> Optional: copy `.env.example` to `.env` to configure port/logging/storage. You can also set `COMPOSE_PROFILES` to enable `redis/pgsql/mysql` with one compose file (see examples in `.env.example`).

> Deployment consistency: Local (FastAPI), Docker, and Cloudflare Workers share the same admin behavior semantics (token filters, API key management, and admin API responses).
> Upstream key-sync (2026-02-20): chat now includes "Retry last response" and "Click to retry broken image" in all three deployment modes.
> Cloudflare keeps one-click deployment via `.github/workflows/cloudflare-workers.yml` (with the two required secrets configured), and Docker keeps one-command startup via `docker compose up -d`.

### Admin panel

URL: `http://<host>:8000/login`  
Default username/password: `admin` / `admin` (config keys `app.admin_username` / `app.app_key`, change it in production).

Pages:
- `http://<host>:8000/admin/token`: Token management (import/export/batch ops/auto register)
- `http://<host>:8000/admin/keys`: API key management (stats/filter/create/edit/delete)
- `http://<host>:8000/admin/datacenter`: Data center (metrics + log viewer)
- `http://<host>:8000/admin/config`: Configuration (including auto register settings)
- `http://<host>:8000/admin/cache`: Cache management (local cache + online assets)

### Mobile Responsiveness (Site-wide)

- Covered pages: `/login`, `/admin/token`, `/admin/keys`, `/admin/cache`, `/admin/config`, `/admin/datacenter`, `/chat`, `/admin/chat`.
- Admin top navigation now uses a mobile drawer (open/close, click-mask-to-close, auto-close on link click, `Esc` to close).
- Tables keep a horizontal-scroll-first strategy on mobile (no forced card conversion).
- Toast notifications are edge-aware on narrow screens (no fixed minimum width overflow).
- Bottom batch action bars (Token/Cache) switch to full-width bottom cards on mobile to reduce interaction blocking.
- Same behavior across Local FastAPI, Docker, and Cloudflare Workers because they share the same static frontend assets.

### Token Management Enhancements (Filters + State Rules)

- Type filters: `sso`, `supersso` (combinable).
- Status filters: `active`, `invalid`, `exhausted` (combinable, union semantics).
- Includes result count and reset filters.
- Selection/batch operations after filtering are token-key based (not row-index based), preventing accidental operations on hidden rows.
- State classification rules:
  - `invalid`: `status in invalid/expired/disabled`
  - `exhausted`: `status = cooling`, or (`quota_known = true` and `quota <= 0`), or (super token with `heavy_quota_known = true` and `heavy_quota <= 0`)
  - `active`: neither invalid nor exhausted
- Type mapping: `ssoBasic -> sso`, `ssoSuper -> supersso` (API `token_type` values are `sso` / `ssoSuper`).

### API Key Management Enhancements

- New stat cards: total, active, inactive, exhausted today.
- Toolbar supports search (name/key), status filter (all/active/inactive/exhausted), and reset.
- Create/edit modal improvements:
  - Centered floating modal with mask + entrance animation
  - Click mask or press `Esc` to close
  - Responsive modal grid and scroll behavior on mobile
  - Auto-generate key
  - Quick quota presets (recommended/unlimited)
  - Disable submit button while submitting (prevent duplicate submit)
  - Copy key convenience after successful creation
- Better error surface: frontend now prioritizes backend `detail/error/message`.
- Updating a non-existent key returns `404` on both FastAPI and Workers.

### Auto Register (Token -> Add -> Auto Register)

Auto register will:
- Start a local Turnstile Solver first (default 5 threads), then run registration
- Stop the solver automatically when the job finishes
- After a successful sign-up, it will automatically: accept TOS + set BirthDate + enable NSFW
  - If any TOS/BirthDate/NSFW step fails, the registration attempt is marked as failed and the UI will show the reason

Required config keys (Admin -> Config, `register.*`):
- `register.worker_domain` / `register.email_domain` / `register.admin_password`: temp-mail Worker settings
- `register.solver_url` / `register.solver_browser_type` / `register.solver_threads`: local solver settings
- Optional: `register.yescaptcha_key` (when set, YesCaptcha is preferred and local solver is not required)
=======
> Docker Compose port variables:
>
> - `SERVER_PORT`: app listening port inside the container
> - `HOST_PORT`: host-side published port (Docker Compose only)
>
> Tip: mapping follows `HOST_PORT:SERVER_PORT` - users connect to `HOST_PORT`, while the app listens on `SERVER_PORT` inside the container.
>
> Example: `HOST_PORT=9000 SERVER_PORT=8011 docker compose up -d`, then access `http://localhost:9000`.

### Vercel
>>>>>>> upstream/main

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/chenyme/grok2api&env=LOG_LEVEL,LOG_FILE_ENABLED,DATA_DIR,SERVER_STORAGE_TYPE,SERVER_STORAGE_URL&envDefaults=%7B%22DATA_DIR%22%3A%22/tmp/data%22%2C%22LOG_FILE_ENABLED%22%3A%22false%22%2C%22LOG_LEVEL%22%3A%22INFO%22%2C%22SERVER_STORAGE_TYPE%22%3A%22local%22%2C%22SERVER_STORAGE_URL%22%3A%22%22%7D)

> Set `DATA_DIR=/tmp/data` and disable file logs with `LOG_FILE_ENABLED=false`.
>
> For persistence, use MySQL / Redis / PostgreSQL and set `SERVER_STORAGE_TYPE` and `SERVER_STORAGE_URL`.

### Render

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/chenyme/grok2api)

> Render free instances sleep after 15 minutes of inactivity; redeploy/restart will lose data.
>
> For persistence, use MySQL / Redis / PostgreSQL and set `SERVER_STORAGE_TYPE` and `SERVER_STORAGE_URL`.

<br>

## Admin Panel

- Access: `http://<host>:<port>/admin` (use `SERVER_PORT` for local run and `HOST_PORT` for Docker Compose; both default to `8000`)
- Default password: `grok2api` (config `app.app_key`, recommended to change)

**Features**:

- **Token Management**: import/add/delete tokens, view status and quota
- **Status Filter**: filter by status (active/limited/expired) or NSFW status
- **Batch Ops**: batch refresh/export/delete/enable NSFW
- **NSFW Enable**: one-click Unhinged for tokens (proxy or `cf_clearance` required)
- **Config Management**: update system config online
- **Cache Management**: view and clear media cache

<br>

## Environment Variables

> Configure `.env`

| Name | Description | Default | Example |
| :-- | :-- | :-- | :-- |
| `LOG_LEVEL` | Log level | `INFO` | `DEBUG` |
| `LOG_FILE_ENABLED` | Enable file logging | `true` | `false` |
| `DATA_DIR` | Data dir (config/tokens/locks) | `./data` | `/data` |
| `SERVER_HOST` | Bind address | `0.0.0.0` | `0.0.0.0` |
| `SERVER_PORT` | Server port | `8000` | `8000` |
| `HOST_PORT` | Host published port for Docker Compose | `8000` | `9000` |
| `SERVER_WORKERS` | Server worker count | `1` | `2` |
| `SERVER_STORAGE_TYPE` | Storage type (`local`/`redis`/`mysql`/`pgsql`) | `local` | `pgsql` |
| `SERVER_STORAGE_URL` | Storage DSN (optional for local) | `""` | `postgresql+asyncpg://user:password@host:5432/db` |

> MySQL example: `mysql+aiomysql://user:password@host:3306/db` (if you provide `mysql://`, it will be converted to `mysql+aiomysql://`).

<br>

## Quotas

- Basic account: 80 requests / 20h
- Super account: 140 requests / 2h

<br>

## Models

| Model | Cost | Account | Chat | Image | Video |
| :-- | :--: | :-- | :--: | :--: | :--: |
| `grok-3` | 1 | Basic/Super | Yes | Yes | - |
| `grok-3-mini` | 1 | Basic/Super | Yes | Yes | - |
| `grok-3-thinking` | 1 | Basic/Super | Yes | Yes | - |
| `grok-4` | 1 | Basic/Super | Yes | Yes | - |
<<<<<<< HEAD
| `grok-4-mini` | 1 | Basic/Super | Yes | Yes | - |
=======
>>>>>>> upstream/main
| `grok-4-thinking` | 1 | Basic/Super | Yes | Yes | - |
| `grok-4-heavy` | 4 | Super | Yes | Yes | - |
| `grok-4.1-mini` | 1 | Basic/Super | Yes | Yes | - |
| `grok-4.1-fast` | 1 | Basic/Super | Yes | Yes | - |
| `grok-4.1-expert` | 4 | Basic/Super | Yes | Yes | - |
| `grok-4.1-thinking` | 4 | Basic/Super | Yes | Yes | - |
| `grok-4.20-beta` | 1 | Basic/Super | Yes | Yes | - |
| `grok-imagine-1.0` | - | Basic/Super | - | Yes | - |
<<<<<<< HEAD
=======
| `grok-imagine-1.0-fast` | - | Basic/Super | - | Yes | - |
>>>>>>> upstream/main
| `grok-imagine-1.0-edit` | - | Basic/Super | - | Yes | - |
| `grok-imagine-1.0-video` | - | Basic/Super | - | - | Yes |

<br>

## API

> The examples below use `localhost:8000` by default; if you set `HOST_PORT` in Docker Compose, replace the port accordingly.

### `POST /v1/chat/completions`

> Generic endpoint: chat, image generation, image editing, video generation, video upscaling

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $GROK2API_API_KEY" \
  -d '{
    "model": "grok-4",
    "messages": [{"role":"user","content":"Hello"}]
  }'
```

<details>
<summary>Supported request parameters</summary>

<br>

| Field | Type | Description | Allowed values |
| :-- | :-- | :-- | :-- |
| `model` | string | Model ID | See model list above |
| `messages` | array | Message list | See message format below |
| `stream` | boolean | Enable streaming | `true`, `false` |
| `reasoning_effort` | string | Reasoning effort | `none`, `minimal`, `low`, `medium`, `high`, `xhigh` |
| `temperature` | number | Sampling temperature | `0` ~ `2` |
| `top_p` | number | Nucleus sampling | `0` ~ `1` |
| `tools` | array | Tool definitions | OpenAI function tools |
| `tool_choice` | string/object | Tool choice | `auto`, `required`, `none`, or a specific tool |
| `parallel_tool_calls` | boolean | Allow parallel tool calls | `true`, `false` |
| `video_config` | object | **Video model only** | Supported: `grok-imagine-1.0-video` |
| └─ `aspect_ratio` | string | Video aspect ratio | `16:9`, `9:16`, `1:1`, `2:3`, `3:2`, `1280x720`, `720x1280`, `1792x1024`, `1024x1792`, `1024x1024` |
| └─ `video_length` | integer | Video length (seconds) | `6` ~ `30` |
| └─ `resolution_name` | string | Resolution | `480p`, `720p` |
| └─ `preset` | string | Style preset | `fun`, `normal`, `spicy`, `custom` |
| `image_config` | object | **Image models only** | Supported: `grok-imagine-1.0` / `grok-imagine-1.0-fast` / `grok-imagine-1.0-edit` |
| └─ `n` | integer | Number of images | `1` ~ `10` |
| └─ `size` | string | Image size | `1280x720`, `720x1280`, `1792x1024`, `1024x1792`, `1024x1024` |
| └─ `response_format` | string | Response format | `url`, `b64_json`, `base64` |

**Message format (messages)**:

| Field | Type | Description |
| :-- | :-- | :-- |
| `role` | string | `developer`, `system`, `user`, `assistant` |
| `content` | string/array | Plain text or multimodal array |

**Multimodal content block types (content array)**:

| type | Description | Example |
| :-- | :-- | :-- |
| `text` | Text | `{"type": "text", "text": "Describe this image"}` |
| `image_url` | Image URL | `{"type": "image_url", "image_url": {"url": "https://..."}}` |
| `input_audio` | Audio | `{"type": "input_audio", "input_audio": {"data": "https://..."}}` |
| `file` | File | `{"type": "file", "file": {"file_data": "https://..."}}` |

**Notes**:

- `image_url/input_audio/file` only supports URL or Data URI (`data:<mime>;base64,...`); raw base64 will be rejected.
- `reasoning_effort`: `none` disables thinking output; any other value enables it.
- Tool calling is **prompt-based + client-executed**: the model emits `<tool_call>{...}</tool_call>` and the server parses it into `tool_calls`; tools are not executed server-side.
- `grok-imagine-1.0-fast` works similarly to the imagine waterfall stream, and can be called directly via `/v1/chat/completions`. Its `n/size/response_format` are globally controlled by the server's `[imagine_fast]` config.
- `grok-imagine-1.0-fast` streaming output in `/chat/completions` only returns the final image, hiding intermediate preview images.
- `grok-imagine-1.0-fast` streaming URL output will retain the original image filename (without appending `-final`).
- `grok-imagine-1.0-edit` requires an image; if multiple are provided, the **last 3** images and last text are used.
- `grok-imagine-1.0-video` supports text-to-video and image-to-video via `image_url` (**only the first image is used**).
- Any other parameters will be discarded and ignored.

<br>

</details>

<br>

### `POST /v1/responses`

> OpenAI Responses API compatible endpoint (subset)

```bash
curl http://localhost:8000/v1/responses \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $GROK2API_API_KEY" \
  -d '{
    "model": "grok-4",
    "input": "Explain quantum tunneling",
    "stream": true
  }'
```

<details>
<summary>Supported request parameters</summary>

<br>

| Field | Type | Description |
| :-- | :-- | :-- |
| `model` | string | Model ID |
| `input` | string/array | Input content (string, message array, or multimodal blocks) |
| `instructions` | string | System instructions |
| `stream` | boolean | Enable streaming |
| `temperature` | number | Sampling temperature |
| `top_p` | number | Nucleus sampling |
| `tools` | array | Tool definitions (function tools; built-in tool types listed below) |
| `tool_choice` | string/object | Tool choice (auto/required/none or a specific tool) |
| `parallel_tool_calls` | boolean | Allow parallel tool calls |
| `reasoning` | object | Reasoning options (supports `effort`) |
| └─ `effort` | string | Reasoning effort | `none`, `minimal`, `low`, `medium`, `high`, `xhigh` |

**Notes**:

- Built-in tools `web_search` / `file_search` / `code_interpreter` are mapped to function tools for **tool call emission only**; hosted tool execution is not performed.
- Streaming includes `response.output_text.*` and `response.function_call_arguments.*` events.

<br>

</details>

<br>

### `POST /v1/images/generations`

> Image generation endpoint

```bash
curl http://localhost:8000/v1/images/generations \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $GROK2API_API_KEY" \
  -d '{
    "model": "grok-imagine-1.0",
    "prompt": "A cat floating in space",
    "n": 1
  }'
```

<details>
<summary>Supported request parameters</summary>

<br>

| Field | Type | Description | Allowed values |
| :-- | :-- | :-- | :-- |
| `model` | string | Image model ID | `grok-imagine-1.0` |
| `prompt` | string | Prompt | - |
| `n` | integer | Number of images | `1` - `10` (streaming: `1` or `2` only) |
| `size` | string | Image size / aspect ratio (experimental method) | `1024x1024`, `1280x720`, `720x1280`, `1792x1024`, `1024x1792`, `16:9`, `9:16`, `1:1`, `2:3`, `3:2` |
| `concurrency` | integer | Parallel upstream calls (experimental method) | `1` - `3` (default `1`) |
| `stream` | boolean | Enable streaming | `true`, `false` |
<<<<<<< HEAD
| `response_format` | string | Output format | `url`, `base64`, `b64_json` (defaults to `app.image_format`) |

Notes:
- when `grok.image_generation_method=imagine_ws_experimental`, `stream=true` uses SSE realtime image events (`image_generation.partial_image` then `image_generation.completed`) and keeps SSE semantics even on fallback.
- `size` is normalized to aspect ratios: `1024x576/1280x720/1536x864 -> 16:9`, `576x1024/720x1280/864x1536 -> 9:16`, `1024x1024/512x512 -> 1:1`, `1024x1536/1024x1792/512x768/768x1024 -> 2:3`, `1536x1024/1792x1024/768x512/1024x768 -> 3:2`; unsupported values default to `2:3`.
- any other parameters will be discarded and ignored.
=======
| `size` | string | Image size | `1280x720`, `720x1280`, `1792x1024`, `1024x1792`, `1024x1024` |
| `quality` | string | Image quality | - (not supported) |
| `response_format` | string | Response format | `url`, `b64_json`, `base64` |
| `style` | string | Style | - (not supported) |

**Notes**:

- `quality` and `style` are OpenAI compatibility placeholders and are not customizable yet.
- If more than 3 images are provided, only the **last 3** are used.

<br>

</details>

<br>

### `POST /v1/images/edits`

> Image edit endpoint (multipart/form-data)

```bash
curl http://localhost:8000/v1/images/edits \
  -H "Authorization: Bearer $GROK2API_API_KEY" \
  -F "model=grok-imagine-1.0-edit" \
  -F "prompt=Make the image clearer" \
  -F "image=@/path/to/image.png" \
  -F "n=1"
```

<details>
<summary>Supported request parameters</summary>

<br>

| Field | Type | Description | Allowed values |
| :-- | :-- | :-- | :-- |
| `model` | string | Image model ID | `grok-imagine-1.0-edit` |
| `prompt` | string | Edit prompt | - |
| `image` | file | Source image | `png`, `jpg`, `webp` |
| `n` | integer | Number of images | `1` - `10` (streaming: `1` or `2` only) |
| `stream` | boolean | Enable streaming | `true`, `false` |
| `size` | string | Image size | `1280x720`, `720x1280`, `1792x1024`, `1024x1792`, `1024x1024` |
| `quality` | string | Image quality | - (not supported) |
| `response_format` | string | Response format | `url`, `b64_json`, `base64` |
| `style` | string | Style | - (not supported) |

**Notes**:

- `quality` and `style` are OpenAI compatibility placeholders and are not customizable yet.

<br>

</details>

<br>

### `POST /v1/videos`

> Video generation endpoint (OpenAI videos.create compatible)

```bash
curl http://localhost:8000/v1/videos \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $GROK2API_API_KEY" \
  -d '{
    "model": "grok-imagine-1.0-video",
    "prompt": "Neon rainy street at night, cinematic slow tracking shot",
    "size": "1792x1024",
    "seconds": 18,
    "quality": "standard"
  }'
```

<details>
<summary>Supported request parameters</summary>

<br>

| Field | Type | Description | Allowed values |
| :-- | :-- | :-- | :-- |
| `model` | string | Video model | `grok-imagine-1.0-video` |
| `prompt` | string | Video prompt | - |
| `size` | string | Frame size (mapped to aspect_ratio) | `1280x720`, `720x1280`, `1792x1024`, `1024x1792`, `1024x1024` |
| `seconds` | integer | Target duration (seconds) | `6` ~ `30` |
| `quality` | string | Video quality (mapped to resolution) | `standard`, `high` |
| `image_reference` | object/string | Reference image (optional) | `{"image_url":"https://..."}` or Data URI |
| `input_reference` | file | multipart reference image (optional) | `png`, `jpg`, `webp` |

**Notes**:

- Server-side chain extension now supports 6~30 seconds automatically, so **`/v1/video/extend` is not required**.
- `quality=standard` maps to `480p`; `quality=high` maps to `720p`.
- For basic-pool requests at `720p`, generation falls back to `480p` first, then upscales according to `video.upscale_timing`.
- If both `image_reference` and `input_reference` are provided, references are processed in order; the video pipeline uses the first image only.
>>>>>>> upstream/main

<br>

</details>

<br>

### `GET /v1/images/method`
> Get the active image-generation backend mode (used by `/chat` and `/admin/chat` to toggle the experimental waterfall UI).

```bash
curl http://localhost:8000/v1/images/method \
  -H "Authorization: Bearer $GROK2API_API_KEY"
```

Response example:
```json
{ "image_generation_method": "legacy" }
```

`image_generation_method` values:
- `legacy`
- `imagine_ws_experimental`

### `POST /v1/images/edits`
> Image edit endpoint (`multipart/form-data`)

```bash
curl http://localhost:8000/v1/images/edits \
  -H "Authorization: Bearer $GROK2API_API_KEY" \
  -F "model=grok-imagine-1.0-edit" \
  -F "prompt=Add sunglasses to this cat" \
  -F "image=@./cat.png" \
  -F "n=1" \
  -F "response_format=url"
```

<details>
<summary>Supported request parameters</summary>

<br>

| Field | Type | Description | Allowed values |
| :--- | :--- | :--- | :--- |
| `model` | string | Image model ID | `grok-imagine-1.0-edit` |
| `prompt` | string | Edit prompt | - |
| `image` | file[] | Source image(s), up to 16 files | `png`, `jpg`, `jpeg`, `webp` |
| `n` | integer | Number of images | `1` - `10` (streaming: `1` or `2` only) |
| `stream` | boolean | Enable streaming | `true`, `false` |
| `response_format` | string | Output format | `url`, `base64`, `b64_json` (defaults to `app.image_format`) |

Note: `mask` is currently ignored.

<br>

</details>

<br>

### Admin API Compatibility Changes (FastAPI + Workers)

1. `GET /api/v1/admin/tokens` adds fields (additive, legacy-compatible):
   - `token_type`
   - `quota_known`
   - `heavy_quota`
   - `heavy_quota_known`
2. `POST /api/v1/admin/keys/update`:
   - Returns `404` when key does not exist.
3. Quota semantics:
   - `quota_known = false` means quota is unknown (e.g., `remaining_queries = -1`) and should not be treated as exhausted directly.

## Configuration

Config file: `data/config.toml`

> [!NOTE]
> In production or behind a reverse proxy, make sure `app.app_url` is a publicly accessible URL,
> otherwise file links may be incorrect or result in 403.

> [!TIP]
> **v2.0 config migration**: old configs are automatically migrated. The old `[grok]` section
> is mapped into the new config structure.

## Upgrade & Migration

When upgrading from older versions, the service will keep existing local data and migrate legacy files on startup:

- Legacy config: if `data/setting.toml` exists, it will be merged into `data/config.toml` (only fills missing keys or keys still set to defaults).
- Legacy cache dir: old `data/temp/{image,video}` will be migrated to `data/tmp/{image,video}` so unexpired caches are not lost.
- Legacy accounts (best-effort, one-time): after upgrade, existing tokens will automatically run a TOS + BirthDate + NSFW pass once (concurrency 10) to keep old accounts compatible.
- Docker: make sure `./data:/app/data` (and `./logs:/app/logs`) are mounted persistently, otherwise container rebuilds will lose local data.

| Module | Field | Key | Description | Default |
<<<<<<< HEAD
| :--- | :--- | :--- | :--- | :--- |
| **app** | `app_url` | App URL | External access URL for Grok2API (used for file links). | `http://127.0.0.1:8000` |
| | `admin_username` | Admin username | Username for the Grok2API admin panel. | `admin` |
| | `app_key` | Admin password | Password for the Grok2API admin panel. | `admin` |
| | `api_key` | API key | Bearer token required to call Grok2API. | `""` |
| | `image_format` | Image format | Output image format (`url`, `base64`, or `b64_json`). | `url` |
| | `video_format` | Video format | Output video format (url only). | `url` |
| **grok** | `temporary` | Temporary chat | Enable temporary conversation mode. | `true` |
| | `stream` | Streaming | Enable streaming by default. | `true` |
| | `thinking` | Thinking chain | Enable model thinking output. | `true` |
| | `dynamic_statsig` | Dynamic fingerprint | Enable dynamic Statsig value generation. | `true` |
| | `filter_tags` | Filter tags | Auto-filter special tags in Grok responses. | `["xaiartifact", "xai:tool_usage_card", "grok:render"]` |
| | `video_poster_preview` | Video poster preview | Replace `<video>` tags in responses with a clickable poster preview image. | `false` |
| | `timeout` | Timeout | Timeout for Grok requests (seconds). | `120` |
| | `base_proxy_url` | Base proxy URL | Base service address proxying Grok official site. | `""` |
| | `asset_proxy_url` | Asset proxy URL | Proxy URL for Grok static assets (images/videos). | `""` |
| | `cf_clearance` | CF Clearance | Cloudflare clearance cookie for verification. | `""` |
| | `max_retry` | Max retries | Max retries on Grok request failure. | `3` |
| | `retry_status_codes` | Retry status codes | HTTP status codes that trigger retry. | `[401, 429, 403]` |
| | `image_generation_method` | Image generation method | Image invoke method (`legacy` is stable default; `imagine_ws_experimental` is experimental). | `legacy` |
| |  |  | Backward-compatible aliases (`imagine_ws`, `experimental`, `new`, `new_method`) are automatically normalized to `imagine_ws_experimental`. |  |
| **token** | `auto_refresh` | Auto refresh | Enable automatic token refresh. | `true` |
| | `refresh_interval_hours` | Refresh interval | Token refresh interval (hours). | `8` |
| | `fail_threshold` | Failure threshold | Consecutive failures before a token is disabled. | `5` |
| | `save_delay_ms` | Save delay | Debounced save delay for token changes (ms). | `500` |
| | `reload_interval_sec` | Consistency refresh | Token state refresh interval in multi-worker setups (sec). | `30` |
| **cache** | `enable_auto_clean` | Auto clean | Enable cache auto clean; cleanup when exceeding limit. | `true` |
| | `limit_mb` | Cleanup threshold | Cache size threshold (MB) that triggers cleanup. | `1024` |
| | `keep_base64_cache` | Keep base64 cache | Keep downloaded image/video cache files when returning Base64 (avoid “local cache = 0”). | `true` |
| **performance** | `assets_max_concurrent` | Assets concurrency | Concurrency cap for assets upload/download/list. Recommended 25. | `25` |
| | `media_max_concurrent` | Media concurrency | Concurrency cap for video/media generation. Recommended 50. | `50` |
| | `usage_max_concurrent` | Usage concurrency | Concurrency cap for usage queries. Recommended 25. | `25` |
| | `assets_delete_batch_size` | Asset cleanup batch | Batch concurrency for online asset deletion. Recommended 10. | `10` |
| | `admin_assets_batch_size` | Admin cleanup batch | Batch concurrency for admin asset stats/cleanup. Recommended 10. | `10` |
| **register** | `worker_domain` | Worker domain | Temp-mail Worker domain (without `https://`). | `""` |
| | `email_domain` | Email domain | Temp-mail domain, e.g. `example.com`. | `""` |
| | `admin_password` | Worker admin password | Admin password/key for the temp-mail Worker panel. | `""` |
| | `yescaptcha_key` | YesCaptcha key | Optional. Prefer YesCaptcha when set. | `""` |
| | `solver_url` | Solver URL | Local Turnstile solver URL. | `http://127.0.0.1:5072` |
| | `solver_browser_type` | Solver browser | `chromium` / `chrome` / `msedge` / `camoufox`. | `camoufox` |
| | `solver_threads` | Solver threads | Threads when auto-starting solver. | `5` |
| | `register_threads` | Register concurrency | Registration concurrency. | `10` |
| | `default_count` | Default count | Default register count if not specified in UI. | `100` |
| | `auto_start_solver` | Auto start solver | Auto-start local solver when using localhost endpoint. | `true` |
| | `solver_debug` | Solver debug | Enable solver debug logging. | `false` |
| | `max_errors` | Max errors | Stop the job after this many failures (0 = auto). | `0` |
| | `max_runtime_minutes` | Max runtime | Stop the job after N minutes (0 = unlimited). | `0` |
=======
| :-- | :-- | :-- | :-- | :-- |
| **app** | `app_url` | App URL | External base URL used for file links. | `""` |
|  | `app_key` | Admin password | Login password for admin panel. | `grok2api` |
|  | `api_key` | API key | Optional API key for access (comma-separated string or array). | `""` |
|  | `function_enabled` | Function mode | Enable function pages/features. | `false` |
|  | `function_key` | Function key | Access key for function endpoints/pages (optional). | `""` |
|  | `image_format` | Image format | `url` or `base64`. | `url` |
|  | `video_format` | Video format | `html` or `url` (processed link). | `html` |
|  | `temporary` | Temporary chat | Enable temporary chat mode. | `true` |
|  | `disable_memory` | Disable memory | Disable Grok memory. | `true` |
|  | `stream` | Stream | Enable streaming by default. | `true` |
|  | `thinking` | Thinking | Enable reasoning output by default. | `true` |
|  | `dynamic_statsig` | Dynamic statsig | Generate dynamic Statsig values. | `true` |
|  | `custom_instruction` | Custom instruction | Multi-line text passed through as Grok `customPersonality`. | `""` |
|  | `filter_tags` | Filter tags | Filter special tags in responses. | `["xaiartifact","xai:tool_usage_card","grok:render"]` |
| **proxy** | `base_proxy_url` | Base proxy URL | Proxy to Grok web. | `""` |
|  | `asset_proxy_url` | Asset proxy URL | Proxy to Grok assets (img/video). | `""` |
|  | `cf_cookies` | CF cookies | Full cookie string written by FlareSolverr refresh. | `""` |
|  | `skip_proxy_ssl_verify` | Skip proxy SSL verify | Enable when proxy uses a self-signed cert (proxy only; upstream TLS is still verified). | `false` |
|  | `enabled` | CF auto refresh | Enable Cloudflare auto refresh. | `false` |
|  | `flaresolverr_url` | FlareSolverr URL | FlareSolverr HTTP endpoint. | `""` |
|  | `refresh_interval` | Refresh interval | Refresh cf_clearance interval (seconds). | `3600` |
|  | `timeout` | Challenge timeout | CF challenge timeout (seconds). | `60` |
|  | `cf_clearance` | CF clearance | Cloudflare clearance cookie. | `""` |
|  | `browser` | Browser fingerprint | curl_cffi fingerprint (e.g. chrome136). | `chrome136` |
|  | `user_agent` | User-Agent | HTTP User-Agent string. | `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/136.0.0.0 Safari/537.36` |
| **retry** | `max_retry` | Max retry | Max retries for upstream failures. | `3` |
|  | `retry_status_codes` | Retry codes | HTTP status codes that trigger retry. | `[401, 429, 403]` |
|  | `reset_session_status_codes` | Reset session codes | HTTP status codes that trigger session reset (proxy rotation). | `[403]` |
|  | `retry_backoff_base` | Backoff base | Retry backoff base seconds. | `0.5` |
|  | `retry_backoff_factor` | Backoff factor | Exponential backoff factor. | `2.0` |
|  | `retry_backoff_max` | Backoff max | Max delay per retry (seconds). | `20.0` |
|  | `retry_budget` | Retry budget | Max total retry time (seconds). | `60.0` |
| **token** | `auto_refresh` | Auto refresh | Enable token auto refresh. | `true` |
|  | `refresh_interval_hours` | Refresh interval | Basic token refresh interval (hours). | `8` |
|  | `super_refresh_interval_hours` | Super refresh interval | Super token refresh interval (hours). | `2` |
|  | `fail_threshold` | Fail threshold | Consecutive failures to disable. | `5` |
|  | `save_delay_ms` | Save delay | Merge write delay (ms). | `500` |
|  | `usage_flush_interval_sec` | Usage flush interval | Minimum interval to flush usage fields to DB (seconds). | `5` |
|  | `reload_interval_sec` | Reload interval | Multi-worker token reload interval (seconds). | `30` |
| **cache** | `enable_auto_clean` | Auto clean | Enable cache auto cleanup. | `true` |
|  | `limit_mb` | Size limit | Cleanup threshold (MB). | `512` |
| **chat** | `concurrent` | Concurrency | Reverse chat concurrency limit. | `50` |
|  | `timeout` | Timeout | Reverse chat timeout (seconds). | `60` |
|  | `stream_timeout` | Stream timeout | Stream idle timeout (seconds). | `60` |
| **image** | `timeout` | Timeout | WebSocket timeout (seconds). | `60` |
|  | `stream_timeout` | Stream timeout | WS stream idle timeout (seconds). | `60` |
|  | `final_timeout` | Final timeout | Seconds to wait for final image. | `15` |
|  | `blocked_grace_seconds` | Blocked grace | Grace seconds for suspected moderation. | `10` |
|  | `nsfw` | NSFW | Enable NSFW. | `true` |
|  | `medium_min_bytes` | Medium min bytes | Min bytes for medium image. | `30000` |
|  | `final_min_bytes` | Final min bytes | Min bytes for final image. | `100000` |
|  | `blocked_parallel_attempts` | Parallel attempts | Parallel retries on suspected block. | `5` |
|  | `blocked_parallel_enabled` | Parallel enabled | Enable parallel retries. | `true` |
| **imagine_fast** | `n` | Count | Applies to grok-imagine-1.0-fast only. | `1` |
|  | `size` | Size | `1280x720` / `720x1280` / `1792x1024` / `1024x1792` / `1024x1024` | `1024x1024` |
|  | `response_format` | Response format | `url` / `b64_json` / `base64` | `url` |
| **video** | `concurrent` | Concurrency | Reverse video concurrency limit. | `100` |
|  | `timeout` | Timeout | Reverse video timeout (seconds). | `60` |
|  | `stream_timeout` | Stream timeout | Stream idle timeout (seconds). | `60` |
|  | `upscale_timing` | Upscale timing | Basic-pool 720p upscale mode: `single` (after each extension round) / `complete` (after all rounds). | `complete` |
| **voice** | `timeout` | Timeout | Voice request timeout (seconds). | `60` |
| **asset** | `upload_concurrent` | Upload concurrency | Upload concurrency. | `100` |
|  | `upload_timeout` | Upload timeout | Upload timeout (seconds). | `60` |
|  | `download_concurrent` | Download concurrency | Download concurrency. | `100` |
|  | `download_timeout` | Download timeout | Download timeout (seconds). | `60` |
|  | `list_concurrent` | List concurrency | Asset list concurrency. | `100` |
|  | `list_timeout` | List timeout | Asset list timeout (seconds). | `60` |
|  | `list_batch_size` | List batch size | Tokens per list batch. | `50` |
|  | `delete_concurrent` | Delete concurrency | Asset delete concurrency. | `100` |
|  | `delete_timeout` | Delete timeout | Asset delete timeout (seconds). | `60` |
|  | `delete_batch_size` | Delete batch size | Tokens per delete batch. | `50` |
| **nsfw** | `concurrent` | Concurrency | NSFW batch concurrency. | `60` |
|  | `batch_size` | Batch size | NSFW batch size. | `30` |
|  | `timeout` | Timeout | NSFW timeout (seconds). | `60` |
| **usage** | `concurrent` | Concurrency | Usage batch concurrency. | `100` |
|  | `batch_size` | Batch size | Usage batch size. | `50` |
|  | `timeout` | Timeout | Usage timeout (seconds). | `60` |
>>>>>>> upstream/main

<br>

## Fixes In This Release

- Fixed token page `refreshStatus` relying on global `event`; now passes button reference explicitly.
- Added unified token normalization (`normalizeSsoToken`) to fix `sso=` dedupe/import/batch-selection inconsistencies.
- Fixed API key update to return `404` for non-existent keys instead of false success.
- Improved token/key page error messages by surfacing backend details (`detail/error/message`).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=TQZHR/grok2api&type=Timeline)](https://star-history.com/#TQZHR/grok2api&Timeline)
