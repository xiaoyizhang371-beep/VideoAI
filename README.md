# DoVideoAI

DoVideoAI 是一个面向长视频内容理解的 Video Agent 项目。用户上传课程、会议、演示或录屏视频后，可以用自然语言提出分析目标，系统会把视频转换为带时间戳的语音转写、关键帧 OCR 和可检索证据，再由 Agent 生成结构化结论、时间戳依据、建议与可追问结果。

项目采用 Vue 3 + Spring Boot 3.5 + RocketMQ + Redis + MySQL + MinIO + Qdrant 的组合，重点解决长视频分析中的大文件上传、异步处理、断点恢复、证据检索、模型调用成本控制和结果可追溯问题。

## 项目预览

登录与注册

![登录与注册](docs/images/login-register.png)

视频工作台

![视频工作台](docs/images/video-library.png)

Agent 目标输入

![Agent 目标输入](docs/images/agent-compose.png)

Agent 分析结果

![Agent 分析结果](docs/images/agent-result.png)

## 核心功能

- 用户认证：支持注册、登录、退出和基于 Token 的接口鉴权。
- 视频上传：支持普通文件上传、分片上传、断点续传和在线视频链接解析。
- 媒体管理：支持视频列表、在线播放、删除和分析结果下载。
- 异步分析：通过 RocketMQ 将耗时的视频分析任务从 HTTP 请求链路中拆出。
- 多模态上下文：通过 FFmpeg 提取音频和关键帧，结合 ASR 与 Tesseract OCR 生成带时间戳的 VideoContext。
- 证据检索：按视频片段生成摘要、关键词和 Embedding，使用 Qdrant 做语义召回，并在不可用时降级到本地关键词检索。
- Agent 工作流：使用 Planner、Executor、Critic 的受控流程完成任务拆解、结构化生成和证据校验。
- 多分析模式：支持通用分析、学习复习、内容审查和内容创作四类模式。
- 状态恢复：使用 MySQL 与 Redis 保存 Agent Checkpoint，支持失败重试和阶段恢复。
- 实时进度：前端通过 SSE 接收转写、分析和最终结果事件。
- 失败任务管理：记录失败分析任务，提供管理接口重新投递。

## 技术栈

| 模块 | 技术 | 说明 |
| :--- | :--- | :--- |
| 前端 | Vue 3, Vite, Axios, Marked, SSE | 上传工作台、视频管理、Agent 交互和实时进度 |
| 后端 | Java 21, Spring Boot 3.5.9, Undertow, MyBatis-Plus | REST API、鉴权、任务编排和业务状态管理 |
| 队列与缓存 | RocketMQ 5.3.2, Redis 7.4, Redisson | 异步消费、分布式锁、限流、热状态和任务事件 |
| 数据与存储 | MySQL 8, MinIO, Qdrant | 用户数据、视频对象、Checkpoint 和向量检索 |
| 视频与 AI | FFmpeg, Tesseract, SiliconFlow API, LangChain4j | 音视频处理、OCR、ASR、LLM 和 Embedding |
| 部署 | Docker Compose | 本地中间件编排 |

## 系统流程

```mermaid
sequenceDiagram
    autonumber
    actor User as 用户
    participant Web as Vue 工作台
    participant API as Spring Boot API
    participant MQ as RocketMQ
    participant Worker as 分析消费者
    participant Context as VideoContext
    participant Search as Qdrant/关键词检索
    participant Agent as AgentLoop
    participant State as MySQL + Redis

    User->>Web: 上传视频并填写分析目标
    Web->>API: 分片上传或链接解析
    API-->>Web: 返回媒体信息
    Web->>API: 提交分析任务
    API->>MQ: 投递异步分析消息
    API-->>Web: 返回任务已受理
    MQ->>Worker: 消费分析任务
    Worker->>State: 读取 Checkpoint
    alt 已有可复用上下文
        State-->>Worker: 返回 VideoContext 或阶段结果
    else 首次处理
        par 音频分支
            Worker->>Context: FFmpeg 切片 + ASR
        and 视觉分支
            Worker->>Context: 关键帧抽取 + OCR
        end
        Context->>State: 保存多模态上下文
    end
    Worker->>Search: 召回相关证据片段
    Search-->>Agent: 返回带时间戳证据
    loop 未通过校验且未超过预算
        Agent->>Agent: Planner -> Executor -> Critic
        Agent->>Search: 按反馈补充证据
    end
    Agent->>State: 保存最终结果与 Checkpoint
    Worker-->>Web: SSE 推送进度和结果
    Web-->>User: 展示结论、证据和追问入口
```

