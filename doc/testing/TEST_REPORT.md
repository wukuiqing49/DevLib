# 安装归因 SDK 迁出到 DevHub（2026-11-30）

SDK 已迁至 DevHub 的 `sdk/android/devhub-attribution`，这是唯一维护入口；本仓恢复 23 个库/22 个独立页面。以下首版与优化报告均为迁出前历史证据，不代表本仓仍包含 core_attribution。

| 验收条件 | 结果 |
| --- | --- |
| 源码和 API 完整迁移 | 本次通过：4 个生产 Kotlin 文件、1 个测试文件及 Manifest 共 6 个文件迁移前后 SHA-256 相同；包名 com.wkq.attribution、公开 API、minSdk 26、缓存及回执格式保留。目标构建对齐 DevHub 工具链，不依赖 DevLib 的目录、Base 或版本目录。 |
| DevHub 独立构建 | 本次通过：22 项归因测试、175 项原 SDK 测试，零失败/错误/跳过；归因模块 lintDebug 报告 No issues found；新 Release AAR、POM 和原 SDK Debug AAR 构建通过。原 SDK 未自动引入归因模块。 |
| DevLib 迁出闭环 | 本次通过：移除模块、settings、profile、依赖版本、Demo 类/路由/Manifest/XML 和三个语言资源。物理目录测试 3 项、目录脚本测试 11 项、目录单测 6 项、Agent 结构及 App Debug 构建通过。最终 APK 中不存在旧 SDK 包、旧路由或 AttributionActivity。 |
| 静态校验 | Agent/构建/架构/UI 通过；严格国际化仍因既有 93 项 zh-rCN 缺译失败，未将其写为全工程通过。修改的目录测试文件源码审计零问题。目标 SDK 审计 5 文件，只有既有 fun interface 的精确扫描误报例外，中文 KDoc 已人工核对。 |
| 真实设备/业务 | 排除/未执行：没有 adb、安装、Play 下载、新注册后台归因、CMS 或远端发布；活动归因专用服务端接口仍待开发。迁移不等于这些链路验收。 |

Windows 占用旧 R.jar 导致前两次迁出构建失败；重启 Gradle 并使用 in-process 编译后最终构建成功（647 任务，485 执行、162 up-to-date）。一次重试中的 PowerShell 参数解析问题已修正。所有通过结果来自最终重新生成的 APK 和最新测试报告，不复用旧 APK。

原模块与 Demo 归档在被 Git 忽略的 build 目录作可恢复备份，不是另一处源码维护入口。保留历史证据，移除旧 ATTR-SDK/DELIVERY/INTEGRATION/BUILD 活动基线，只记录本次迁出用例。维护说明同步至 AGENTS、README、库索引和目标 DevHub 文档；没有改变 CI、JitPack、正式发布、服务端或 CMS，也没有提交/推送。迁入不涉及新页面或翻译，既有 Base/MVVM 及系统栏处理不改动。

[本仓迁出证据、源码指纹和 APK 哈希](evidence/2026-11-30-attribution-migration-out/summary.json)。DevHub 迁入证据位于其 docs/evidence/2026-11-30-attribution-migration/summary.json；接入文档为 sdk/android/devhub-attribution/README.md。迁入及回归日志位于 DevHub 的 build/attribution-migration.log 和 build/attribution-migration-regression.log，迁出最终日志为本仓 build/attribution-migration-out-final.log。

最终迁出命令：

```powershell
.\gradlew.bat :app:assembleDebug :feature:feature_app:testDebugUnitTest --max-workers=2 --console=plain '-Pkotlin.compiler.execution.strategy=in-process'
python -B scripts/test_core_layout.py
python -B scripts/test_verify_demo_catalog.py
python -B scripts/verify_demo_catalog.py --apk app/build/outputs/apk/debug/app-debug.apk
```

---

# SDK 可靠性与接入优化（2026-11-30）

本轮已完成 SDK 范围优化及本地验证；真实 Play 和账号后台闭环仍未验收。保留上轮未提交修改，无自动提交、推送或发布。

| 验收条件 | 实现与结果 |
| --- | --- |
| 安全重复交付 | 本次通过：新增 deliverPending 和 AttributionDelivery；独立交付锁串行化读取、宿主上报及回执。注册/来源两个事件并发时只有一次确认成功的后台调用，后续 NoPending。false 返回 Deferred；读取失败返回 Unavailable。 |
| 失败/取消不丢来源 | 本次通过：网络异常、取消、本地回执写入失败均保留待交付数据；错误传播，不假报 Confirmed。后台回调期间可读缓存，继续运行于调用者协程上下文。后端幂等与账号固定仍由宿主承担，回调不支持重入同一交付入口。 |
| 参数及缓存保护 | 本次通过：严格 UTF-8 解码拒绝损坏身份标识，解析参数不可修改；缓存命中不反复发布 Loading/Ready，避免观察者触发循环；已存在而不可读的路径不当作首次安装覆盖。 |
| SDK 回归 | 本次通过：22 项（核心 19、文件存储 3），零失败/错误/跳过，比首版新增 9 项并扩展损坏参数用例。测试使用模拟来源/后台和 Robolectric API 28，不代表真实 Play 联调。 |
| 构建与静态 | 本次通过：App Debug、SDK Release AAR，41 秒完成；最后仅追加状态观察测试后重跑 SDK 测试，20 秒通过。定向源码审计 4 个改动文件零问题、无需例外；git diff --check 通过。 |
| 设备、Play、后台 | 排除/未执行：沿用用户不做设备/adb 的偏好，无真实安装、新账号后台绑定或渲染证据，不宣称整条产品链路已验收。 |

接入文档更新为推荐的单入口用法：先固定本次注册账号和鉴权，回调内向自己的后台提交，只在后台明确成功时返回 true。旧 fetch/pendingAttribution/acknowledge 签名保留；没有增加依赖、账号缓存、自动初始化或自动网络上报。纯 SDK 改动不涉及 Base、页面、翻译及系统栏新适配；Demo 继续复用上轮 Base/MVVM 和 Insets，没有本轮视觉验收。全工程既有 93 项中文缺译没有改动或重测，历史失败结论保留。

工程与接入旅程为单智能体自查。采用既有架构/构建、需求澄清、工程评审、接入旅程、功能回归和验收流程，未委派独立智能体。需求、实现边界与验收条件合入 core_attribution/DESIGN.md，不重做视觉方案。

验证命令：

```powershell
.\gradlew.bat :core:core_attribution:testDebugUnitTest :core:core_attribution:assembleRelease :app:assembleDebug --max-workers=2 --console=plain
.\gradlew.bat :core:core_attribution:testDebugUnitTest --max-workers=2 --console=plain
```

[本轮源码指纹、22 项测试和产物哈希](evidence/2026-11-30-attribution-optimization/summary.json) · [4 文件源码审计](evidence/2026-11-30-attribution-optimization/source-audit.json)。完整日志：build/attribution-optimize.log、build/attribution-optimize-tests-final.log。只推进 ATTR-SDK、ATTR-DELIVERY、ATTR-BUILD 自动基线；首版证据保留在下方。

---

# 安装来源 SDK 首版（2026-11-30）

已实现独立功能库 `core_attribution`、工作台 Demo、目录及接入文档。本地源码/构建/自动测试完成；真实 Play 下载、后台账号绑定和设备视觉验收未完成。core_google 与基础库实现未修改，无提交、推送、CI 或远端发布。

| 用例 | 本轮结果与证据 |
| --- | --- |
| ATTR-SDK | 本次通过：13 项（SDK 11、Android 文件缓存 2），零失败/错误/跳过。覆盖编码、非法/重复参数、并发缓存、重建、回执、自然来源、重试上限、单次超时恢复、来源晚到、取消、写入失败和损坏文件。来源为可控替身，文件 API 为 Robolectric API 28，未连接真实 Play。 |
| ATTR-INTEGRATION | 本次通过：feature_app 目录 6 项、物理目录 Python 3 项、目录校验脚本测试 11 项；APK 核查为 24 库/23 独立页面（lib_operations 内部支撑），新路由存在且 Manifest/生成代码一致。 |
| ATTR-BUILD | 本次通过：App Debug、独立 Release AAR、发布 POM；最终 Gradle BUILD SUCCESSFUL，706 任务（41 执行、665 up-to-date）。POM 只包含协程、Kotlin 标准库和 Install Referrer。未发布 Maven，也不等同消费应用 R8 验收。 |
| ATTR-STATIC | 本次新增 12 个文案的默认/en/zh-rCN 严格检查通过；源码审计 10 文件无未豁免问题。存在 1 个 fun interface 的 DOC001 扫描误报，第 11 行已有中文 KDoc，已精确记录例外及人工复核依据。Agent 结构、构建配置、架构及 UI 静态检查通过（仍有既有提示），未将静态检查等同视觉通过。 |
| ATTR-STATIC 全工程 | 失败：严格聚合工作流仍因 feature_demo_files 已有 93 个 zh-rCN 缺译失败，逐项数量通过 git HEAD 资源集核实为修改前存在。本次新增 key 已全量翻译，不批量改写无关历史文案；不推进 ATTR-STATIC 完整通过基线。 |
| ATTR-PLAY | 未执行：没有消费项目真实后台或本轮 Play 发布环境；需验证点击 → 下载 → 首启 → 注册先/后来源 → 后台幂等归属 → 回执完整链路。SDK 不提供后台服务或注册实现。 |
| ATTR-UI | 排除：按项目策略未执行 adb、安装、截图和设备操作；小屏/横屏/字体缩放/RTL、明暗主题、分屏及 API 26/35/37 系统栏/刘海实际效果未验证。源码复用 Base 唯一 Insets owner，不代表视觉验收完成。 |

