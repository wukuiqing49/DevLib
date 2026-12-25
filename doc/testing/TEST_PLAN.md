# 安装归因 SDK 迁出（2026-11-30）

SDK 唯一维护位置改为 DevHub 的 sdk/android/devhub-attribution，本仓不再保留或执行 ATTR-SDK/DELIVERY 的当前基线；以下首版与优化计划为迁出前历史记录。

本轮检查：库清单恢复 23；旧模块及 Demo/路由/资源依赖完全移除；目录单元测试和 App 构建通过；APK 中不残留归因模块及旧路由。对应 Python 目录/结构检查、feature_app:testDebugUnitTest、app:assembleDebug 和构建后 APK 检查。沿用设备/adb 排除项，不新增 DevHub 运行时依赖。

---

# SDK 可靠性与接入优化（2026-11-30）

用户选择优先 SDK 可靠性和接入。本轮承接首版未提交实现，仅改 core_attribution 的参数解析、缓存读取/状态和推荐交付入口及其文档、测试，不修改 Demo 视觉、账号或后台业务。

| ID | 条件与预期 | 验证 |
| --- | --- | --- |
| ATTR-DELIVERY | 多个事件并发交付只产生一次已确认后台提交；false/异常/取消/回执写盘失败均保留来源；来源不可用/无推广参数不调用后台；网络回调不占缓存锁且保留调用者协程上下文 | SDK 测试中的 6 个交付用例，可控来源与后台回调；后台仍需幂等 |
| ATTR-SDK 增量 | 拒绝损坏 UTF-8，合法 Unicode 保留；解析参数不可修改；缓存命中不重发 Loading/Ready；已存在却打不开的缓存返回 storage_error，禁止当作缺失覆盖 | 新增 3 项测试并扩展原损坏参数用例；总计 22 项 SDK 测试，文件行为使用 Robolectric API 28 |
| ATTR-BUILD | 原 public API 保留，新增 deliverPending 和结果类型可编译，消费者 App Debug 与 SDK Release AAR 可构建 | 受影响构建和定向源码审计；无新依赖或发布配置 |

沿用用户设备/adb 排除项；Play、真实后台和视觉不推进自动基线。目录/国际化本轮无改动，复用首版有效证据及已记录的 93 项历史缺译结论，不重复执行无关测试。

---

# 安装来源 SDK（2026-11-30）

范围：新增 core_attribution，以及 feature_demo_files 的独立页面、目录与路由映射。依赖为 Play Install Referrer 2.2、协程及 Android 单文件缓存。账号、后台、奖励不在本库内实现。全新功能没有历史有效基线，选择新增测试和目录/App 消费者回归，未扩大到无关领域库全量测试。

| ID | 功能、前置和预期 | 方法与关联 |
| --- | --- | --- |
| ATTR-SDK | 特殊字符双层编码不丢失，拒绝重复键/损坏参数；并发读取合并、三次重试上限、超时后恢复、取消传播、晚到来源可补报、缓存及回执恢复、磁盘失败明确可见 | core_attribution:testDebugUnitTest；可控来源替身，覆盖新库全部源码；文件存储为 Robolectric API 28，不代表真实 Play |
| ATTR-INTEGRATION | 新库是 functional；core 不依赖 feature；目录有独立入口，生成路由、Manifest 及 APK 中含来源页面；旧分类不混入新入口 | scripts/test_core_layout.py、scripts/test_verify_demo_catalog.py、verify_demo_catalog.py --apk、feature_app:testDebugUnitTest；目录依赖新增模块与 Demo 资源 |
| ATTR-BUILD | Debug 宿主、Release 独立 AAR 和发布 POM 可生成，依赖只包含所需底层能力 | core_attribution:assembleRelease、generatePomFileForReleasePublication、app:assembleDebug；未执行远端发布 |
| ATTR-STATIC | 本次声明有中文 KDoc，Base/资源复用；新增文案默认/en/zh-rCN 一致；全工程历史缺译单列 | 定向源码审计、严格工作流和新增 attribution.xml 的严格翻译检查；SAM 类型扫描误报需精确记录 |
| ATTR-PLAY | 网页真实 click_id → Play 安装 → 首次打开 → 新注册或来源晚到 → 后台幂等绑定 → 确认回执 | 未执行；需要消费项目、真实 Play 分发和后台环境 |
| ATTR-UI | 页面主/次操作、取消/返回，明暗主题、长文案/字体缩放、RTL、小屏/横屏/平板、多窗口、API 26/35/37 系统栏及刘海 | 源码复用 DemoActivity/Base；运行和视觉待验收，用户设备/adb 排除项持续有效 |

