# Calling

本项目是一个**本地最小化 LLM 网页对话框**（带工具 Agent + 文档翻译），通过自己的 API Key 调用各家模型。

## 功能概览

### Chat 标签

| 功能 | 说明 |
|------|------|
| **多模型支持** | Claude / Gemini / Grok，UI 内可选或手动输入 model id |
| **20 轮上下文窗口** | 服务端自动裁剪，只保留最近 20 轮（user + assistant） |
| **Function Calling** | `web_search`（全网搜索，优先 Tavily，回退 DuckDuckGo）；`read_file`（读项目内任意文件，`__TREE__` 获取目录树） |
| **强制联网开关** | 开启后本轮回答前模型必须调用一次 `web_search` |
| **文件上传** | 上传后存入 `data/uploads/`，支持多文件 |
| **RAG（开关）** | 上传时对文件分块 embedding（需配置 `GEMINI_API_KEY`），对话时自动检索注入上下文 |
| **多会话** | 侧边栏管理历史会话，支持新建 / 切换 / 删除 |

### Translate 标签（文档翻译）

| 功能 | 说明 |
|------|------|
| **支持格式** | `.txt` `.md` `.rmd` `.rtf` `.doc` `.docx` `.pdf` |
| **可选模型** | 与 Chat 共用同一模型列表 |
| **原语言** | 自动识别（留空）或手动指定 |
| **目标语言** | 26 种常用语言下拉选择 |
| **分块策略** | 见下方详细说明 |
| **流式进度条** | 每翻译完一个 chunk 实时更新输出和进度 |
| **急停按钮** | 翻译进行中可随时点 Stop 终止，已翻译部分仍可复制/下载 |
| **输出格式** | Markdown，尽量保留原文排版结构 |
| **复制 / 下载** | 一键复制到剪贴板，或下载为 `原文件名_translated.md` |

#### 分块策略详解

翻译时按「父块 → 子块」两级切割，每个子块单独调用模型，结果拼回父块顺序输出。

| 模式 | 说明 |
|------|------|
| **Separator-based（默认）** | 按分隔符优先级贪心合并，直到达到「父块最大字符数」 |
| **LLM-assisted split** | 先用一个轻量模型把全文切成逻辑段落（返回 JSON 数组），再翻译各段 |

**内置分隔符预设：**

| 预设 | 使用的分隔符（按优先级） |
|------|------------------------|
| `paragraph`（默认） | `\n\n\n` → `\n\n` → `\n` |
| `sentence` | 段落分隔符 + `. ` `! ` `? ` |
| `heading` | Markdown 标题行 + 段落分隔符 |
| `custom` | 自行输入，多个分隔符用 `|` 隔开，如 `\n\n|---` |

**参数建议：**
- 父块最大（Parent max）：2000–4000 字符，过大单次 API 耗时长
- 子块最大（Child max）：600–1200 字符，过小翻译割裂感强

---

## 安装与运行

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

核心依赖（翻译相关额外包）：

```
python-docx   # .docx 解析
pdfminer.six  # .pdf 文本提取
striprtf      # .rtf 解析
```

### 2. 配置环境变量

复制 `.env.example` 为 `.env` 并填写：

```env
# 至少填一个模型的 Key
CLAUDE_API_KEY=sk-ant-...
GEMINI_API_KEY=AIza...
GROK_API_KEY=xai-...

# 可选：Claude 代理（与 Tenshi 同名变量）
# Proxy1 三档：Fable 用 Prime→Max；Opus/Sonnet 用 Base→Prime→Max；再 Proxy2→Official
CLAUDE_PROXY_BASE_URL=https://your-proxy/v1
CLAUDE_PROXY_KEY_BASE=...
CLAUDE_PROXY_KEY_PRIME=...
CLAUDE_PROXY_KEY_MAX=...
CLAUDE_PROXY_KEY_2=...
CLAUDE_PROXY_BASE_URL_2=https://your-proxy2/v1

# 可选：Tavily 联网搜索（比 DuckDuckGo 更稳定）
TAVILY_KEY=tvly-...

# 可选：默认模型
DEFAULT_CHAT_MODEL=claude-3-5-sonnet-20241022

# 可选：RAG 参数
RAG_CHUNK_SIZE=1200
RAG_CHUNK_OVERLAP=150
RAG_TOP_K=5

# 可选：服务器
HOST=127.0.0.1
PORT=8000
```