最终构建命令：

```powershell
.\gradlew.bat :core:core_attribution:testDebugUnitTest :core:core_attribution:assembleRelease :core:core_attribution:generatePomFileForReleasePublication :app:assembleDebug :feature:feature_app:testDebugUnitTest --max-workers=2 --console=plain
python -B scripts/test_core_layout.py
python -B scripts/test_verify_demo_catalog.py
python -B scripts/verify_demo_catalog.py --apk app/build/outputs/apk/debug/app-debug.apk
python -B .agents/scripts/validate_agent_structure.py --project-root .
python -B .agents/scripts/validate_android_workflows.py --project-root . --skip-figma --strict-i18n
```

工程与接入旅程自查：单智能体核对了发现文档 → 依赖 → 主动读取 → 注册/来源双事件汇合 → 幂等提交 → 后台确认回执 → 取消/失败恢复。缓存放 noBackupFilesDir，避免系统恢复旧安装数据；每安装仅一份回执，账号选择和归属校验由宿主/后端承担。公开 suspend API 不持有 Activity，不自动初始化、采集广告 ID 或上传网络。

设计与风格自查：DemoActivity / BaseVMTitleActivity、DemoViewModel / BaseViewModel、共享样式及结果区；普通边到边，标题栏负责 top，Base 根容器负责 bottom/horizontal/IME，不新增全屏或弹窗。主读取和次模拟入口分离，模拟不写真实缓存、不假报绑定。中文注释已人工核对。方案与未验证画面范围见库 DevHub 仓库的 sdk/android/devhub-attribution/DESIGN.md（已迁出，历史位置不再有效）。

验证过程中的失败已修复：初次 Gradle 依赖块插入缺少换行、Robolectric API 调用签名错误、目录期望数量未随新增库更新。首次 APK 检查发生在前次构建因目录测试中止、APK 尚未重新打包时，使用旧产物导致缺少新路由；最终成功构建后重新核查通过。最终结果仅以上述最新证据为准。

证据：[源码指纹、测试摘要及产物 SHA-256](evidence/2026-11-30-attribution/summary.json)、[源码审计](evidence/2026-11-30-attribution/source-audit.json)、[精确扫描例外](evidence/2026-11-30-attribution/source-exceptions.json)。本机完整日志在 build/attribution-final.log、build/attribution-static-final.log。本轮只更新 ATTR-SDK、ATTR-INTEGRATION、ATTR-BUILD 的自动基线，不更新设备、视觉或真实归因基线。

---

# 2026-11-12 Play 窗口兼容与最低版本升级

用户授权必要的最低版本升级后，最终采用统一现代窗口入口；先前保留 Legacy 主题的中间方案已被替换。当前 DevLib 源码、本地构建和自动测试完成，设备/视觉及 Play 产物验收未完成。

| 用例 | 结果与证据 |
| --- | --- |
| WINDOW-THEME | 本次通过：XPopup minSdk 21 → 23、AndroidX Core 1.16.0 → 1.18.0；统一 WindowCompat.enableEdgeToEdge，移除手写 cutout/对比度分支与 Legacy/分版本主题，工作台及 XPopup 主题均移除本仓显式废弃系统栏颜色项。公开 API、包名和版本不变，宿主须支持 API 23+。 |
| WINDOW-INSETS | 本次通过：XPopup 10 项、Base 16 项，零失败/错误/跳过。新增 4 项窗口初始化用例覆盖 API 23/28/35、API 35 上 target 34 宿主的透明系统栏及刘海/对比度；现有安全区和键盘回归继续使用。XPopup 最终 Test 重新执行；Base 在同一生产输入的前次调用已通过，最终任务 up-to-date，未称强制重跑。 |
| WINDOW-BUILD | 本次通过：App Debug、XPopup Release AAR、发布 POM 生成成功，652 任务、38 执行、614 up-to-date。检查 AAR minSdk 23、Core 1.18.0 POM、唯一透明主题无本仓显式颜色项，编译类调用 enableEdgeToEdge 且没有直接 cutout 赋值。Release AAR 不含 .so，无 native 改动。 |
| WINDOW-LARGE | 本次静态通过：main Manifest 与当前 Debug 合并清单无固定方向、禁止缩放、宽高比限制，源码未发现动态方向锁定。未把无限制等同于实际大屏布局验收通过。 |
| WINDOW-RUNTIME | 排除：未执行 adb、安装、设备截图或视觉检查；API 23/28/35 沙箱不等于实际系统画面、导航模式、旋转、分屏或 API 36/37 运行通过。 |
| WINDOW-PLAY | 未执行：本地无 keystore.properties，App 要求正式签名，未绕过要求运行签名 Release/R8；未更新外部消费应用、上传或复核 Play 提示。AndroidX/AppCompat 仍有兼容 API/属性，不能保证产物没有废弃引用。 |

验证命令：

```powershell
.\gradlew.bat :core:lib_xpopup:testDebugUnitTest :core:core_base:testDebugUnitTest :app:assembleDebug :core:lib_xpopup:assembleRelease :core:lib_xpopup:generatePomFileForReleasePublication --max-workers=2 --console=plain
python -B .agents/scripts/validate_android_workflows.py --project-root . --skip-figma --strict-i18n
```

严格工作流及 Agent 结构通过；UI/国际化零警告，架构脚本另有 33 条提示，构建脚本有两项要求保留主题旧颜色属性的建议，未为消除建议恢复废弃配置。整文件源码审计退出码 1，八个未修改历史方法缺少中文注释；本次修改声明与新测试已有中文 KDoc。新增测试首次因使用 Application 而非 XPopup 要求的 Activity Context 失败，改为可销毁的真实测试 Activity 后重新执行全部 XPopup 测试通过；失败尝试不作为通过证据。

实现继续复用 Base、ProtectionLayout、安全区、IME 与焦点恢复，不另建框架；无新增可见文案，无翻译或视觉重设计，设计交接不适用。所用 Skills：android-ui-workflow、android-build-workflow、android-project-architecture-workflow、android-functional-test-workflow、engineering-review、acceptance-review。单智能体工程自查，未提交、推送、远端发布或调整 CI；未推进设备或全功能基线。

证据：[最终产物、测试、依赖与源码指纹](evidence/2026-11-12-window-modernization/summary.json)。本地日志：`build/edge-to-edge-validation.log`、`build/edge-to-edge-static.log`、`build/edge-to-edge-source-audit.json`。先前中间状态证据已标记 superseded，不代表最终源码。以下保留历史报告。

---

# 2026-10-31 全部库强制重测补充

按用户要求补测未修改的库。19 个模块中，17 个有测试的模块实际重新执行，无测试任务使用 up-to-date/缓存；core_router_annotation、core_router_api 为 NO-SOURCE，不计通过。JUnit 共 338 项，337 通过、1 跳过、0 失败/错误。编译等前置任务允许缓存；最终 Gradle 327 任务、17 执行、310 up-to-date。

首次 --rerun-tasks 全量重编译遇到 daemon 意外退出，降低并发后对所有 Test 禁用 up-to-date 与缓存并重跑成功，未修改产品源码或项目并发配置。设备操作仍排除，不等于 API 37 真机/视觉验收。证据：[逐模块强制重测](evidence/2026-10-31-api37-immersive/full-retest.json)。下方保留此前增量构建报告。

---

# 2026-10-31 全部库 API 37 与沉浸式

