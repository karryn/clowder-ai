# Windows安装包制作

<cite>
**本文引用的文件列表**
- [cat-cafe.iss](file://desktop/installer/cat-cafe.iss)
- [post-install-offline.ps1](file://desktop/scripts/post-install-offline.ps1)
- [build-desktop.ps1](file://desktop/scripts/build-desktop.ps1)
- [sync-agent-hooks-offline.mjs](file://desktop/scripts/sync-agent-hooks-offline.mjs)
- [generate-desktop-config.ps1](file://desktop/scripts/generate-desktop-config.ps1)
- [start-portable.bat](file://desktop/scripts/start-portable.bat)
- [afterPack.js](file://desktop/afterPack.js)
- [desktop/package.json](file://desktop/package.json)
- [desktop/README.md](file://desktop/README.md)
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
10. [附录](#附录)

## 简介
本指南面向Windows平台桌面应用安装包的完整制作流程，基于Inno Setup 6.x脚本，围绕离线安装包的批量压缩包提取策略、文件权限与注册表配置、tar.gz归档文件的使用、目录结构设计以及安装后的关键步骤（快捷方式创建、卸载程序配置、长期路径支持启用）进行深入说明。同时详解post-install-offline.ps1脚本的功能，包括.env配置生成、技能系统设置、用户级Agent CLI钩子同步，以及Portable模式下的启动流程。

## 项目结构
安装包构建涉及以下关键目录与文件：
- desktop/installer：Inno Setup安装脚本与资源
- desktop/scripts：安装后配置脚本与辅助工具
- desktop/assets：安装器图标与资源
- desktop-dist：Electron应用打包产物
- bundled：运行时依赖（node、redis、deploy包）
- packages：各子包源码（api、web、mcp-server）

```mermaid
graph TB
A["安装脚本<br/>desktop/installer/cat-cafe.iss"] --> B["安装产物<br/>{app}/"]
C["构建脚本<br/>desktop/scripts/build-desktop.ps1"] --> D["打包产物<br/>desktop-dist/"]
C --> E["运行时依赖<br/>bundled/"]
C --> F["Inno Setup编译<br/>dist/CatCafe-Setup-*.exe"]
B --> G["post-install脚本<br/>scripts/post-install-offline.ps1"]
B --> H["快捷方式<br/>桌面/开始菜单"]
B --> I["卸载程序<br/>Add/Remove Programs"]
```

图表来源
- [cat-cafe.iss:1-216](file://desktop/installer/cat-cafe.iss#L1-L216)
- [build-desktop.ps1:333-418](file://desktop/scripts/build-desktop.ps1#L333-L418)

章节来源
- [desktop/README.md:17-34](file://desktop/README.md#L17-L34)
- [desktop/README.md:163-200](file://desktop/README.md#L163-L200)

## 核心组件
- Inno Setup安装脚本：定义安装器元数据、语言、目录、文件、运行时任务与卸载行为
- 批量归档与提取：使用tar.gz归档与Windows内置tar.exe进行快速解压
- 安装后配置脚本：生成.env、挂载技能、同步Agent CLI钩子、生成桌面配置
- Electron应用：桌面壳层，负责服务编排与UI展示
- 便携运行时：Node.js与Redis的便携版本，确保离线可用

章节来源
- [cat-cafe.iss:17-51](file://desktop/installer/cat-cafe.iss#L17-L51)
- [build-desktop.ps1:333-365](file://desktop/scripts/build-desktop.ps1#L333-L365)
- [post-install-offline.ps1:97-121](file://desktop/scripts/post-install-offline.ps1#L97-L121)

## 架构总览
下图展示了安装包构建与安装过程的关键交互：

```mermaid
sequenceDiagram
participant Dev as "开发者"
participant Builder as "构建脚本<br/>build-desktop.ps1"
participant ISS as "安装脚本<br/>cat-cafe.iss"
participant OS as "Windows系统"
participant Inst as "安装器"
participant Post as "post-install脚本<br/>post-install-offline.ps1"
participant Hook as "Agent钩子同步<br/>sync-agent-hooks-offline.mjs"
Dev->>Builder : 触发构建
Builder->>Builder : pnpm deploy api/web/mcp-server
Builder->>Builder : 打包Node.js/Redis/Electron
Builder->>ISS : 编译Inno Setup
ISS-->>Dev : 生成CatCafe-Setup-*.exe
Dev->>Inst : 运行安装器
Inst->>OS : 写入文件与注册表
Inst->>Post : 调用post-install生成.env/挂载技能
Post->>Hook : 同步用户级Agent CLI钩子
Inst->>OS : 创建桌面/开始菜单快捷方式
Inst->>OS : 启用长路径支持注册表
```

图表来源
- [build-desktop.ps1:367-418](file://desktop/scripts/build-desktop.ps1#L367-L418)
- [cat-cafe.iss:134-196](file://desktop/installer/cat-cafe.iss#L134-L196)
- [post-install-offline.ps1:97-161](file://desktop/scripts/post-install-offline.ps1#L97-L161)
- [sync-agent-hooks-offline.mjs:31-44](file://desktop/scripts/sync-agent-hooks-offline.mjs#L31-L44)

## 详细组件分析

### Inno Setup安装脚本（cat-cafe.iss）
- 元数据与界面
  - 应用名称、版本、发布者、图标、许可证文件
  - 现代向导风格，记录安装日志，要求管理员权限
- 目录与文件
  - 预先创建目标目录（packages/api、packages/web、packages/mcp-server、desktop-dist、node）
  - 批量归档文件（deploy-api.tar.gz、deploy-web.tar.gz、deploy-mcp-server.tar.gz、electron.tar.gz、node.tar.gz）
  - 小文件清单（配置、文档、脚本、资产、插件、Redis）
- 运行时任务
  - 使用Windows内置tar.exe解压批量归档至目标目录
  - 创建scripts/node_modules到packages/api/node_modules的符号链接
  - 清理临时归档目录
  - 启用Windows长路径支持（注册表）
  - 调用post-install脚本生成.env、挂载技能、验证产物
  - 用户级Agent CLI钩子同步（以原用户身份运行）
  - 生成桌面配置
  - 可选启动应用
- 卸载任务
  - 强制停止同名进程
  - 删除由tar.exe创建的目录与链接

章节来源
- [cat-cafe.iss:17-51](file://desktop/installer/cat-cafe.iss#L17-L51)
- [cat-cafe.iss:56-127](file://desktop/installer/cat-cafe.iss#L56-L127)
- [cat-cafe.iss:134-196](file://desktop/installer/cat-cafe.iss#L134-L196)
- [cat-cafe.iss:202-216](file://desktop/installer/cat-cafe.iss#L202-L216)

### 批量压缩包提取策略与tar.gz归档
- 目标：避免Inno Setup对30K+文件逐一解压带来的NTFS元数据与Defender扫描开销
- 实施：构建阶段将api/web/mcp-server/electron/node分别打包为tar.gz，安装阶段使用Windows内置tar.exe一次性解压
- 性能收益：将文件清单从约30K降至约100条，显著缩短安装时间

章节来源
- [build-desktop.ps1:333-365](file://desktop/scripts/build-desktop.ps1#L333-L365)
- [cat-cafe.iss:66-74](file://desktop/installer/cat-cafe.iss#L66-L74)
- [cat-cafe.iss:134-156](file://desktop/installer/cat-cafe.iss#L134-L156)

### 目录结构设计
安装包内的目录组织遵循“按功能域分层”的原则：
- packages/api、packages/web、packages/mcp-server：运行时包（扁平化node_modules）
- desktop-dist：Electron应用（win-unpacked）
- node：便携Node.js运行时
- scripts：安装后配置脚本与钩子同步工具
- .claude/hooks/user-level：用户级Agent CLI钩子模板
- .cat-cafe/redis/windows：便携Redis
- docs、cat-cafe-skills、assets、guides、plugins：文档、技能、系统提示、引导与插件资源
- bundled/archives：安装阶段解压的tar.gz归档（安装后会被清理）

章节来源
- [cat-cafe.iss:56-127](file://desktop/installer/cat-cafe.iss#L56-L127)
- [build-desktop.ps1:420-531](file://desktop/scripts/build-desktop.ps1#L420-L531)

### post-install-offline.ps1脚本功能详解
- 参数
  - AppDir：应用安装根目录
  - AgentHooksOnly：仅执行Agent CLI钩子同步
- 步骤
  1) 生成.env：若存在.env.example则复制，否则写入最小化示例；追加REDIS_URL
  2) 挂载技能：在用户目录下为.clause、.codex、.gemini、.kimi创建skills软链接（优先目录符号链接，失败回退到目录连接）
  3) 验证：检查关键产物是否存在（API/WEB运行时、共享模块、Next构建产物等）
  4) Redis：检测便携Redis是否就绪
- Node.js集成：将bundled/node加入PATH，便于后续脚本（如钩子同步）使用

章节来源
- [post-install-offline.ps1:97-161](file://desktop/scripts/post-install-offline.ps1#L97-L161)
- [post-install-offline.ps1:163-188](file://desktop/scripts/post-install-offline.ps1#L163-L188)
- [post-install-offline.ps1:82-89](file://desktop/scripts/post-install-offline.ps1#L82-L89)

### Agent CLI钩子同步（sync-agent-hooks-offline.mjs）
- 功能：将安装包中的钩子模板同步到用户主目录下的.clause、.codex、.gemini、.kimi目录
- 机制：解析命令行参数或环境变量，定位项目根与目标根，动态导入packages/api/dist/agent-hooks/index.js并调用syncAgentHooks

章节来源
- [sync-agent-hooks-offline.mjs:31-44](file://desktop/scripts/sync-agent-hooks-offline.mjs#L31-L44)

### 桌面配置生成（generate-desktop-config.ps1）
- 功能：生成desktop-config.json，记录安装版本与时间戳，便于桌面层识别安装状态

章节来源
- [generate-desktop-config.ps1:10-22](file://desktop/scripts/generate-desktop-config.ps1#L10-L22)

### Portable模式启动流程（start-portable.bat）
- 首次运行检测：若不存在.env，则依次执行：
  - 生成.env、挂载技能、验证产物
  - 同步Agent CLI钩子（以原用户身份）
  - 生成desktop-config.json
- 长路径支持：尝试启用Windows长路径支持（尽力而为）
- 启动应用：打开desktop-dist/Cat Cafe.exe

章节来源
- [start-portable.bat:12-44](file://desktop/scripts/start-portable.bat#L12-L44)
- [start-portable.bat:46-55](file://desktop/scripts/start-portable.bat#L46-L55)

### 卸载程序配置与快捷方式
- 快捷方式：在开始菜单组与桌面创建应用快捷方式，以及卸载程序快捷方式
- 卸载任务：停止同名进程，删除由tar.exe创建的目录与链接

章节来源
- [cat-cafe.iss:129-132](file://desktop/installer/cat-cafe.iss#L129-L132)
- [cat-cafe.iss:202-216](file://desktop/installer/cat-cafe.iss#L202-L216)

### 长期路径支持启用
- 注册表项：HKLM\SYSTEM\CurrentControlSet\Control\FileSystem.LongPathsEnabled
- 安装器：在安装阶段以管理员权限写入REG_DWORD 1
- Portable：启动脚本尝试启用长路径（非管理员时为尽力而为）

章节来源
- [cat-cafe.iss:172-176](file://desktop/installer/cat-cafe.iss#L172-L176)
- [start-portable.bat:46-55](file://desktop/scripts/start-portable.bat#L46-L55)

## 依赖关系分析
- 构建阶段依赖
  - pnpm deploy：扁平化node_modules，避免Windows junction绝对路径问题
  - electron-builder：打包Electron应用
  - Inno Setup 6：编译安装器
- 安装阶段依赖
  - Windows内置tar.exe：批量解压
  - PowerShell脚本：生成.env、挂载技能、同步钩子、生成桌面配置
  - 注册表：启用长路径支持

```mermaid
graph LR
A["build-desktop.ps1"] --> B["pnpm deploy api/web/mcp-server"]
A --> C["electron-builder"]
A --> D["Inno Setup编译"]
D --> E["cat-cafe.iss"]
E --> F["Windows内置tar.exe"]
E --> G["PowerShell脚本"]
E --> H["注册表修改"]
```

图表来源
- [build-desktop.ps1:70-151](file://desktop/scripts/build-desktop.ps1#L70-L151)
- [build-desktop.ps1:279-331](file://desktop/scripts/build-desktop.ps1#L279-L331)
- [cat-cafe.iss:134-196](file://desktop/installer/cat-cafe.iss#L134-L196)

章节来源
- [build-desktop.ps1:14-37](file://desktop/scripts/build-desktop.ps1#L14-L37)
- [desktop/package.json:18-129](file://desktop/package.json#L18-L129)

## 性能考量
- 批量归档解压：将30K+文件解压替换为100条归档文件，显著降低NTFS元数据与Defender扫描压力
- 扁平化node_modules：避免Windows junction绝对路径问题，提升跨机器可移植性
- 便携运行时：避免系统依赖缺失导致的安装失败与二次修复
- 长路径支持：减少深层目录创建时的权限与路径限制问题

章节来源
- [build-desktop.ps1:14-18](file://desktop/scripts/build-desktop.ps1#L14-L18)
- [build-desktop.ps1:333-365](file://desktop/scripts/build-desktop.ps1#L333-L365)
- [cat-cafe.iss:66-74](file://desktop/installer/cat-cafe.iss#L66-L74)

## 故障排除指南
- 安装时间过长
  - 检查是否使用了批量归档与tar.exe解压
  - 确认Inno Setup版本与编译参数
- .env未生成或配置错误
  - 确认post-install脚本执行成功
  - 检查.env.example是否存在
- 技能未挂载
  - 确认用户目录存在且具备写权限
  - 尝试以管理员身份运行或开启开发者模式
- Agent CLI钩子未同步
  - 确认Node.js可执行文件存在并已加入PATH
  - 检查用户主目录解析是否正确
- 长路径相关错误
  - 安装器阶段：以管理员身份运行安装器
  - Portable阶段：以管理员身份运行一次以启用长路径
- 卸载失败或残留
  - 确认卸载程序已停止所有相关进程
  - 检查卸载阶段是否删除了由tar.exe创建的目录与链接

章节来源
- [post-install-offline.ps1:97-121](file://desktop/scripts/post-install-offline.ps1#L97-L121)
- [post-install-offline.ps1:123-161](file://desktop/scripts/post-install-offline.ps1#L123-L161)
- [post-install-offline.ps1:48-79](file://desktop/scripts/post-install-offline.ps1#L48-L79)
- [cat-cafe.iss:172-176](file://desktop/installer/cat-cafe.iss#L172-L176)
- [cat-cafe.iss:202-216](file://desktop/installer/cat-cafe.iss#L202-L216)

## 结论
通过Inno Setup 6.x脚本与批量归档解压策略，本项目实现了高性能、可维护的Windows桌面应用安装包。安装器在安装阶段完成文件部署、注册表配置与环境准备，并在安装后通过post-install脚本完成.env生成、技能挂载与Agent CLI钩子同步。Portable模式提供无需管理员权限的启动体验，进一步提升了用户体验与可移植性。

## 附录
- 构建与安装命令参考
  - 完整构建：使用desktop/scripts/build-desktop.ps1或desktop/README.md中的pnpm脚本
  - 安装器编译：Inno Setup 6.x的iscc.exe
  - Portable启动：双击desktop/scripts/start-portable.bat或运行Cat Cafe.exe

章节来源
- [desktop/README.md:163-189](file://desktop/README.md#L163-L189)
- [build-desktop.ps1:367-418](file://desktop/scripts/build-desktop.ps1#L367-L418)