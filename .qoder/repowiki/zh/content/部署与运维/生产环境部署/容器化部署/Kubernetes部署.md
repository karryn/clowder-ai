# Kubernetes部署

<cite>
**本文档引用的文件**
- [README.md](file://README.md)
- [SETUP.md](file://SETUP.md)
- [scripts/start-windows.ps1](file://scripts/start-windows.ps1)
- [scripts/stop-windows.ps1](file://scripts/stop-windows.ps1)
- [scripts/user-redis.sh](file://scripts/user-redis.sh)
- [scripts/user-redis-autobackup.sh](file://scripts/user-redis-autobackup.sh)
- [scripts/thread-exports-autosave.sh](file://scripts/thread-exports-autosave.sh)
- [docs/harness-feedback/eval-domains/community-fixtures/custom-domain-example.yaml](file://docs/harness-feedback/eval-domains/community-fixtures/custom-domain-example.yaml)
- [guides/registry.yaml](file://guides/registry.yaml)
- [cat-cafe-skills/manifest.yaml](file://cat-cafe-skills/manifest.yaml)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本指南面向在Kubernetes集群中部署Clowder AI（Cat Café）平台，提供从资源配置到运维管理的完整实践。Clowder AI是一个多智能体协作平台，支持多模型路由、持久化身份、跨模型评审、共享记忆与技能框架等能力。本指南基于仓库中的脚本与配置文件，提炼出适用于Kubernetes的部署要点，包括服务编排、存储持久化、网络暴露、安全与权限控制、监控与备份等。

## 项目结构
Clowder AI采用多包（monorepo）结构，核心服务包括API后端、前端界面、可选的嵌入服务（Embedding）、语音服务（ASR/TTS/LLM后处理），以及本地Redis作为内存/持久化存储。部署时应关注以下关键目录与文件：
- packages/api：后端服务，监听3004端口
- desktop：桌面应用打包与安装器（可忽略于纯K8s部署）
- scripts：本地开发与运维脚本（包含Redis与备份相关脚本）
- docs：架构与使用文档
- guides与cat-cafe-skills：工作流与技能清单（可作为部署后业务配置参考）

```mermaid
graph TB
subgraph "开发与部署"
Scripts["scripts/* 脚本"]
Docs["docs/* 文档"]
Guides["guides/* 引导"]
Skills["cat-cafe-skills/* 技能"]
end
subgraph "运行时服务"
API["packages/api 后端服务<br/>端口 3004"]
Frontend["前端界面<br/>端口 3003"]
Redis["Redis 存储<br/>端口 6399"]
Embed["嵌入服务可选<br/>端口 9880"]
ASR["语音识别可选<br/>端口 9876"]
TTS["语音合成可选<br/>端口 9879"]
LLMPost["LLM后处理可选<br/>端口 9878"]
end
Scripts --> API
Scripts --> Frontend
Scripts --> Redis
Scripts --> Embed
Scripts --> ASR
Scripts --> TTS
Scripts --> LLMPost
Guides --> API
Skills --> API
Docs --> API
```

图表来源
- [SETUP.md:553-634](file://SETUP.md#L553-L634)
- [scripts/start-windows.ps1:159-166](file://scripts/start-windows.ps1#L159-L166)
- [scripts/start-windows.ps1:398-427](file://scripts/start-windows.ps1#L398-L427)

章节来源
- [README.md:74-121](file://README.md#L74-L121)
- [SETUP.md:475-485](file://SETUP.md#L475-L485)

## 核心组件
- API后端服务：提供REST接口与WebSocket通信，监听3004端口，默认仅绑定本地回环地址，远程部署需开放至0.0.0.0并配置CORS。
- 前端界面：Next.js应用，监听3003端口，通过环境变量NEXT_PUBLIC_API_URL指向后端。
- Redis存储：默认端口6399，支持持久化与内存模式（--memory），生产环境建议独立部署并启用备份。
- 可选服务：嵌入服务（9880）、ASR（9876）、TTS（9879）、LLM后处理（9878）。

章节来源
- [SETUP.md:475-485](file://SETUP.md#L475-L485)
- [SETUP.md:559-572](file://SETUP.md#L559-L572)
- [scripts/start-windows.ps1:160-162](file://scripts/start-windows.ps1#L160-L162)

## 架构总览
Clowder AI在Kubernetes中的典型拓扑如下：前端通过Ingress暴露，后端API通过Service暴露，Redis作为Stateful服务或外部托管，可选的嵌入与语音服务以Deployment方式部署并通过Service暴露。

```mermaid
graph TB
Client["客户端浏览器/移动应用"]
Ingress["K8s Ingress<br/>域名与TLS"]
SVC_API["Service API<br/>ClusterIP:3004"]
POD_API["Pod API<br/>容器: API"]
SVC_FE["Service Frontend<br/>ClusterIP:3003"]
POD_FE["Pod Frontend<br/>容器: Next.js"]
SVC_REDIS["Service Redis<br/>ClusterIP:6399"]
STS_REDIS["StatefulSet Redis<br/>PVC 持久化"]
SVC_EMB["Service Embedding<br/>ClusterIP:9880"]
POD_EMB["Pod Embedding<br/>容器: 嵌入服务"]
SVC_ASRTTS["Service ASR/TTS/LLM<br/>ClusterIP:9876/9879/9878"]
POD_ASRTTS["Pod ASR/TTS/LLM<br/>容器: 语音服务"]
Client --> Ingress --> SVC_API
Client --> Ingress --> SVC_FE
SVC_FE --> POD_FE
SVC_API --> POD_API
POD_API --> SVC_REDIS --> STS_REDIS
POD_API --> SVC_EMB --> POD_EMB
POD_API --> SVC_ASRTTS --> POD_ASRTTS
```

图表来源
- [SETUP.md:559-583](file://SETUP.md#L559-L583)
- [SETUP.md:574-585](file://SETUP.md#L574-L585)
- [scripts/start-windows.ps1:160-162](file://scripts/start-windows.ps1#L160-L162)

## 详细组件分析

### API后端服务（Deployment + Service）
- Pod模板：镜像来自packages/api构建产物，挂载必要配置（如.env），设置环境变量（API_SERVER_HOST、REDIS_URL、FRONTEND_URL等）。
- 健康检查：提供存活探针与就绪探针，探针路径可参考后端实现。
- 服务暴露：Service ClusterIP:3004，配合Ingress进行域名与TLS终止。
- 滚动更新：设置最大不可用/最大溢出副本数，确保平滑升级。
- 资源配额：根据并发与响应时间设定requests/limits，避免雪崩效应。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Ingress as "Ingress"
participant Svc as "Service API"
participant Pod as "Pod API"
participant Redis as "Redis"
Client->>Ingress : HTTPS 请求
Ingress->>Svc : 转发到 3004
Svc->>Pod : 转发到 Pod
Pod->>Redis : 读写键值数据
Redis-->>Pod : 返回结果
Pod-->>Svc : 响应
Svc-->>Ingress : 响应
Ingress-->>Client : 返回结果
```

图表来源
- [SETUP.md:559-572](file://SETUP.md#L559-L572)
- [SETUP.md:587-600](file://SETUP.md#L587-L600)

章节来源
- [SETUP.md:559-572](file://SETUP.md#L559-L572)
- [SETUP.md:587-600](file://SETUP.md#L587-L600)

### 前端服务（Deployment + Service）
- Pod模板：Next.js静态资源与SSR，通过NEXT_PUBLIC_API_URL指向后端API。
- 服务暴露：Service ClusterIP:3003，Ingress统一入口。
- 回源策略：Ingress可配置反向代理到前端Service，或直接由浏览器访问。

章节来源
- [SETUP.md:213-217](file://SETUP.md#L213-L217)
- [SETUP.md:563-568](file://SETUP.md#L563-L568)

### Redis存储（StatefulSet + PVC）
- 独立部署：StatefulSet + Headless Service + PVC，持久化到本地盘或云盘。
- 内存模式：通过环境变量MEMORY_STORE启用，适合测试环境。
- 备份策略：使用脚本实现本地与异地备份，建议在K8s中以CronJob运行。

```mermaid
flowchart TD
Start(["启动"]) --> CheckMode{"是否启用内存模式？"}
CheckMode --> |是| MemMode["设置 MEMORY_STORE=1<br/>跳过Redis"]
CheckMode --> |否| DeployRedis["部署 StatefulSet Redis<br/>PVC 持久化"]
DeployRedis --> Backup["配置备份任务 CronJob<br/>本地与异地"]
MemMode --> End(["完成"])
Backup --> End
```

图表来源
- [scripts/start-windows.ps1:423-427](file://scripts/start-windows.ps1#L423-L427)
- [scripts/user-redis.sh:173-198](file://scripts/user-redis.sh#L173-L198)
- [scripts/user-redis-autobackup.sh:206-231](file://scripts/user-redis-autobackup.sh#L206-L231)

章节来源
- [scripts/start-windows.ps1:398-427](file://scripts/start-windows.ps1#L398-L427)
- [scripts/user-redis.sh:173-198](file://scripts/user-redis.sh#L173-L198)
- [scripts/user-redis-autobackup.sh:206-231](file://scripts/user-redis-autobackup.sh#L206-L231)

### 嵌入服务（Deployment + Service）
- 用途：为记忆检索提供向量嵌入，提升召回质量。
- 部署：Deployment + Service ClusterIP:9880，API后端通过环境变量EMBED_URL访问。
- 依赖：Python运行时与模型库，建议使用GPU节点或专用资源池。

章节来源
- [SETUP.md:54-56](file://SETUP.md#L54-L56)
- [SETUP.md:574-585](file://SETUP.md#L574-L585)

### 语音服务（ASR/TTS/LLM后处理）
- ASR（Whisper/Qwen3）：端口9876，支持本地部署与远端访问。
- TTS（Qwen3/Kokoro/edge-tts）：端口9879，支持缓存目录配置。
- LLM后处理：端口9878，用于语音纠错。
- 部署：独立Deployment + Service，API后端通过环境变量配置URL。

章节来源
- [SETUP.md:286-308](file://SETUP.md#L286-L308)
- [SETUP.md:574-585](file://SETUP.md#L574-L585)

### Ingress配置（外部访问与TLS）
- 域名解析：通过DNS将域名指向Ingress控制器IP。
- TLS证书：使用Let's Encrypt或私有CA证书，Ingress注解配置证书密文。
- 路由规则：/api/与/sockjs-node/转发到后端Service，静态资源转发到前端Service。
- CORS与私有网络：根据需要设置CORS_ALLOW_PRIVATE_NETWORK与API_SERVER_HOST。

```mermaid
sequenceDiagram
participant User as "用户"
participant DNS as "DNS"
participant Ingress as "Ingress"
participant FE_SVC as "Frontend Service"
participant API_SVC as "API Service"
User->>DNS : 解析域名
DNS-->>User : 返回 Ingress IP
User->>Ingress : HTTPS 请求
Ingress->>FE_SVC : / 路由到前端
Ingress->>API_SVC : /api/ 路由到后端
API_SVC-->>Ingress : 响应
FE_SVC-->>Ingress : 响应
Ingress-->>User : 返回页面与API响应
```

图表来源
- [SETUP.md:587-600](file://SETUP.md#L587-L600)
- [SETUP.md:563-568](file://SETUP.md#L563-L568)

章节来源
- [SETUP.md:587-600](file://SETUP.md#L587-L600)

### ConfigMap与Secret
- ConfigMap：存放非敏感配置（如前端NEXT_PUBLIC_*、日志级别等）。
- Secret：存放敏感信息（如API密钥、数据库连接串、TLS证书密钥对）。
- 挂载方式：通过volumeMounts挂载到Pod，或通过环境变量注入。

章节来源
- [SETUP.md:197-246](file://SETUP.md#L197-L246)

### 资源配额、请求与限制
- CPU/内存：根据负载模型设置requests与limits，避免节点资源争用。
- HPA：基于CPU使用率或自定义指标（如HTTP请求数、队列长度）启用水平扩展。
- PodDisruptionBudget：保障最小可用副本数，配合滚动更新。

章节来源
- [SETUP.md:559-572](file://SETUP.md#L559-L572)

### RBAC与安全上下文
- RBAC：为后端与运维组件创建ServiceAccount与Role/ClusterRole，限制权限范围。
- 安全上下文：设置fsGroup、runAsUser、allowPrivilegeEscalation=false等，降低攻击面。
- 网络策略：限制Ingress到后端的流量，仅允许必要的端口与路径。

章节来源
- [SETUP.md:602-612](file://SETUP.md#L602-L612)

### 命名空间管理
- 建议按环境（dev/staging/prod）划分命名空间，隔离资源与权限。
- 通过ResourceQuota与LimitRange约束资源使用。

章节来源
- [SETUP.md:559-572](file://SETUP.md#L559-L572)

### kubectl命令行操作指南
- 基本操作：获取Pod/Service/Ingress状态，查看日志与事件。
- 滚动更新：替换镜像版本，观察滚动进度与健康状态。
- 调试：exec进入Pod，检查网络连通性与端口监听。
- 备份恢复：导出/导入Redis快照，恢复线程数据。

章节来源
- [SETUP.md:521-551](file://SETUP.md#L521-L551)

### 集群监控配置
- 指标采集：Prometheus/Grafana监控Pod CPU/内存/网络与后端指标。
- 日志采集：Fluentd/Elasticsearch收集容器日志，结合Kibana可视化。
- 告警：基于阈值与异常模式设置告警规则（如5xx错误率、延迟、Redis连接数）。

章节来源
- [SETUP.md:521-551](file://SETUP.md#L521-L551)

## 依赖关系分析
- API后端依赖Redis存储与可选的嵌入/语音服务。
- 前端依赖后端API，通过NEXT_PUBLIC_API_URL配置。
- Ingress负责域名解析与TLS终止，转发到相应Service。
- 备份与导出脚本可作为运维工具集成到K8s CronJob。

```mermaid
graph LR
FE["前端"] --> API["后端API"]
API --> Redis["Redis"]
API --> Embed["嵌入服务"]
API --> ASR["ASR/TTS/LLM"]
Ingress["Ingress"] --> FE
Ingress --> API
Cron["CronJob 备份/导出"] --> Redis
```

图表来源
- [SETUP.md:559-585](file://SETUP.md#L559-L585)
- [scripts/user-redis-autobackup.sh:206-231](file://scripts/user-redis-autobackup.sh#L206-L231)
- [scripts/thread-exports-autosave.sh:129-165](file://scripts/thread-exports-autosave.sh#L129-L165)

章节来源
- [SETUP.md:559-585](file://SETUP.md#L559-L585)

## 性能考虑
- 资源预留：为API与前端设置合理的requests/limits，避免突发流量导致OOM或CPU饥饿。
- 连接池：Redis连接池大小与超时配置，避免连接耗尽。
- 缓存策略：前端静态资源与API响应缓存，减少后端压力。
- 网络优化：Ingress启用gzip/HTTP/2，CDN加速静态资源。

## 故障排查指南
- 启动失败：检查Pod事件与日志，确认端口占用与依赖服务可达。
- Redis问题：检查PVC与持久化卷，确认备份任务是否成功。
- CORS错误：核对FRONTEND_URL与API_SERVER_HOST，确保CORS白名单正确。
- 语音服务不可用：检查端口监听与Python依赖，确认ffmpeg可用。

章节来源
- [SETUP.md:613-634](file://SETUP.md#L613-L634)

## 结论
通过将Clowder AI的核心服务容器化并纳入Kubernetes管理，可以实现高可用、弹性伸缩与统一运维。建议遵循本指南的资源配置、网络暴露、安全与权限控制、监控与备份最佳实践，结合业务需求逐步完善部署细节。

## 附录
- 评估域示例：社区项目可参考custom-domain-example.yaml定义评估域，便于在K8s中统一管理。
- 引导与技能：guides/registry.yaml与cat-cafe-skills/manifest.yaml可用于指导部署后的业务配置与工作流编排。

章节来源
- [docs/harness-feedback/eval-domains/community-fixtures/custom-domain-example.yaml:12-31](file://docs/harness-feedback/eval-domains/community-fixtures/custom-domain-example.yaml#L12-L31)
- [guides/registry.yaml:1-173](file://guides/registry.yaml#L1-L173)
- [cat-cafe-skills/manifest.yaml:1-800](file://cat-cafe-skills/manifest.yaml#L1-L800)