# HAProxy负载均衡配置

<cite>
**本文档引用的文件**
- [SETUP.md](file://SETUP.md)
- [SETUP.zh-CN.md](file://SETUP.zh-CN.md)
- [service-manager.js](file://desktop/service-manager.js)
- [anthropic-proxy.mjs](file://scripts/anthropic-proxy.mjs)
- [package.json](file://package.json)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)

## 简介
本指南面向在Clowder AI环境中部署HAProxy负载均衡器的技术人员，结合项目现有端口规划与反向代理实践，提供专业的HA配置建议。Clowder AI采用多服务架构：前端Next.js运行于3003端口，API服务运行于3004端口，Redis运行于6399端口；同时项目内提供了Anthropic API网关代理（9877端口），用于路由第三方网关请求。基于这些信息，本指南将详细说明如何在Clowder AI环境中部署HAProxy，涵盖frontend与backend配置、监听端口、绑定地址、负载均衡算法、会话保持、健康检查、权重与故障转移、SSL终止、HTTP重写与ACL控制，并给出性能优化建议。

## 项目结构
Clowder AI的服务端口与部署形态如下：
- 前端（Next.js）：3003
- API后端：3004
- Redis：6399
- 语音服务（ASR/TTS/LLM后处理）：9876/9878/9879
- Anthropic网关代理：9877

上述端口信息来自项目文档与脚本实现，为HAProxy配置提供依据。

```mermaid
graph TB
subgraph "客户端"
U["用户浏览器/移动应用"]
end
subgraph "Clowder AI内部服务"
FE["前端 Next.js<br/>端口 3003"]
API["API 后端<br/>端口 3004"]
RDS["Redis<br/>端口 6399"]
ASR["ASR 服务<br/>端口 9876"]
TTS["TTS 服务<br/>端口 9879"]
LLM["LLM 后处理<br/>端口 9878"]
PROXY["Anthropic 网关代理<br/>端口 9877"]
end
U --> |"HTTP/HTTPS"| FE
FE --> |"HTTP"| API
API --> RDS
API --> ASR
API --> TTS
API --> LLM
API --> PROXY
```

**图表来源**
- [SETUP.md:475-484](file://SETUP.md#L475-L484)
- [SETUP.zh-CN.md:475-484](file://SETUP.zh-CN.md#L475-L484)
- [anthropic-proxy.mjs:38](file://scripts/anthropic-proxy.mjs#L38)

**章节来源**
- [SETUP.md:475-484](file://SETUP.md#L475-L484)
- [SETUP.zh-CN.md:475-484](file://SETUP.zh-CN.md#L475-L484)
- [anthropic-proxy.mjs:38](file://scripts/anthropic-proxy.mjs#L38)

## 核心组件
- 前端服务（Next.js）：负责静态资源与SSR渲染，默认监听3003端口。在生产部署中，前端通常由反向代理统一入口，HAProxy可在此层实现SSL终止与静态资源缓存。
- API后端：提供REST与WebSocket接口，默认监听3004端口。HAProxy可在此层实现健康检查、会话保持与故障转移。
- Redis：默认监听6399端口，供API读写。HAProxy一般不直接代理Redis，但可配合防火墙策略限制访问。
- 语音服务：ASR（9876）、TTS（9879）、LLM后处理（9878）默认仅绑定127.0.0.1，若跨主机部署需显式绑定0.0.0.0。
- Anthropic网关代理：监听9877端口，用于将上游网关请求按slug转发至真实上游，具备重试与SSE规范化能力。

**章节来源**
- [SETUP.md:475-484](file://SETUP.md#L475-L484)
- [SETUP.zh-CN.md:475-484](file://SETUP.zh-CN.md#L475-L484)
- [anthropic-proxy.mjs:38](file://scripts/anthropic-proxy.mjs#L38)

## 架构总览
在Clowder AI环境中，HAProxy可部署于API与前端之间，承担以下职责：
- SSL终止与证书管理
- HTTP/HTTPS流量分发
- 健康检查与故障转移
- 会话保持（基于Cookie或Source IP）
- ACL访问控制与重写规则
- 与Anthropic网关代理协同

```mermaid
graph TB
subgraph "外部访问"
C["客户端"]
end
subgraph "HAProxy"
FE_BE["frontend backend<br/>监听 80/443"]
API_BE["api backend<br/>监听 3004"]
PROXY_BE["anthropic proxy backend<br/>监听 9877"]
end
subgraph "Clowder AI服务"
FE["前端 Next.js<br/>3003"]
API["API 后端<br/>3004"]
PROXY["Anthropic 代理<br/>9877"]
end
C --> |"HTTPS"| FE_BE
FE_BE --> |"HTTP"| FE
C --> |"HTTPS"| API_BE
API_BE --> |"HTTP"| API
C --> |"HTTP"| PROXY_BE
PROXY_BE --> |"HTTP"| PROXY
```

**图表来源**
- [SETUP.md:631-632](file://SETUP.md#L631-L632)
- [anthropic-proxy.mjs:38](file://scripts/anthropic-proxy.mjs#L38)

## 详细组件分析

### HAProxy frontend与backend配置
- 监听端口
  - 80/443：对外暴露HTTP/HTTPS入口，建议在生产环境强制HTTPS。
  - 3004：API后端监听端口，HAProxy将其转发至API容器。
  - 9877：Anthropic网关代理监听端口，用于第三方网关请求。
- 绑定地址
  - 建议将HAProxy绑定到0.0.0.0，以便接收来自外网的请求。
  - API与前端服务可在同一主机内监听回环地址，由HAProxy统一转发。
- frontend配置要点
  - 使用ACL匹配路径与主机头，实现多域名或多租户隔离。
  - 对静态资源（/static、/_next等）可启用压缩与缓存策略。
- backend配置要点
  - API后端：使用动态后端发现或静态后端列表，结合健康检查。
  - 前端后端：可直接指向前端容器，或通过路径重写映射到3003端口。
  - Anthropic代理后端：按slug转发，保留原始路径。

**章节来源**
- [SETUP.md:631-632](file://SETUP.md#L631-L632)
- [SETUP.zh-CN.md:621-622](file://SETUP.zh-CN.md#L621-L622)

### 负载均衡算法
- roundrobin：默认算法，适合无状态服务的均匀分发。
- static-rr：基于权重的静态轮询，适合不同规格实例的混合集群。
- leastconn：将新连接分配给活跃连接数最少的后端，适合长连接或会话密集型服务。
- source：基于客户端IP的哈希，确保同一客户端始终命中同一后端，便于会话保持。

**章节来源**
- [SETUP.md:631-632](file://SETUP.md#L631-L632)

### 会话保持策略
- Cookie粘性：在HAProxy层面设置cookie，确保同一会话命中同一后端。
- Source IP粘性：通过hash-type插入客户端IP，实现基于源地址的一致性。
- 适用场景：前端Next.js与API后端均可采用，但需注意后端实例扩缩容时的平滑迁移。

**章节来源**
- [SETUP.md:631-632](file://SETUP.md#L631-L632)

### 健康检查、权重与故障转移
- 健康检查：对API后端与前端后端分别进行HTTP GET探测，路径可设为/health或/。
- 权重：根据实例规格设置权重，实现资源倾斜。
- 故障转移：当后端不可用时，自动切换至备用实例；可结合重试与超时策略提升可用性。

**章节来源**
- [SETUP.md:631-632](file://SETUP.md#L631-L632)

### SSL终止与证书管理
- 建议在HAProxy层进行SSL终止，统一管理证书与TLS参数。
- 使用强加密套件与现代TLS版本，禁用不安全算法。
- 证书更新可通过自动化流程（如acme.sh）与HAProxy热重载结合。

**章节来源**
- [SETUP.md:560-568](file://SETUP.md#L560-L568)

### HTTP重写与ACL访问控制
- 路径重写：将外部路径映射到内部服务端口或子路径。
- 主机头匹配：基于Host头区分多域名或子域。
- 访问控制：基于IP白名单/黑名单、地理位置或业务ACL进行过滤。

**章节来源**
- [SETUP.md:631-632](file://SETUP.md#L631-L632)

### 与Anthropic网关代理的集成
- HAProxy可将特定路径（如/api/proxy/*）转发至9877端口的代理。
- 代理按slug解析上游，剥离前缀后转发至真实上游，具备重试与SSE规范化能力。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant HAProxy as "HAProxy"
participant Proxy as "Anthropic代理(9877)"
participant Upstream as "第三方网关"
Client->>HAProxy : "POST /api/proxy/my-gateway/v1/messages"
HAProxy->>Proxy : "转发请求剥离/my-gateway"
Proxy->>Proxy : "解析slug并校验"
Proxy->>Upstream : "转发至真实上游"
Upstream-->>Proxy : "返回响应含SSE/JSON"
Proxy-->>HAProxy : "规范化SSE/JSON"
HAProxy-->>Client : "返回标准化响应"
```

**图表来源**
- [anthropic-proxy.mjs:315-356](file://scripts/anthropic-proxy.mjs#L315-L356)
- [anthropic-proxy.mjs:403-452](file://scripts/anthropic-proxy.mjs#L403-L452)

**章节来源**
- [anthropic-proxy.mjs:38](file://scripts/anthropic-proxy.mjs#L38)
- [anthropic-proxy.mjs:315-356](file://scripts/anthropic-proxy.mjs#L315-L356)
- [anthropic-proxy.mjs:403-452](file://scripts/anthropic-proxy.mjs#L403-L452)

## 依赖关系分析
- HAProxy依赖Clowder AI各服务的端口与可达性：前端3003、API3004、Redis6399、语音服务9876/9878/9879、代理9877。
- 代理与上游网关的依赖关系通过配置文件动态管理，HAProxy需确保代理端口可达。
- 服务发现：可采用静态后端列表或外部服务发现（如Consul/Kubernetes）。

```mermaid
graph TB
HA["HAProxy"]
FE["前端(3003)"]
API["API(3004)"]
RDS["Redis(6399)"]
ASR["ASR(9876)"]
TTS["TTS(9879)"]
LLM["LLM(9878)"]
PROXY["代理(9877)"]
HA --> FE
HA --> API
HA --> RDS
HA --> ASR
HA --> TTS
HA --> LLM
HA --> PROXY
```

**图表来源**
- [SETUP.md:475-484](file://SETUP.md#L475-L484)
- [anthropic-proxy.mjs:38](file://scripts/anthropic-proxy.mjs#L38)

**章节来源**
- [SETUP.md:475-484](file://SETUP.md#L475-L484)
- [anthropic-proxy.mjs:38](file://scripts/anthropic-proxy.mjs#L38)

## 性能考量
- 连接池与并发：合理设置maxconn与内核参数，避免连接耗尽。
- 压缩与缓存：对静态资源启用gzip/deflate与缓存头，降低带宽与延迟。
- TLS优化：启用OCSP stapling与会话复用，减少握手开销。
- 健康检查频率：避免过于频繁导致后端压力过大，建议适度间隔。
- 日志与监控：开启access/error日志，结合Prometheus/Grafana监控关键指标。

## 故障排除指南
- 前端无法访问：检查HAProxy到3003端口的连通性与健康检查结果。
- API 502/504：确认API后端存活与响应时间，排查上游超时与重试策略。
- 代理转发异常：检查代理配置文件与slug映射，关注SSE规范化与重试逻辑。
- 语音服务不可达：确认语音服务绑定地址与防火墙策略，必要时改为0.0.0.0监听。

**章节来源**
- [SETUP.md:631-632](file://SETUP.md#L631-L632)
- [anthropic-proxy.mjs:524-536](file://scripts/anthropic-proxy.mjs#L524-L536)

## 结论
在Clowder AI环境中部署HAProxy的关键在于明确各服务端口与访问边界，结合SSL终止、健康检查、会话保持与ACL控制，构建高可用、可扩展的入口层。通过与Anthropic代理的协同，可进一步增强第三方网关的稳定性与兼容性。建议在生产环境中配套完善的监控与告警体系，持续优化性能与可靠性。