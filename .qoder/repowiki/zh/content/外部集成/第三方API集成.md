# 第三方API集成

<cite>
**本文档引用的文件**
- [README.md](file://README.md)
- [embed-api.py](file://scripts/services/embed-api.py)
- [llm-postprocess-api.py](file://scripts/services/llm-postprocess-api.py)
- [qwen3-asr-api.py](file://scripts/services/qwen3-asr-api.py)
- [tts-api.py](file://scripts/services/tts-api.py)
- [whisper-api.py](file://scripts/services/whisper-api.py)
- [start-windows.ps1](file://scripts/start-windows.ps1)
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
本文件面向第三方API集成场景，聚焦于以下能力：
- 嵌入向量API：提供OpenAI兼容的/v1/embeddings端点，支持多后端（MLX/GPU、ONNX Runtime/CPU、SentenceTransformers/CPU+GPU），具备批处理、长度截断与归一化等特性。
- LLM后处理API：对语音识别结果进行本地LLM后编辑，修正同音字、断句与标点问题，保持原意与风格。
- 语音服务API：ASR（Whisper/Qwen3-ASR）、TTS（Qwen3/TTS Clone、MLX-Audio、Edge-TTS、Piper、SAPI）统一OpenAI兼容端点。
- 代理环境配置：通过环境变量控制服务开关与端口，支持本地侧车（sidecar）生命周期管理与健康检查。
- MCP协议与自定义工具：结合MCP服务器路径与启动脚本，为跨模型工具共享与回调桥接提供基础。

## 项目结构
围绕第三方API集成的关键目录与文件：
- scripts/services：提供独立的Python服务（嵌入向量、ASR、TTS、LLM后处理）。
- scripts/start-windows.ps1：负责加载.env、应用配置文件默认值、启动Redis与各服务进程，并设置代理环境变量。
- README.md：平台概述与功能清单，包含MCP集成说明。

```mermaid
graph TB
subgraph "脚本与服务"
E["嵌入向量服务<br/>scripts/services/embed-api.py"]
W["Whisper ASR服务<br/>scripts/services/whisper-api.py"]
Q["Qwen3-ASR服务<br/>scripts/services/qwen3-asr-api.py"]
T["TTS服务<br/>scripts/services/tts-api.py"]
L["LLM后处理服务<br/>scripts/services/llm-postprocess-api.py"]
S["Windows启动脚本<br/>scripts/start-windows.ps1"]
end
subgraph "平台文档"
R["README.md"]
end
S --> E
S --> W
S --> Q
S --> T
S --> L
R --> S
```

**图表来源**
- [embed-api.py:1-422](file://scripts/services/embed-api.py#L1-L422)
- [whisper-api.py:1-220](file://scripts/services/whisper-api.py#L1-L220)
- [qwen3-asr-api.py:1-179](file://scripts/services/qwen3-asr-api.py#L1-L179)
- [tts-api.py:1-620](file://scripts/services/tts-api.py#L1-L620)
- [llm-postprocess-api.py:1-287](file://scripts/services/llm-postprocess-api.py#L1-L287)
- [start-windows.ps1:57-625](file://scripts/start-windows.ps1#L57-L625)
- [README.md:1-459](file://README.md#L1-L459)

**章节来源**
- [README.md:1-459](file://README.md#L1-L459)
- [start-windows.ps1:57-625](file://scripts/start-windows.ps1#L57-L625)

## 核心组件
- 嵌入向量服务（embed-api.py）
  - 端点：/v1/embeddings（OpenAI兼容）
  - 特性：多后端自动选择（MLX→fastembed→sentence-transformers），批处理限制、文本长度截断、维度裁剪与L2归一化。
  - 健康检查：/health返回模型状态、后端设备、请求计数、内存占用等。
- ASR服务（whisper-api.py 与 qwen3-asr-api.py）
  - Whisper端点：/v1/audio/transcriptions（OpenAI兼容）
  - Qwen3-ASR端点：/v1/audio/transcriptions（OpenAI兼容，Apple Silicon原生）
  - 特性：文件大小限制、音频格式转换（必要时）、并发锁保护。
- TTS服务（tts-api.py）
  - 端点：/v1/audio/speech（OpenAI兼容）
  - 特性：多适配器（qwen3-clone、mlx-audio、edge-tts、piper、sapi），支持声音克隆（参考音频/文本/指令），深度健康探测。
- LLM后处理服务（llm-postprocess-api.py）
  - 端点：/v1/text/refine（OpenAI兼容风格）
  - 特性：系统提示引导修正，上下文注入，MLX/VLM或Transformers后端，生成长度校验与回退。

**章节来源**
- [embed-api.py:113-181](file://scripts/services/embed-api.py#L113-L181)
- [whisper-api.py:81-126](file://scripts/services/whisper-api.py#L81-L126)
- [qwen3-asr-api.py:95-138](file://scripts/services/qwen3-asr-api.py#L95-L138)
- [tts-api.py:469-568](file://scripts/services/tts-api.py#L469-L568)
- [llm-postprocess-api.py:140-181](file://scripts/services/llm-postprocess-api.py#L140-L181)

## 架构总览
下图展示平台侧车服务与启动脚本的关系，以及与API层的交互模式。

```mermaid
graph TB
subgraph "平台启动"
SW["Windows启动脚本<br/>start-windows.ps1"]
ENV[".env 配置<br/>加载与覆盖"]
end
subgraph "侧车服务"
E["嵌入向量<br/>embed-api.py"]
W["Whisper ASR<br/>whisper-api.py"]
Q["Qwen3-ASR<br/>qwen3-asr-api.py"]
T["TTS<br/>tts-api.py"]
L["LLM后处理<br/>llm-postprocess-api.py"]
end
subgraph "外部接口"
API["API层HTTP/WS"]
MCP["MCP服务器"]
end
SW --> ENV
SW --> E
SW --> W
SW --> Q
SW --> T
SW --> L
E --> API
W --> API
Q --> API
T --> API
L --> API
MCP --> API
```

**图表来源**
- [start-windows.ps1:57-625](file://scripts/start-windows.ps1#L57-L625)
- [embed-api.py:29-49](file://scripts/services/embed-api.py#L29-L49)
- [whisper-api.py:26-40](file://scripts/services/whisper-api.py#L26-L40)
- [qwen3-asr-api.py:36-43](file://scripts/services/qwen3-asr-api.py#L36-L43)
- [tts-api.py:49-63](file://scripts/services/tts-api.py#L49-L63)
- [llm-postprocess-api.py:28-45](file://scripts/services/llm-postprocess-api.py#L28-L45)

## 详细组件分析

### 嵌入向量API（embed-api.py）
- 认证机制
  - 未内置鉴权头校验；CORS允许本地回环主机访问。
- 请求格式
  - POST /v1/embeddings
  - 参数：input（字符串或字符串列表）、model（忽略，使用服务端模型）
  - 批大小上限与单条文本长度上限受控。
- 响应处理
  - 返回OpenAI兼容结构：object、data（含embedding索引与向量）、model、usage（prompt/total tokens）。
  - 向量经维度裁剪与L2归一化。
- 错误与重试
  - 模型未加载返回503；空输入/超长返回400；文件过大返回400；异常返回500。
  - 建议客户端在503时进行指数退避重试。
- 性能与资源
  - 并发通过异步锁串行化推理；支持多后端自动降级；健康端点暴露内存与请求统计。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant API as "嵌入向量API"
participant Model as "后端模型"
Client->>API : POST /v1/embeddings {input, model}
API->>API : 校验输入与批大小
API->>Model : 编码(texts)
Model-->>API : 归一化向量
API-->>Client : {data, model, usage}
```

**图表来源**
- [embed-api.py:127-165](file://scripts/services/embed-api.py#L127-L165)

**章节来源**
- [embed-api.py:113-181](file://scripts/services/embed-api.py#L113-L181)
- [embed-api.py:186-246](file://scripts/services/embed-api.py#L186-L246)
- [embed-api.py:251-417](file://scripts/services/embed-api.py#L251-L417)

### LLM后处理API（llm-postprocess-api.py）
- 认证机制
  - 未内置鉴权头校验；CORS允许本地回环主机访问。
- 请求格式
  - POST /v1/text/refine
  - 参数：text（ASR原文）、context（可选上下文）
- 响应处理
  - 返回修正后的text与处理耗时；若输出可疑则回退原文。
- 错误与重试
  - 模型未加载返回503；文本过长返回413；异常返回500。
  - 建议客户端在503/500时进行指数退避重试。
- 性能与资源
  - 采用后台线程加载模型；MLX/VLM或Transformers后端；深度健康探测验证合成链路。

```mermaid
flowchart TD
Start(["进入 /v1/text/refine"]) --> CheckLoaded["检查模型是否已加载"]
CheckLoaded --> |否| Err503["返回 503"]
CheckLoaded --> |是| BuildPrompt["构建系统提示与用户消息"]
BuildPrompt --> Gen["调用后端生成"]
Gen --> Validate{"输出长度合理？"}
Validate --> |否| Fallback["回退原文"]
Validate --> |是| Return["返回修正文本与耗时"]
Fallback --> Return
```

**图表来源**
- [llm-postprocess-api.py:140-172](file://scripts/services/llm-postprocess-api.py#L140-L172)

**章节来源**
- [llm-postprocess-api.py:64-91](file://scripts/services/llm-postprocess-api.py#L64-L91)
- [llm-postprocess-api.py:140-181](file://scripts/services/llm-postprocess-api.py#L140-L181)
- [llm-postprocess-api.py:246-282](file://scripts/services/llm-postprocess-api.py#L246-L282)

### ASR服务（whisper-api.py 与 qwen3-asr-api.py）
- 认证机制
  - 未内置鉴权头校验；CORS允许本地回环主机访问。
- 请求格式
  - POST /v1/audio/transcriptions
  - 参数：file（multipart上传）、language、initial_prompt
  - 文件大小上限受控。
- 响应处理
  - 返回OpenAI兼容结构：{"text": "..."}。
- 错误与重试
  - 模型未加载返回503；文件过大/空文件返回400；异常返回500。
  - 建议客户端在503/500时进行指数退避重试。
- 性能与资源
  - Whisper：Apple Silicon原生MLX后端优先，失败则降级到CPU/CUDA的faster-whisper。
  - Qwen3-ASR：Apple Silicon原生，需将非WAV转换为16kHz单声道WAV。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant ASR as "ASR服务"
participant Conv as "音频转换"
participant Model as "模型"
Client->>ASR : POST /v1/audio/transcriptions {file, language, initial_prompt}
ASR->>ASR : 校验文件大小/空文件
ASR->>Conv : 必要时转换为WAV
Conv-->>ASR : WAV路径
ASR->>Model : 转录
Model-->>ASR : 文本
ASR-->>Client : {"text" : "..."}
```

**图表来源**
- [whisper-api.py:81-117](file://scripts/services/whisper-api.py#L81-L117)
- [qwen3-asr-api.py:95-129](file://scripts/services/qwen3-asr-api.py#L95-L129)

**章节来源**
- [whisper-api.py:81-126](file://scripts/services/whisper-api.py#L81-L126)
- [whisper-api.py:131-213](file://scripts/services/whisper-api.py#L131-L213)
- [qwen3-asr-api.py:95-138](file://scripts/services/qwen3-asr-api.py#L95-L138)
- [qwen3-asr-api.py:141-174](file://scripts/services/qwen3-asr-api.py#L141-L174)

### TTS服务（tts-api.py）
- 认证机制
  - 未内置鉴权头校验；CORS允许本地回环主机访问。
- 请求格式
  - POST /v1/audio/speech
  - 参数：input、voice、model、response_format、speed、lang_code、ref_audio、ref_text、instruct、temperature（仅克隆模式）
- 响应处理
  - 返回音频二进制流，Content-Type为audio/<format>。
- 错误与重试
  - 适配器未就绪返回503；异常返回500。
  - 建议客户端在503/500时进行指数退避重试。
- 性能与资源
  - 多适配器抽象（TtsAdapter）：qwen3-clone（声音克隆）、mlx-audio（Apple Silicon原生）、edge-tts（云端回退）、Piper（离线ONNX）、SAPI（Windows离线）。
  - 提供深度健康探测（/health/deep）以检测管道失效。

```mermaid
classDiagram
class TtsAdapter {
+name : str
+model_name : str
+synthesize(text, voice, lang_code, speed, audio_format)
+warmup()
}
class Qwen3CloneAdapter {
+name : "qwen3-clone"
+synthesize(text, voice, lang_code, speed, audio_format, ref_audio, ref_text, instruct, temperature)
+warmup()
}
class MlxAudioAdapter {
+name : "mlx-audio"
+synthesize(...)
+warmup()
}
class EdgeTtsAdapter {
+name : "edge-tts"
+synthesize(...)
}
class PiperAdapter {
+name : "piper"
+synthesize(...)
+warmup()
}
class SapiAdapter {
+name : "sapi"
+synthesize(...)
}
TtsAdapter <|-- Qwen3CloneAdapter
TtsAdapter <|-- MlxAudioAdapter
TtsAdapter <|-- EdgeTtsAdapter
TtsAdapter <|-- PiperAdapter
TtsAdapter <|-- SapiAdapter
```

**图表来源**
- [tts-api.py:69-102](file://scripts/services/tts-api.py#L69-L102)
- [tts-api.py:341-435](file://scripts/services/tts-api.py#L341-L435)
- [tts-api.py:107-168](file://scripts/services/tts-api.py#L107-L168)
- [tts-api.py:173-229](file://scripts/services/tts-api.py#L173-L229)
- [tts-api.py:268-335](file://scripts/services/tts-api.py#L268-L335)
- [tts-api.py:234-263](file://scripts/services/tts-api.py#L234-L263)

**章节来源**
- [tts-api.py:469-523](file://scripts/services/tts-api.py#L469-L523)
- [tts-api.py:531-568](file://scripts/services/tts-api.py#L531-L568)
- [tts-api.py:574-615](file://scripts/services/tts-api.py#L574-L615)

### 代理环境配置与服务发现
- 环境变量与服务开关
  - ASR_ENABLED、TTS_ENABLED、LLM_POSTPROCESS_ENABLED、EMBED_ENABLED等用于控制服务启用状态。
  - ANTHROPIC_PROXY_ENABLED用于代理开关。
- 启动流程
  - 加载.env；应用配置文件默认值；根据开关启动Redis与各服务；设置端口与就绪信号。
- 服务发现
  - API层通过本地回环地址与固定端口访问侧车服务；Windows脚本计算并导出EMBED_URL/EMBED_PORT等变量，便于API定位侧车。

```mermaid
flowchart TD
A[".env 加载"] --> B["应用配置文件默认值"]
B --> C{"服务开关"}
C --> |启用| D["启动侧车服务"]
C --> |禁用| E["跳过该服务"]
D --> F["导出端口/URL变量"]
F --> G["API层发现并调用"]
```

**图表来源**
- [start-windows.ps1:70-87](file://scripts/start-windows.ps1#L70-L87)
- [start-windows.ps1:104-147](file://scripts/start-windows.ps1#L104-L147)
- [start-windows.ps1:279-286](file://scripts/start-windows.ps1#L279-L286)
- [start-windows.ps1:519-625](file://scripts/start-windows.ps1#L519-L625)

**章节来源**
- [start-windows.ps1:57-150](file://scripts/start-windows.ps1#L57-L150)
- [start-windows.ps1:279-286](file://scripts/start-windows.ps1#L279-L286)
- [start-windows.ps1:519-625](file://scripts/start-windows.ps1#L519-L625)

### MCP协议与自定义工具开发
- MCP服务器路径
  - 启动脚本设置CAT_CAFE_MCP_SERVER_PATH指向编译产物，供运行时加载。
- 工具开发要点
  - 使用TtsAdapter抽象扩展新提供商；在create_adapter中注册新适配器。
  - 保持OpenAI兼容端点风格，确保路由与序列化一致。
  - 在健康端点中提供深度探测，避免僵尸进程。

**章节来源**
- [start-windows.ps1:467-472](file://scripts/start-windows.ps1#L467-L472)
- [tts-api.py:440-457](file://scripts/services/tts-api.py#L440-L457)

## 依赖关系分析
- 组件内聚与耦合
  - 各服务均为独立FastAPI应用，通过本地端口通信，内聚度高、耦合度低。
  - 共享CORS中间件与健康端点规范，降低集成复杂度。
- 外部依赖
  - 嵌入向量：MLX、fastembed、sentence-transformers、ONNX Runtime。
  - ASR：mlx-whisper、faster-whisper、mlx-audio。
  - TTS：mlx-audio、edge-tts、piper-tts、pyttsx3。
  - LLM后处理：mlx-lm、mlx-vlm、transformers。
- 循环依赖
  - 无直接循环依赖；服务间通过HTTP调用，不存在模块级循环。

```mermaid
graph LR
E["嵌入向量"] --> |HTTP| API["API层"]
W["Whisper ASR"] --> |HTTP| API
Q["Qwen3-ASR"] --> |HTTP| API
T["TTS"] --> |HTTP| API
L["LLM后处理"] --> |HTTP| API
```

**图表来源**
- [embed-api.py:29-49](file://scripts/services/embed-api.py#L29-L49)
- [whisper-api.py:26-40](file://scripts/services/whisper-api.py#L26-L40)
- [qwen3-asr-api.py:36-43](file://scripts/services/qwen3-asr-api.py#L36-L43)
- [tts-api.py:49-63](file://scripts/services/tts-api.py#L49-L63)
- [llm-postprocess-api.py:28-45](file://scripts/services/llm-postprocess-api.py#L28-L45)

**章节来源**
- [embed-api.py:1-422](file://scripts/services/embed-api.py#L1-L422)
- [whisper-api.py:1-220](file://scripts/services/whisper-api.py#L1-L220)
- [qwen3-asr-api.py:1-179](file://scripts/services/qwen3-asr-api.py#L1-L179)
- [tts-api.py:1-620](file://scripts/services/tts-api.py#L1-L620)
- [llm-postprocess-api.py:1-287](file://scripts/services/llm-postprocess-api.py#L1-L287)

## 性能考虑
- 并发与锁
  - 嵌入向量与ASR均使用异步/线程锁串行化推理，避免GPU/CPU资源争用。
- 后端选择策略
  - 优先Apple Silicon原生后端（MLX/ONNX），失败再降级至CPU/CUDA，兼顾速度与稳定性。
- 批处理与长度限制
  - 嵌入向量与ASR均设置批大小与文本/文件长度上限，防止内存溢出。
- 健康监控
  - 健康端点暴露请求计数、内存占用、后端设备信息，便于容量规划与故障定位。

[本节为通用指导，无需特定文件来源]

## 故障排查指南
- 503未就绪
  - 嵌入向量/ASR/TTS/LLM后处理在模型加载完成前返回503；等待健康端点status变为ok。
- 413/400参数错误
  - 输入为空、文件过大、文本过长；检查客户端参数与大小限制。
- 500内部错误
  - 模型加载失败、后端异常；查看服务日志与深度健康探测结果。
- 健康探测
  - 使用/health与/health/deep端点确认服务状态与管道可用性。

**章节来源**
- [embed-api.py:127-139](file://scripts/services/embed-api.py#L127-L139)
- [whisper-api.py:87-95](file://scripts/services/whisper-api.py#L87-L95)
- [qwen3-asr-api.py:100-111](file://scripts/services/qwen3-asr-api.py#L100-L111)
- [tts-api.py:531-568](file://scripts/services/tts-api.py#L531-L568)
- [llm-postprocess-api.py:175-181](file://scripts/services/llm-postprocess-api.py#L175-L181)

## 结论
本项目通过一组独立的侧车服务实现了对嵌入向量、语音识别与合成、LLM后处理的统一OpenAI兼容接入，并以环境变量与启动脚本实现灵活的代理与服务发现。建议在生产环境中：
- 明确各服务的健康阈值与重试策略；
- 对外网访问启用鉴权与速率限制；
- 使用负载均衡与故障转移提升可用性；
- 将MCP工具与自定义适配器纳入统一的版本与发布流程。

[本节为总结，无需特定文件来源]

## 附录
- 关键端点一览
  - 嵌入向量：/v1/embeddings
  - ASR：/v1/audio/transcriptions
  - TTS：/v1/audio/speech
  - LLM后处理：/v1/text/refine
- 健康端点
  - /health、/health/deep（TTS）

**章节来源**
- [embed-api.py:127-181](file://scripts/services/embed-api.py#L127-L181)
- [whisper-api.py:81-126](file://scripts/services/whisper-api.py#L81-L126)
- [qwen3-asr-api.py:95-138](file://scripts/services/qwen3-asr-api.py#L95-L138)
- [tts-api.py:483-568](file://scripts/services/tts-api.py#L483-L568)
- [llm-postprocess-api.py:140-181](file://scripts/services/llm-postprocess-api.py#L140-L181)