不执行设备、adb、安装、截图、正式签名发布或真实账号操作；不把 SDK 替身测试作为 Play 数据或真实新注册绑定证明。测试数据为 demo_click 等模拟参数。

---

# Play 窗口兼容提示优化（2026-11-12）

范围为当前 DevLib 工作台与 XPopup，核对边到边、废弃系统栏颜色项及大屏方向/尺寸限制；不是外部应用 1.0.6 的产物验收。复用 Base Insets、XPopup ProtectionLayout 和焦点恢复；用户已授权 XPopup minSdk 从 21 升到 23，Core 升到 1.18.0，公开 API 保持不变。

| ID | 关联与预期 | 方法 |
| --- | --- | --- |
| WINDOW-THEME | 工作台由 Base 配置透明栏；XPopup 统一由 WindowCompat.enableEdgeToEdge 配置，无 Legacy 或废弃主题颜色项，API 35 旧 target 宿主仍透明 | 源码与编译类审查、API 23/28/35 Robolectric 窗口测试、Release AAR 主题/minSdk 检查、独立 POM Core 1.18.0 核对 |
| WINDOW-INSETS | Base 与 XPopup 的刘海、标题栏、重复分发及 IME 计算不退化 | 两模块 testDebugUnitTest；其中 API 35 Robolectric 不等同设备验收 |
| WINDOW-BUILD | 工作台资源集成与独立库 Release 产物可生成 | app assembleDebug、lib_xpopup assembleRelease、generatePomFileForReleasePublication |
| WINDOW-LARGE | 源码与本次 Debug 合并清单无固定方向、禁止缩放或宽高比限制 | Manifest 扫描及动态方向设置源码搜索 |
| WINDOW-RUNTIME | API 23/26/35/36/37、手势/三键、深浅色、键盘、横屏、平板、分屏、全屏开关、旋转与旧 target 宿主窗口行为 | API 23/28/35 窗口初始化为 Robolectric 自动验证；设备操作按执行策略排除，真实画面与 API 36/37 运行保留未验证 |
| WINDOW-PLAY | 签名 Release/R8、外部消费更新与 Play 提示复核 | 本轮未执行，不宣称控制台提示消失 |

---

# 全部库 API 37 与沉浸式（2026-10-31）

用户要求全部库适配 API 37 并处理沉浸式。范围为 DevLib 的 16 个 Android 库、3 个 JVM 路由工具及工作台集成；不修改外部 DropLAN，不进行远端发布或设备操作。保留公开 API、各库 minSdk 与 JVM 工具模块边界，不为了升级 SDK 批量升级无关三方依赖。

| ID | 关联与预期 | 方法 |
| --- | --- | --- |
| SDK37-LIBS | 所有 Android 库 compileSdk 37，工作台 targetSdk 37；JVM 工具保持可编译 | verifyLibrarySdk、assembleLibraries、App Debug 构建 |
| SDK37-REGRESSION | 所有库已有 JVM 回归与新安全区用例无失败 | testLibraries；Gradle up-to-date 结果按未变输入复用，不称全部重新运行 |
| SDK37-INSETS | 标题栏/刘海按最大值、重复分发不累加、键盘收起恢复基线、顶部固定高度恢复 | SystemBarInsetsTest 四项 Robolectric API 35 回归 |
| SDK37-POPUP | 全屏 Auto 保留桌面标题栏，显式 EdgeToEdge 由宿主管理，原安全区/键盘策略不退化 | PopupInsetCalculatorTest 六项纯 JVM 回归 |
| SDK37-STATIC | 中文注释、资源化、架构与构建门禁；现有缺口与新增问题区分 | Android 工作流严格聚合、完整文件扫描及改动声明人工审查 |
| SDK37-RUNTIME | API 21/23/26、35/36/37，手势/三键、刘海、键盘、深浅色、横屏/分屏/桌面；全屏进入/退出、临时唤栏、权限弹窗/后台返回、重建 | 排除设备操作，全部保留未验证；API 35 沙箱不替代 API 37 实际画面 |
| SDK37-CONSUMER | 发布新库并替换 DropLAN 旧 Maven，重新生成上传产物检查 Play 警告 | 本轮未执行远端发布及外部消费更新，不能宣称 Play 警告消失 |

