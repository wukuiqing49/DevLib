# 库源码目录

[项目说明与全部库接入索引](../README.md#库目录) · [专题文档](../doc/README.md)

| 目录 | 职责 | 模块 |
| --- | --- | --- |
| architecture | 架构底座，8 个模块、5 套体系 | [core_base](architecture/core_base/README.md)、[core_utils](architecture/core_utils/README.md)、[core_network](architecture/core_network/README.md)、[core_router_annotation](architecture/core_router_annotation/README.md)、[core_router_api](architecture/core_router_api/README.md)、[core_router_processor](architecture/core_router_processor/README.md)、[core_router_gradle_plugin](architecture/core_router_gradle_plugin/README.md)、[lib_xpopup](architecture/lib_xpopup/README.md) |
| functional | 独立功能，13 个模块 | [core_guide](functional/core_guide/README.md)、[core_archive](functional/core_archive/README.md)、[core_document](functional/core_document/README.md)、[core_image_render](functional/core_image_render/README.md)、[core_qrcode](functional/core_qrcode/README.md)、[core_nas](functional/core_nas/README.md)、[core_usb](functional/core_usb/README.md)、[lib_drop](functional/lib_drop/README.md)、[lib_metadata](functional/lib_metadata/README.md)、[lib_upload](functional/lib_upload/README.md)、[core_location](functional/core_location/README.md)、[core_location_address](functional/core_location_address/README.md)、[core_log_report](functional/core_log_report/README.md) |
| thirdparty | 第三方平台服务适配 | [core_google](thirdparty/core_google/README.md) |
| internal | 功能库共用的内部契约 | [lib_operations](internal/lib_operations/README.md) |

分类依据是库的职责，而不是来源项目或是否使用第三方依赖。XPopup 属于现有架构底座；NAS 等协议封装仍属于功能库。`core_usb` 提供 Android SAF 存储访问，不是 USB 驱动。

22 个模块的名称、公开包名、发布坐标保持原样；Gradle 逻辑引用仍为 `:core:<module>`，例如 `implementation project(':core:core_document')`。settings.gradle 通过显式 projectDir 映射到分组目录，分类目录本身不是模块。

新增库时同步维护根 settings.gradle、docs/library-catalog.json 的 category / directoryGroup / path、项目档案和演示接入。来源快照与历史测试证据保留当时路径，不作为当前目录入口。新工程生成器的通用模板不受本仓库物理分组影响。

目录迁移保持库实现不变。后续 App 已同步为架构、功能、三方、工作区四入口，详见 [分类与页面对照](../doc/library-organization.md)；下方为目录迁移阶段的验证记录。

## API 37 兼容基线

全部 18 个 Android 库使用 compileSdk 37；3 个 JVM 路由工具沿用 JVM 工具链，不设置 Android SDK。工作台 targetSdk 37，消费 App 仍须自行设置 targetSdk 并处理运行时权限。`verifyLibrarySdk` 校验所有 Android 库与根 SDK 配置一致，`assembleLibraries` 自动执行此门禁。

普通页面沿用 Base 边到边布局，全屏媒体页使用 BaseFullScreenActivity；XPopup 负责自己的 Dialog Window。Insets、桌面标题栏、键盘和全屏恢复说明见 [Base](architecture/core_base/README.md#api-37-与窗口策略) 与 [XPopup](architecture/lib_xpopup/README.md#api-37-与沉浸式)。网络能力的权限由宿主负责，不能把 compileSdk 升级当作全部 Android 17 行为已验证。

本仓源码修改不会自动更新 DropLAN 或其他项目正在使用的旧 Maven AAR；需要发布并更新消费依赖后再验证 Play 产物。

## 目录迁移验证（2026-10-30）

- 844 个原 Git 跟踪文件均已迁入且未被忽略规则排除；架构库文件内容保持不变。
- `:app:assembleDebug assembleLibraries testLibraries` 通过，共 827 个构建任务；JUnit 报告合计 333 项，332 通过、1 跳过、0 失败或错误。
- APK 检查确认 19 个模块清单、18 个独立入口及 5 组路由初始化信息一致。
- 目录映射测试 2 项、库目录测试 11 项、生成器测试 8 项、Agent 结构测试 14 项、工作流测试 6 项通过。
- Agent 结构、配置及构建静态检查通过；架构检查保留独立消费示例和 Utils 初始化的两项既有提示。
- 元数据测试文件整文件注释审计发现 8 个未改动方法的既有缺口；本次调整的类和方法已补中文说明，不将整文件审计标为通过。
- 无页面、文案或窗口行为变更，Base/UI/国际化/沉浸式实现沿用现状；未进行设备或视觉验收，未提交、推送或调整 CI。

## 独立补丁版本

| 模块 | 原仓库最新标签 | 本仓本轮版本 |
| --- | --- | --- |
| core_base | v1.3.0 | 1.3.1 |
| core_utils | v1.1.1 | 1.1.2 |
| lib_xpopup | v3.3.1 | 3.3.2 |

版本存储于对应模块 version.properties，通用发布脚本同步到项目和 Maven 元数据；其他库继续使用根 devlibVersion。本表描述 DevLib 产物配置，原仓库、标签及远端产物未自动更新。消费示例随版本同步，禁止手工替换 AAR 而丢失传递依赖。

- [core_log_report](functional/core_log_report/README.md)：主动开启的本地诊断收集、卡顿/崩溃线索、历史与 ZIP 分享；不自动上传服务器。

- [core_guide](functional/core_guide/README.md)：独立 View 功能引导、高亮、长文排版、主题与动画；支持边到边及全屏宿主，不改变系统栏。


安装归因 SDK 已于 2026-11-30 迁至 DevHub 仓库的 `sdk/android/devhub-attribution` 独立维护，保留 `com.wkq.attribution` API；本仓不再注册或发布 core_attribution，也不保留其 Demo。历史验证记录不代表当前模块清单。
