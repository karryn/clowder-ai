# macOS应用打包

<cite>
**本文档引用的文件**
- [desktop/package.json](file://desktop/package.json)
- [desktop/scripts/build-mac.sh](file://desktop/scripts/build-mac.sh)
- [desktop/afterPack.js](file://desktop/afterPack.js)
- [desktop/main.js](file://desktop/main.js)
- [desktop/service-manager.js](file://desktop/service-manager.js)
- [desktop/project-root.js](file://desktop/project-root.js)
- [desktop/installer/cat-cafe.iss](file://desktop/installer/cat-cafe.iss)
- [desktop/scripts/post-install-offline.ps1](file://desktop/scripts/post-install-offline.ps1)
- [desktop/scripts/generate-desktop-config.ps1](file://desktop/scripts/generate-desktop-config.ps1)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本指南面向在macOS平台上构建与分发桌面应用的开发者，基于仓库中的现有实现，系统讲解从源码到.app包再到.dmg镜像的完整打包流程。内容涵盖：
- .app bundle的创建与配置（Info.plist、图标资源、可执行文件包装）
- 代码签名策略（当前采用ad-hoc签名以规避大包EMFILE问题）
- 验证与公证（公证流程、状态检查、常见失败原因与解决）
- .dmg磁盘映像制作（背景图、卷标、隐藏文件夹处理）
- 开发与生产的差异化打包策略（开发版与发布版）

## 项目结构
桌面应用相关的核心文件集中在desktop目录，包含打包配置、构建脚本、运行时服务管理等模块。

```mermaid
graph TB
A["desktop/package.json<br/>electron-builder配置"] --> B["desktop/scripts/build-mac.sh<br/>macOS构建流水线"]
B --> C["desktop/afterPack.js<br/>打包后注入额外资源"]
B --> D["dist/<arch>/Cat Cafe.app<br/>.app bundle"]
D --> E[".dmg镜像<br/>hdiutil制作"]
A --> F["desktop/main.js<br/>Electron主进程"]
F --> G["desktop/service-manager.js<br/>服务管理器"]
G --> H["desktop/project-root.js<br/>项目根解析"]
```

**图表来源**
- [desktop/package.json:18-129](file://desktop/package.json#L18-L129)
- [desktop/scripts/build-mac.sh:227-298](file://desktop/scripts/build-mac.sh#L227-L298)
- [desktop/afterPack.js:9-44](file://desktop/afterPack.js#L9-L44)
- [desktop/main.js:18-31](file://desktop/main.js#L18-L31)
- [desktop/service-manager.js:86-94](file://desktop/service-manager.js#L86-L94)
- [desktop/project-root.js:12-24](file://desktop/project-root.js#L12-L24)

**章节来源**
- [desktop/package.json:1-131](file://desktop/package.json#L1-L131)
- [desktop/scripts/build-mac.sh:1-311](file://desktop/scripts/build-mac.sh#L1-L311)

## 核心组件
- 打包配置与目标：通过electron-builder在desktop/package.json中定义mac目标、图标、额外资源、asar策略与打包后钩子。
- 构建脚本：desktop/scripts/build-mac.sh负责多阶段构建（Web、部署产物、Node/Redis便携包、生成.app、ad-hoc签名、制作.dmg）。
- 打包后处理：afterPack.js在electron-builder完成后复制node_modules到.app的Resources目录，并为脚本目录创建符号链接。
- 主进程与服务：main.js启动窗口与托盘；service-manager.js负责启动Redis、API、Web服务，并处理用户数据目录与符号链接。
- 项目根解析：project-root.js用于定位项目根，确保服务启动时能正确读取资源。

**章节来源**
- [desktop/package.json:18-129](file://desktop/package.json#L18-L129)
- [desktop/scripts/build-mac.sh:64-298](file://desktop/scripts/build-mac.sh#L64-L298)
- [desktop/afterPack.js:9-44](file://desktop/afterPack.js#L9-L44)
- [desktop/main.js:150-174](file://desktop/main.js#L150-L174)
- [desktop/service-manager.js:96-170](file://desktop/service-manager.js#L96-L170)
- [desktop/project-root.js:12-24](file://desktop/project-root.js#L12-L24)

## 架构总览
下图展示从源码到最终.dmg的端到端流程，以及关键配置点与验证步骤。

```mermaid
sequenceDiagram
participant Dev as "开发者"
participant EB as "electron-builder"
participant AP as "afterPack.js"
participant CS as "codesign"
participant HD as "hdiutil"
participant App as ".app bundle"
participant DMG as ".dmg镜像"
Dev->>EB : 运行构建命令macOS目标
EB-->>Dev : 生成dist/<arch>/Cat Cafe.app
EB->>AP : 触发打包后钩子
AP-->>EB : 复制node_modules并创建符号链接
EB->>CS : ad-hoc签名.app深度签名
CS-->>EB : 验证通过
EB->>HD : 使用hdiutil创建.dmg
HD-->>DMG : 输出CatCafe-<version>-<arch>.dmg
DMG-->>Dev : 可分发的安装包
```

**图表来源**
- [desktop/scripts/build-mac.sh:240-298](file://desktop/scripts/build-mac.sh#L240-L298)
- [desktop/afterPack.js:9-44](file://desktop/afterPack.js#L9-L44)

## 详细组件分析

### electron-builder配置与目标
- 目标与架构：mac目标为dmg，支持arm64与x64；通过脚本参数控制单架构构建。
- 资源与图标：mac.icon指向assets/icon.icns；extraResources包含便携Node与Redis二进制。
- 打包后钩子：afterPack指向desktop/afterPack.js，用于注入node_modules与符号链接。
- 其他：禁用asar，dmg写更新信息关闭。

**章节来源**
- [desktop/package.json:26-51](file://desktop/package.json#L26-L51)
- [desktop/package.json:127-129](file://desktop/package.json#L127-L129)

### macOS构建脚本（build-mac.sh）
- 步骤概览
  - 构建Web应用与部署产物（pnpm deploy）。
  - 为两种架构下载或编译便携式Node.js与Redis。
  - 生成icon.icns（若不存在）。
  - 调用electron-builder仅生成.app（不自动生成dmg），避免大包空间不足。
  - 对.app进行ad-hoc签名（codesign --deep），绕过electron-builder的并发文件限制。
  - 使用hdiutil为每个架构创建.dmg，包含/Applications快捷方式以便拖拽安装。
- 关键注意
  - electron-builder的内置dmg构建在afterPack注入大量node_modules时会因磁盘空间不足而失败，因此改用手动hdiutil。
  - 由于electron-builder配置了identity=null，避免其在打包时打开过多文件导致EMFILE错误。

```mermaid
flowchart TD
Start(["开始"]) --> BuildWeb["构建Web与部署产物"]
BuildWeb --> BundleRuntime["打包便携Node/Redis双架构"]
BundleRuntime --> GenIcon["生成icon.icns如缺失"]
GenIcon --> EBDir["electron-builder生成.app仅目录"]
EBDir --> Sign["ad-hoc签名.app深度签名"]
Sign --> HDIUtil["hdiutil创建.dmg含/Applications快捷方式"]
HDIUtil --> End(["完成"])
```

**图表来源**
- [desktop/scripts/build-mac.sh:64-298](file://desktop/scripts/build-mac.sh#L64-L298)

**章节来源**
- [desktop/scripts/build-mac.sh:64-298](file://desktop/scripts/build-mac.sh#L64-L298)

### 打包后处理（afterPack.js）
- 功能
  - 在electron-builder完成后，将bundled/deploy下的node_modules复制到.app的Resources目录。
  - 为scripts目录创建相对符号链接，使其能解析packages/api/node_modules中的ESM模块。
- 原因
  - electron-builder v20.15.2起会跳过名为node_modules的目录，需要手动复制。

**章节来源**
- [desktop/afterPack.js:9-44](file://desktop/afterPack.js#L9-L44)

### 主进程与服务管理（main.js、service-manager.js）
- 主进程
  - 单实例锁、托盘、启动窗口与闪屏。
  - 在macOS上将日志目录置于用户库的应用支持路径。
- 服务管理
  - 解析用户数据目录（Library/Application Support）。
  - 启动Redis（优先便携版本，否则内存模式）、API、Web。
  - 为关键目录创建符号链接，确保API路由与MCP服务能正确解析资源。
  - 在macOS上补充PATH，保证CLI检测正常工作。

```mermaid
classDiagram
class ServiceManager {
+constructor(projectRoot, options)
+startAll()
-_startRedis(userDataDir)
-_startApi(nodeExe, userDataDir)
-_startNextJs()
-_ensureUserDataDir(baseDir)
-_startProcess(name, cmd, args, opts)
+stopAll()
}
class ProjectRootResolver {
+resolveProjectRootFromDir(startDir)
+hasApiEntrypoint(rootDir)
+hasCompleteRuntime(rootDir)
}
class MainProcess {
+createSplashWindow()
+createMainWindow()
+createTray()
+quitApp()
}
ServiceManager --> ProjectRootResolver : "解析项目根"
MainProcess --> ServiceManager : "管理后台服务"
```

**图表来源**
- [desktop/service-manager.js:86-94](file://desktop/service-manager.js#L86-L94)
- [desktop/project-root.js:12-24](file://desktop/project-root.js#L12-L24)
- [desktop/main.js:150-174](file://desktop/main.js#L150-L174)

**章节来源**
- [desktop/main.js:18-31](file://desktop/main.js#L18-L31)
- [desktop/main.js:150-174](file://desktop/main.js#L150-L174)
- [desktop/service-manager.js:22-31](file://desktop/service-manager.js#L22-L31)
- [desktop/service-manager.js:96-170](file://desktop/service-manager.js#L96-L170)
- [desktop/project-root.js:12-24](file://desktop/project-root.js#L12-L24)

### .dmg磁盘映像制作
- 制作流程
  - 将.app与/Applications符号链接放入临时目录。
  - 使用hdiutil以压缩格式创建.dmg。
- 用户体验
  - 包含/Applications快捷方式，便于用户直接拖拽安装。

**章节来源**
- [desktop/scripts/build-mac.sh:272-298](file://desktop/scripts/build-mac.sh#L272-L298)

## 依赖关系分析
- 打包链路
  - desktop/package.json定义electron-builder目标与资源。
  - desktop/scripts/build-mac.sh驱动整个构建流程。
  - desktop/afterPack.js在打包后注入依赖。
- 运行时链路
  - desktop/main.js依赖desktop/service-manager.js启动服务。
  - desktop/service-manager.js依赖desktop/project-root.js解析项目根。

```mermaid
graph LR
Pkg["package.json"] --> BM["build-mac.sh"]
BM --> AP["afterPack.js"]
BM --> App[".app bundle"]
App --> SM["service-manager.js"]
SM --> PR["project-root.js"]
Main["main.js"] --> SM
```

**图表来源**
- [desktop/package.json:18-129](file://desktop/package.json#L18-L129)
- [desktop/scripts/build-mac.sh:227-298](file://desktop/scripts/build-mac.sh#L227-L298)
- [desktop/afterPack.js:9-44](file://desktop/afterPack.js#L9-L44)
- [desktop/main.js:150-174](file://desktop/main.js#L150-L174)
- [desktop/service-manager.js:96-170](file://desktop/service-manager.js#L96-L170)
- [desktop/project-root.js:12-24](file://desktop/project-root.js#L12-L24)

**章节来源**
- [desktop/package.json:18-129](file://desktop/package.json#L18-L129)
- [desktop/scripts/build-mac.sh:227-298](file://desktop/scripts/build-mac.sh#L227-L298)
- [desktop/afterPack.js:9-44](file://desktop/afterPack.js#L9-L44)
- [desktop/main.js:150-174](file://desktop/main.js#L150-L174)
- [desktop/service-manager.js:96-170](file://desktop/service-manager.js#L96-L170)
- [desktop/project-root.js:12-24](file://desktop/project-root.js#L12-L24)

## 性能考虑
- 大包文件签名
  - electron-builder在打包时同时打开大量文件，容易触发EMFILE错误。当前方案通过在package.json中将identity设为null，改由脚本在打包后使用codesign --deep进行签名，有效规避该问题。
- 磁盘空间与压缩
  - electron-builder内置dmg构建在afterPack注入大量node_modules时可能因空间不足失败。改为hdiutil手动创建.dmg，更可靠。
- 便携运行时
  - 为每种架构单独打包便携Node与Redis，减少系统依赖不确定性，提升首次启动成功率。

**章节来源**
- [desktop/scripts/build-mac.sh:22-26](file://desktop/scripts/build-mac.sh#L22-L26)
- [desktop/scripts/build-mac.sh:237-245](file://desktop/scripts/build-mac.sh#L237-L245)
- [desktop/scripts/build-mac.sh:272-298](file://desktop/scripts/build-mac.sh#L272-L298)

## 故障排除指南
- ad-hoc签名后首次启动提示“未识别的开发者”
  - 系统提示是预期行为，用户可通过右键选择“打开”完成首次启动。
- “磁盘空间不足”或dmg创建失败
  - 检查afterPack是否成功注入node_modules；确认hdiutil创建前的临时目录空间充足。
- 服务启动失败或端口占用
  - 检查API/Web/Redis进程是否已存在；确认端口（3003/3004/6399）未被占用。
- 符号链接或资源解析失败
  - 确认afterPack.js已为scripts创建符号链接；macOS需确保符号链接目标路径正确且可访问。
- 验证与公证（公证流程、状态检查、常见失败原因与解决）
  - 当前构建脚本采用ad-hoc签名，未集成Apple公证服务。若后续切换至正式签名，请按以下步骤操作：
    - 申请Developer ID Application证书并配置entitlements.plist。
    - 使用Developer ID签名.app（而非ad-hoc）。
    - 使用xcrun altool或xcrun notarytool提交公证。
    - 使用xcrun stapler为.app附加公证票据。
    - 使用xcrun notarytool查看公证状态。
    - 常见失败原因：证书过期、entitlements不匹配、公证凭据权限不足、网络超时、二进制未签名等。

**章节来源**
- [desktop/scripts/build-mac.sh:253-269](file://desktop/scripts/build-mac.sh#L253-L269)
- [desktop/service-manager.js:427-485](file://desktop/service-manager.js#L427-L485)
- [desktop/afterPack.js:37-43](file://desktop/afterPack.js#L37-L43)

## 结论
本项目在macOS平台的打包流程通过脚本化与手动控制实现了高可靠性：规避了electron-builder在大包场景下的并发文件限制，采用hdiutil稳定生成.dmg，并在打包后注入运行时依赖与符号链接，确保应用在首次启动时具备完整的运行环境。若未来需要合规发布，可在现有脚本基础上增加Developer ID签名与Apple公证流程。

## 附录

### Info.plist与图标资源
- Info.plist
  - electron-builder根据package.json中的build字段生成.app的Info.plist，包含应用标识、产品名称、类别、图标等元数据。
- 图标资源
  - mac.icon指向assets/icon.icns；若缺失，脚本会从assets/icon.png生成icon.icns。

**章节来源**
- [desktop/package.json:36-37](file://desktop/package.json#L36-L37)
- [desktop/scripts/build-mac.sh:207-225](file://desktop/scripts/build-mac.sh#L207-L225)

### 代码签名与公证（建议流程）
- 证书与entitlements
  - 申请Developer ID Application证书，准备entitlements.plist（如需要特定权限）。
- 签名
  - 使用Developer ID对.app进行深度签名（codesign --deep --force）。
- 公证
  - 使用xcrun notarytool提交公证请求，附带apple-id、team-id、password等凭据。
- 票据附加
  - 使用xcrun stapler为.app附加公证票据。
- 状态检查
  - 使用xcrun notarytool查看公证状态，直至通过。
- 常见失败与解决
  - 证书过期：重新下载并安装证书。
  - entitlements不匹配：核对entitlements.plist与实际需求一致。
  - 凭据权限不足：确保apple-id具有相应团队权限。
  - 网络超时：重试或改善网络环境。
  - 二进制未签名：确认所有嵌入的二进制均已完成签名。

[本节为通用实践说明，不直接分析具体文件，故无“章节来源”]

### .dmg制作细节
- 背景图与卷标
  - 当前脚本未设置背景图与自定义卷标，可参考hdiutil参数扩展。
- 隐藏文件夹
  - 通过符号链接/Applications简化安装流程；如需隐藏某些文件夹，可在hdiutil创建前进行处理。

**章节来源**
- [desktop/scripts/build-mac.sh:272-298](file://desktop/scripts/build-mac.sh#L272-L298)

### 开发与生产打包策略
- 开发版
  - 使用ad-hoc签名，便于快速迭代与测试；首次启动需右键“打开”。
  - 可通过脚本参数跳过Web/部署/Redis/Node构建以加速本地调试。
- 生产版
  - 切换为Developer ID签名与Apple公证，确保用户侧无“损坏”提示。
  - 严格校验entitlements与签名链路，发布前完成公证票据附加与状态检查。

**章节来源**
- [desktop/scripts/build-mac.sh:14-26](file://desktop/scripts/build-mac.sh#L14-L26)
- [desktop/scripts/build-mac.sh:22-26](file://desktop/scripts/build-mac.sh#L22-L26)