Base 继续负责普通页面；标题页由 CommonTitleBar 独占顶部安全区；BaseFullScreenActivity 管理自己的 Window 和全屏根安全区，媒体自定义铺满时由前景接管；XPopup 处理自己的 Dialog Window 与前景 Insets。无新业务页面或用户可见文案，沿用 XML/ViewBinding 与现有文案体系。

不推进设备基线；工作区含此前未提交的 Skill 调整，源码工作区指纹单独保留。本轮不自动提交、推送或修改 CI。以下保留历史计划。

---

# 四类库组织与四入口同步（2026-10-30）

按用户要求同步 .agents、AGENTS.md、当前文档与 Demo。选择直接受影响的目录、导航和接入详情；库引擎及基础库实现未改，本轮不重复执行其全部业务测试。目录迁移阶段已运行全部库构建与单元测试，结果单独记录，不能与本轮目录策略测试混计。

| ID | 关联与预期 | 方法 |
| --- | --- | --- |
| ORG-AGENT | 分类规则、项目档案、工作流、Skill 引用无冲突，生成参数不覆盖现有工程 | Agent 结构检查、结构及工作流脚本测试 |
| ORG-LAYOUT | 19 个模块映射一致，category / directoryGroup / path 对齐，core 依赖边界仍有效 | test_core_layout、test_verify_demo_catalog |
| ORG-DIRECTORY | 架构五套体系、功能九库、三方 Google 互斥；路由子模块、快捷区及搜索仍正确 | DirectoryPolicyTest 六项 JVM 测试 |
| ORG-INTEGRATION | 接入详情显示实际分类和源码路径，Gradle 依赖、路由及发布坐标保持兼容 | App Debug 构建、源码审查、APK 路由检查 |
| ORG-I18N | 新导航、标题、统计及源码位置默认中文、zh-rCN、en 键与占位符一致 | 严格聚合国际化与 UI 检查、资源编译 |
| ORG-ADAPT | 沿用 Base 的系统栏、IME 唯一 owner；子页独立状态，旧分类参数回退可读 | 源码与 XML 审查；真实交互未执行 |

本轮按 executionPolicy 排除所有 adb、设备安装、截图及真实账号、购买和网络动作；不创建或修改 CI。未验证小屏/横屏/平板/分屏、RTL、大字体、旋转及进程重建的实际视觉与交互，不推进设备或全功能基线。旧三入口设备结果保留为历史。

---

# Google 单库原生支付页面（2026-10-30）

本轮按用户要求把引擎、页面与状态统一到 core_google，不新增 UI 模块，不改基础库实现。现有 executionPolicy 排除 adb/设备操作；历史 Pixel 8 授权不用于本轮支付验证。无真实付费、兑换、账号及远端 CI 操作。

| ID | 关联与选择原因 | 方法及预期 |
| --- | --- | --- |
| GPAY-QUOTE | core_google 新页面策略 | JVM：精确基础方案匹配、保留多报价、缺失报价不可购买、报价变化重新确认、未知/待付款不授予 Pro、快照保留核对时间 |
| GPAY-PAGE | 新 Manifest、BaseVMActivity、XML、XPopup | Robolectric API 35：无配置完整页膨胀、BottomSheet 膨胀、兑换说明切换、缺失结果为未知 |
| GPAY-ENGINE | 引擎快照发布及缓存边界变更 | 运行已有计费/评分测试；缓存绑定账号与商品集合，退出清空状态，历史缓存失效后重查 |
| GPAY-DEMO | GoogleActivity 新调用入口及原恢复状态 | feature_demo_google JVM、App Debug 与 AndroidTest APK 构建；不执行设备端测试 |
| GPAY-API | 公共 Contract、StateFlow、Base/XPopup 依赖 | Release AAR 本地发布、POM 检查、published-consumer 编译调用两种入口及 StateFlow |
| GPAY-I18N | 新增所有原生文案、14 个语言区域 | core_google 严格资源校验、宿主聚合严格校验；翻译不视为母语/法律通过 |
| GPAY-ADAPT | 新布局及独立透明承载窗口 | 源码检查：完整页 Base、底部 XPopup 唯一 Insets owner，弹层依实际根窗口大小；无设备视觉结论 |
| GPAY-CATALOG | 原模块数和路由不应改变 | 最终 APK 门禁：19 个正式模块、18 个能力入口 |