本轮源码实现与本地工程验证完成，设备/视觉及消费项目产物验收未完成。范围为 DevLib 的全部 19 个模块：16 个 Android 库统一 compileSdk 37（修复 XPopup 硬编码 36），3 个 JVM 路由工具保持原工具链；App targetSdk 37。新增 verifyLibrarySdk 门禁并接入 assembleLibraries，不改变 minSdk 声明、公开包名或发布版本。

| 用例 | 状态 | 当前证据与边界 |
| --- | --- | --- |
| SDK37-LIBS | 本次通过 | 全部库构建、SDK 一致性门禁、Demo Debug 构建通过；836 个任务，29 执行、807 up-to-date；19 模块产物均存在 |
| SDK37-REGRESSION | 本次通过 | 所有库 testLibraries 成功；JUnit 共 338 项，337 通过、1 跳过、0 失败/错误，包含未变输入的 Gradle up-to-date 结果；NO-SOURCE 不计通过 |
| SDK37-INSETS | 本次通过 | 新增四项 API 35 Robolectric：桌面标题栏、刘海、重复分发、键盘恢复、固定工具栏高度、全屏 IME 可选策略 |
| SDK37-POPUP | 本次通过 | XPopup 六项纯 JVM 回归通过，含新增全屏 Auto 桌面标题栏与显式 EdgeToEdge 策略；原五项均重跑 |
| SDK37-STATIC | 本次通过 | 严格聚合门禁、Agent 结构及目录映射三项测试通过；构建/UI/国际化零门禁警告，架构保留两个既有提示；git diff --check 通过 |
| SDK37-RUNTIME | 排除 | 按 executionPolicy 不执行 adb、设备及截图。API 21/23/26、35/36/37，手势/三键、低版本、横屏/分屏/桌面、深浅色、字体、真实键盘、全屏进入/退出/焦点与重建仍未验证 |
| SDK37-CONSUMER | 未执行 | 未发布新库、未修改 DropLAN 旧 Maven 依赖、未构建上传 Play 产物；不能据此判断 1.0.4 警告已消失 |

实现复用：普通 Base 页面及 CommonTitleBar 保持唯一 Insets owner；SystemBarInsets 纳入桌面标题栏并新增全屏安全区策略；BaseFullScreenActivity 返回前台/恢复焦点时重置自身全屏；XPopup 独立窗口仅获焦时更新系统栏，Auto 全屏前景保护桌面标题栏；Utils 使用现有 AndroidX Core 1.18 的兼容边到边入口并纳入刘海。显式 EdgeToEdge 与自定义全屏背景由宿主保护操作控件，未强制把普通页面隐藏系统导航。

工程自查：新/修改声明已补中文说明，未新增可见文案；XML/ViewBinding/MVVM 与既有资源继续复用。整文件扫描和 HEAD 对比无新增发现，仍有 121 项未改动声明的历史注释等缺口，未批量重写。聚合静态检查覆盖工作台与 8 个 feature，不能替代全部库人工或视觉验收。保留既有 AGP/Gradle、Kotlin 注解与低版本兼容弃用提示，不宣称零编译警告。中间文件占用已通过停止守护进程并使用 --no-daemon 重测解决。

所用 Skills：android-build-workflow、android-project-architecture-workflow、android-ui-workflow、engineering-review、android-functional-test-workflow、acceptance-review。没有新增业务页面或视觉重设计，ui-design 设计交接不适用；没有新增或修改用户可见文案，未变动语言资源。单智能体自查，未创建独立评审智能体。未执行 release/R8、远端发布、提交/push 或 CI 修改；保留既有未提交的 Skills 优化。

证据：[逐模块产物、测试与工作区指纹](evidence/2026-10-31-api37-immersive/summary.json)、[命令与复核说明](evidence/2026-10-31-api37-immersive/commands.md)、[测试计划](TEST_PLAN.md)。未推进设备或全部功能通过基线。以下保留历史报告。

---

# 2026-10-30 全部库 README 与项目总览

- 更新 19 个模块 README：按实际职责区分 8 架构、9 功能、1 三方、1 内部；补齐主要源码入口、调用流程、宿主责任、模块依赖、模块 SDK/JVM 声明、本地发布与检查命令、Demo 入口和验证边界。Google/文档导出的详细接入与既有可靠性说明保留。
- 根 README 成为完整项目入口；doc/README 保留兼容入口并改为专题导航；core 索引链接到各库。修正路由插件发布任务与独立消费示例的分类用语，拆开 NAS/USB 职责，明确网络库远端发布配置不代表全部模块均已配置远端。
- 文档静态检查通过：23 份 README、全部本地链接、UTF-8/代码围栏、19 模块覆盖；详细计数和 SHA-256 见证据。Gradle help 仅验证 57 个文档任务存在；目录映射测试 3/3、catalog 16 AAR/3 JVM、Agent 结构校验及 git diff --check 通过。
- 文档任务按通用 execution 规则执行；无 Android 功能、页面、类或方法变更，Base/UI/国际化/Insets 与中文源码注释不适用；未重跑 Android 编译/单测，未做设备、外部链接实时、服务器或远端发布验收。保留历史构建结论，不将其当成本轮结果。未提交、未推送、未调整 CI。

证据：[结果与文档指纹](evidence/2026-10-30-library-readmes/summary.json)、[复核命令](evidence/2026-10-30-library-readmes/commands.md)。以下保留历史报告。

---

# 2026-10-30 网络库发布配置

- 使用项目 android-build-workflow；保留基础库源码、公开包名及标准坐标，仅扩展网络库构建配置。
- 增加通用 HTTPS/file Maven、GitHub Packages 目标及根 JitPack 构建入口；普通构建无需发布凭据，实际上传前检查凭据。网络库版本可单独覆盖。
- 本地通用 file Maven 发布成功：release AAR（含 classes.jar、Manifest、consumer rules）、20 个源码文件附件、POM 与 module metadata 均已检查；版本覆盖正确，Retrofit/OkHttp/Gson/协程 API 传递依赖保留。网络库 JVM 单测 6/6 通过。
- Maven Local 安装入口通过，重定向至隔离临时仓库，未污染用户 Maven Local。
- 构建门禁 0 警告、Agent 结构校验通过，JitPack YAML 可解析，Git 差异空白检查通过。GitHub Actions 未修改；JitPack 使用 bash 执行现有非 executable Wrapper。
- 未执行远端 Maven/GitHub Packages 上传、JitPack 服务端构建、提交/push、adb 或设备验证；没有创建自动 CI。UI、Base 页面、国际化与沉浸式不适用于本次发布配置变更。保留已有 Gradle 弃用提示，不宣称 Maven Central 发布能力。

证据：[产物与单测检查](evidence/2026-10-30-network-publishing/summary.json)。以下保留历史报告。

---

# 2026-10-30 库分类、Agent 与四入口 Demo 同步

当前分类统一为架构 8、功能 9、三方服务 1、内部支撑 1，共 19 个模块。App 为架构、功能、三方、工作区四入口；架构默认首页，Google 不再混入功能列表。库目录 15 项，路由详情保留三个子入口，总计 18 个能力路由。接入页展示真实源码位置，保留既有 Gradle 路径、公开 API 和发布坐标。

- **本次通过**：DirectoryPolicyTest 6/6，覆盖互斥分类、路由体系、跨页快捷入口、分类搜索、旧导航键与源码路径。
- **本次通过**：目录映射 3、库目录 11、Agent 结构测试 14、工作流测试 6，共 34 项 Python 测试；项目配置与模块清单使用相同路径集合。
- **本次通过**：App Debug 构建与目录单元测试，共 542 个任务；最终 APK 检查 19 个模块、18 个能力路由和 5 组路由初始化信息。
- **本次通过**：严格宿主聚合检查（含 9 个 app/feature 模块）、UI 与国际化 0 警告；7 个任务 Kotlin 文件中文注释/Base/资源化审计 0 发现。架构检查保留独立消费示例和 Utils 初始化的两项既有提示。
- **静态复核**：复用 BaseVMFragment、BaseVMTitleActivity、BaseViewModel、BaseRecyclerViewAdapter；保留 XML/ViewBinding/MVVM。系统栏、刘海与 IME 继续由 MainActivity/BaseTitleActivity 负责，底部导航不重复增加 Insets；普通目录不隐藏系统栏。新文案覆盖默认中文、zh-rCN、en。
- **未执行/排除**：无 adb/设备操作；未验证 API 26/37 运行、小屏/横屏/平板/多窗口、RTL/大字体、旋转/进程重建、真实登录/支付/兑换/服务器及 Release/R8。静态状态恢复逻辑不代表设备恢复通过。

