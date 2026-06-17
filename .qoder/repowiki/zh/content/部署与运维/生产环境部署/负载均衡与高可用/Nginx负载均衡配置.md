# Nginx负载均衡配置

<cite>
**本文档引用的文件**
- [SETUP.md](file://SETUP.md)
- [SETUP.zh-CN.md](file://SETUP.zh-CN.md)
- [F156-websocket-security-hardening.md](file://docs/features/F156-websocket-security-hardening.md)
- [README.md](file://README.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概览](#架构概览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)

## 简介

Clowder AI是一个基于Node.js的多智能体协作平台，采用反向代理架构来提供高可用性和安全性。在Clowder AI中，Nginx作为反向代理服务器位于前端应用和API服务之间，承担着负载均衡、SSL终止、缓存优化和安全防护的重要职责。

该平台的核心服务包括：
- **前端服务**：运行在端口3003，基于Next.js框架
- **API服务**：运行在端口3004，提供RESTful API和WebSocket支持
- **实时通信**：通过Socket.IO和WebSocket实现双向通信

## 项目结构

Clowder AI采用微服务架构，主要组件分布如下：

```mermaid
graph TB
subgraph "客户端层"
Browser[Web浏览器]
Mobile[移动应用]
Desktop[桌面应用]
end
subgraph "反向代理层"
Nginx[Nginx负载均衡器]
SSL[SSL/TLS终止]
end
subgraph "应用服务层"
Frontend[前端服务<br/>端口 3003]
API[API服务<br/>端口 3004]
Redis[Redis缓存<br/>端口 6399]
end
subgraph "外部服务层"
Providers[第三方AI提供商]
Feishu[飞书集成]
Telegram[Telegram集成]
end
Browser --> Nginx
Mobile --> Nginx
Desktop --> Nginx
Nginx --> SSL
SSL --> Frontend
SSL --> API
Frontend --> API
API --> Redis
API --> Providers
API --> Feishu
API --> Telegram
```

**图表来源**
- [SETUP.md:475-484](file://SETUP.md#L475-L484)
- [SETUP.zh-CN.md:475-484](file://SETUP.zh-CN.md#L475-L484)

**章节来源**
- [SETUP.md:475-484](file://SETUP.md#L475-L484)
- [SETUP.zh-CN.md:475-484](file://SETUP.zh-CN.md#L475-L484)

## 核心组件

### 反向代理配置

在Clowder AI中，Nginx作为反向代理服务器，主要负责以下功能：

1. **路径转发**：将`/api/`和`/socket.io/`请求转发到API服务
2. **负载均衡**：在多个API实例之间分发流量
3. **SSL终止**：处理HTTPS加密和证书管理
4. **缓存优化**：静态资源缓存和Gzip压缩
5. **安全防护**：防止CSWSH攻击和跨站WebSocket劫持

### Upstream服务器组

根据Clowder AI的架构要求，建议配置以下upstream服务器组：

```nginx
upstream frontend_servers {
    server 127.0.0.1:3003 max_fails=3 fail_timeout=30s;
    server 127.0.0.1:3003 backup;
}

upstream api_servers {
    server 127.0.0.1:3004 max_fails=3 fail_timeout=30s;
    server 127.0.0.1:3004 max_fails=3 fail_timeout=30s;
    server 127.0.0.1:3004 backup;
}
```

### 负载均衡算法

Clowder AI支持多种负载均衡算法：

1. **轮询（默认）**：简单平均分配请求
2. **最少连接**：将新请求分配给当前连接数最少的服务器
3. **IP哈希**：基于客户端IP地址的哈希值分配请求

**章节来源**
- [SETUP.md:631](file://SETUP.md#L631)
- [SETUP.zh-CN.md:620](file://SETUP.zh-CN.md#L620)

## 架构概览

Clowder AI的反向代理架构设计遵循以下原则：

```mermaid
sequenceDiagram
participant Client as 客户端浏览器
participant Nginx as Nginx负载均衡器
participant Frontend as 前端服务
participant API as API服务
participant Redis as Redis缓存
Client->>Nginx : HTTPS请求
Nginx->>Nginx : SSL/TLS解密
Nginx->>Nginx : 路径匹配和转发
alt API请求
Nginx->>API : 转发到API服务器
API->>Redis : 数据库查询
Redis-->>API : 查询结果
API-->>Nginx : API响应
else 静态资源
Nginx->>Frontend : 转发到前端服务器
Frontend-->>Nginx : 静态资源
end
Nginx-->>Client : 响应数据
```

**图表来源**
- [SETUP.md:631](file://SETUP.md#L631)
- [SETUP.zh-CN.md:620](file://SETUP.zh-CN.md#L620)

## 详细组件分析

### 反向代理配置详解

#### 基础代理设置

```nginx
location / {
    proxy_pass http://frontend_servers;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

#### API路径转发

```nginx
location /api/ {
    proxy_pass http://api_servers/;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_cache_bypass $http_upgrade;
}
```

#### WebSocket支持

```nginx
location /socket.io/ {
    proxy_pass http://api_servers/socket.io/;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_cache_bypass $http_upgrade;
    proxy_read_timeout 86400;
    proxy_send_timeout 86400;
}
```

### 健康检查配置

Clowder AI的健康检查机制确保服务的高可用性：

```nginx
upstream api_servers {
    server 127.0.0.1:3004 max_fails=3 fail_timeout=30s;
    server 127.0.0.1:3004 max_fails=3 fail_timeout=30s;
    keepalive 32;
}

server {
    location /api/health {
        access_log off;
        return 200 "healthy\n";
        add_header Content-Type text/plain;
    }
}
```

### 超时设置优化

针对Clowder AI的实时通信需求，建议配置以下超时参数：

```nginx
proxy_connect_timeout 10s;
proxy_send_timeout 10s;
proxy_read_timeout 60s;
send_timeout 10s;

# WebSocket超时
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
proxy_read_timeout 86400;
proxy_send_timeout 86400;
```

### 错误处理策略

```nginx
error_page 500 502 503 504 /50x.html;
location = /50x.html {
    internal;
}

# 自定义错误页面
error_page 404 /404.html;
location = /404.html {
    internal;
}
```

### SSL/TLS证书配置

```nginx
server {
    listen 443 ssl http2;
    server_name clowder-ai.example.com;
    
    ssl_certificate /path/to/fullchain.pem;
    ssl_certificate_key /path/to/private.key;
    
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512:ECDHE-RSA-AES256-GCM-SHA128:DHE-RSA-AES256-GCM-SHA128;
    ssl_prefer_server_ciphers off;
    
    # HSTS配置
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    
    # 安全头设置
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header X-Content-Type-Options "nosniff" always;
}
```

### HTTPS重定向

```nginx
server {
    listen 80;
    server_name clowder-ai.example.com;
    return 301 https://$server_name$request_uri;
}
```

### 静态资源缓存

```nginx
location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
    expires 7d;
    add_header Cache-Control "public, immutable";
    access_log off;
}

location ~* \.(woff|woff2|eot|ttf|otf)$ {
    expires 1y;
    add_header Cache-Control "public";
    access_log off;
}
```

### Gzip压缩优化

```nginx
gzip on;
gzip_vary on;
gzip_min_length 1024;
gzip_comp_level 6;
gzip_types text/plain text/css application/json application/javascript application/xml+rss image/svg+xml;
gzip_proxied any;
gzip_disable "MSIE [1-6]\.";
```

### Keep-Alive连接优化

```nginx
keepalive_timeout 65;
keepalive_requests 1000;

upstream api_servers {
    server 127.0.0.1:3004 max_fails=3 fail_timeout=30s;
    keepalive 32;
}

location /api/ {
    proxy_pass http://api_servers/;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_keepalive_requests 1000;
    proxy_keepalive_timeout 65;
}
```

**章节来源**
- [F156-websocket-security-hardening.md:17-40](file://docs/features/F156-websocket-security-hardening.md#L17-L40)
- [F156-websocket-security-hardening.md:45-53](file://docs/features/F156-websocket-security-hardening.md#L45-L53)

## 依赖关系分析

Clowder AI的反向代理依赖关系如下：

```mermaid
graph TB
subgraph "外部依赖"
Cert[SSL证书]
DNS[域名解析]
CDN[CDN缓存]
end
subgraph "内部依赖"
Frontend[前端服务]
API[API服务]
Redis[Redis缓存]
Providers[AI提供商]
end
subgraph "Nginx配置"
Proxy[反向代理]
LB[负载均衡]
Cache[缓存策略]
Security[安全策略]
end
Cert --> Proxy
DNS --> Proxy
CDN --> Proxy
Proxy --> Frontend
Proxy --> API
Proxy --> Redis
Proxy --> Providers
LB --> Proxy
Cache --> Proxy
Security --> Proxy
```

**图表来源**
- [SETUP.md:555-572](file://SETUP.md#L555-L572)
- [SETUP.zh-CN.md:555-572](file://SETUP.zh-CN.md#L555-L572)

**章节来源**
- [SETUP.md:555-600](file://SETUP.md#L555-L600)
- [SETUP.zh-CN.md:555-600](file://SETUP.zh-CN.md#L555-L600)

## 性能考虑

### 连接池优化

```nginx
upstream api_servers {
    server 127.0.0.1:3004 max_fails=3 fail_timeout=30s;
    server 127.0.0.1:3004 max_fails=3 fail_timeout=30s;
    keepalive 64;
}

location /api/ {
    proxy_pass http://api_servers/;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_keepalive_requests 1000;
    proxy_keepalive_timeout 65;
}
```

### 缓存策略

```nginx
# API响应缓存
location ~* ^/api/(?!socket\.io/).*$ {
    proxy_cache api_cache;
    proxy_cache_valid 200 1m;
    proxy_cache_valid 404 1s;
    proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
    proxy_cache_lock on;
}

# 静态资源缓存
location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
    expires 7d;
    add_header Cache-Control "public, immutable, stale-while-revalidate=300, stale-if-error=3600";
}
```

### 压缩优化

```nginx
gzip_static on;
gzip_min_length 1024;
gzip_buffers 4 16k;
gzip_comp_level 6;
gzip_types text/plain text/css application/json application/javascript application/xml+rss image/svg+xml;
gzip_vary on;
```

## 故障排除指南

### 常见问题诊断

1. **WebSocket连接失败**
   - 检查`proxy_set_header Connection "upgrade"`配置
   - 验证`proxy_read_timeout`和`proxy_send_timeout`设置
   - 确认`/socket.io/`路径的特殊处理

2. **API响应超时**
   - 调整`proxy_connect_timeout`和`proxy_read_timeout`
   - 检查上游服务器的健康状态
   - 验证Redis连接配置

3. **SSL证书问题**
   - 确认证书文件路径正确
   - 验证证书链完整性
   - 检查SSL协议版本兼容性

### 监控和日志

```nginx
# 启用详细的访问日志
access_log /var/log/nginx/clowder-access.log combined;

# 启用错误日志
error_log /var/log/nginx/clowder-error.log debug;

# 自定义日志格式
log_format clowder '$remote_addr - $remote_user [$time_local] "$request" '
                  '$status $body_bytes_sent "$http_referer" '
                  '"$http_user_agent" "$http_x_forwarded_for" '
                  'rt=$request_time uct="$upstream_connect_time" '
                  'uht="$upstream_header_time" urt="$upstream_response_time"';
```

**章节来源**
- [F156-websocket-security-hardening.md:157-173](file://docs/features/F156-websocket-security-hardening.md#L157-L173)

## 结论

Clowder AI的Nginx负载均衡配置提供了完整的反向代理解决方案，涵盖了现代Web应用的所有关键需求。通过合理的负载均衡策略、安全防护措施和性能优化配置，该架构能够确保Clowder AI平台的高可用性、安全性和可扩展性。

关键优势包括：
- **高可用性**：通过健康检查和故障转移确保服务连续性
- **安全性**：实施CSWSH防护和严格的Origin验证
- **性能优化**：通过缓存、压缩和连接池提升响应速度
- **灵活性**：支持多种负载均衡算法和动态配置

建议在生产环境中定期监控和优化这些配置，以适应不断增长的业务需求和技术演进。