执行命令及结果记录在 TEST_REPORT.md 和 evidence/2026-10-30-google-billing。仅覆盖直接变更及消费者，未重跑无关 NAS/USB/文档业务。不推进全功能基线。

未执行：真实 Play 购买/订阅替换/退款/待付款/兑换，API 26/37 运行，日夜/RTL/TalkBack/200% 大字体/横屏/多窗口/系统强杀原生视觉与交互，Release R8 安装。HTML 几何检查独立于原生验收。以下为历史计划。

---

# 三入口信息架构重整（2026-10-27）

| ID | 范围与预期 | 验证方法 |
| --- | --- | --- |
| NAV-DIRECTORY | 10 个功能库含 Google/统一文档；基础与功能不重叠；8 个基础模块组织成 5 套体系；路由子模块可搜索 | DirectoryPolicyTest JVM |
| NAV-SHORTCUT | 常用优先、最近补充、去重并排除已移除及跨页路由 | DirectoryPolicyTest JVM |
| NAV-PAGES | 三个顶层独立子页面，查询/分类不因切页清空；工作区文件与历史分开 | App/AndroidTest APK 构建，Pixel 8 定向冒烟 |
| NAV-INTEGRATION | 独立接入详情、路由子模块切换、正确 runtime/KSP/plugin 指引 | 静态检查与 Pixel 8 页面抽查 |
| NAV-WORKSPACE | 独立文件/历史适配器、图片缩略图、最多 20 项选择与兼容工具流转 | 公共层 JVM、文档模型 JVM、静态检查；真实导入分享不执行 |
| NAV-CATALOG | 原 18 库路由与 5 组初始化器保留 | 最终 APK 目录门禁 |

复用 BaseVMFragment、BaseVMTitleActivity、BaseViewModel、BaseRecyclerViewAdapter、XPopup、ImageLoaderUtil；不改基础库实现。使用架构/UI/国际化/构建/功能测试 Skills。沿用用户本会话明确的 Pixel 8 部署授权，仅覆盖安装和本地导航冒烟，不进行购买、真实服务器访问、分享、文件删除或清数据。

API 26/37、平板、多窗口、全语言视觉、系统强杀恢复、Release/R8 与所有业务闭环未纳入本轮设备验收。不创建或调整 CI；完成验证后按用户明确要求提交并推送。以下计划为历史。

---

# Pixel 8 图标包部署（2026-10-27）

用户明确要求运行到 Pixel 8，本轮覆盖默认设备排除，仅对该设备覆盖安装最新 Debug APK、冷启动、首页截图及当前进程崩溃日志抽查。不清数据、不卸载、不操作账户和外部服务。图标已本地构建及资源检查；Launcher 实际裁切、单色主题图标及全功能回归不属于此次运行验收。

---

# 当前增量计划：统一记录导出（2026-10-27）

本轮将 PDF 与 Office 合并为 `core_document`，共 19 个模块、18 个能力入口。使用当前 Android 17 / API 37 工具链；下文早期工具链和模块数仅为历史记录。

| ID | 范围与预期 | 方法 |
| --- | --- | --- |
| RECORD-CONTENT | 同一记录的字段、备注、明细、附件进入三格式；数字与文本保持类型 | 库 JVM、Office XML 检查；PDF 设备用例仅编译 |
| RECORD-TEMPLATE | 区块排序/隐藏、列选择、样式、模板版本与水印交换；拒绝非法输入及路径 | RecordTemplateTest JVM |
| RECORD-PROFILES | 公司、个人及多人签署共享布局，快照保存原资料和图片 | JVM 快照与 Office 内容检查；真实图片设备用例仅编译 |
| RECORD-ATOMIC | 整批成功发布，失败/取消回滚，不覆盖历史文件 | RecordExporterTest JVM |
| RECORD-HOST | Base 页面、模板管理、资料编辑、图片选择与 PDF 首页预览 | document/common JVM、App 构建、严格资源/架构/源码检查 |
| RECORD-PUBLISH | 合并后 AAR 及新增模型依赖可由独立消费者接入 | 本地 Maven 发布、消费者 compileDebugKotlin |
| RECORD-CATALOG | 合并旧入口，保留图片 PDF 二级路由与 SPI | 最终 APK 目录校验 |