### 3. 启动

```bash
# 推荐（跨平台，不依赖 PATH）
python -m uvicorn backend.main:app --reload

# 或者直接
python -m backend.main
```

打开 [http://127.0.0.1:8000](http://127.0.0.1:8000)

---

## 部署到 Vercel（傻瓜版）

> 目标：把 Calling 部署成一个 **Vercel Python Serverless Function**，并且开启 **强认证 + 限流**，避免 API 被刷爆。

### 0. 你需要准备

- 一个 GitHub 账号（用来登录你的 Calling）
- 一个 Vercel 账号（用来部署）
- 至少一个模型的 API Key（Claude / Gemini / Grok 任意一个）

### 1. 一键适配：本仓库已经包含 Vercel 入口

Calling 已经内置：

- `vercel.json`：把所有路由转给后端（`/`、`/static/*`、`/api/*`）
- `api/index.py`：Vercel 的 Python Functions 入口，直接导出 FastAPI `app`

你不需要再手写 Vercel 路由。

### 2. 在 Vercel 导入项目

1. 进入 Vercel → **Add New...** → **Project**
2. 选择你的 GitHub 仓库（含 `Calling/` 目录的那个仓库）
3. **Root Directory** 选择 `Calling`
4. 直接 Deploy

### 3. 配置环境变量（最重要）

Vercel → Project → Settings → Environment Variables。

#### 3.1 模型 Key（至少填一个）

- `CLAUDE_API_KEY` 或 `GEMINI_API_KEY` 或 `GROK_API_KEY`  
- 如果你要启用 **未登录试用 `glm-4.7-flash`**，还需要配置一个 OpenAI 兼容网关（见下）

#### 3.2 开启强认证（推荐 GitHub OAuth）

Calling 的认证模式由 `CALLING_AUTH_MODE` 控制：

- `none`：不需要登录（不推荐，上线会被扫）
- `apikey`：要求 `x-api-key` 请求头（适合脚本调用）
- `password`：网页登录时输入密码
- `github`：**网页登录 GitHub（推荐）**

推荐配置（GitHub OAuth + 白名单）：

```env
CALLING_AUTH_MODE=github
CALLING_AUTH_SECRET=随便长一点的随机字符串（建议 32+ 字符）

GITHUB_CLIENT_ID=...
GITHUB_CLIENT_SECRET=...
GITHUB_ALLOWED_USERS=你的github用户名
# 或者你想允许整个组织：
# GITHUB_ALLOWED_ORGS=your-org
```

##### GitHub OAuth 怎么拿 Client ID/Secret？

1. 打开 GitHub → Settings → Developer settings → OAuth Apps → **New OAuth App**
2. Homepage URL 填你的 Vercel 域名（例如 `https://xxx.vercel.app`）
3. Authorization callback URL 填：
   - `https://你的域名/api/auth/github/callback`
4. 创建后把 Client ID / Client Secret 填回 Vercel 环境变量

> **重要**：为了安全，Calling 默认必须配置 `GITHUB_ALLOWED_USERS` 或 `GITHUB_ALLOWED_ORGS`，否则就算 OAuth 成功也会拒绝登录。

#### 3.2.1 试用模式（未登录仅允许 glm-4.7-flash）

当 `CALLING_AUTH_MODE != none` 时：

- **未登录**：仍可打开界面并聊天，但后端会强制：
  - 只能使用 `CALLING_TRIAL_MODEL`（默认 `glm-4.7-flash`）
  - 禁用：上传 / RAG / 翻译 / 会话管理
- **已登录**：默认模型仍是 `glm-4.7-flash`（避免误触 Claude 坑钱），你需要手动切模型才会用到其它模型

要让 `glm-4.7-flash` 能调用成功，你需要一个 **OpenAI 兼容网关**（示例）：

```env
DEFAULT_CHAT_MODEL=glm-4.7-flash
CALLING_TRIAL_MODEL=glm-4.7-flash

OPENAI_COMPAT_BASE_URL=https://glama.ai/api/gateway/openai/v1
OPENAI_COMPAT_API_KEY=你的key
```

你也可以用 OpenRouter（或任何 OpenAI 兼容的 provider），只要把 `BASE_URL` 和 `API_KEY` 换成对应值即可。

另外，如果你担心 Vercel 的运行时长/额度被刷爆，可以给试用模式加一个**全站总额度**（不管多少人，每小时总共只服务 N 次试用聊天请求）：

```env
CALLING_TRIAL_GLOBAL_PER_HOUR=10
```

> 想要这个额度在多实例/冷启动下仍然严格生效，请务必配置 Upstash Redis（下一节）。

#### 3.3（强烈推荐）接 Upstash Redis 做稳定限流

Serverless 会冷启动，内存限流会“重置”。想要真正抗刷，推荐 Upstash：

1. 去 Upstash 新建 Redis（免费额度通常够用）
2. 把这两个环境变量填到 Vercel：

```env
UPSTASH_REDIS_REST_URL=...
UPSTASH_REDIS_REST_TOKEN=...
```

然后你可以调节限流（每分钟）：

```env
CALLING_RL_IP_PER_MIN=60
CALLING_RL_USER_PER_MIN=120
```

### 4. 上线后的使用方式

1. 打开你的 Vercel 域名
2. 右上角会出现登录按钮：
   - **Login with GitHub**：推荐
   - **Login with Password**：当你设置了 `CALLING_AUTH_MODE=password` 时使用
3. 登录成功后即可正常使用 Chat / Translate

---

## 防刷策略说明（你关心的“设备验证器”）

### GitHub / Vercel 验证能做到吗？

- **GitHub 绑定**：✅ 已做（OAuth 登录 + 用户/组织白名单）
- **设备绑定**：✅ 已做（前端生成 `device_id`，后端把 session 绑定到该 device；换设备 cookie 直接失效）
- **Vercel 自带登录**：Vercel 本身没有给你的应用提供“内置用户认证”，需要你在应用里做（我们已经做了 GitHub/密码/API Key）

### Telegram 发验证码能做到吗？

能，但要做成真正“防刷”的 Telegram OTP，通常还要处理：

- 用户必须先对 Bot 点过 Start（否则 Bot 不能主动发消息）
- 绑定 chat_id / username 的流程
- OTP 存储与过期（最好配 Redis）

这套我可以继续给你加上，但现阶段 **GitHub OAuth + 白名单 + Upstash 限流** 已经足够“很难刷爆”。

---

## 日志面板

页面**右下角**有两个悬浮按钮：

| 按钮 | 功能 |
|------|------|
| 📋（日志） | 展开/收起日志弹窗 |
| ⏹（停止） | 向服务端发送关机信号，服务器会在 0.5 秒后退出 |

日志弹窗特性：
- **实时流式**：通过 SSE 推送，连接后自动回放最近 500 条历史记录
- **级别着色**：INFO 灰白、DEBUG 暗蓝、WARNING 黄色、ERROR 红色
- **自动滚动**：跟随最新日志；手动向上滚动后暂停，滚回底部恢复
- **Clear** 按钮清空当前显示（不影响后端日志）
- 断线后 3 秒自动重连

日志同时输出到终端 stdout，格式：

```
2026-03-30 12:00:00,000 [INFO] calling.translate: [translate] start file=doc.pdf model=claude-3-5-sonnet-20241022 target=Chinese (Simplified) split_mode=separator
2026-03-30 12:00:01,000 [INFO] calling.translate: [translate] extracted 15234 chars from doc.pdf
2026-03-30 12:00:01,100 [INFO] calling.translate: [translate] 6 parent chunks to translate
2026-03-30 12:00:05,000 [INFO] calling.translate: [translate] chunk 1/6 sub 1/1 chars=2843
...
```

调试级别（verbose）可在 `backend/main.py` 顶部将 `level=logging.INFO` 改为 `level=logging.DEBUG`。

## 服务管理

### 启动

```bash
# 推荐（跨平台，不依赖 PATH）
python -m uvicorn backend.main:app --reload

# Windows 如果 uvicorn 不在 PATH
C:\Users\<你的用户名>\AppData\Roaming\Python\Python313\Scripts\uvicorn.exe backend.main:app --reload
```

### 关闭

**方法 1（推荐）**：点击网页右下角 ⏹ 按钮，服务端会优雅退出。

**方法 2**：在运行 uvicorn 的终端按 `Ctrl+C`。

**方法 3**：通过 API
```bash
curl -X POST http://127.0.0.1:8000/api/server/shutdown
```

### 重启

关闭后在原终端重新运行启动命令即可。如果使用 `--reload` 模式，修改 Python 文件后 uvicorn 会**自动热重载**，无需手动重启。

---

## 文件结构

```
Calling/
├── backend/
│   ├── main.py           # FastAPI 应用，所有 HTTP 端点
│   ├── agent.py          # 多 Provider 工具调用逻辑（Claude/Gemini/Grok）
│   ├── translate.py      # 文档翻译：解析 → 分块 → LLM 翻译 → 输出
│   ├── config.py         # 环境变量加载
│   ├── conversation_store.py  # 会话持久化（JSON）
│   ├── ingest.py         # RAG 文件入库
│   ├── rag_store.py      # SQLite 向量存储（余弦相似度）
│   ├── embeddings.py     # Gemini embedding 封装
│   ├── tools.py          # web_search / read_file 工具实现
│   └── util.py           # 通用工具函数
├── frontend/
│   ├── index.html        # 单页应用入口
│   └── static/
│       ├── app.js        # 全部前端逻辑
│       └── styles.css    # 样式
├── data/
│   ├── uploads/          # 上传文件存放目录
│   ├── conversations.json
│   ├── rag.sqlite3       # RAG 向量数据库
│   └── provider_health.json  # 探活结果（Calling secrets 探出；运行时 gate 读它）
├── scripts/
│   └── claude_proxy_reachability.py  # Claude 代理可达性探测（GitHub Actions 用）
├── reports/              # 探活/诊断报告（provider_health、claude-proxy-reachability，由工作流自动生成/提交）
├── .env.example
└── requirements.txt
```

---

## API 端点

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/models` | 可用模型列表 |
| POST | `/api/conversations/new` | 新建会话 |
| GET | `/api/conversations` | 列出所有会话 |
| GET | `/api/conversations/{id}` | 获取会话详情 |
| DELETE | `/api/conversations/{id}` | 删除会话 |
| POST | `/api/upload` | 上传文件（支持 RAG） |
| POST | `/api/chat` | 发送消息（返回完整 JSON） |
| GET | `/api/translate/languages` | 可用语言 + 分隔符预设列表 |
| POST | `/api/translate` | 翻译文件（同步，等待全部完成） |
| POST | `/api/translate/stream` | 翻译文件（SSE 流式，逐块返回） |
| POST | `/api/translate/abort/{job_id}` | 中止流式翻译任务 |

---

## 通路探活（Provider Health，GitHub Actions）

线上「某个 provider 一路降级」时，很难判断是 **runner 出网到不了通路**、**证书/域名变了**，
还是 **key 被禁用 / 额度用尽 / 模型不可用**。本仓库是 Tenshi 回复的 **primary 运行时**
（Calling secrets + Tenshi 代码），日常探活就在这里跑：`.github/workflows/provider_health.yml`
用**本仓库的 Calling secrets** 探活，结果**存回 Calling 仓库**。探活脚本与 dashboard 脚本
仍来自 Tenshi 检出（`tenshi/scripts/`，代码共享），但变量与结果按仓库归属：Calling 的密钥
探出来的结论只给 Calling 运行时用。

- **每 6 小时**（北京时间 02 / 08 / 14 / 20，UTC+8）：DNS → TCP → TLS → `GET /models` 鉴权 →
  **全模型**逐项非生成校验（模型列表成员 / count tokens）；**全程只走官方「非生成」端点，
  不真实调用模型**：没有生成费用，也不吃生成额度；判不出来的通路按「没结论」放行
  （fail-open，不 ban）。余额 / 额度类问题不会在这些免费端点暴露（只在真调用时出现），
  这类交给运行时的超时 + 逐档降级兜底。

覆盖 claude（代理1 Base/Prime/Max · 代理2 · 官方）、gemini（代理1/代理2/OpenRouter/官方）、
deepseek（官方/OpenRouter；Fireworks 代理已停用，仅留壳）、gpt（代理1/代理2/OpenRouter/官方）、grok（代理/OpenRouter/官方）、
glm（官方/OpenRouter）、magmarouter、openrouter 的**全部通路**——通路顺序直接复用 Tenshi 的
`config/providers.py PROVIDER_PATH_POLICIES` 与 `llm_routing.build_*_paths()`，探的就是跑的。
每条通路再按 Tenshi 模型注册表把**该 provider 的全部模型**逐一核对（含 Claude 的日期快照），
通路级结论由模型级汇总：任一模型可用 → 通路绿；判不出来 → 「没结论」放行（fail-open）。
运行时 gate 只认通路级 `ok`/`severity`，模型级结论是用于定位「哪个模型不可用」的细化信息。
跑在回复任务同款容器里（容器的 DNS/出网/证书链与宿主 runner 不同，
只在宿主上探会得出「一切正常」而容器里可能全灭）。

运行前确保本仓库 Secrets 已注入新增的渠道/代理变量（与 Tenshi `.env.example` 的 [C] 段同名）：
`GEMINI_PROXY2_BASE_URL/KEY`、`GPT_PROXY_BASE_URL/KEY`、`GPT_PROXY2_BASE_URL/KEY`、`GROK_PROXY_BASE_URL/KEY`、
`CODERPLAN_PROXY_BASE_URL`、`CLAUDE_OFFICIAL_BASE_URL`、`GEMINI_OFFICIAL_BASE_URL`、
`DEEPSEEK_BASE_URL`、`QWEN_BASE_URL`、`OPENROUTER_FALLBACK_MAP` 等；
改完可跑 Tenshi 的 `scripts/check_env_matrix.py --strict` 校验矩阵是否完整。

### 结果在哪、运行时怎么读

- `data/provider_health.json` —— 机读结果（运行时 gate 读它：绿则照常调用，红则在最外层 ban 掉）
- `reports/provider_health/latest.md` —— 人读报告（同时进 Step Summary 与 artifact）
- `reports/provider_health/history.jsonl` —— 每次一行历史（dashboard 趋势用）
- `reports/provider_health/dashboard.html` / `dashboard.md` —— 趋势看板
- `reports/provider_health/tenshi-dashboard.html` —— Tenshi 那份看板的副本（供 Vercel 渲染）

### 浏览器看板（Vercel）

GitHub 里点 `.html` 只会**显示源码**、不会渲染，所以看板统一挂在本仓库的 Vercel 站点上
（`backend/main.py` 新增只读路由，直接从仓库里的自包含 HTML 返回）：

| 路径 | 内容 |
|---|---|
| `/dashboard` | 一个页面里切换 **Calling primary** / **Tenshi fallback** 两份看板 |
| `/dashboard/calling` | Calling 运行时（Calling secrets）的探活看板 |
| `/dashboard/tenshi` | Tenshi 备用运行时的探活看板（`provider_health.yml` 从 Tenshi 检出把 `dashboard.html` 复制成 `reports/provider_health/tenshi-dashboard.html`） |

- 每次探活提交都会触发 Vercel 自动重新部署，页面随之更新（`Cache-Control: no-store`）。
- 若 Vercel 项目开了 **Deployment Protection（SSO）**，需要先登录 Vercel 才能打开。
- 看板只含 URL、状态与**掩码后的 key 前缀**，不含完整密钥。

Calling 的 3 个运行时 workflow（`telegram_webhook.yml`、`perception_trigger.yml`、
`schedule_update.yml`）在 Checkout Tenshi 之后把本仓 `data/` 稀疏检出到 `calling/`，并让
`PROVIDER_HEALTH_PATH` 指向 `${{ github.workspace }}/calling/data/provider_health.json` ——
读的是 **Calling 自己的**那份探活结果。该文件缺失时 `src/provider_health.py` 会 fail-open
（全部通路照常调用、不 ban），所以检出失败也不会挡住回复。

> **两套运行时各自独立**：Tenshi 仓库是 **fallback 运行时**，用 Tenshi 的 secrets，有自己的
> 探活工作流，结果存 Tenshi 仓库、由 Tenshi 运行时读它自己那份。两边刻意不共享探活结果——
> 探活必须用各自运行时真正拿到的那套密钥，否则会「用 Calling 的变量探、按 Tenshi 的结论 ban」。
> 探活仍跑在 Calling 是因为完整的一套 provider secrets 在**本仓库**（Tenshi 仓库只有一部分，
> 例如代理1 的三档 key 只配在这里）；脚本属于 Tenshi 只是代码共享，产物归属不变。
> Tenshi 侧的探活细节见 Tenshi README「通路探活与红通路屏蔽」。

### Claude 代理深度诊断（手动）

`claude_proxy_reachability.yml` 保留为**手动触发**的放大镜：分层 DNS/TCP/TLS + 证书到期 +
**宿主 vs 容器对照**（`compare.md`）+ 「用 Tenshi 同款 SDK / 同款原始 env 调用复现」
（把 SDK 藏在 `__cause__` 里的真实原因打出来）。日常告警由上面的 provider 探活承担。

- 脚本：`scripts/claude_proxy_reachability.py`（只用标准库，不依赖 Tenshi 代码；
  `--compare A.json B.json` 可离线生成对照报告）
- 产出：`reports/claude-proxy-reachability/`（`host/` 与 `container/` 各一份报告 + `compare.md`），
  同时进 Step Summary 与 artifact

## 许可证与网站政策

- 本仓库代码采用 [AGPL-3.0](LICENSE)。
- Calling 作为 `https://calling.hisoutenshi.uk/` 提供服务时，同时适用主站的 [服务条款](https://hisoutenshi.uk/terms-and-conditions/)、[隐私政策](https://hisoutenshi.uk/privacy-policy/) 与 [文本内容条款](https://hisoutenshi.uk/terms-and-conditions/#content-license)：代码许可保持 AGPL，主站政策覆盖下的原创非代码网页文字为 All Rights Reserved + No Capture（NC 指 No Capture，非 NonCommercial）。
- 主站隐私政策已具体说明 Calling 的密码/GitHub OAuth 登录、`calling_session` 与 `calling_device_id`、会话与 RAG 上传存储、向模型/搜索提供商转发内容以及服务端日志等处理；政策泛化覆盖 `*.hisoutenshi.uk` 现有及未来所有子域名与根域名下所有现有及未来文件夹/路径。

<p align="center"><sub>Copyright © 2026–2027 緋想天子 (Hisou-Tenshi) · 最后更新 2027-01</sub></p>