## 目录结构

```text
DoVideoAI/
|-- client/                 # Vue 3 前端
|-- server/                 # Spring Boot 后端与 Video Agent
|-- rocketmq/               # RocketMQ Broker 配置
|-- docs/                   # 项目文档和截图
|-- docker-compose.yml      # 本地中间件
|-- .env.example            # 环境变量模板
`-- README.md
```

## 环境要求

- JDK 21
- Node.js 22 或兼容版本
- Docker 与 Docker Compose
- FFmpeg，可在终端直接调用
- Tesseract OCR，建议安装 `chi_sim` 与 `eng` 语言包
- yt-dlp，可选，仅解析在线视频链接时需要
- SiliconFlow API Key，用于 LLM、ASR 和 Embedding 调用

## 快速启动

### 1. 准备环境变量

复制模板文件：

```bash
cp .env.example .env
```

Windows PowerShell 可使用：

```powershell
Copy-Item .env.example .env
```

然后编辑 `.env`，至少确认以下配置：

- `MYSQL_ROOT_PASSWORD`、`DB_USERNAME`、`DB_PASSWORD`、`DB_URL`
- `REDIS_PASSWORD`
- `MINIO_ACCESS_KEY`、`MINIO_SECRET_KEY`、`MINIO_ROOT_USER`、`MINIO_ROOT_PASSWORD`
- `SILICONFLOW_API_KEY`
- `LLM_MODEL`、`EMBEDDING_MODEL`、`ASR_MODEL`
- `FFMPEG_DIR`、`OCR_COMMAND`、`YTDLP_PATH`

默认后端地址为 `http://localhost:9090`，默认前端地址为 `http://localhost:5173`。

### 2. 启动中间件

```bash
docker compose up -d
```

该命令会启动 MySQL、Redis、MinIO、Qdrant、RocketMQ NameServer、RocketMQ Broker 和 RocketMQ Dashboard。

常用访问地址：

| 服务 | 地址 |
| :--- | :--- |
| MySQL | `localhost:3307` |
| Redis | `localhost:6379` |
| MinIO API | `http://localhost:9000` |
| MinIO Console | `http://localhost:9001` |
| Qdrant | `http://localhost:6333` |
| RocketMQ Dashboard | `http://localhost:8180` |

### 3. 加载环境变量

如果使用 Git Bash、macOS 或 Linux：

```bash
set -a
source .env
set +a
```

如果使用 Windows PowerShell：

```powershell
Get-Content .env | Where-Object { $_ -and $_ -notmatch '^\s*#' } | ForEach-Object {
  $name, $value = $_ -split '=', 2
  [Environment]::SetEnvironmentVariable($name, $value.Trim("'`""), 'Process')
}
```

### 4. 启动后端

```bash
cd server
./mvnw spring-boot:run
```

Windows PowerShell 可使用：

```powershell
cd server
.\mvnw.cmd spring-boot:run
```

后端启动后会监听 `http://localhost:9090`，并根据 `server/src/main/resources/schema.sql` 初始化所需数据表。

### 5. 启动前端

在新的终端中重新加载 `.env`，然后运行：

```bash
cd client
npm install
npm run dev
```

浏览器访问：

```text
http://localhost:5173
```

只想查看前端演示界面时，可以访问：

```text
http://localhost:5173/?demo
```

Demo 模式使用内置示例数据，不依赖后端分析链路。

## 常用接口

| 模块 | 接口 | 说明 |
| :--- | :--- | :--- |
| 用户 | `POST /user/register` | 注册 |
| 用户 | `POST /user/login` | 登录 |
| 用户 | `POST /user/logout` | 退出 |
| 媒体 | `POST /media/init-upload` | 初始化分片上传 |
| 媒体 | `GET /media/upload-status` | 查询已上传分片 |
| 媒体 | `POST /media/upload-chunk` | 上传分片 |
| 媒体 | `POST /media/complete-upload` | 合并分片 |
| 媒体 | `POST /media/upload` | 普通文件上传 |
| 媒体 | `POST /media/upload-url` | 在线视频链接解析 |
| 媒体 | `GET /media/list` | 视频列表 |
| 媒体 | `GET /media/playback` | 视频播放 |
| 媒体 | `DELETE /media/delete` | 删除视频 |
| 分析 | `POST /analysis/ai` | 提交 Agent 分析任务 |
| 分析 | `POST /analysis/follow-up` | 基于同一视频继续追问 |
| 分析 | `GET /analysis/analysis-status` | 查询分析状态 |
| 分析 | `GET /analysis/analysis-events` | 订阅分析 SSE 事件 |
| 分析 | `GET /analysis/evidence-search` | 检索视频证据 |
| 分析 | `GET /analysis/download` | 下载分析结果 |
| 管理 | `GET /admin/failed-analysis` | 查询失败分析任务 |
| 管理 | `POST /admin/failed-analysis/{id}/replay` | 重新投递失败任务 |