排除：adb/真机/模拟器、真实分享、Word/Excel/WPS/LibreOffice 人工打开与打印、API 26/37 运行期、日夜/大字体/旋转/进程死亡端到端、Release R8。设备用例构建不计为执行通过；不创建 CI，不推进未执行项基线。基础库源码保持不变。

---

# 历史测试计划：Demo 业务与接入优化

日期：2026-10-26，Asia/Singapore。基于 be55dc3 的增量工作区；19 个库模块不变，基础库源码不动。用户明确不做真机测试。

| ID | 变更与依赖 | 本轮验证及预期 |
| --- | --- | --- |
| DEMO-ERROR | 公共 DemoViewModel / DemoErrors，影响全部 Demo | 7 项 JVM：输入、权限、缺文件、超时、证书、包装网络异常、循环 cause；提示不引用底层 message |
| DEMO-BILLING-RESUME | Google Activity → PurchaseStateRecovery → 现有 BillingManager | 6 项 JVM：未配置不连接；错过回调后主动恢复；旧请求不覆盖新结果；重新配置清空旧结果；失败与超时可重试 |
| DEMO-TASK-HISTORY | Transfer 页面 → 数据库任务流与本地选择记录 | 5 项 JVM：恢复选择、隔离宿主其他任务、兼容旧本地/新远端连接、删除记录回退、相似前缀拒绝 |
| DEMO-PAIRING | Drop 页面单项审批及接收页编号展示 | Node 5 项；批准/拒绝、下载流程及编号展示/不展示 ticket；人工设备配对排除 |
| DEMO-UI-BUILD | Upload 协议选择与参数校验、Transfer 远端目标/任务列表、五种图片路径、格式化其他 Demo | App/AndroidTest APK 构建，资源/基础样式/注册关系和 UI 静态检查；不把构建称作视觉验收 |
| DEMO-CATALOG | lib_operations 产物事实纠正，格式化后的路由类识别 | Python 8 项策略测试；构建前 artifact 分类 15 AAR / 4 JVM；APK 19 模块、18 入口、5 组 SPI |
| DEMO-PUBLISH | 发布消费者扩展到全部 10 个功能库公开入口 | 本地发布全部库后编译独立消费工程；不通过 project() 或直接补第三方 SDK 依赖掩盖公开边界 |
| DEMO-CI | CI 授权边界与本地验证 | 撤回本次未经授权新增的工作流；检查无残留触发配置，本地验证入口保留 |

环境：Gradle 8.13、AGP 8.13.2、Kotlin 2.1.21、JDK 17、compile/target SDK 36、Demo min SDK 26、XML/ViewBinding。SDK 路径和机器信息不入库。

本轮测试重点是演示层与新增门禁，底层库实现未变，不重复执行其全部 JVM 用例。2026-10-23 的基础与功能库证据为历史通过未复测。本轮不创建远端 CI；全库 testLibraries 未在本轮执行。

排除：设备安装/adb 操作、深浅主题与字体缩放、旋转/进程死亡端到端恢复、Insets 与键盘实测、真实 OAuth/Firebase/Play 交易、SMB/WebDAV/SFTP/FTP 服务、局域网浏览器实传、Native 格式/ABI/16KB 设备验收、生产签名发布。

新增纯 JVM 的恢复与选择用例不能冒充 Android 系统进程重建测试。远程连接只在用户点击测试或确认任务后发起；密码输入不保存 View 状态。Transfer 底层加密保存密码供后台任务，Upload Demo 不落盘凭据。

证据留在 evidence/2026-10-26-demo-optimization，临时日志在 .ai-work。没有可靠源码工作区指纹，不推进 TEST_BASELINE.json。

## 开发者工作台增量（2026-10-26）

