# Docker环境配置

<cite>
**本文档引用的文件**
- [F102-记忆适配器重构.md](file://docs/features/F102-memory-adapter-refactor.md)
- [F145-MCP便携式配置.md](file://docs/features/F145-mcp-portable-provisioning.md)
- [start-dev.sh](file://scripts/start-dev.sh)
- [setup.sh](file://scripts/setup.sh)
- [start-windows.ps1](file://scripts/start-windows.ps1)
- [stop-windows.ps1](file://scripts/stop-windows.ps1)
- [start-entry.mjs](file://scripts/start-entry.mjs)
- [check-env-example.test.mjs](file://scripts/check-env-example.test.mjs)
- [derive-worktree-ports.mjs](file://scripts/derive-worktree-ports.mjs)
- [runtime-worktree.sh](file://scripts/runtime-worktree.sh)
- [check-env-registry.test.mjs](file://scripts/check-env-registry.test.mjs)
- [check-env-port-drift.test.mjs](file://scripts/check-env-port-drift.test.mjs)
- [check-env-example.test.mjs](file://scripts/check-env-example.test.mjs)
- [check-env-registry.test.mjs](file://scripts/check-env-registry.test.mjs)
- [check-env-port-drift.test.mjs](file://scripts/check-env-port-drift.test.mjs)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概览](#架构概览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介

本指南提供了Clowder AI项目完整的Docker环境配置说明。该项目采用多服务架构，包含API服务器、前端应用、Redis缓存以及可选的语音处理服务。文档涵盖了Docker环境准备、Docker Compose配置、服务定义、网络配置、卷挂载、环境变量设置，以及开发和生产环境的不同配置策略。

## 项目结构

Clowder AI项目采用monorepo结构，主要包含以下核心模块：

```mermaid
graph TB
subgraph "项目根目录"
Root[项目根目录]
Scripts[scripts/ - 启动和配置脚本]
Docs[docs/ - 文档]
Packages[packages/ - 核心包]
Desktop[desktop/ - 桌面应用]
end
subgraph "核心包"
API[packages/api - API服务器]
Web[packages/web - 前端应用]
Shared[packages/shared - 共享模块]
MCP[mcp-server - MCP服务器]
end
subgraph "配置文件"
Env[.env - 环境配置]
Setup[setup.sh - 安装脚本]
Dev[start-dev.sh - 开发启动脚本]
Windows[start-windows.ps1 - Windows启动脚本]
end
Root --> Scripts
Root --> Docs
Root --> Packages
Root --> Desktop
Packages --> API
Packages --> Web
Packages --> Shared
Packages --> MCP
Root --> Env
Root --> Setup
Root --> Dev
Root --> Windows
```

**图表来源**
- [start-dev.sh:1-100](file://scripts/start-dev.sh#L1-L100)
- [setup.sh:1-100](file://scripts/setup.sh#L1-L100)

**章节来源**
- [start-dev.sh:1-200](file://scripts/start-dev.sh#L1-L200)
- [setup.sh:1-200](file://scripts/setup.sh#L1-L200)

## 核心组件

### 环境变量系统

项目使用灵活的环境变量系统，支持多种配置模式：

| 环境变量类别 | 描述 | 默认值 | 用途 |
|------------|------|--------|------|
| 核心端口 | FRONTEND_PORT, API_SERVER_PORT, REDIS_PORT | 3003, 3004, 6399 | 应用服务端口配置 |
| 功能开关 | ANTHROPIC_PROXY_ENABLED, ASR_ENABLED, TTS_ENABLED | 0/1 | 可选服务启用控制 |
| 存储配置 | REDIS_URL, MESSAGE_TTL_SECONDS | redis://localhost:6399 | 数据持久化配置 |
| 模型配置 | EMBED_MODE, WHISPER_URL, TTS_URL | off/http://localhost:9876 | AI服务集成 |

### 启动脚本架构

项目提供多平台启动脚本，支持不同的运行模式：

```mermaid
flowchart TD
Start[启动入口] --> Platform{平台检测}
Platform --> |Linux/macOS| BashScript[start-dev.sh]
Platform --> |Windows| PowerShell[start-windows.ps1]
BashScript --> Mode{运行模式}
PowerShell --> Mode
Mode --> |开发模式| DevMode[开发模式启动]
Mode --> |生产模式| ProdMode[生产模式启动]
Mode --> |内存模式| MemoryMode[内存存储模式]
DevMode --> RedisCheck{Redis可用?}
ProdMode --> RedisCheck
MemoryMode --> RedisCheck
RedisCheck --> |是| RedisEnabled[使用Redis]
RedisCheck --> |否| MemoryStorage[使用内存存储]
RedisEnabled --> Services[启动服务]
MemoryStorage --> Services
Services --> Complete[启动完成]
```

**图表来源**
- [start-dev.sh:1-150](file://scripts/start-dev.sh#L1-L150)
- [start-windows.ps1:57-120](file://scripts/start-windows.ps1#L57-L120)

**章节来源**
- [start-dev.sh:90-180](file://scripts/start-dev.sh#L90-L180)
- [setup.sh:285-380](file://scripts/setup.sh#L285-L380)
- [start-windows.ps1:57-120](file://scripts/start-windows.ps1#L57-L120)

## 架构概览

### 服务架构图

```mermaid
graph TB
subgraph "客户端层"
Browser[浏览器客户端]
DesktopApp[桌面应用]
Mobile[移动应用]
end
subgraph "API层"
APIServer[API服务器]
Auth[认证服务]
Proxy[代理服务]
end
subgraph "AI服务层"
ASR[语音识别服务]
TTS[语音合成服务]
Embedding[嵌入向量服务]
LLMPost[LLM后处理服务]
end
subgraph "数据层"
Redis[(Redis缓存)]
FileSystem[(文件系统)]
VectorDB[(向量数据库)]
end
Browser --> APIServer
DesktopApp --> APIServer
Mobile --> APIServer
APIServer --> Auth
APIServer --> Proxy
APIServer --> Redis
APIServer --> FileSystem
APIServer --> ASR
APIServer --> TTS
APIServer --> Embedding
APIServer --> LLMPost
ASR --> FileSystem
TTS --> FileSystem
Embedding --> VectorDB
LLMPost --> FileSystem
```

**图表来源**
- [F102-记忆适配器重构.md:37-68](file://docs/features/F102-memory-adapter-refactor.md#L37-L68)
- [F145-MCP便携式配置.md:28-52](file://docs/features/F145-mcp-portable-provisioning.md#L28-L52)

### 网络拓扑

```mermaid
graph LR
subgraph "Docker网络"
subgraph "前端网络"
FrontendNet[frontend-net]
Frontend[前端容器]
API[API容器]
end
subgraph "AI服务网络"
AINet[ai-services-net]
ASR[ASR服务]
TTS[TTS服务]
Embedding[嵌入服务]
LLMPP[LLM后处理]
end
subgraph "数据网络"
DataNet[data-net]
Redis[Redis容器]
Storage[存储卷]
end
end
FrontendNet -.->|内部通信| AINet
AINet -.->|AI服务| DataNet
Frontend --> API
API --> Redis
ASR --> Embedding
TTS --> LLMPP
```

**图表来源**
- [F102-记忆适配器重构.md:293-300](file://docs/features/F102-memory-adapter-refactor.md#L293-L300)
- [setup.sh:302-377](file://scripts/setup.sh#L302-L377)

## 详细组件分析

### API服务器配置

API服务器是系统的核心，负责业务逻辑处理和数据协调：

```mermaid
classDiagram
class APIServer {
+number port
+string nodeEnv
+RedisClient redis
+AuthService auth
+start() void
+stop() void
+healthCheck() boolean
}
class RedisClient {
+string host
+number port
+string password
+connect() Promise
+disconnect() void
+ping() Promise
}
class AuthService {
+string jwtSecret
+validateToken(token) User
+generateToken(user) string
}
class APIService {
+processRequest(req) Response
+validateInput(data) boolean
+handleError(error) ErrorResponse
}
APIServer --> RedisClient : "使用"
APIServer --> AuthService : "依赖"
APIServer --> APIService : "包含"
APIService --> RedisClient : "读写"
```

**图表来源**
- [start-dev.sh:775-797](file://scripts/start-dev.sh#L775-L797)
- [start-windows.ps1:522-570](file://scripts/start-windows.ps1#L522-L570)

### Redis缓存配置

Redis作为主要的数据存储，支持多种配置模式：

| 配置模式 | 描述 | 适用场景 | 性能特点 |
|----------|------|----------|----------|
| 开发模式(dev) | 本地开发，数据可丢失 | 开发测试 | 低延迟，易重置 |
| 生产模式(production) | 生产环境，数据持久化 | 生产部署 | 高可靠性 |
| 开源模式(opensource) | 开源演示，简化配置 | 社区使用 | 最简配置 |

**章节来源**
- [start-dev.sh:253-309](file://scripts/start-dev.sh#L253-L309)
- [start-dev.sh:426-453](file://scripts/start-dev.sh#L426-L453)

### AI服务配置

项目集成了多种AI服务，支持语音识别、语音合成、嵌入向量和LLM后处理：

```mermaid
sequenceDiagram
participant Client as 客户端
participant API as API服务器
participant ASR as 语音识别
participant TTS as 语音合成
participant Embed as 嵌入服务
participant LLM as LLM后处理
Client->>API : 请求语音处理
API->>ASR : 转录音频
ASR-->>API : 文本结果
API->>LLM : 文本纠错
LLM-->>API : 纠错结果
API->>Embed : 向量嵌入
Embed-->>API : 向量表示
API->>TTS : 合成语音
TTS-->>API : 音频文件
API-->>Client : 处理结果
```

**图表来源**
- [setup.sh:314-377](file://scripts/setup.sh#L314-L377)
- [F145-MCP便携式配置.md:53-70](file://docs/features/F145-mcp-portable-provisioning.md#L53-L70)

**章节来源**
- [setup.sh:385-435](file://scripts/setup.sh#L385-L435)
- [F145-MCP便携式配置.md:70-111](file://docs/features/F145-mcp-portable-provisioning.md#L70-L111)

## 依赖分析

### 环境依赖

项目对系统环境有明确的要求：

```mermaid
graph TD
subgraph "必需依赖"
NodeJS[Node.js v20+]
PNPM[pnpm包管理器]
Git[Git版本控制]
end
subgraph "可选依赖"
Python[Python3]
Redis[Redis服务器]
Docker[Docker引擎]
Compose[Docker Compose]
end
subgraph "容器化依赖"
DockerEngine[Docker Engine]
ComposeV2[Docker Compose v2]
Network[自定义网络]
Volume[命名卷]
end
NodeJS --> Project[项目构建]
PNPM --> Project
Git --> Project
Python --> AIFeatures[AI功能]
Redis --> DataStorage[数据存储]
DockerEngine --> Containerization[容器化]
ComposeV2 --> Orchestration[编排]
Network --> ServiceDiscovery[服务发现]
Volume --> Persistence[数据持久化]
```

**图表来源**
- [setup.sh:65-117](file://scripts/setup.sh#L65-L117)
- [start-dev.sh:49-56](file://scripts/start-dev.sh#L49-L56)

### 服务依赖关系

```mermaid
graph LR
subgraph "启动顺序"
Redis[Redis服务]
APIServer[API服务器]
Frontend[前端应用]
AIServices[AI服务]
end
subgraph "依赖检查"
PortCheck[端口检查]
HealthCheck[健康检查]
DependencyCheck[依赖检查]
end
Redis --> PortCheck
APIServer --> HealthCheck
Frontend --> DependencyCheck
PortCheck --> APIServer
HealthCheck --> AIServices
DependencyCheck --> Frontend
APIServer --> AIServices
AIServices --> Redis
```

**图表来源**
- [start-dev.sh:719-762](file://scripts/start-dev.sh#L719-L762)
- [start-windows.ps1:301-306](file://scripts/start-windows.ps1#L301-L306)

**章节来源**
- [setup.sh:65-117](file://scripts/setup.sh#L65-L117)
- [start-dev.sh:477-557](file://scripts/start-dev.sh#L477-L557)

## 性能考虑

### 端口管理和资源分配

项目实现了智能的端口管理和资源分配机制：

| 端口类别 | 默认端口 | 功能描述 | 资源需求 |
|----------|----------|----------|----------|
| 前端端口 | 3003 | 开发热重载 | 低 |
| API端口 | 3004 | 主要API服务 | 中等 |
| Redis端口 | 6399 | 数据缓存 | 低 |
| ASR端口 | 9876 | 语音识别 | 中等 |
| TTS端口 | 9879 | 语音合成 | 中等 |
| 嵌入端口 | 9880 | 向量服务 | 中等 |
| LLM端口 | 9878 | 文本纠错 | 中等 |

### 内存和存储优化

```mermaid
flowchart TD
MemoryOptimization[内存优化] --> CacheStrategy[缓存策略]
StorageOptimization[存储优化] --> VolumeMount[卷挂载]
CacheStrategy --> RedisConfig[Redis配置]
CacheStrategy --> MemoryLimit[内存限制]
VolumeMount --> PersistentVolume[持久卷]
VolumeMount --> TemporaryVolume[临时卷]
RedisConfig --> EvictionPolicy[淘汰策略]
RedisConfig --> MaxMemory[最大内存]
MemoryLimit --> ContainerMemory[容器内存]
MemoryLimit --> SwapMemory[交换内存]
PersistentVolume --> DataDir[数据目录]
PersistentVolume --> BackupDir[备份目录]
TemporaryVolume --> TempDir[临时目录]
TemporaryVolume --> LogDir[日志目录]
```

**图表来源**
- [start-dev.sh:426-453](file://scripts/start-dev.sh#L426-L453)
- [start-dev.sh:351-374](file://scripts/start-dev.sh#L351-L374)

**章节来源**
- [start-dev.sh:351-453](file://scripts/start-dev.sh#L351-L453)
- [start-dev.sh:465-466](file://scripts/start-dev.sh#L465-L466)

## 故障排除指南

### 常见启动问题

| 问题类型 | 症状 | 解决方案 | 预防措施 |
|----------|------|----------|----------|
| 端口冲突 | 启动失败，端口已被占用 | 使用`--memory`模式或修改端口 | 启动前检查端口占用 |
| Redis连接失败 | 数据库连接异常 | 检查Redis服务状态 | 使用健康检查脚本 |
| 环境变量错误 | 配置不生效 | 验证.env文件格式 | 使用配置验证脚本 |
| 依赖缺失 | 构建失败 | 安装缺失依赖 | 运行安装检查脚本 |

### 调试工具和方法

```mermaid
graph TB
subgraph "调试工具"
PortChecker[端口检查器]
HealthMonitor[健康监控]
LogAnalyzer[日志分析器]
ConfigValidator[配置验证器]
end
subgraph "诊断流程"
Issue[问题发现]
Collect[收集信息]
Analyze[分析问题]
Fix[解决问题]
Verify[验证修复]
end
Issue --> Collect
Collect --> PortChecker
Collect --> HealthMonitor
Collect --> LogAnalyzer
Collect --> ConfigValidator
PortChecker --> Analyze
HealthMonitor --> Analyze
LogAnalyzer --> Analyze
ConfigValidator --> Analyze
Analyze --> Fix
Fix --> Verify
```

**图表来源**
- [start-dev.sh:621-638](file://scripts/start-dev.sh#L621-L638)
- [start-dev.sh:738-762](file://scripts/start-dev.sh#L738-L762)

**章节来源**
- [start-dev.sh:621-762](file://scripts/start-dev.sh#L621-L762)
- [check-env-example.test.mjs:19](file://scripts/check-env-example.test.mjs#L19)

## 结论

Clowder AI项目的Docker环境配置展现了现代微服务架构的最佳实践。通过灵活的环境变量系统、多平台启动脚本、智能的端口管理和资源优化，项目实现了高度的可移植性和可维护性。

关键优势包括：
- **多环境支持**：开发、生产和开源演示三种配置模式
- **容器化友好**：完整的Docker配置和健康检查
- **服务解耦**：AI服务独立部署和管理
- **自动化运维**：完善的启动、停止和监控脚本

建议在生产环境中使用独立的Docker Compose文件，结合Kubernetes进行服务编排，以获得更好的可扩展性和可靠性。

## 附录

### Docker Compose配置模板

```yaml
version: '3.8'

services:
  api:
    build: ./packages/api
    ports:
      - "3004:3004"
    environment:
      - NODE_ENV=production
      - REDIS_URL=redis://redis:6379
    depends_on:
      - redis
    volumes:
      - ./packages/api:/app
      - /app/node_modules
  
  frontend:
    build: ./packages/web
    ports:
      - "3003:3003"
    environment:
      - NEXT_PUBLIC_API_URL=http://localhost:3004
    depends_on:
      - api
  
  redis:
    image: redis:6-alpine
    ports:
      - "6399:6399"
    volumes:
      - redis-data:/data
  
  asr-service:
    image: python:3.9-slim
    ports:
      - "9876:9876"
    environment:
      - MODEL_PATH=/models
    volumes:
      - asr-models:/models
      - asr-cache:/cache

volumes:
  redis-data:
  asr-models:
  asr-cache:

networks:
  default:
    name: clowder-network
```

### 环境变量参考

完整的环境变量列表和默认值可以在以下文件中找到：
- [setup.sh:298-377](file://scripts/setup.sh#L298-L377)
- [start-dev.sh:351-374](file://scripts/start-dev.sh#L351-L374)
- [start-windows.ps1:70-87](file://scripts/start-windows.ps1#L70-L87)