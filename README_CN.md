# Lepusa

[English](README.md)

Lepusa 是面向 MoonBit 的独立桌面应用框架，构建在系统 WebView 之上，应用编写方式贴近 Rabbita。项目吸收了 Tauri 与 Lepus 的工程思路，但所有核心契约均由 MoonBit 维护，应用作者不必引入额外的桌面壳层依赖。

入门文档如下：

| 文档 | 内容说明 |
| --- | --- |
| [产品契约](docs/PRODUCT_CONTRACT.md) | 组件定位、职责边界、能力矩阵与验证命令 |
| [文档导航](docs/README.md) | 仓库阅读顺序、目录映射与测试建议 |
| [架构选型调研](docs/DESKTOP_FRAMEWORK_RESEARCH.md) | 桌面框架选型依据 |
| [架构设计](docs/ARCHITECTURE.md) | 运行时、桥接、清单、边车服务与打包分层 |
| [路线图](docs/ROADMAP.md) | 已落地阶段与后续平台演进计划 |

## 整体形态

```text
MoonBit app code
  -> Rabbita-style Lepusa app syntax
  -> typed command + event IPC
  -> capability-scoped platform plugins
  -> system WebView runtime
  -> platform bundles for macOS, Windows, and Linux
```

当前仓库已经覆盖了公开的 MoonBit 桌面应用基础层。根包定义了接近 Rabbita 风格的 `cell_with_emit` 和 `new(cell)` 应用构建入口，内置窗口配置 `WindowConfig`、资源来源 `Source`、插件声明 `Plugin`、能力授权 `Capability`，以及面向强类型 IPC 的请求响应契约。项目清单 `ProjectManifest` 通过校验后，可直接下沉为 `LaunchPlan`、`RuntimePlan`、`BundlePlan`，供原生运行时和打包工具直接消费。

配套子包按职责拆分，避免应用层直接接触平台胶水。`@lepusa/ui` 封装了轻量 HTML 构造器与 `UiProgram` 状态流，`@lepusa/project` 负责读取独立 `lepusa.json` 清单并展开官方插件路由。需要快速生成工程或插件骨架时，外部工具可以直接调用 `@lepusa/scaffold`。面向官方桌面能力，`@lepusa/desktop` 同步维护插件声明、能力授权清单与运行时处理器，减少手工对齐出错的概率。

在运行时与分发一侧，`@lepusa/runtime` 产出宿主与会话快照，让各平台后端无需重新解析应用配置。`NativeRuntime` 汇总了后端引导、自定义资源协议响应以及 IPC 分发流程。`NativeOperationExecutor` 则划定了启动、生命周期和桥接排空的统一边界。打包层由 `@lepusa/bundle` 负责，直接从 `BundlePlan` 落盘各平台产物，不依赖 CLI 内部状态。

## 快速上手

典型的应用入口代码相当精简：

```moonbit nocheck
///|
fn main {
  let (emit, cell) = @lepusa.cell_with_emit(model=init_model(), update~, view=(
    emit,
    model,
  ) => render_app(emit, model))
  let app = @lepusa.new(cell)
    .with_startup(load_initial_state(emit))
    .on_shutdown(persist_state(emit))
    .window(title="Hello Lepusa", width=1000, height=720)
  match app.launch_plan() {
    Ok(plan) => boot_native_runtime(plan)
    Err(problems) => fail_fast(problems)
  }
}
```

如果偏好纯 MoonBit 编写界面，可以引入可选包 `@lepusa/ui`，其返回类型仍是根包的 `@lepusa.Html`：

```moonbit nocheck
///|
fn render_app(emit, model) {
  @ui.main_([
    @ui.h1([@ui.text("Counter")]),
    @ui.p([@ui.text("Count: \{model.count}")], attrs=[@ui.class_name("metric")]),
    @ui.p([@ui.text("Starting")], attrs=[@ui.id("status")]),
    @ui.button("Increment", attrs=[@ui.on_click("counter.increment")]),
    @ui.text_listener("ready", "#status"),
  ])
}
```

对于原生运行时和打包流水线，应用模型可以直接转换为目标无关的计划对象：

```moonbit nocheck
///|
let runtime = app.runtime_plan(config=@lepusa.RuntimeConfig::system_webview())

///|
let bundle = @lepusa.BundleConfig::new(
  @lepusa.AppMetadata::new(
    identifier="dev.example.app",
    product_name="Example App",
    version="0.1.0",
  ),
)
```

启用官方桌面插件套件时，通过 `@lepusa/desktop.DesktopProject` 可以从同一份配置派生运行时宿主和打包计划：

```moonbit nocheck
///|
let project = @desktop.DesktopProject::new(metadata, root)
  .window(title="Desk", source=@lepusa.Source::html("<main></main>"))
  .with_sync_plugins()

///|
let host = project.runtime_host().unwrap()

///|
let bundle = project.bundle_plan(target=@lepusa.MacOS).unwrap()
```

使用独立配置文件的应用则直接调用 `@lepusa/project` 加载 `lepusa.json`：

```moonbit nocheck
///|
match @project.ProjectConfig::load("lepusa.json") {
  Ok(project) =>
    project.manifest().runtime_plan(project.root())
  Err(problems) =>
    fail_fast(problems)
}
```