| ID | 实现与依赖 | 验证 |
| --- | --- | --- |
| WORKBENCH-SHELL | 四入口、分类搜索、收藏与最近使用 | App/AndroidTest APK 构建与目录门禁；视觉未执行 |
| WORKBENCH-ASSETS | 私有文件副本、ID 流转、产物关联与另存 | WorkspacePolicy JVM 7 项；SQLite SQL 结构检查；Android 数据库及 SAF 未执行 |
| WORKBENCH-TABLE | 单元格与行列编辑、SavedStateHandle | DocumentTable JVM 5 项；实际恢复未执行 |
| WORKBENCH-PAGES | PDF 排序缩略图、元数据字段、归档多产物 | App 构建；设备交互未执行 |
| WORKBENCH-CATALOG | 多行目录与带构造参数的 VM 识别 | 目录策略增至 10 项，保留 APK SPI/排除检查 |

本轮受公共宿主层影响，执行 common/document/files/google JVM；不重跑 core 全库及本地发布，因为未改底层库产物。保留此前本地发布和消费者编译为历史证据。工作台本轮证据使用 evidence/2026-10-26-workbench，不推进有效基线。

## Android 17 / API 37 配置回归

- A17-BUILD：AGP 9.1.1 / Gradle 9.3.1 / Kotlin 2.2.10 / KSP 2.2.10-2.0.2，App Debug 与 AndroidTest APK 构建、相关 JVM 测试。
- A17-SKILL：SDK 与工具链门禁测试、临时目录脚手架生成与不支持版本拒绝、Agent 结构、工作流静态检查。
- A17-LAN（设备未执行）：共享/上传/远端传输权限允许、拒绝、永久拒绝、撤销及 Activity 重建；公网和本地文件不依赖 LAN 权限；任务恢复使用原任务目标。
- A17-UI（设备未执行）：API 37 手机、sw>=600dp 平板/折叠屏、横竖屏、多窗口、键盘、Insets、字体缩放及状态恢复，另保留 API 26 回归。
- A17-RELEASE（未执行）：release/R8、native 16KB、已发布 AAR/JAR 消费者回归。
- 用户长期排除真机验证；本轮同样不运行模拟器或真实外部事务。构建与静态结果不推进设备功能基线。

## 注释与缺译收尾（2026-10-26）

- COMMENT-CLOSURE：按原审计的 241 项逐条补充职责、参数含义和异步/权限/文件边界；33 个 feature Kotlin 文件仅增加 KDoc。对本轮修改前快照比对非注释 token，避免覆盖既有工作区实现。
- I18N-CLOSURE：feature_app 的 values-en 与 values-zh-rCN 各补齐 81 项；核对默认资源的 key、占位符及换行一致性，执行全宿主严格缺译检查。
- SOURCE-ENUM：修正 Kotlin enum class 的名称解析，测试有/无中文 KDoc 的枚举声明，不增加规则豁免。
- 构建：App assembleDebug 同时验证所有被宿主使用的 feature；执行 common/document/files/google 已有 30 项 JVM 用例。未改 core 运行逻辑，不重复全库测试或发布。
- UI 静态复核：列表条目与按钮为 wrap_content、正文自然换行，保留 Base、MVVM 和唯一 Insets owner；没有改布局。英文长文案在小屏、横屏、大字体、RTL 的实际显示，以及真实外部事务仍按用户要求排除设备验证。
- 当前构建环境沿用上节 Android 17 工具链，不能将文首历史 SDK 36 环境当作本轮环境；测试结果以最新 TEST_REPORT 为准。

## 稳定性与业务英文覆盖（2026-10-26）

- STABLE-FINALIZE：历史持久化普通失败需要显示独立提示，始终解除 busy；正常完成、磁盘错误、错误提示回调异常、任务取消、取消叠加磁盘故障及显式取消由 6 项 JVM 用例覆盖。产物和原操作结果不因历史失败被替换。
- STABLE-SELECTION：最多 20 项、禁止重复，任何记录/文件缺失或类型不符时拒绝整批；清空旧输入，成功后才记录已接收状态。5 项 JVM 用例覆盖保序、缺失后重试、文件删除、类型混入、空/超量/重复。
- I18N-BUSINESS：六个 feature_demo 模块新增 values-en，检查所有字符串及 string-array；默认中文继续作为中文回退。目标档案强制宿主存在 en，避免整个语言目录缺失被漏检。协议枚举、模块名、用户输入和真实服务器返回不机械翻译。
- RECEIVER-I18N：接收网页按浏览器 zh 选择中文，其余使用英文；7 项 Node 用例覆盖原协议流程、英文错误与未知语言回退；仍不执行真实网络传输。
- STABLE-BUILD：Debug App、common/document/files/google JVM、App Release 签名门禁、本地库发布及不使用 project() 的消费者 compileDebugKotlin。正式签名缺失不得修改门禁或以 Debug 签名冒充正式构建。
- 范围排除：基础库源码、设备/视觉、真实购买和外部服务；R8、原生 ABI/16KB 的设备结论不能由库 Release 编译代替。测试基线不推进未执行项。