## 分析模式

| 模式 | 参数 | 适用场景 | 输出重点 |
| :--- | :--- | :--- | :--- |
| 通用分析 | `GENERAL` | 默认视频总结、会议纪要、内容理解 | 结论、证据、建议 |
| 学习复习 | `LEARNING` | 课程、讲座、知识讲解视频 | 知识大纲、重点难点、自测题、易错点 |
| 内容审查 | `REVIEW` | 观点核查、事实审查、质量评估 | 逻辑漏洞、夸大表述、遗漏点、存疑结论 |
| 内容创作 | `CREATION` | 短视频切片、文案提炼、传播素材 | 爆点片段、标题、简介、口播脚本 |

## 配置说明

| 变量 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `SERVER_PORT` | `9090` | 后端端口 |
| `VITE_API_BASE_URL` | `http://localhost:9090` | 前端请求的后端地址 |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:5173,http://127.0.0.1:5173` | 允许跨域来源 |
| `SILICONFLOW_BASE_URL` | `https://api.siliconflow.cn/v1` | 模型网关地址 |
| `LLM_MODEL` | `deepseek-ai/DeepSeek-V3.2` | Agent 使用的大语言模型 |
| `LLM_TIMEOUT_SECONDS` | `300` | LLM 请求超时时间 |
| `EMBEDDING_MODEL` | `BAAI/bge-m3` | 向量模型 |
| `ASR_MODEL` | `TeleAI/TeleSpeechASR` | 语音识别模型 |
| `QDRANT_ENABLED` | `true` | 是否启用 Qdrant 语义检索 |
| `QDRANT_COLLECTION` | `video_chunks` | Qdrant 集合名 |
| `AGENT_MAX_ROUNDS` | `2` | Agent 最大修正轮数 |
| `AGENT_MAX_DURATION_MS` | `120000` | Agent 预算时长 |
| `MINIO_BUCKET` | `media` | 视频与关键帧对象桶 |
| `ROCKETMQ_ANALYSIS_TOPIC` | `video-analysis-topic` | 分析任务主题 |
| `ROCKETMQ_ANALYSIS_DEAD_TOPIC` | `video-analysis-dead-topic` | 失败任务主题 |

敏感信息只应保存在本地 `.env` 中，不要提交到代码仓库。

## 开发命令

前端：

```bash
cd client
npm install
npm run dev
npm run build
```

后端：

```bash
cd server
./mvnw spring-boot:run
./mvnw test
```

查看中间件状态：

```bash
docker compose ps
docker compose logs -f
```

停止中间件：

```bash
docker compose down
```

如需同时清理本地数据卷目录，请先确认不再需要 `mysql/`、`redis/`、`minio/`、`qdrant/` 中的数据。

## 排查建议

- 后端启动失败：优先检查 `.env` 是否已加载、MySQL/Redis 是否可连接、端口是否被占用。
- 上传失败：检查 MinIO 账号密码、桶配置、单文件大小和网络中断后的续传状态。
- 分析一直排队：检查 RocketMQ Dashboard、Broker 日志和 `ROCKETMQ_NAME_SERVER`。
- 没有语音结果：检查 `SILICONFLOW_API_KEY`、`ASR_MODEL`、FFmpeg 是否可调用。
- 没有 OCR 结果：检查 Tesseract 是否安装，`chi_sim` 与 `eng` 语言包是否可用。
- 语义召回异常：检查 Qdrant 是否启动；禁用 Qdrant 后系统会降级到关键词检索。
- 前端无法连接后端：检查 `VITE_API_BASE_URL` 和 `CORS_ALLOWED_ORIGINS`。

## License

本项目基于 [MIT License](LICENSE) 开源。
