# custom_sub_v2 · 技术设计文档

> 文章 → 多场景讲解短视频（1080p / 30fps）的端到端自动化系统
>
> 版本：v0.1.0 · 文档生成日期：2026-05-12

---

## 0. 文档导读

| 章节 | 内容 | 适合读者 |
|------|------|----------|
| [§1 项目概述](#1-项目概述) | 一段话讲清楚做什么 | 所有人 |
| [§2 典型 Use Case](#2-典型-use-case) | 5 个核心使用场景 | PM / 客户 / 一线 |
| [§3 整体方案](#3-整体方案) | 架构图 + 模块划分 + 数据流 | 架构师 / 后端 |
| [§4 关键技术细节](#4-关键技术细节) | 5 步流水线的实现拆解 | 后端 / 算法 |
| [§5 典型 Use Case 时序图](#5-典型-use-case-时序图) | 5 张端到端 Mermaid 时序 | 全员 |
| [§6 数据模型](#6-数据模型) | 状态机、目录结构、JSON Schema | 后端 |
| [§7 API 与 CLI 表面](#7-api-与-cli-表面) | REST 路由 + CLI 命令 | 前端 / 集成方 |
| [§8 配置与部署](#8-配置与部署) | 环境变量、运行依赖、启动方式 | SRE / DevOps |
| [§9 已知限制与产品化路线](#9-已知限制与产品化路线) | 不能做的事 / 下一步 | PM / 架构师 |

---

## 1. 项目概述

**custom_sub_v2** 是一个把一篇中文长文，自动转换成多场景讲解短视频（1080p / 30fps，可配置）的端到端工具。它把这条原本需要「编剧 + 配音员 + 动画师 + 剪辑师」四个角色协作的链路，封装成一条可一键触发的 5 步流水线，并通过 FastAPI / Click CLI / React Web UI 三种入口对外开放。

**核心价值**

- **一文成片**：输入一篇 Markdown / 纯文本文章 + 一句风格要求，几分钟内得到带配音和字幕的 MP4。
- **可干预**：每个 scene 都是一份独立的 React 组件代码，可由 LLM 写、也可由人改、还可以再次调用 LLM 修。
- **可重现**：所有动画基于「帧号」而非「时间」，渲染过程是确定性的，可重跑、可分布式。
- **可外发**：除了视频，还提供完整的 React 工程 ZIP，让用户拿去二次开发或部署。

**技术栈一览**

```text
后端：Python 3.11+ · FastAPI · Pydantic v2 · httpx · aiofiles · Click
LLM：OpenRouter (Claude Sonnet) · Claude Agent SDK
TTS：阿里云 DashScope CosyVoice
前端生成：Vite · React 18 · TypeScript（多入口工程）
渲染：Playwright (Chromium headless) · ffmpeg (libx264 + AAC)
Web UI：React 18 · @xyflow/react · SSE
```

---

## 2. 典型 Use Case

> 下面 5 个场景从「最常见」到「最精细」排序，覆盖了系统设计针对的全部交互模式。

### UC-1 · 一键生成（最常见）

**角色**：内容运营 / 自媒体作者
**场景**：把一篇公众号文章直接生成一个 60–90 秒的解说短视频。

```text
用户准备一篇 markdown 文章 → 调用 POST /api/sessions
      → 系统返回 proj_xxx → 用户在 Web UI 等待进度条
      → 完成后下载 output.mp4
```

**关键点**

- 用户不需要懂前端 / 动画 / TTS，全部细节由系统封装。
- 默认风格、默认音色、默认 1920×1080@30fps。

### UC-2 · 带要求生成

**角色**：内容运营 / KOL 团队
**场景**：希望视频满足某些主观要求，比如「3 个场景、轻松幽默、强调案例」。

```text
POST /api/sessions
  body: { article, requirements: "3 个场景，轻松幽默，强调真实案例" }
```

**关键点**

- `requirements` 会被原样拼到 Scriptwriter 的 system + user prompt 中，影响 scene 拆分与字幕风格。
- 同样的 article + 不同的 requirements 会产生完全不同的脚本与画面。

### UC-3 · 看效果不满意 → Resume 修改

**角色**：内容运营 / 视觉设计师
**场景**：成片出来了，但觉得「整体偏暗」「字幕太小」「第二个场景图标不合适」。

```text
POST /api/sessions/{proj_id}/resume
  body: { prompt: "背景换成浅色调，字幕加大到 32px，第二个场景换成柱状图" }
```

**关键点**

- 不重跑 Script、不重跑 TTS、只重跑 Animation + Render + Package。
- `version` 自增，旧版日志保留；当前实现会把 prompt 应用到所有 scene。
- 适合「整体风格性调整」，不适合「我只想改第 2 个场景」（这是 P2 改进项）。

### UC-4 · CLI 批量生成（自动化 / CI）

**角色**：数据 / 算法 / 内容工程
**场景**：把若干篇文章批量生成视频，作为定时任务跑。

```bash
# 批量提交
for f in articles/*.md; do
  custom-sub-v2 submit "$f" -r "知识科普风格" --no-wait
done

# 跟进所有会话
custom-sub-v2 list

# 单独看某个项目
custom-sub-v2 progress proj_xxxx
```

**关键点**

- CLI 等价于 REST，但便于 shell 编排。
- `--no-wait` 让脚本立即返回，配合后续 `progress` 检查。

### UC-5 · 拿到工程包后二次开发

**角色**：前端开发 / 动画设计师
**场景**：自动生成的画面 60% 满意，但想自己改最后一个 scene 的动画细节。

```bash
# 通过 API 下载工程
curl -O http://server/api/sessions/proj_xxxx/download
unzip custom_sub_v2_proj_xxxx_project.zip
cd project
npm install
npm run dev
# 浏览器打开 scene03.html?frame=60 查看 / 修改
```

**关键点**

- 输出的工程是完整的 Vite 多入口项目，可在本地开发预览。
- 改完后可以本地 build，也可以通过将代码塞回 sessions 目录后调用 `POST /api/sessions/{id}/render` 重新渲染。

---

## 3. 整体方案

### 3.1 系统上下文图

```mermaid
flowchart LR
  subgraph Clients["客户端"]
    A1[Web UI<br/>React]
    A2[CLI<br/>Click]
    A3[REST 客户端<br/>curl / SDK]
  end

  subgraph Server["custom_sub_v2 进程（FastAPI）"]
    B1[API Routes<br/>+ SSE 日志]
    B2[Pipeline Orchestrator<br/>asyncio.Task]
    B3[Session Manager<br/>本地文件]
    B4[Per-Project Logger]
  end

  subgraph External["外部服务"]
    C1[OpenRouter<br/>Claude Sonnet]
    C2[DashScope<br/>CosyVoice TTS]
    C3[Claude Agent SDK<br/>子进程 npx/claude]
  end

  subgraph LocalRT["本地运行时"]
    D1[Vite Dev Server<br/>每会话一个]
    D2[Playwright<br/>Chromium Headless]
    D3[ffmpeg]
    D4[Filesystem<br/>sessions/proj_xxx/]
  end

  A1 --> B1
  A2 --> B1
  A3 --> B1
  B1 --> B2
  B1 --> B3
  B2 --> B3
  B2 --> B4
  B2 -- "生成脚本" --> C1
  B2 -- "合成语音" --> C2
  B2 -- "生成动画代码" --> C3
  B2 -- "渲染" --> D1
  B2 -- "截帧" --> D2
  B2 -- "编码" --> D3
  B3 --> D4
  B4 --> D4
```

### 3.2 模块结构

```text
src/custom_sub_v2/
├── config.py              # Pydantic Settings：所有可配置项
├── main.py                # FastAPI 应用入口
├── cli.py                 # Click CLI（七个子命令）
├── api/
│   ├── models.py          # Pydantic 请求/响应模型 + 枚举
│   └── routes.py          # 13 个 REST 路由 + 1 路 SSE
├── services/
│   ├── logger.py          # 每项目独立 logger，支持 SSE 流
│   ├── session.py         # 双 ID 会话管理（文件持久化）
│   ├── scriptwriter.py    # OpenRouter 直调，生成 subtitles.json
│   ├── tts.py             # DashScope CosyVoice 合成 + 时长回填
│   ├── animator.py        # Claude Agent SDK 生成动画代码
│   ├── renderer.py        # Playwright 截帧 + ffmpeg 编码
│   └── pipeline.py        # 5 步流水线编排 + Resume + 自愈
└── templates/
    └── project_base/      # 多入口 Vite + React 工程基座
```

### 3.3 关键设计决策

| 决策 | 选择 | 取舍 |
|------|------|------|
| 渲染范式 | 帧号驱动（page.goto?frame=N） | 牺牲渲染速度，换取确定性 / 可分布式 |
| 工程组织 | 多入口 Vite + 共享 App.tsx | 共享依赖，避免每 scene 一次 npm install |
| 动画生成 | Claude Agent SDK 直接改文件 | 牺牲沙箱安全，换取灵活度（产品化必须沙箱化） |
| LLM 调用 | OpenRouter 直调 + Agent SDK 双轨 | Scriptwriter 用直调（轻），Animator 用 Agent SDK（重） |
| 状态持久化 | 本地文件 status.json | 牺牲并发与扩展性，换取零部署成本 |
| 任务调度 | asyncio.Task + 进程内字典 | 单机简单，无法跨副本 |
| 失败处理 | 渲染失败 → Agent 自愈 3 次 | 兜底自动化，但可能死循环 |

---

## 4. 关键技术细节

### 4.1 Step 1 · Scriptwriter（文章 → subtitles.json）

**职责**：把任意长度的中文文章，转成符合短视频规范的 scene 数组。

```mermaid
flowchart LR
  A[article.txt] --> B[拼 system+user prompt]
  B --> C[httpx POST openrouter.ai/api/v1/chat/completions]
  C --> D[Claude Sonnet 返回 JSON 文本]
  D --> E[剥离 markdown 代码块]
  E --> F[_repair_json: 修引号 / 全角符号]
  F --> G[json.loads]
  G --> H[写 sessions/proj_xxx/subtitles.json]
```

**System Prompt 要点**（参见 `scriptwriter.py` 顶部常量）：

- 强约束：每条字幕 ≤25 汉字、subtitles 数组 ≤4、不允许双引号
- 强约束：中英文之间加半角空格、标点用全角
- 输出要求：直接 JSON，不要 markdown
- 视频结构：开头吸引点 → 核心论点 → 结尾 CTA

**JSON 修复策略**（`_repair_json`）：

- 检测每行 `"key": "value"` 模式，剔除 value 中的非法引号
- 把 value 之外的全角逗号 / 冒号替换为半角

**配置**

| 环境变量 | 默认值 | 说明 |
|----------|--------|------|
| `OPENROUTER_API_KEY` | （必填） | API Key |
| `OPENROUTER_SCRIPTWRITER_MODEL` | `anthropic/claude-sonnet-4-20250514` | 写稿模型 |
| `temperature` | 0.7（写死） | 创造性 |
| `max_tokens` | 8192（写死） | 上限 |

### 4.2 Step 2 · TTS（subtitles.json → audio/*.mp3）

**职责**：为每条字幕合成中文 MP3，并把真实时长回填进 subtitles.json。

```mermaid
flowchart TD
  A[读 subtitles.json] --> B{遍历每个 scene}
  B --> C{遍历每条 subtitle}
  C --> D[DashScope SpeechSynthesizer.call text]
  D --> E[写 audio/sceneN-segM.mp3]
  E --> F[mutagen.MP3 读 duration_ms]
  F --> G[seg.duration_ms = N ms]
  G --> C
  B --> H[按 fps 推 start_frame / end_frame]
  H --> I[scene.total_frames = sum]
  I --> J[回写 subtitles.json]
```

**关键实现**

- 使用 `cosyvoice-v1` 模型，默认音色 `zhishuo`
- 用户配置的 `TTS_RATE` / `TTS_PITCH`（0–100）线性映射到引擎单位 0.5–2.0
- 通过 `run_in_executor` 把 SDK 的同步调用包装成 async
- 使用 mutagen 读真实时长，比按字符数估算更准；找不到时退化到「按文件大小估算」

**帧时序计算**（关键，决定后续渲染对齐）：

```python
fps = settings.video_fps  # default 30
current_frame = 0
for scene in scenes:
    scene_start = current_frame
    for seg in scene["subtitles"]:
        duration_frames = max(1, round(seg["duration_ms"] / 1000 * fps))
        seg["start_frame"] = current_frame
        seg["end_frame"] = current_frame + duration_frames
        current_frame += duration_frames
    scene["total_frames"] = current_frame - scene_start
```

**输出 schema 增量**

```json
{
  "subtitles": [{
    "file": "scene1-seg1.mp3",
    "text": "...",
    "duration_ms": 2340,
    "start_frame": 0,
    "end_frame": 70
  }],
  "total_frames": 280
}
```

### 4.3 Step 3 · Animator（subtitles.json → React 多入口工程）

**职责**：在「多入口 Vite + React + TS」基座上，为每个 scene 生成精美的帧驱动动画。

```mermaid
flowchart TD
  A[拷贝 templates/project_base 到 sessions/proj_xxx/project] --> B[为每个 scene 创建子目录]
  B --> C[写入默认 SceneContent.tsx]
  C --> D[写入 scene01.html / scene02.html ...]
  D --> E[改写 vite.config.ts 加多入口 rollupOptions]
  E --> F[npm install --prefer-offline 一次]
  F --> G{对每个 scene}
  G --> H[Claude Agent SDK query]
  H --> I[Agent 用 Write/Edit/Read/Bash 工具改 SceneXX/index.tsx]
  I --> G
```

**为什么用多入口而非单入口**

- 每个 scene 是独立的 HTML 文件，独立的 React 渲染上下文；Playwright 渲染时不会被其他 scene 干扰。
- 共享 `src/App.tsx` / `src/hooks/` / `src/utils/`，减少代码重复。
- npm install 只跑一次，节省时间和磁盘。

**Scene 入口模板**（自动生成）：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>...</head>
<body>
  <div id="root"></div>
  <script>window.__SCENE_CONFIG__ = { scene:1, name:"...", subtitles:[...], total_frames:280 };</script>
  <script>window.__SCENE_ID__ = "Scene01";</script>
  <script type="module" src="/src/main.tsx"></script>
</body>
</html>
```

**Agent 调用方式**（`animator.py:_generate_scene_animation`）：

```python
async for msg in query(
    prompt=scene_prompt,
    options=ClaudeCodeOptions(
        model=settings.openrouter_model,           # claude-sonnet-4-...
        cwd=str(project_dir),                       # 限定工作目录
        system_prompt=ANIMATOR_SYSTEM_PROMPT,       # 帧驱动动画严格规约
        allowed_tools=["Write", "Edit", "Read", "Bash"],
        max_turns=20,                               # 防失控
        permission_mode="bypassPermissions",        # ⚠️ 产品化必须收紧
        env={
            "ANTHROPIC_AUTH_TOKEN": settings.openrouter_api_key,
            "ANTHROPIC_BASE_URL":   "https://openrouter.ai/api",
            "ANTHROPIC_API_KEY":    "",
        },
    ),
):
    ...
```

**System Prompt 核心约束**

- ❌ 禁止：CSS transition / animation / setTimeout / setInterval / requestAnimationFrame / GSAP
- ✅ 必须：基于 `useCurrentFrame()` + `interpolate()` + `spring()`
- ✅ 每场景 ≥ 5 个视觉元素、≥ 3 种动画
- ✅ 70% 视觉元素是图形/图标，文字 ≤ 30%

> **为什么不允许时间动画**：渲染是「逐帧 navigate → 截图」的，时间相关动画在每次新页面加载时会重置为 0，无法对齐预期帧。

### 4.4 Step 4 · Renderer（React 工程 → output.mp4）

**职责**：把生成好的 Vite 工程渲染成 MP4，并合成音轨。

```mermaid
flowchart TD
  A[找 free port] --> B[启动 npx vite --port N --host 127.0.0.1]
  B --> C[轮询 http GET 等待 Vite ready]
  C --> D{遍历 scenes}
  D --> E[Playwright launch Chromium headless]
  E --> F{遍历 0..total_frames-1}
  F --> G[page.goto scenes/sceneNN.html?mode=render&frame=K&fps=30]
  G --> H[wait_for_function window.__SCENE_READY__]
  H --> I[page.screenshot frame_KKKKKK.png]
  I --> F
  F --> J[ffmpeg adelay/amix 合成 scene_audio.mp3]
  J --> K[ffmpeg libx264 + AAC 合成 sceneN.mp4]
  K --> D
  D --> L[ffmpeg concat 全部 sceneN.mp4 → output.mp4]
  L --> M[关闭 Vite 进程]
```

**两条关键 ffmpeg 命令**

1. **单 scene 视频 + 音轨合成**

```bash
ffmpeg -y \
  -framerate 30 -i frames_dir/frame_%06d.png \
  -i scene_audio.mp3 \
  -c:v libx264 -preset medium -crf 18 -pix_fmt yuv420p \
  -c:a aac -b:a 128k -shortest \
  sceneN.mp4
```

2. **多 scene 拼接为最终视频**（无重新编码）

```bash
ffmpeg -y -f concat -safe 0 -i concat_list.txt -c copy output.mp4
```

**字幕音轨时序对齐**

```bash
# 对每条 subtitle 用 adelay 延迟到对应起始帧（毫秒），再用 amix 叠加
filter_complex="
  [0]adelay=0|0[a0];
  [1]adelay=2333|2333[a1];     # start_frame=70, fps=30 → 2333ms
  [2]adelay=4866|4866[a2];
  [a0][a1][a2]amix=inputs=3:duration=longest[out]
"
```

**渲染时的就绪检测**（通过 `?mode=render` 参数告诉前端进入渲染态）：

```tsx
// project_base/src/App.tsx
useEffect(() => {
  if (isRendering()) {
    requestAnimationFrame(() => { window.__SCENE_READY__ = true })
  }
}, [frame])
```

Playwright 会 `wait_for_function("window.__SCENE_READY__ === true", timeout=5000)`，超时则等 100ms 兜底，再截图，再把 ready 标志重置为 false 准备下一帧。

**自愈机制**（`pipeline._fix_render_error`）：

```mermaid
flowchart LR
  A[render_all_scenes 抛错] --> B{attempt < 3 ?}
  B -- "是" --> C[Claude Agent 读 error 信息]
  C --> D[Agent 修改 SceneXX/index.tsx]
  D --> A
  B -- "否" --> E[Step Render = failed]
```

### 4.5 Step 5 · Package（项目目录 → ZIP）

**职责**：把可二次开发的 React 工程打包外发。

```python
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as zf:
    for root, dirs, files in project_dir.walk():
        dirs[:] = [d for d in dirs if d != "node_modules"]  # 排除依赖
        for file in files:
            zf.write(file_path, arcname)
```

**为什么排除 node_modules**：保持 ZIP 体积小（几 MB vs 数百 MB），用户拿到后自行 `npm install`。

### 4.6 Session 与 Logger

**Session 持久化**

- 每个项目一个目录：`sessions/proj_xxx/`
- 元数据放 `status.json`（aiofiles 异步读写，**无锁**）
- 双 ID：`proj_xxxx`（项目主键）+ `agent_xxxx`（保留给未来 Agent 关联）
- 每次状态变更全量重写 `status.json`

**Per-Project Logger**

- 每个项目一个 `logs/pipeline.log`
- Python `logging` 同时写文件 + console
- 通过 `tail -F` 风格的异步循环实现 SSE 流（`logger.stream()`）

### 4.7 并发控制

```python
_running_tasks: dict[str, asyncio.Task] = {}

async def start_pipeline(project_id):
    task = asyncio.create_task(_run_pipeline(project_id))
    _running_tasks[project_id] = task
    task.add_done_callback(lambda t: _running_tasks.pop(project_id, None))

async def stop_pipeline(project_id):
    task = _running_tasks.get(project_id)
    if task and not task.done():
        task.cancel()
        try: await task
        except asyncio.CancelledError: pass
    await session_manager.stop_session(project_id)
```

**局限**

- 单进程：跨副本无效
- 进程重启：丢失所有正在运行的任务（`status.json` 不会被自动恢复）
- 无队列：所有任务并发跑，机器吃满直接 OOM

---

## 5. 典型 Use Case 时序图

### 5.1 UC-1 · 一键生成（全链路）

```mermaid
sequenceDiagram
  autonumber
  actor U as 用户
  participant W as Web UI / CLI
  participant API as FastAPI Routes
  participant SM as SessionManager
  participant P as Pipeline (asyncio.Task)
  participant SW as Scriptwriter
  participant TTS as DashScope CosyVoice
  participant AN as Animator (Claude Agent)
  participant VITE as Vite Dev Server
  participant PW as Playwright
  participant FF as ffmpeg
  participant FS as Filesystem

  U->>W: 输入文章 + 点击提交
  W->>API: POST /api/sessions {article, requirements}
  API->>SM: create_session()
  SM->>FS: mkdir sessions/proj_xxx/ + 写 status.json
  SM-->>API: project_id
  API->>P: start_pipeline(project_id)  [立即返回]
  API-->>W: {project_id, agent_id, status:pending}

  Note over P: 后台串行执行 5 个 step

  P->>SW: generate_script(article, requirements)
  SW->>SW: POST openrouter.ai /v1/chat/completions
  SW-->>P: scenes[] (JSON)
  P->>FS: 写 subtitles.json
  P->>SM: update_step(script, completed)

  loop 每条字幕
    P->>TTS: synthesizer.call(text)
    TTS-->>P: MP3 bytes
    P->>FS: 写 audio/sceneN-segM.mp3
    P->>P: mutagen 读 duration_ms
  end
  P->>FS: 回写 subtitles.json (含 start_frame/end_frame)

  P->>P: copytree templates/project_base → project/
  P->>FS: 生成 sceneNN.html + 默认 SceneContent.tsx
  P->>P: npm install --prefer-offline
  loop 每个 scene
    P->>AN: claude_code_sdk.query(scene prompt)
    AN->>FS: Write/Edit src/scenes/SceneNN/index.tsx
    AN-->>P: 多轮消息直至完成
  end
  P->>SM: update_step(animation, completed)

  P->>VITE: spawn npx vite --port N
  P->>VITE: GET / 等待就绪
  loop 每个 scene
    P->>PW: launch chromium headless
    loop 0..total_frames-1
      P->>VITE: GET /sceneNN.html?mode=render&frame=K
      VITE-->>PW: HTML + JS
      PW->>PW: wait_for_function window.__SCENE_READY__
      PW->>FS: screenshot frame_KKKKKK.png
    end
    P->>FF: ffmpeg adelay/amix → scene_audio.mp3
    P->>FF: ffmpeg libx264 → sceneN.mp4
  end
  P->>VITE: terminate
  P->>FF: ffmpeg concat → output.mp4
  P->>SM: update_step(render, completed)

  P->>FS: zip project/ → project.zip (排除 node_modules)
  P->>SM: status = completed

  loop 每 3s 轮询
    W->>API: GET /api/sessions/{id}
    API->>SM: get_progress()
    SM-->>API: 当前 step 状态
    API-->>W: SessionProgress
  end
  W->>API: GET /api/sessions/{id}/video
  API->>FS: FileResponse output.mp4
  API-->>U: 下载 MP4
```

### 5.2 UC-2 · 带要求生成

> 与 UC-1 几乎一致，唯一差别是 Scriptwriter 阶段。

```mermaid
sequenceDiagram
  autonumber
  participant U as 用户
  participant API as FastAPI
  participant P as Pipeline
  participant SW as Scriptwriter
  participant OR as OpenRouter

  U->>API: POST /api/sessions<br/>{article, requirements: "3 个场景，轻松幽默"}
  API->>P: start_pipeline()
  P->>SW: generate_script(article, requirements)
  Note over SW: user_prompt 拼接：<br/>"用户的具体要求：<br/>3 个场景，轻松幽默<br/><br/>文章内容：<br/>..."
  SW->>OR: POST 含 requirements 的 prompt
  OR-->>SW: 生成 3 个 scene 的 JSON
  SW-->>P: scenes (短，符合风格)
  P->>P: ... 继续 TTS / Animation / Render / Package
```

### 5.3 UC-3 · Resume 修改

```mermaid
sequenceDiagram
  autonumber
  actor U as 用户
  participant W as Web UI
  participant API as FastAPI
  participant SM as SessionManager
  participant P as Pipeline
  participant AN as Animator (Claude Agent)
  participant FF as ffmpeg

  Note over U,W: 用户看完 output.mp4 后不满意

  U->>W: 输入 "背景换成浅色，字幕加大到 32px"
  W->>API: POST /api/sessions/{id}/resume {prompt}
  API->>SM: get_progress()
  SM-->>API: status in [completed/failed/stopped] ✓
  API->>SM: update_status(generating_animation)
  API->>SM: increment_version() → v2
  API->>P: resume_pipeline(id, prompt) [立即返回]
  API-->>W: {message:"Resume started"}

  Note over P: 后台执行：仅 Animation + Render + Package

  loop 每个 scene
    P->>AN: query(modify prompt + 当前 scene_data)
    AN->>AN: 读现有 index.tsx + 应用修改
    AN-->>P: 完成
  end

  P->>P: render_all_scenes (复用渲染流程)
  P->>FF: 生成新的 output.mp4
  P->>P: 重新打包 project.zip
  P->>SM: status = completed (version=2)

  W->>API: GET /api/sessions/{id}
  API-->>W: status=completed
  W->>API: GET /api/sessions/{id}/video
  API-->>U: 新版 MP4
```

### 5.4 UC-4 · CLI 批量

```mermaid
sequenceDiagram
  autonumber
  participant Shell as Bash 脚本
  participant CLI as custom-sub-v2 CLI
  participant SM as SessionManager
  participant P as Pipeline

  loop 每篇文章
    Shell->>CLI: submit article.md -r "..." --no-wait
    CLI->>SM: create_session()
    SM-->>CLI: proj_id
    CLI->>P: start_pipeline() [后台]
    CLI-->>Shell: print proj_id
  end

  Note over Shell: 提交完毕，开始监控

  loop 周期性 / 直到全部完成
    Shell->>CLI: list
    CLI->>SM: list_sessions()
    SM-->>CLI: items[]
    CLI-->>Shell: 表格输出
    Shell->>Shell: 解析输出，判断是否还有 in_progress
    alt 有未完成
      Shell->>Shell: sleep N
    else 全部完成
      Shell->>Shell: 退出循环
    end
  end

  loop 对每个 proj_id
    Shell->>CLI: progress proj_id
    CLI->>SM: get_progress()
    SM-->>CLI: 状态 + 步骤
    CLI-->>Shell: 打印
  end
```

### 5.5 UC-5 · 下载工程 + 本地二次开发

```mermaid
sequenceDiagram
  autonumber
  actor Dev as 前端开发
  participant API as FastAPI
  participant FS as Filesystem
  participant Local as 本地机器
  participant Vite as 本地 Vite
  participant Browser as 本地 Chrome

  Dev->>API: GET /api/sessions/{id}/download
  API->>FS: FileResponse project.zip
  API-->>Dev: project.zip

  Dev->>Local: unzip + cd project
  Dev->>Local: npm install
  Local-->>Dev: node_modules 就绪
  Dev->>Vite: npm run dev
  Vite-->>Dev: http://localhost:5173

  Dev->>Browser: open scene03.html?frame=60
  Browser->>Vite: GET / 加载 React + Scene03
  Vite-->>Browser: 渲染
  Dev->>Local: vim src/scenes/Scene03/index.tsx
  Note over Local,Vite: 改完保存，HMR 自动刷新
  Browser-->>Dev: 看到最新效果

  alt 满意，本地 build
    Dev->>Vite: npm run build
    Vite-->>Dev: dist/
  else 想用服务端渲染
    Dev->>API: 把改后文件回灌（产品化项）
    API->>API: POST /api/sessions/{id}/render
  end
```

### 5.6 Stop 流程（横切场景）

```mermaid
sequenceDiagram
  autonumber
  actor U as 用户
  participant API as FastAPI
  participant SM as SessionManager
  participant P as 正在运行的 asyncio.Task

  U->>API: POST /api/sessions/{id}/stop
  API->>API: is_running(id) ?
  alt 正在运行
    API->>P: task.cancel()
    P->>P: 抛 CancelledError
    P->>SM: update_status(stopped)
  else 不在运行
    API->>SM: stop_session(id) (仅改状态)
  end
  API-->>U: {message: "Session stopped"}
```

### 5.7 SSE 日志流

```mermaid
sequenceDiagram
  autonumber
  participant W as Web UI
  participant API as FastAPI
  participant L as ProjectLogger
  participant P as Pipeline

  W->>API: GET /api/sessions/{id}/logs (text/event-stream)
  API->>L: get_project_logger(id).stream()

  L->>L: 读取已有 pipeline.log 全部内容
  loop 已有行
    L-->>API: yield line
    API-->>W: data: <line>\n\n
  end

  loop 实时
    P->>L: logger.info("Capturing frame 30/280")
    L->>L: 写文件 + readline 拿到新行
    L-->>API: yield line
    API-->>W: data: <line>\n\n
    W->>W: 追加到日志面板
  end
```

---

## 6. 数据模型

### 6.1 状态机

```mermaid
stateDiagram-v2
  [*] --> pending: create_session
  pending --> generating_script: Step 1 start
  generating_script --> generating_tts: script 完成
  generating_tts --> generating_animation: tts 完成
  generating_animation --> rendering: animation 完成
  rendering --> completed: render+package 完成
  generating_script --> failed: 抛错
  generating_tts --> failed: 抛错
  generating_animation --> failed: 抛错
  rendering --> failed: 重试 3 次仍失败
  pending --> stopped: stop_pipeline
  generating_script --> stopped: stop_pipeline
  generating_tts --> stopped: stop_pipeline
  generating_animation --> stopped: stop_pipeline
  rendering --> stopped: stop_pipeline
  completed --> generating_animation: resume_pipeline
  failed --> generating_animation: resume_pipeline
  stopped --> generating_animation: resume_pipeline
  completed --> [*]
  failed --> [*]
  stopped --> [*]
```

### 6.2 会话目录结构

```text
sessions/proj_183e099ca2/
├── article.txt                 # 原文（UTF-8）
├── requirements.txt            # 风格要求（可选）
├── status.json                 # 双 ID + 5 step + version + error
├── subtitles.json              # 脚本 + TTS 时长 + 帧号
├── audio/
│   ├── scene1-seg1.mp3
│   ├── scene1-seg2.mp3
│   └── ...
├── scenes/                     # 预留（未使用）
├── project/                    # 多入口 Vite 工程
│   ├── package.json
│   ├── vite.config.ts          # 自动生成多入口
│   ├── scene01.html            # 自动生成
│   ├── scene02.html
│   ├── ...
│   ├── public/audio/           # 拷贝自 ../audio/
│   └── src/
│       ├── main.tsx
│       ├── App.tsx             # 共享，按 __SCENE_ID__ 动态加载
│       ├── types.ts
│       ├── hooks/useFrame.ts
│       ├── utils/animation.ts
│       ├── components/Subtitle.tsx
│       └── scenes/
│           ├── Scene01/index.tsx  # Agent 生成
│           ├── Scene02/index.tsx
│           └── ...
├── videos/
│   ├── scene1.mp4
│   ├── scene2.mp4
│   └── ...
├── logs/
│   └── pipeline.log
├── output.mp4                  # 最终成片
└── project.zip                 # 可外发工程
```

### 6.3 subtitles.json Schema

```json
[
  {
    "scene": 1,
    "name": "镜头一：开头吸引点",
    "annotation": "[标注语气：疑问→反转]",
    "description": "画面描述，要完整",
    "total_frames": 280,
    "subtitles": [
      {
        "file": "scene1-seg1.mp3",
        "text": "字幕文本，≤25 个汉字",
        "rate": "+40%",
        "pitch": "+0Hz",
        "duration_ms": 2340,
        "start_frame": 0,
        "end_frame": 70
      }
    ]
  }
]
```

### 6.4 status.json Schema

```json
{
  "project_id": "proj_183e099ca2",
  "agent_id": "agent_9767021a25",
  "status": "completed",
  "created_at": "2026-03-16T07:13:50Z",
  "updated_at": "2026-03-16T07:54:13Z",
  "article_preview": "前 200 字...",
  "error": null,
  "video_width": 1920,
  "video_height": 1080,
  "video_fps": 30,
  "version": 1,
  "claude_session_id": null,
  "steps": {
    "script":    {"name":"script","status":"completed","message":"Generated 9 scenes","started_at":"...","completed_at":"..."},
    "tts":       {"name":"tts","status":"completed","message":"Generated 34 audio segments","started_at":"...","completed_at":"..."},
    "animation": {"name":"animation","status":"completed","message":"Generated animations for 9 scenes","started_at":"...","completed_at":"..."},
    "render":    {"name":"render","status":"completed","message":"Video rendered successfully","started_at":"...","completed_at":"..."},
    "package":   {"name":"package","status":"completed","message":"Project packaged","started_at":"...","completed_at":"..."}
  }
}
```

---

## 7. API 与 CLI 表面

### 7.1 REST API

| Method | Path | 说明 | 返回 |
|--------|------|------|------|
| `POST` | `/api/sessions` | 提交文章 + 启动流水线 | `{project_id, agent_id, status, message}` |
| `GET` | `/api/sessions` | 列出所有会话 | `{sessions: [SessionListItem]}` |
| `GET` | `/api/sessions/{id}` | 查询进度 | `SessionProgress` |
| `POST` | `/api/sessions/{id}/resume` | 修改并重渲 | `{project_id, message}` |
| `POST` | `/api/sessions/{id}/stop` | 停止 | `{message}` |
| `DELETE` | `/api/sessions/{id}` | 删除（先 stop） | `{message}` |
| `GET` | `/api/sessions/{id}/video` | 下载 output.mp4 | `video/mp4` |
| `GET` | `/api/sessions/{id}/scenes` | 列出场景视频/预览状态 | `{scenes: [SceneVideoInfo]}` |
| `GET` | `/api/sessions/{id}/scenes/{n}/video` | 下载单场景视频 | `video/mp4` |
| `GET` | `/api/sessions/{id}/scenes/{n}/preview` | 获取预览信息（开发模式） | `{scene, project_dir, entry}` |
| `POST` | `/api/sessions/{id}/render` | 触发重新渲染（不重新写代码） | `{message, url}` |
| `GET` | `/api/sessions/{id}/subtitles` | 读取 subtitles.json | JSON 数组 |
| `GET` | `/api/sessions/{id}/download` | 下载 project.zip | `application/zip` |
| `GET` | `/api/sessions/{id}/logs` | **SSE** 实时日志流 | `text/event-stream` |

### 7.2 CLI

```bash
custom-sub-v2 serve [--host 0.0.0.0] [--port 8000]
custom-sub-v2 submit <article.md> [-r "要求"] [--width 1920] [--height 1080] [--fps 30] [--no-wait]
custom-sub-v2 progress <proj_id>
custom-sub-v2 list
custom-sub-v2 resume <proj_id> "<修改 prompt>"
custom-sub-v2 stop <proj_id>
custom-sub-v2 delete <proj_id>
```

---

## 8. 配置与部署

### 8.1 环境变量

```ini
# OpenRouter
OPENROUTER_API_KEY=sk-or-xxx
OPENROUTER_MODEL=anthropic/claude-sonnet-4-20250514
OPENROUTER_SCRIPTWRITER_MODEL=anthropic/claude-sonnet-4-20250514

# DashScope
DASHSCOPE_API_KEY=sk-xxx
TTS_VOICE=zhishuo            # 默认音色
TTS_RATE=45                  # 0-100 → 0.5-2.0
TTS_PITCH=25                 # 0-100 → 0.5-2.0
TTS_VOLUME=60                # 0-100
TTS_SAMPLE_RATE=16000        # 16000/22050/24000/44100/48000
TTS_FORMAT=mp3

# Video
VIDEO_WIDTH=1920
VIDEO_HEIGHT=1080
VIDEO_FPS=30

# Server
HOST=0.0.0.0
PORT=8000

# Paths
SESSIONS_DIR=sessions
```

### 8.2 运行依赖

| 依赖 | 用途 | 安装方式 |
|------|------|----------|
| Python 3.11+ | 后端 | `uv sync` |
| Chromium | 截帧 | `uv run playwright install chromium` |
| ffmpeg | 编码 | 系统包管理器（brew / apt） |
| Node 18+ / npm | Vite 构建 | nvm / nodejs.org |
| Bun / pnpm | Web UI 开发（可选） | bun.sh / pnpm.io |

### 8.3 启动

```bash
# 1. 安装
cd custom_sub_v2
uv sync
uv run playwright install chromium

# 2. 配置
cp .env.example .env
# 编辑 .env 填写 API Keys

# 3. 启动服务
uv run python -m custom_sub_v2.cli serve
# 或
uv run uvicorn custom_sub_v2.main:app --host 0.0.0.0 --port 8000

# 4. Web UI 开发模式
cd web
npm install
npm run dev   # http://localhost:3000

# 4'. Web UI 生产模式（被 FastAPI 静态托管）
cd web
npm run build  # 产物到 web/dist/，FastAPI 启动时自动 mount 到 /
```

---

## 9. 已知限制与产品化路线

> 当前实现是「单机能跑通」的原型，距离可商业化的 SaaS 还有相当距离。下列 12 项缺口按严重性排序（P0=阻塞上线 / P1=显著影响 / P2=可后续迭代）。

| # | 维度 | 严重度 | 缺口 | 建议方案 |
|---|------|--------|------|----------|
| 1 | 沙箱 | **P0** | Agent 以 `bypassPermissions` + Bash 权限跑在主机；Agent 生成代码被 Chromium 加载 | 每个 session 跑在 K8s Pod / gVisor / Firecracker，限制网络出口与 CPU/内存配额；禁用 Bash 工具或加白名单 |
| 2 | 鉴权多租户 | **P0** | 无登录，`CORS=*`，list/delete 全开放 | 接 OAuth/JWT；引入 `tenant_id` 隔离；下载链改签名 URL |
| 3 | 持久化 | **P0** | status.json 无锁；`_running_tasks` 进程内字典；重启即失联 | 元数据迁 PostgreSQL；任务迁 Temporal / Celery + Redis；支持租约续期 |
| 4 | 密钥管理 | **P0** | OpenRouter / DashScope key 明文放 .env | KMS / Secret Manager；按租户分 key（可选） |
| 5 | 内容合规 | **P0** | 无输入审核、无输出审核 | 入口对 article/requirements 跑敏感词；出口对字幕做二次审核；人工 review 队列 |
| 6 | 存储 / 交付 | P1 | 全部产物在本地磁盘，无 CDN、无 TTL | 产物入对象存储（OSS/S3）+ CDN；签名 URL；session TTL 自动清理 |
| 7 | 渲染性能 | P1 | 每帧 `page.goto`（cold load），不并行；npm install 每会话一次 | 单页面内 `page.evaluate(setFrame)` 切帧；多 worker 并行；pnpm 全局存储 / 全局 node_modules cache |
| 8 | 可观测 | P1 | 文件日志 + console，无 metrics/traces | 接入 OpenTelemetry（团队 otel-tracing skill）+ Prometheus + Sentry |
| 9 | 成本配额 | P1 | 无 token 计数、无用户配额、无预算 | 每次外部调用计费埋点；租户级日生成数 / 月分钟数上限 |
| 10 | 部署 | P2 | 无 Dockerfile / Helm | 用团队 docker-project-setup skill 产出多阶段镜像（含 chromium + ffmpeg）+ ACR 工作流 |
| 11 | 测试 | P2 | 无 tests/ | 服务层单测（mock LLM/TTS）+ 路由集成测试 + 视觉回归基线 |
| 12 | 模板生态 | P2 | 仅 1 套暗色科技风模板；只有横屏；只有中文 | 抽出「模板」资源（配色 / 字体 / 片头片尾）；支持 9:16 / 1:1；多语言 prompt + 多 TTS |

---

## 附录 A · 代码索引

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/custom_sub_v2/main.py` | 53 | FastAPI 应用入口 + CORS + 静态托管 |
| `src/custom_sub_v2/cli.py` | 186 | Click 七子命令 |
| `src/custom_sub_v2/config.py` | 56 | Pydantic Settings |
| `src/custom_sub_v2/api/models.py` | 115 | Pydantic 请求/响应模型 |
| `src/custom_sub_v2/api/routes.py` | 284 | 13 个 REST + 1 路 SSE |
| `src/custom_sub_v2/services/session.py` | 242 | 文件持久化会话管理 |
| `src/custom_sub_v2/services/logger.py` | 118 | 每项目独立 logger + SSE 流 |
| `src/custom_sub_v2/services/scriptwriter.py` | 188 | OpenRouter 直调 + JSON 修复 |
| `src/custom_sub_v2/services/tts.py` | 132 | DashScope 合成 + 时长回填 |
| `src/custom_sub_v2/services/animator.py` | 390 | Claude Agent SDK 生成动画 |
| `src/custom_sub_v2/services/renderer.py` | 388 | Playwright + ffmpeg |
| `src/custom_sub_v2/services/pipeline.py` | 305 | 5 步编排 + Resume + 自愈 |

## 附录 B · 关键约束一览

- 视频：**默认 1920×1080@30fps**，可由请求覆盖
- 字幕：**单条 ≤25 汉字**，**每 scene 字幕 ≤4 条**
- 动画：**必须基于帧号**，禁用 CSS transition / setTimeout
- LLM：**Scriptwriter 直调，Animator 经 Claude Agent SDK**（通过 env 重写到 OpenRouter）
- 自愈：渲染失败 **最多重试 3 次**，每次调 Claude Agent 改代码
- Resume：**只重跑 Animation + Render + Package**，不重新写脚本和配音
- 并发：**单进程 asyncio.Task**，不支持跨副本
- 持久化：**纯文件**（status.json 无锁，进程崩溃即失联）

---

**End of document.**