## 2026-10-27 NAS / USB 轻量库迁入

- NAS-UNIT：core_nas 原有协议验证、相对路径及 MockWebServer 用例，本地 JVM/Robolectric；不访问真实 NAS。
- USB-UNIT：core_usb 原有 SAF 提供方测试，使用本地 Robolectric 夹具；不操作真实盘。
- STORAGE-LAB：宿主隔离读写测试的文件归属、冲突、内容不一致、取消、清理错误、内存边界与下载超限清理。
- WORKSPACE-STORAGE：NAS/USB 路由、工作区输入选择及上传库退役协议提示，执行受影响宿主与 lib_upload 单元测试。
- STORAGE-INTEGRATION：20 库本地发布、仅 Maven 坐标消费者编译、App Debug 构建及 APK 19 页面/路由校验。
- STATIC-STORAGE：Agent 结构、九个宿主模块严格 i18n/UI/架构检查与变更源码中文注释审计。
- 排除：按用户要求不执行 adb、真机、模拟器、外部服务器或真实 USB 测试。视觉、多窗口、字体放大、授权恢复、拔盘及 Android 17 权限运行期检查未执行。
- 旧 lib_transfer 的持久队列、同步、历史数据库不迁移；不运行已移除库测试。测试不能代表后台传输或所有 NAS 固件通过。


## 2026-10-27 Google 评分功能适配

- GOOGLE-RATE-POLICY：使用时长、关键操作门槛、30 天冷却、时间回拨、零时间戳、关闭偏好及配置合法性，执行纯 JVM 测试。
- GOOGLE-RATE-FLOW：本地 Robolectric + 官方 FakeReviewManager，检查事件去重、有界存储、失败节流、无资格不创建客户端、前后台切换、请求前取消和流程中取消防重入。
- GOOGLE-RATE-HOST：复用现有 Base/ViewModel/Utils，增加评分条件诊断、完成事件模拟、开关、商店与独立反馈入口；回归 Google 宿主现有购买恢复测试。
- GOOGLE-RATE-PUBLISH：发布受影响 core_google，独立 Maven 消费者编译评分状态公开类型；App Debug、APK 路由和新增 Review SDK 类型检查。
- 原 SiteReport / PressIPTC 仓库只读，保留来源摘要；不迁入报告 ID 门槛、五星预筛选、品牌或邮件地址。
- 按用户要求不执行 adb、真机或模拟器；不提交真实评分或发送真实邮件。字体缩放、系统栏、Play 实际展示及分发资格保留设备验收项。


## 2026-10-27 全库可靠性优化

- LIB-RELIABILITY：testLibraries，执行所有正式库已配置的本地 JVM/编译测试；新增订阅账号/永久权益/未知状态、HTTP 非重放/实际取消、USB 失败清理、NAS 中断、分享关闭、解压预算、中间 Bitmap 预算、PDF 溢出、Office 替换/中断、EXIF 事务与操作契约用例。
- HOST-RELIABILITY：common/files/document/google 的 JVM 测试，包含错误分类和现有流程；App Debug 构建、19 页面 APK 目录检查。
- PUBLISH-RELIABILITY：20 个库本地发布，独立 Maven 消费者 compileDebugKotlin，不用 project 依赖掩盖公开 API/传递依赖问题。
- STATIC-RELIABILITY：Agent 结构、九个宿主严格 UI/i18n/build/architecture；宿主全文源码审计和功能库修改声明人工复核；基础库源码差异核对。
- 回环 HTTP、Robolectric SAF、FakeReviewManager 和图片测试不代表真实服务器、USB 设备、购买或 UI 展示通过；按用户要求不执行 adb、真机、模拟器。
- App 正式签名/R8、native ABI/16KB、阅读器视觉和 Android 17 运行期行为未验证；不推进这些用例基线。