证据：[结果与 APK 指纹](evidence/2026-10-30-library-organization/summary.json)、[源码指纹](evidence/2026-10-30-library-organization/source-files.json)、[源码审计](evidence/2026-10-30-library-organization/source-audit.json)、[命令](evidence/2026-10-30-library-organization/commands.md)。本轮未提交、未推送、未修改 CI，不推进设备或全功能基线。以下保留历史结果，不与本轮测试计数合并。

---

# 2026-10-30 Google 单库原生支付页面

支付引擎、Activity、XPopup BottomSheet、兑换说明、恢复和公开付费状态统一进入 `core_google`，没有新增 UI 模块；工作台增加两个显式测试入口。基础库源码未改。既有运行时及页面配置继续使用，商品/账号/条款/业务 Pro 映射由宿主维护。

- **本地 JVM/Robolectric 64/64 通过，失败/错误/跳过均为 0**：core_google 58、feature_demo_google 6。新增 8 项覆盖真实完整页/弹层 XML 膨胀、兑换说明切换、缺失结果未知、基础方案匹配、报价变化及待付款不授予 Pro。页面测试 SDK 为 35，不代表 API 37 设备测试。
- **App Debug 与 AndroidTest APK 构建通过**；AndroidTest 仅打包，未执行。Release AAR 本地发布通过；POM 保留 Base/XPopup 传递依赖，公开 ActivityResult 和 StateFlow 类型具有 compile API 依赖。独立 published-consumer 调用两种入口和状态流编译通过。
- **严格聚合静态检查、core_google 严格国际化及 UI 检查通过**。原生 14 个语言区域完整键覆盖；7 个明确选定任务文件源码审计 0 发现。引擎已有历史声明不在这 7 文件范围，不宣称整个库历史注释全部合规；Manager 本次修改的发布、缓存和报价转换做人工差异复核。
- **最终 APK 目录门禁通过**：19 个正式模块、18 个能力入口、5 组路由。`lib_operations` 继续内部支撑。
- BaseVMActivity、BaseViewModel、BaseRecyclerViewAdapter、XPopup，XML/ViewBinding/MVVM；完整页 Base Insets，弹层 XPopup 单独消费，按根窗口尺寸确定弹层大小；全页显式沉浸式、透明窗口结束恢复原宿主窗口。资源支持日夜、RTL 与可滚动长文案，但不宣称设备视觉通过。
- 购买前重新查询报价，变化要求重新选择；未建模试用/多阶段优惠不销售。兑换只打开官方 Play，回到前台核对真实订单。未知及待付款不授予 Pro。缓存绑定商品集合，核对时间不因读取缓存伪装更新，账号退出重置状态流。
- **未执行**：adb/真机/模拟器、真实购买/兑换/订阅替换/退款、API 26/37 运行、原生多语言/RTL/日夜/200% 字体/多窗口/旋转/系统强杀/TalkBack 的视觉交互验收、Release R8 安装。母语与计费法律文案未审校。无需自建后台不等于防篡改授权或可靠退款推送。
- 构建保留已有 AGP DSL、Gradle 弃用及 SDK XML 工具版本警告；未为消除警告调整无关构建环境。没有新增 CI，未提交、未推送，未推进全功能测试基线。