## 目录结构与官方插件

仓库按核心契约、运行时、插件和 CLI 组织：

| 路径 | 职责说明 |
| --- | --- |
| 根包 `vectie/lepusa` | 应用原语、窗口与资源定义、IPC 契约、能力策略、发布就绪检查 |
| `ui/` | 可选 MoonBit 视图辅助函数与 `UiProgram` |
| `project/` | `lepusa.json` 解析、官方插件展开与清单校验 |
| `desktop/` | 应用侧官方桌面插件组合入口 |
| `plugins/*` | 23 个官方平台插件契约（含 `app`、`auto_launch`、`browser_host`、`catalog`、`clipboard`、`deep_link`、`dialog`、`file_dialog`、`fs`、`localhost`、`log`、`menu`、`notification`、`opener`、`process`、`service_discovery`、`shell`、`single_instance`、`store`、`tray`、`updater`、`window`、`window_state`） |
| `runtime/` | 后端无关会话、桥接调度、`bundled` 打包运行时，以及 `macos`、`windows`、`linux` 后端 |
| `bundle/` | 各平台打包落盘、签名检查、分发清单与安装冒烟脚本生成 |
| `scaffold/` | 应用与插件骨架代码生成 |
| `deployment/` | 部署事务与执行器抽象 |
| `frontend/` | 前端桥接绑定辅助 |
| `cmd/main`、`cmd/runtime` | 开发诊断、打包构建与打包运行时原生 CLI |

## 原生 CLI 常用命令

仓库自带两组原生 CLI 入口：`cmd/main` 面向开发诊断、脚手架与打包，`cmd/runtime` 则读取打包产物里的 `lepusa/runtime.json` 并驱动目标平台运行时。

```bash
moon run cmd/main --target native -- doctor macos
moon run cmd/main --target native -- plan --project examples/static/lepusa.json
moon run cmd/main --target native -- manifest --project examples/static/lepusa.json
moon run cmd/main --target native -- verify linux --project examples/static/lepusa.json
moon run cmd/main --target native -- run macos --launch --project examples/static/lepusa.json
moon run cmd/main --target native -- init _build/lepusa-app
moon run cmd/main --target native -- plugin new file-dialog _build/lepusa-plugin-file-dialog
moon run cmd/main --target native -- bundle-plan macos --json
moon run cmd/main --target native -- bundle-write linux _build/lepusa-bundle --project examples/static/lepusa.json
moon run cmd/main --target native -- publish-plan linux --project examples/static/lepusa.json
moon run cmd/runtime --target native -- run --manifest _build/lepusa-bundle/lepusa-app/lepusa/runtime.json
```

常用子命令按阶段分工明确。诊断阶段使用 `doctor` 检查跨平台计划、宿主机 WebView 依赖（macOS WKWebView、Windows WebView2、Linux WebKitGTK）以及签名条件，加上 `--json` 输出结构化健康报告，加上 `--strict` 则作为 CI 门禁。规划阶段可通过 `plan`、`manifest`、`native-plan`、`launch-session` 导出解析后的加载地址和启动会话。

开发与运行阶段支持 `run`、`verify`、`dev`，对网关型应用还会依据 `Source::localhost(...)` 自动托管本地 HTTP 边车服务并在进程退出时负责清理。针对协议与桥接调试，`asset`、`lifecycle`、`bridge-*`、`invoke` 允许在不弹窗的情况下测试 `lepusa://` 资源解析和同步或异步命令分发。发布阶段则由 `bundle-plan`、`bundle-write`、`bundle-inspect`、`bundle-release-*`、`bundle-package-*`、`bundle-install-smoke-*`、`publish-plan` 串联，覆盖从文件落盘、分发清单检查到安装后冒烟脚本的完整链路。

## 平台运行时与打包支持

macOS 后端基于 WKWebView，在文档启动阶段注入 `window.lepusa` 桥接脚本，借助 `WKURLSchemeHandler` 处理 `lepusa://` 资源请求，支持多窗口、菜单与托盘点击分发、原生文件选择及下载保存。打包脚本支持生成带 `Applications` 快捷方式的磁盘镜像，配置 Developer ID 与公证凭据后可自动完成签名和装订。

Linux 后端基于 WebKitGTK，通过 URI 协议回调将 `lepusa://` 资源交回 MoonBit 解析，同步与异步桥接调度、动态窗口操作以及边车进程生命周期清理均走统一运行时契约。

Windows 后端基于 WebView2 COM 事件循环，在 `WebView2Loader.dll` 与系统 WebView2 Runtime 就绪时支持资源请求回调映射和动态窗口控制。打包流程默认产出原生 C 启动器源码与 `installer.nsi` 安装脚本，方便下游安装器直接集成。

## 验证与测试

日常开发或提交前可运行以下检查：

```bash
moon check
moon test
moon test --target native
```

## 职责边界

Lepusa 只负责通用桌面框架层，涵盖原生窗口与系统 WebView 运行时、前端到 MoonBit 的强类型桥接、能力权限校验、官方平台插件契约以及开发构建 CLI。

具体消费方产品（例如 Moondesk、MoonGate、MoonRobo）独立拥有业务行为、领域路由、数据模型、后台服务和界面工作流，不侵入 Lepusa 核心包。