## 2026-10-27 Pixel 8 定向运行

用户明确要求运行到 px8，本任务覆盖历史设备排除偏好。PX8-DEPLOY：Debug 构建、覆盖安装、冷启动；PX8-PDF-SMOKE：首页进入 PDF，内置示例图片生成并预览。仅操作 Pixel 8，不清数据，不做登录购买、真实 NAS/USB 或外部分享；Android 16 结果不能代表 Android 17 验收。


## 2026-10-27 UI 与色彩统一

- UI-THEME：语义色深浅主题、主次按钮、输入容器和结果卡片，严格资源/i18n/构建检查，12 组文本对比度。
- UI-SOURCE：任务前快照对比，42 个 app/feature Kotlin/XML 文件审计，人工复核 Base 复用、中文 KDoc 与 Insets owner。
- UI-BUILD：App Debug、公共层现有 27 个 JVM 用例、APK 目录路由校验；仅资源主题 bool 收尾后重跑 App 构建。
- UI-PX8：延续用户明确真机授权，仅 Pixel 8；首页深浅、横屏工具列表、130% 字体、PDF 键盘与示例生成/预览、Google/NAS 表单。无真实交易/服务器/USB/分享。
- 完成后恢复主题/字体/旋转偏好。API 37、平板、多窗口、三键导航、200% 字体、RTL/英文视觉、全 19 个业务闭环及 Release 不纳入已验收范围。


## 2026-11-02 LocationKit 迁入增量验证

- LOC-MIGRATE：两个独立功能库源码、包名、原数据库、来源提交及 Gradle 映射完整；不带原 Base/App/二次 AAR。
- LOC-SESSION：超时默认位置失败、停止后无回调、单次释放、替换旧请求、无权限失败；Robolectric。
- LOC-GEODB：真实预置库可复制/重开/查询，无覆盖不合成地址；SQLite quick_check。
- LOC-HOST：两项功能目录、独立路由、接入说明、原分组不回流；App 构建、目录/Workspace JVM 回归及 APK 检查。
- LOC-STATIC：受影响源码中文注释、严格 UI/i18n、模块清单、Agent 结构与构建门禁。
- LOC-DEVICE：真实 GPS/网络/近似权限、传感器、前台服务、撤权及 API 26/37 与视觉；按 executionPolicy 排除设备命令，本轮未执行。


## 2026-11-25 core_guide 增量验证

- GUIDE-SESSION / GUIDE-GEOMETRY：生命周期、替换重入、返回、等待超时、目标消失、文字/颜色/点击/动画及小容器滚动；API 26/35 Robolectric + JVM。
- GUIDE-HOST / GUIDE-CATALOG：目录、模块计数、路由与 APK 集成回归。
- GUIDE-BUILD / GUIDE-PUBLISH / GUIDE-CONSUMER：AAR、工作台 APK、lint、本地 Maven 和独立消费验证。
- GUIDE-SOURCE / GUIDE-I18N-NEW / GUIDE-AGENT：注释、资源、EN/简中和 Agent 配置；完整国际化既有缺口另列。
- GUIDE-DEVICE / GUIDE-VISUAL：API 26/35/36/37、全屏、IME、刘海、导航、RTL、大字体、宽窗口和读屏按项目策略排除，未执行。


## 2026-11-25 core_guide V3 页面及浮层重做

- 演示页与浮层一起重做；42 项库测试、lint、Debug APK、Release AAR、本地发布及独立消费者编译通过。
- 用户明确授权 OPPO 测试，已在 PCAM00 / API 30 操作分步、长文、样式、全屏恢复、关闭动画及 Dialog；API 35/37 真机、完整设备矩阵及用户最终视觉认可仍未验证。
- 当前记录与截图见 [V3 验证记录](core-guide-v3-2026-11-25.md)。历史未执行设备的表述仅适用于原轮次；本轮未提交或远端发布，不推进全工程基线。

## 2026-11-25 日志页引导增量

选择日志库状态策略单测、源码/国际化、lint、发布链和 LensDock 远程消费打包验证；既有日志采集引擎与业务埋点不改动。设备只记录实际完成部分，未完成的读屏、横屏/字体缩放、API 35/37、完整采集分享保留待测，不推进全设备基线。结果见 [日志引导记录](log-report-guide-2026-11-25.md)。