所用 Skills：项目架构、UI、国际化、构建、功能测试；设计参考沿用 Apple Design Skill。接入示例见 [core_google README](../../core/core_google/README.md#原生支付页面单库调用)。证据：[测试计数与源码/APK 指纹](evidence/2026-10-30-google-billing/summary.json)、[命令与边界](evidence/2026-10-30-google-billing/commands.md)、[静态检查](evidence/2026-10-30-google-billing/static-checks.txt)、[7 文件源码审计](evidence/2026-10-30-google-billing/source-audit.json)。以下为历史报告。

---

# 2026-10-27 三入口信息架构重整

原四入口改为功能库、基础组件、工作区。CatalogFragment 仅负责导航，库目录和工作区使用独立子 Fragment/状态；10 个功能库完整展示，基础按 5 套体系覆盖 8 模块，Routers 四模块在独立接入详情内切换。常用与最近去重，目录缩短摘要；工作区文件缩略图与操作历史分开，文件/历史分别保存搜索和滚动状态。新增记录三格式的工作区流转入口。

- **本次通过：36 项 JVM，失败/错误/跳过 0**：目录 4、公共层 27、文档模型 5。未变化任务允许 UP-TO-DATE；不宣称全部重新执行。
- **本次通过：最终 App Debug 与 AndroidTest APK 构建**，55s，582 tasks（24 executed / 558 up-to-date）。instrumentation 仅构建、未执行。
- **本次通过：严格聚合门禁、源码扫描与 APK 目录**。build/UI/i18n 0 警告；architecture 保留 2 项既有提示。29 个任务文件源码扫描 0 发现；18 库路由、19 模块、5 组初始化器保留。
- **本次通过：Pixel 8 定向导航冒烟**。沿用用户本会话明确的部署授权，Android 16/API 36，覆盖安装成功保留数据，最终冷启动 711ms；三页切换、搜索返回保留、5 体系/8 模块、路由处理器详情及 KSP 指引、文件缩略图和独立历史页通过。当前进程日志抽查无崩溃关键字。首轮脚本受转场/IME/筛选条件影响的断言按稳定 UI 与实际输入重查，边界见命令记录。
- BaseVMFragment、BaseVMTitleActivity、BaseViewModel、BaseRecyclerViewAdapter、XPopup、ImageLoaderUtil 复用；基础库源码未改。普通 Edge-to-edge 和 top/bottom/IME owner 沿用 Base；新增文案默认中文、zh-rCN 与 en 显式覆盖。
- **未执行**：API 26/37、平板/多窗口、英文/RTL/大字体视觉、旋转及系统进程强杀恢复、真实导入/分享/账户/交易/服务器、Release/R8、全部库业务闭环。静态状态保存实现不等于这些运行场景通过。

证据：[结果与源码/APK 指纹](evidence/2026-10-27-navigation/summary.json)、[截图](evidence/2026-10-27-navigation/overview.png)、[命令与阶段边界](evidence/2026-10-27-navigation/commands.md)。源码验证时未提交；完成后按用户授权提交推送。不修改 CI，不推进全功能基线。产品说明见 [开发者工作台](../developer-workbench.md)。以下均为历史报告。

---

# 2026-10-27 工具箱图标包：Pixel 8 运行

用户明确授权本轮设备部署，按 android-functional-test-workflow 执行。Pixel 8 实际 Android 16 / API 36；最新 App Debug（含工具箱自适应和单色主题图标）覆盖安装 Success，保留原数据。MainActivity 冷启动 Status ok，TotalTime 639ms；首页截图确认工作台正常显示，当前进程日志抽查未匹配 FATAL EXCEPTION / AndroidRuntime / Fatal signal。

本轮仅安装启动冒烟，不代表 Android 17、Launcher 图标裁切/主题图标、文档导出或全部功能验收通过。首页仍显示“11 个功能库”的旧统计文案，本轮仅记录，不扩大设备部署任务修改业务代码。未推进全功能基线、未提交推送、未改变 CI。

本地截图：`build/functional-test/px8-launcher/app.png`；APK：`app/build/outputs/apk/debug/app-debug.apk`；构建日志：`build/launcher-icon-build.log`。构建前轮已通过，本轮复用同一 APK，未重复构建。设备临时截图已删除。

---

# 2026-10-27 统一记录导出、资料与模板

PDF 与 Office 合并到 `core_document`，同一记录可生成 PDF / XLSX / DOCX。补齐公司与个人资料、Logo/头像、多人签署与签名图、模板新建/复制/排序/筛选/交换、主题样式、文字/图片水印、PDF 首页预览和历史快照恢复。模板为结构化 JSON，不是任意 Office 文件解析器；签名图不等于证书数字签名。详见 [功能与接入边界](../record-export.md)。

- 本地 JVM **56/56 通过，失败/错误/跳过均为 0**：文档库 24、文档页面模型 5、公共宿主 27。部分未变化任务复用 UP-TO-DATE，不宣称全部重新执行。
- 最终 App Debug、文档库 AndroidTest APK、文档库 Release AAR 本地发布及独立 Maven 消费者 compileDebugKotlin 均成功；设备测试仅编译，未执行。
- 严格聚合校验通过：build/UI/i18n 无警告；architecture 保留两项既有启发式提示。宿主 19 个任务文件、新引擎 9 个文件源码扫描均为 0 发现；历史迁入声明未冒充全面注释合规。
- 最终 APK：19 个正式模块、18 个能力入口、5 个路由组。旧图片 PDF 路由作为二级页面保留；基础库源码不动。
- 页面复用 DemoActivity/Base、DemoViewModel、BaseRecyclerViewAdapter、XPopup、既有图片加载及 Insets owner；XML/ViewBinding/MVVM，新增可见文案中英文资源齐全。纯引擎不额外引入页面 Base 或 ViewModel。
- 未执行：adb/真机/模拟器、中文字体与分页视觉、实际 Word/Excel/WPS/LibreOffice 打开及打印、日夜/大字体/旋转/系统进程恢复、API 26/37 运行期与 Release R8。PDF 跨页表格不重复表头；Excel 图片水印打印位置仍需阅读器验收。
- 源码未提交、未推送，CI 未改变，测试基线未推进。Windows Gradle JAR 占用通过停止旧 daemon、后续 no-daemon 构建解决，不修改业务或关闭验证。

证据：[结果与源码指纹](evidence/2026-10-27-record-export/summary.json)、[命令](evidence/2026-10-27-record-export/commands.md)、[静态检查](evidence/2026-10-27-record-export/static-checks.txt)。以下报告均为历史，不代表本轮重新执行。

---

# 2026-10-27 页面、配色与窗口适配优化

按项目 UI、架构、国际化、构建及功能测试 Skills，统一 19 个能力入口共享的宿主视觉体系。蓝色主操作、青色辅助信息、中性背景与独立结果卡片，明确主次/停止操作；43 处表单容器显式共享样式。修复深色返回图标、标题单位重复缩放风险、无产物时空操作区、横屏固定页头挤没列表及 IME 避让。基础库源码保持不变。

- 构建：最终 Debug 成功；公共层 JVM 27/27 通过；资源初始系统栏 bool 的最后补充仅重跑 App 构建，未重跑无关库测试。
- 静态：9 个宿主模块 UI/严格 i18n/构建/架构通过；42 个任务文件源码审计 0 项；12 组文本颜色对比度 >=4.5。保留 2 项既有架构提示，不是设备验收。
- APK：20 模块 / 19 页面 / 5 路由组通过。
- 真机：用户上一轮明确授权 Pixel 8，本轮延续页面复核；Android 16 / API 36。覆盖安装及冷启动通过，深浅主题首页、横屏工具列表、130% 字体首页、PDF 输入键盘、示例生成/结果预览、Google/NAS 长表单抽查通过；当前进程日志无崩溃关键字。最终主题初始图标 bool 补充后重新安装并复核深浅首页，详细阶段见 commands.md。
- 手机偏好恢复：深色 yes、font_scale=1.0、自动旋转=1、user_rotation=0；保留 App 内测试示例和 PDF 产物，无清数据、购买、真实存储访问或外部分享。
- 未验证：API 26/37、平板/多窗口/三键导航、200% 字体、RTL/英文视觉、全部 19 项业务闭环、真实第三方服务及 Release/R8。

证据：[汇总与阶段边界](evidence/2026-10-27-ui-refresh/summary.json)、[命令](evidence/2026-10-27-ui-refresh/commands.md)、[截图预览](evidence/2026-10-27-ui-refresh/overview.png)。[页面分析与实施说明](../ui-page-review.md)。源指纹与 APK SHA 可追踪；不推进任何历史全库或设备全功能基线。未提交、未推送、未修改 CI。

# 2026-10-27 Pixel 8 真机运行

用户明确授权本次设备操作；Pixel 8 实际 Android 16 / API 36。Debug 构建、覆盖安装、MainActivity 冷启动与内置示例图片生成 PDF / 首页预览通过；当前进程日志未匹配到崩溃关键字。返回箭头深色对比度偏低，留作 UI 优化项。未执行全库设备验收或 Android 17 运行期验证。

证据：[Pixel 8 验证记录](evidence/2026-10-27-px8-smoke/result.md)。不推进全功能基线。

# 最新测试报告：全库可靠性优化

日期：2026-10-27。范围为当前全部正式库的本地回归、功能引擎可靠性修复、工作台错误反馈与独立发布接入。源码仍在未提交工作区；[证据摘要](evidence/2026-10-27-library-optimization/summary.json) 保留 HEAD、Git 可见源码指纹、APK 摘要与命令。[逐库修改与边界](../library-optimization.md)。

## 修改结果

- 基础 8 模块源码保持原样，仅修正部分路由接入文档；原项目仓库未写入。20 模块仍为 8 基础、11 功能、1 内部支撑，16 AAR、4 JVM JAR，19 页面。
- Google 订阅查询与永久权益分离，校验当前账号及查询中的切换；未知或部分失败不能确认订阅时明确抛错，宿主保留旧状态。到期时间 0 表示未知，不冒充服务端时间。
- HTTP 写请求禁用自动重放与重定向；协程取消实际 Call，关闭响应体并校验 URI 源长度。FTP/FTPS、NAS 复制保留中断和取消；USB 失败尽力删除本次创建 URI，清理错误附加原异常。
- 分享结束时某个流关闭失败仍完成其他连接、监听及线程池清理；浏览器夹具改为工作台当前接收页，不恢复 lib_html。
- 解压补输入预算、严格路径与重复目标防护；图片解码检查实际中间像素预算并补失败释放；二维码补识别上限、生成清理及扫描防重；PDF 防布局参数溢出。
- Office 在同目录原子替换旧导出，分块响应中断并校验 XLSX 容量；EXIF/XMP 组合写入在副本成功后才发布。元数据依赖、模板数据库、服务与 native 的接入路径已明确，未声称物理拆包或按需分发。
- 工作台继续复用 Base、XML/ViewBinding/MVVM、既有组件与唯一 Insets owner。新增预算、冲突、格式、取消、文件 IO 的资源化错误提示，中英文齐全，不直接展示底层凭据相关消息。

## 本地验证

- `testLibraries`、common/files/document/google JVM 及 App Debug 构建成功。最后分享关闭测试变更后单独回归 lib_drop 并重建 App。
- 当前 Gradle 验证结果共 **361 项：360 通过、0 失败/错误、1 原有跳过**；新增回归 30 项。输入未变化的任务复用 Gradle UP-TO-DATE 结果，不宣称 361 项全部重新执行。详见 [逐模块结果](evidence/2026-10-27-library-optimization/module-results.json) 和 [JUnit](evidence/2026-10-27-library-optimization/junit-results.xml)。
- 原有跳过为 `MetadataScrubberTest.testScrubMetadataKeepOrientation`，源码保留 @Ignore，原因是普通 JVM Android Pair 环境限制。本次没有关闭检查，也没有推进该集成用例基线。
- 20 库本地 Maven 发布成功；独立消费工程 `compileDebugKotlin` 成功，路由插件和全部功能库通过发布依赖接入。
- 最终 APK 校验：20 模块、19 页面、5 路由初始化器；未恢复旧传输引擎。目录 Python 测试 10 项、接收页 Node 测试 7 项通过。
- Agent 结构、九个宿主模块严格聚合校验成功：build/UI/i18n 零警告；architecture 保留 2 项原有启发式警告（独立消费者未注册主 settings、CoreUtils.init 文本命中）。
- 宿主全文审计 32 文件、11 个新增/重写文件定向审计均为 0 发现；功能库已有文件只人工复核本次修改声明的中文文档，不冒充所有上游历史代码已全量合规。Base 复用、资源化和适配静态复核完成，视觉不在此结论内。
- Git 差异检查通过；基础库源码无差异，未创建或调整 CI，未提交或推送。首次 Windows 编译 JAR 占用通过停止 Gradle daemon 重跑解决；测试夹具修正未改变生产依赖版本。

## 未验证范围

按用户要求未执行 adb、真机或模拟器。真实 NAS/FTP/FTPS、USB 拔插/撤权、Google 登录/购买/评分、Android 17 权限与系统栏运行表现、日夜主题/字体/多窗口视觉、实际 Office/PDF 阅读器渲染、App 正式签名与 Release R8、native ABI/16KB 设备验收均未执行。回环服务与 Robolectric 不代表这些场景通过。

USB 清理、NAS/上传远端提交核对及 URI/PFD 回滚存在宿主责任；不能从构建通过推断跨协议原子提交、可靠后台恢复或所有格式无损。本次仅推进上述本地可运行用例基线，其余历史基线保持。

[命令](evidence/2026-10-27-library-optimization/commands.txt) · [静态结果](evidence/2026-10-27-library-optimization/static-checks.txt) · [源码指纹输入](evidence/2026-10-27-library-optimization/source-files.json)。临时完整日志位于 `.ai-work/library-optimization-*.log`。

---

# 历史测试报告：Google 评分迁入

日期：2026-10-27。范围：SiteReport / PressIPTC 评分能力适配至 core_google。未提交工作区，来源提交与 SHA-256、源码工作区指纹和 APK 摘要见 [本轮证据](evidence/2026-10-27-google-rate/summary.json)。

- 两个来源均有评分功能，采用 SiteReport 默认 1 天使用时长、1 次关键操作和 30 天请求间隔，抽成可配置通用策略；保留 com.wkq.google.rate 包名及 GoogleRateManager 门面。
- 去掉报告 ID、GoogleKit 配置、品牌与邮箱耦合，替换为宿主关键完成事件、显式关闭偏好及 Play 原生请求。没有迁入高低星分流弹窗或 isRated/markRated 误判。
- 请求前持久保存尝试次数和冷却；SDK 异步返回后检查 RESUMED 生命周期。协程取消原样传播；已打开流程由 Task 实际结束释放防重入，不因宿主取消而重复请求。
- 工作台在既有 Base/XML/ViewBinding/MVVM 页面增加评分策略检查、模拟完成事件、关闭/恢复提示、商店评分及独立邮件反馈；手动跳转复用 core_utils.IntentUtil。默认策略与 Play 配额不强制绕过。
- JVM 共 50 项通过：新增评分策略 9、官方 FakeReviewManager/Robolectric 流程与存储 10、既有计费 25、宿主购买恢复 6；失败/错误/跳过均为 0。目录校验脚本 10 项通过。
- App Debug 最终构建、core_google 发布与独立 Maven 消费者编译通过；消费者通过公开 GoogleRateState 签名编译，无需直接声明 Play Review SDK。
- 最终 APK 校验仍为 20 模块、19 页面、5 个路由初始化器；GoogleRateManager、GoogleRatePolicy、ReviewManagerFactory 均存在，旧传输引擎保持移出。
- Agent 结构、九个宿主模块聚合严格国际化检查通过；Google 宿主在最终资源变更后单独严格 en 检查通过。build/UI/i18n 零警告，架构保留两项原有启发式警告；本轮 4 个 Kotlin 文件中文注释/Base/资源化审计零发现。
- 初次构建遇到 Windows 编译 JAR 文件占用，停止 Gradle 守护进程后重跑成功；既有 Gradle/API 弃用、SDK XML 与 Debug native 符号警告不作为新功能已设备验收的依据。
- 两个来源仓库及基础库未修改；先前 NAS/USB 和 Skill 工作区改动保留。仅更新本次实测评分用例基线，未创建/修改 CI，未提交或推送。

未执行：按用户要求不执行 adb、真机或模拟器；未提交真实评分、未发送邮件。FakeReviewManager 不显示评分卡片，不能证明 Play 分发资格、配额或真实 UI 展示。Android 17 运行、日夜主题、系统栏、大字体/多窗口及商店/邮件实际跳转仍待设备验收；App 正式签名与 Release R8 未执行。流程结束不代表评分已提交。

[接入说明](../../core/core_google/README.md) · [来源记录](evidence/2026-10-27-google-rate/provenance.json) · [JVM 明细](evidence/2026-10-27-google-rate/junit-results.xml) · [静态检查](evidence/2026-10-27-google-rate/static-checks.txt)。临时日志为 .ai-work/google-rate-*.log。

# 历史报告：NAS / USB 迁入

日期：2026-10-27。范围：NAS / USB 轻量库迁入、独立工作台页面与 lib_transfer 退役。当前为未提交工作区；所用源文件指纹、命令、APK 摘要及测试明细见 [本轮证据](evidence/2026-10-27-nas-usb/summary.json)。

- 新增 core_nas、core_usb，保留公开包名；18 个源码及测试文件与源仓库快照逐字节一致。原仓库未写入，基础库源码未改。
- 两个页面复用 Base 页面、ViewModel、列表及确认组件；中文与英文资源完整，Base 接管 Insets。支持连接或授权、浏览、8 MiB 有界下载、独占上传和 4 KiB 读写校验清理。
- JVM 53 项通过，失败/跳过均为 0：NAS 8、USB 10、隔离读写宿主 7、工作区 25、上传库 3。目录策略 Python 10 项通过。
- App Debug 构建通过，20 个库本地发布通过，独立 Maven 消费工程编译通过。APK 校验确认 20 模块、19 页面、5 路由初始化器，新 NAS/USB 公开类存在，旧传输引擎类不存在。
- Agent 结构、九个宿主模块严格国际化检查通过；build/UI/i18n 零警告，架构保留两项原有启发式警告。宿主变更源码审计 22 文件、0 发现；这不代表上游源码所有既有声明已补中文注释。
- 构建中修正重复发布声明、保留 Google 测试使用的协程别名；Windows 文件占用在停止守护进程并重跑后消除。现有 Gradle/API 弃用、SDK 工具 XML 及 Debug native 符号裁剪警告未当作功能失败，也未据此改动基础库。
- 仅推进本次实测用例基线；其他历史用例保持原基线。此前 Skill 优化工作区保留，本次未创建或修改 GitHub Actions，未提交或推送。

未验证：按用户要求不执行 adb、真机或模拟器。真实 NAS 固件、USB 拔插、SAF 提供方差异、授权恢复、Android 17 局域网权限运行、日夜主题/大字体/多窗口视觉验收未执行；App 正式签名、Release R8 和 native 16KB 设备验收未执行。本次未迁入后台队列或旧任务数据库，不宣称可后台恢复。

[接入和页面操作](../nas-usb-migration.md) · [JVM 明细](evidence/2026-10-27-nas-usb/junit-results.xml) · [静态检查](evidence/2026-10-27-nas-usb/static-checks.txt) · [来源核对](evidence/2026-10-27-nas-usb/provenance.json)。临时构建日志保留于 .ai-work/nas-usb-*.log。

# 历史报告：2026-10-26：稳定性与业务国际化收尾

日期：2026-10-26。证据见 [本轮验证摘要](evidence/2026-10-26-stabilization/summary.json)。

- 修复操作记录保存失败后忙碌状态不能可靠复位的问题，保留当前结果并提示记录失败；取消语义保持。
- 工作区输入按整批校验，拒绝缺失、重复及不支持的文件，失败后允许重试。
- 六个功能演示模块补齐 24 个英文资源文件（362 个字符串、7 个数组）；浏览器接收页支持中英文。语言门禁增加必需目录和数组校验。
- Debug 构建通过；41 项宿主 JVM、40 项 Python、7 项浏览器脚本测试通过。源码审计 97 个文件、0 待复核项；严格国际化检查通过。
- 19 个库本地发布成功，独立消费工程编译通过。目录校验确认 19 个模块、18 个独立页面，lib_operations 为内部支撑。
- App Release 因缺少完整正式签名配置被现有门禁拦截，App R8 与签名打包未通过验收；未降低签名要求。
- 基础库源码及 GitHub Actions 未改动。按用户要求未做真机测试；实际购买、远程服务、屏幕适配与 native 16KB 设备表现未验收。

验证命令及日志结论已提取至摘要；本地临时日志不纳入仓库。提交及推送状态以 Git 历史为准。

# 上一轮：中文注释与缺译收尾

日期：2026-10-26。范围：原审计 241 项中文注释、feature_app 英文与简体中文各 81 个显式翻译键。

## 本次结果

- **241 项注释完成**：33 个宿主 Kotlin 文件补充类型、方法、私有方法、override 与匿名回调的中文 KDoc，说明实际职责和关键边界。按本轮修改前快照对比，非注释 token 完全一致；基础库源码未改。
- **162 条语言资源完成**：新增 values-en、values-zh-rCN 下各自的 catalog.xml、workbench.xml。每种语言 81 项；key、占位符与换行一致，英文无中文回填。
- 源码审计：当前工作区 71 个主源码/XML 文件，0 发现、0 例外。修复 enum class 把类型名识别为 class 的问题，并增加有/无中文文档的回归测试；该枚举确实缺文档，仍已补齐。
- 聚合静态检查：9 个宿主模块通过；严格 i18n 0 警告、UI 和构建配置 0 警告。架构仍有 2 项原有启发式警告（独立消费者未注册主工程、CoreUtils.init 多处文本匹配）。
- Python 测试 37 项通过：公共脚本 32 项、i18n 5 项。i18n 测试中的畸形 XML 错误输出属于预期失败夹具，不是项目资源错误。
- **App Debug 构建通过**（1 分 40 秒）；common/document/files/google 的 **30 项 JVM 测试实际执行通过**，0 失败、0 跳过。
- 构建保留既有 Kotlin StringRes 注解目标提示与 Gradle 弃用提示，本轮未改变注解或构建行为。

## 证据与命令

[变更及资源核对](evidence/2026-10-26-comments-i18n/changes.json) · [源码审计](evidence/2026-10-26-comments-i18n/source-audit.json) · [构建与测试摘要](evidence/2026-10-26-comments-i18n/summary.json)。临时日志位于 .ai-work/docs-i18n-build.log、.ai-work/docs-i18n-static.log。

```powershell
python -B .agents/scripts/validate_android_source.py --project-root . --report .ai-work/source-audit-after.json
python -B -m unittest discover -s .agents/scripts/tests
python -B .agents/skills/android-i18n-workflow/scripts/test_validate_i18n_resources.py
python -B .agents/scripts/validate_android_workflows.py --project-root . --skip-figma --strict-i18n
.\gradlew.bat :app:assembleDebug :feature:feature_demo_common:testDebugUnitTest :feature:feature_demo_document:testDebugUnitTest :feature:feature_demo_files:testDebugUnitTest :feature:feature_demo_google:testDebugUnitTest --no-daemon "-Pkotlin.compiler.execution.strategy=in-process" --console=plain
git diff --check
```

## 未验证范围

源码工具是有限静态检查，零发现不代表全部代码语义与翻译质量获得自动证明。布局静态复核保留自然换行、wrap_content 和现有 Base/MVVM/Insets；未做小屏、横屏、大字体、RTL、深浅主题视觉实测。按用户要求未运行设备命令、OAuth/购买/远程服务等真实外部事务。未执行 release/R8、全 core 测试或发布消费者回归；本轮未改这些实现。不推进设备或发布有效基线。

未新增 CI、未提交、未推送。下方为历史记录，原 241 项与 81 项数字是优化前审计状态，不再代表当前欠账。

---

# 上一轮：Agent 与 Skills 整体优化

日期：2026-10-26。分析及变更详见 [整体审查](../agent-skill-review.md)。

- 公共脚本 31 项、生成器 8 项、Figma 4 项测试通过，共 43 项。
- Agent 结构和 9 个宿主模块聚合静态校验通过；保留 2 项架构警告、2 项 i18n 缺译警告。
- 源码审计覆盖当前工作区 67 个选中文件全文：241 项 DOC001 待复核，退出码 1，未作为通过项。详见 [审计证据](evidence/2026-10-26-skill-optimization/source-audit.json)。
- feature_app 英文、简体中文目录各缺 81 个显式翻译键，仍需后续补译。
- 未运行 Gradle、设备或视觉测试；未改基础库源码和 CI，未提交或推送。下方保留历史验证，不能当作本轮重测。

---

# 上一轮：功能开发 Skill 约束

日期：2026-10-26。本轮只修改 Agent 规范、Skills、聚合校验脚本及其测试；没有修改 Android 业务或基础库源码。

- 强制功能开发读取 Base/UI/国际化/屏幕及系统适配规则；新增及修改的类、接口、具名对象、方法/函数需中文 KDoc/JavaDoc，含 private/override。类名、方法名保持英文及现有公开 API。
- 模块发现测试 3 项通过，覆盖启用/未启用模块、Kotlin 多行 settings、资源参数和自定义 feature 根目录。
- 聚合检查覆盖 9 个模块：app、feature_app、feature_res，以及 demo_common/foundation/files/image/document/google。
- Agent 结构、构建、UI、国际化校验命令均成功。构建/UI 零警告；架构保留 2 项现有启发式警告；国际化新增发现 2 项警告：feature_app 的 values-en、values-zh-rCN 各缺 81 个显式 key，目前使用默认资源 fallback，未补译。不是全语言验收通过。
- 中文注释和 Base/业务职责需改动级代码审查；本轮没有给所有既有源码补注释，也没有实现完整 Kotlin/Java 注释语义校验器，不能声称历史代码全部合规。
- 未运行 Android 构建/设备/视觉测试：本轮没有 Android 源码变化，沿用下方上一轮构建事实，不把历史结果算本次重测。未提交、未推送、未改 CI。

本轮命令：`python -B .agents/scripts/tests/test_validate_android_workflows.py -v`、`python -B .agents/scripts/tests/test_validate_agent_structure.py -v`、`python -B .agents/scripts/validate_android_workflows.py --project-root . --skip-figma`、`git diff --check`。本机日志：`.ai-work/skill-requirements-static.log`、`.ai-work/skill-requirements-tests.log`。

---

# 上一轮：Android 17 配置验证

日期：2026-10-26。范围：Android 17 / API 37 的项目配置、Skill、生成器与宿主局域网权限适配。

## 结果

| 检查 | 本次结果 |
| --- | --- |
| App Debug、Debug AndroidTest APK 构建 | 通过；AndroidTest APK 仅构建，没有安装或运行 |
| 独立库 JVM：testLibraries | 501 项：500 通过、1 原有跳过、0 失败、0 错误 |
| App 侧 JVM（common/document/files/google） | 30 项通过，无失败或跳过 |
| API 37 门禁测试 | 7 项通过 |
| 临时目录脚手架测试 | 8 项通过 |
| Agent 结构校验器测试 | 14 项通过 |
| 演示目录校验器测试 | 10 项通过 |
| 工作流聚合静态检查 | 通过；构建/UI/i18n 零警告，架构有 2 项现有启发式警告 |
| APK 页面、路由及 SPI 检查 | 19 模块、18 页面、5 路由初始化器，通过 |
| 最终 APK SDK / 权限 | aapt 核验 compile 37、target 37、min 26、ACCESS_LOCAL_NETWORK |
| Git 差异检查 | 通过；基础库源码无改动，CI 无改动 |

独立库跳过项为 `MetadataScrubberTest.testScrubMetadataKeepOrientation`，原源码有 `@Ignore`，说明本地 JVM 缺少所需 Android 运行行为。本轮没有新增跳过或关闭检查。

架构警告：独立 published-consumer 工程不在主 settings 注册；CoreUtils.init 文本扫描在工具库内命中多个位置。没有为消除启发式警告修改基础库。

AGP 9.x 的 builtInKotlin/newDsl 过渡配置与现有 Gradle DSL 有弃用警告，当前构建通过；AGP/Gradle 10 尚未兼容。没有以降低 SDK、屏蔽 unsupported SDK 警告或伪造 SDK 元数据通过构建。

## 执行命令

```powershell
.\gradlew.bat :app:assembleDebug :app:assembleDebugAndroidTest :feature:feature_demo_common:testDebugUnitTest :feature:feature_demo_document:testDebugUnitTest :feature:feature_demo_files:testDebugUnitTest :feature:feature_demo_google:testDebugUnitTest --no-daemon "-Pkotlin.compiler.execution.strategy=in-process" --console=plain
.\gradlew.bat testLibraries --no-daemon "-Pkotlin.compiler.execution.strategy=in-process" --console=plain
python -B .agents/skills/android-build-workflow/scripts/test_android17.py -v
python -B .agents/skills/android-project-scaffold-workflow/scripts/test_render_project_scaffold.py -v
python -B .agents/scripts/tests/test_validate_agent_structure.py -v
python -B scripts/test_verify_demo_catalog.py -v
python -B .agents/scripts/validate_android_workflows.py --project-root . --skip-figma
python -B scripts/verify_demo_catalog.py --apk app/build/outputs/apk/debug/app-debug.apk
git diff --check
```

最终 App 构建：BUILD SUCCESSFUL，3m53s，573 tasks（134 executed / 439 up-to-date）。独立库测试：BUILD SUCCESSFUL，3m17s，267 tasks（95 executed / 172 up-to-date）。实际测试任务均已执行；NO-SOURCE 的注解/API 模块不计入测试通过数量。

本机完整日志在 `.ai-work/android17-final.log`、`.ai-work/android17-library-tests.log` 和 `android17-*.log`；不作为跨机器依赖。脱敏证据：[summary.json](evidence/2026-10-26-android17/summary.json)、[JUnit 统计](evidence/2026-10-26-android17/junit-summary.json)。先前开发者工作台结果保存在 `evidence/2026-10-26-workbench/`，不冒充本轮设备测试。

## 未验证与基线

按用户要求未执行真机测试；本轮也未执行模拟器、视觉、大屏/多窗口、权限实际交互与撤销、API 26 运行回归、真实登录购买或生产服务事务。没有执行 release/R8、native 16KB 运行及重新发布消费者测试。

构建与 JVM 测试通过不能证明上述运行能力已通过。TEST_BASELINE 不推进，因本轮源码尚未提交且没有建立可靠工作区指纹。未提交、未推送、没有创建或调整 CI。

配置与实现说明：[Android 17 兼容说明](../android17-compatibility.md)。

## 2026-10-31 独立库补丁版本升级

- 原仓库远端标签已通过 git ls-remote --tags --refs 核对：Base v1.3.0、Utils v1.1.1、XPopup v3.3.1；DevLib 对应模块 VERSION_NAME 升为 1.3.1、1.1.2、3.3.2。原仓库不修改、不打标签。
- 通用发布脚本优先读取模块 version.properties，未声明独立版本的库继续使用根 devlibVersion；撤回误加的 Network 0.1.1，Network/Routers 本轮不升级。
- 执行 `gradlew.bat publishLibrariesToLocalRepository :core:core_base:testDebugUnitTest :core:core_utils:testDebugUnitTest :core:lib_xpopup:testDebugUnitTest --max-workers=1 --console=plain`：BUILD SUCCESSFUL，1m55s，543 tasks（422 executed / 121 up-to-date）。三库单测任务 UP-TO-DATE，复用历史通过结果，不算本轮重跑。
- 本地 Maven 三库 AAR、sources JAR、POM 及 Gradle module metadata 存在且版本正确；Base POM 依赖 lib-xpopup 3.3.2。证据见 [publication-check.json](evidence/2026-10-31-library-patch/publication-check.json)。
- 执行 `gradlew.bat -p samples/published-consumer compileDebugKotlin --max-workers=1 --console=plain`：BUILD SUCCESSFUL，13s，9 tasks（2 executed / 7 up-to-date）；独立消费工程使用新版 Base/Utils 与传递 XPopup，KSP 及 Kotlin 编译通过。
- Agent 结构校验、构建静态校验及 git diff --check 通过。同步模块/根 README、消费示例与 .agents 使用说明。
- 未执行设备、视觉、真实网络服务或远端 Maven/JitPack 发布；没有更新原仓库、打 tag、提交或推送。新版本是 DevLib com.wkq.dev 坐标的本地已验证配置，不冒充旧 com.github 坐标上线。


## 2026-11-02 LocationKit 源码迁入

- 用户明确要求在 DevLib 后续维护 LocationKit。来源提交 `5ed25dea327c3360ba8e559ba84aa0981df9c296`，原 lib_location / lib_address 迁为 `:core:core_location` / `:core:core_location_address`，包名 com.wkq.location / com.wkq.address 保留。未修改原仓库或迁入原 App、Base、APK、LibAAR；DevHub 仍为直接使用外部 SDK 的 README 说明，没有恢复包装模块。
- LOC-MIGRATE 本次通过（源码/构建证据）：清单为 21 库（18 AAR / 3 JVM）；GeoNames 资源 16,089,088 字节与上游哈希一致，193,843 行，SQLite quick_check=ok。两个 Release AAR 与 POM 生成成功，坐标 com.wkq.dev:core-location / core-location-address:0.1.0-SNAPSHOT；未远端发布。
- LOC-SESSION 本次通过：5 项 Robolectric 测试，覆盖默认位置超时失败、停止及晚到事件、单次回调释放、旧会话替换、无权限失败。LOC-GEODB 本次通过：2 项测试，真实数据库复制/查询/重开及无覆盖空结果。
- LOC-HOST 本次通过：feature_app 6 项、feature_demo_common 27 项 JVM 测试，合计本轮受影响测试 40 项全部通过、无跳过。Debug App 构建成功，APK 验证 20 个独立能力路由与 6 个 SPI 初始化器，包括新增 location；目录测试 3 项、Demo 校验测试 11 项通过。
- 最终 Gradle 命令：`:app:assembleDebug :core:core_location:testDebugUnitTest :core:core_location_address:testDebugUnitTest :core:core_location:assembleRelease :core:core_location_address:assembleRelease :feature:feature_app:testDebugUnitTest :core:core_location:generatePomFileForReleasePublication :core:core_location_address:generatePomFileForReleasePublication --max-workers=1 --console=plain`，BUILD SUCCESSFUL。另执行 feature_demo_common:testDebugUnitTest，任务实际执行通过。
- 中间验证曾因 Demo 调用方法写错、Windows classes.jar 锁定及旧目录数量断言失败；已改用现有 execute API、停止占用产物的 Gradle daemon、同步数量及模块覆盖断言，修正后最终检查通过。不将中间失败算作当前通过。
- LOC-STATIC 本次通过：`validate_android_workflows.py --skip-figma --strict-i18n` 的 profile/build/architecture/ui/i18n 均通过；Agent 结构通过；23 个新增/受影响 Kotlin 文件源码审计 0 findings；git diff --check 通过。架构静态检查不代表完整依赖运行图或设备行为。
- 工程/交互/风格自查：复用 DemoActivity/BaseVMTitleActivity、DemoViewModel/BaseViewModel、现有 XML/ViewBinding、语义样式和单一 Insets owner；定位显式授权与单次请求，停止/离开取消，地址输入有范围校验与错误恢复，结果通过 SavedStateHandle 恢复，不新增基础封装。新增库本身不依赖 Router；宿主沿用现有 Router。默认/zh-rCN/en 文案及库通知资源通过严格检查。详情见 [迁移交接](../locationkit-migration.md)。
- LOC-DEVICE 未执行/排除：无 adb/真机、真实 GPS 或传感器精度、后台 Service 与撤权、API 26/37 运行及实际视觉证据；本轮仅源码、静态、JVM、资源、构建与 APK 集成通过，不能称生产或视觉验收完成。未提交、推送、改 CI 或更新消费项目旧 AAR；测试自动基线不推进。
- 可迁移证据：[summary.json](evidence/2026-11-02-locationkit/summary.json)。原有用户 Network 文档、gradle.properties 和既有 UI 证据目录保留。

## 2026-11-02 LocationKit API 37 兼容补充

- 延用工程 compileSdk/targetSdk 37、minSdk 26；核心包名和 API 不变。位置结果交付前重查权限，撤权后停止并返回失败，不转发排队坐标。
- SensorService 复用 AndroidX ServiceCompat，API 29+ 显式 location 类型，API 26–28 使用兼容路径；缺少定位授权或系统拒绝前台提升时停止并记录不含位置的日志。宿主仍须从允许的场景启动，并处理 startForegroundService 调用本身的异常。
- 本轮两个库共 10 项 Robolectric 测试通过：定位 6、服务 2（API 26/35）、地址 2。撤权后结果与服务无权限启动为新增行为回归。Robolectric 未运行 API 37。
- 定位库 lintDebug 与工作台 assembleDebug 通过；API 37 编译使用实际项目 SDK。已有 TrackMapView 的 UseKtx 建议不影响兼容性。Agent 结构、APK 路由验证及本轮 4 文件源码审计通过。构建日志位于忽略目录 .ai-work/location-api37-final.log。
- 使用项目架构、构建和功能回归 Skills；库不需要页面 Base/ViewModel，现有 Demo 继续复用 Base。未改 UI/文案和 CI，不引入后台权限或新基础封装。API 37 设备、真实 GPS、后台限制与视觉验收仍未执行；不将编译通过等同于设备适配完成。


## 2026-11-25 core_guide 通用操作引导库

- 库 36 项（含 API 26/35 Robolectric）与宿主目录 6 项 JVM 通过；Release AAR、Debug APK、lintDebug、本地发布和独立消费编译完成。
- 模块布局 3 项、目录工具 11 项通过；APK 校验 23 模块/19 独立入口/6 路由组。新增资源严格 EN/简中检查通过，完整国际化仍有原演示模块 93 个简中缺译。
- 未运行 adb、设备或视觉验收，API 37 运行兼容不以编译证明。详情和本轮证据见 [core_guide 实现与验证](core-guide-2026-11-25.md)。


## 2026-11-25 core_guide V3 页面及浮层重做

- 演示页与浮层一起重做；42 项库测试、lint、Debug APK、Release AAR、本地发布及独立消费者编译通过。
- 用户明确授权 OPPO 测试，已在 PCAM00 / API 30 操作分步、长文、样式、全屏恢复、关闭动画及 Dialog；API 35/37 真机、完整设备矩阵及用户最终视觉认可仍未验证。
- 当前记录与截图见 [V3 验证记录](core-guide-v3-2026-11-25.md)。历史未执行设备的表述仅适用于原轮次；本轮未提交或远端发布，不推进全工程基线。

## 2026-11-25 日志上报操作引导

- core_log_report 管理/详情页使用 core_guide，首次按状态提示并提供重看入口；教程不自动采集或发送。
- 29 项日志库单测、lint（0 错误/8 警告）、源码/简中文案检查、Debug APK、本地发布及 JitPack log-v0.1.1 发布通过；LensDock 实际远程消费与 APK 构建通过。
- OPPO API 30 仅完成上游首屏自动提示和采集开关仍关闭的观察；宿主设备、完整采集/分享、API 35/37 及扩展视觉矩阵未验证。详见 [日志引导记录](log-report-guide-2026-11-25.md)。
