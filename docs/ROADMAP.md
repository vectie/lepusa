# Lepusa Roadmap

## Milestone 0: Standalone Foundation

- Publish `lepusa` as the public framework name.
- Own public concrete API types in `lepusa` or non-internal `lepusa/*`
  packages.
- Own `LaunchPlan`, `RuntimePlan`, and `BundlePlan` as the first native backend
  boundaries.
- Own `ProjectManifest` as the app-neutral configuration boundary.
- Import useful runtime ideas from existing experiments without making Lepusa a
  wrapper layer over them.
- Keep product-specific requirements out of core packages.

## Milestone 1: Rabbita-Style Desktop App

- Add `cell_with_emit`, `new`, `with_startup`, `window`, validation, and
  `launch_plan` APIs with syntax close to Rabbita.
- Add `@lepusa/ui` HTML node and attribute helpers plus `UiProgram`
  model/update/view state flow for compact MoonBit-authored desktop views.
- Add `@lepusa/desktop.DesktopKit` as the official desktop API kit that keeps
  plugin declarations, capability grants, catalog registries, and runtime hosts
  aligned for app authors, and add `DesktopProject` as the concise app-level
  boundary for deriving runtime hosts and bundle plans from the same desktop
  configuration.
- Lower source-less `App` windows into generated Rabbita-style HTML from the
  root `Cell`.
- Add native `run` once the first runtime backend is wired: macOS now has an
  explicit `lepusa run macos --launch` path.
- Run a desktop counter app authored in MoonBit model/update/view style:
  `UiProgram` now provides the framework boundary. The remaining proof is a
  native-window smoke test around a packaged counter.
- Support direct `WindowConfig::new(..., source=...)` hosting for non-Rabbita
  assets.
- Add a smoke test that proves the WebView is nonblank: `lepusa verify` now
  checks resolvable initial WebView assets for nonblank content. A real
  native-window screenshot smoke remains future platform validation.

## Milestone 2: Native Runtime

- Build the `@lepusa/runtime` host/session boundary over `RuntimePlan`.
- Implement pure custom-protocol asset resolution for bridge, inline, Rabbita,
  and local assets: typed and JSON protocol-handler envelopes exist.
- Provide the native hook JSON codec from generated bridge requests to
  capability-checked `CommandRegistry` dispatch.
- Support async command registry dispatch for native plugin handlers.
- Define per-window WebView boot specs for platform backends.
- Ship a portable runtime launch manifest for WebViews, bridge hooks, protocol
  mappings, command routes, and capability grants.
- Lower `Cmd` startup trees into backend-executable runtime actions.
- Wire runtime lifecycle hooks for startup, shutdown, and window close events:
  initial generic and native runner lowering exists, and source plus packaged
  prepared run plans now embed startup frontend event scripts into the matching
  WebView initialization script.
- Share `@lepusa/runtime` native backend lowering over portable runtime
  operations.
- Expose `RuntimeServicePlan` as the service-specific runtime handoff for
  localhost sidecars, start order, validation, supervisor requirements, and a
  shared start/readiness/shutdown supervisor handoff with native execution
  reports, backend executor hooks, and macOS/Linux/Windows native
  process/readiness execution. Open-window launch paths now execute service
  startup before WebView creation, run `app-will-exit` lifecycle operations
  after the window loop, and execute service shutdown after that lifecycle step.
  Native service hooks now terminate replaced tracked services and install
  runner-exit/interruption cleanup on macOS, Linux, and Windows. macOS and
  Linux native window-close paths also terminate tracked sidecar services inside
  the platform event loop before the normal shutdown report path runs.
- Expose `NativeRuntime` as the single platform-loop facade for backend
  bootstrap, protocol asset resolution, bridge dispatch, service supervisor
  plans/reports/executors, and lifecycle steps.
- Provide a portable bridge dispatch envelope for source and bundled runtimes:
  response JSON plus the WebView callback script now flow through reusable
  runtime APIs and no-window CLI probes.
- Provide a portable bridge handoff envelope for source and bundled runtimes:
  sync routes carry an immediate callback script, while async routes return a
  deferred task that platform event loops can schedule without re-decoding.
- Ship `@lepusa/runtime/bundled` for packaged `lepusa/runtime.json` parsing,
  asset lookup, lifecycle action selection, and bundled service plans.
- Ship `@lepusa/runtime/macos`, `@lepusa/runtime/windows`, and
  `@lepusa/runtime/linux` backend descriptor packages with host availability
  checks for WKWebView, WebView2, and WebKitGTK.
- Enforce `lepusa verify --strict` as the release gate over the no-write
  verifier: missing concrete handlers, known target launch blockers, and bundle
  release-readiness issues fail CI, while the default verifier stays useful for
  framework contract proofing.
- Implement or port WebView window creation for macOS, Windows, and Linux:
  First macOS WKWebView launch path and document-start bridge injection exist.
  Packaged macOS `lepusa-runtime launch` consumes `lepusa/runtime.json`.
  MoonBit-side macOS bridge message dispatch exists, along with Objective-C
  WKScriptMessageHandler wiring for sync command responses and macOS
  WKURLSchemeHandler wiring for Lepusa assets. macOS run plans now
  expose sync versus async bridge route metadata. Runtime-owned bridge message
  preparation separates native capture from sync/async dispatch and shares hook
  bootstrap plus callback script generation across macOS, Linux, and Windows.
  Source and bundled runtime bridge tasks now expose route-level sync/async
  scheduling metadata for backend event loops.
  Bundled runtime bridge transport now preserves packaged plugin registry state
  across repeated bridge calls. macOS, Linux, and Windows launchers now grant
  async-capable bridge sessions when the backend advertises packetized
  event-loop drains. Linux has a WebKitGTK source-window loop
  for resolved HTML/file/remote URLs plus sync WebKitGTK script-message bridge
  dispatch and package-owned URI scheme asset resolution for packaged manifests.
  Windows now prepares typed WebView2 boot plans, bridge bootstrap scripts, and
  a Win32/WebView2 COM creation loop for source and packaged manifests when
  `WebView2Loader.dll`, its required factory exports, Ole32 COM support, and a
  discoverable WebView2 Runtime are available, including sync bridge response
  evaluation, dynamic open/close window consumption, packetized navigation, and
  WebView2 custom asset protocol serving through
  `https://<protocol>.localhost/...` WebView2 requests mapped back to the stable
  MoonBit `lepusa://...` resolver
  contract. Source and bundled launch-session JSON can now advertise
  async-capable bridge scheduling for native loops that wire deferred
  completion, including the reusable async
  bridge executor descriptor over
  `NativeRuntime::bridge_async_dispatch_callback`. Source and bundled bridge
  handoffs now expose typed deferred completion envelopes plus FIFO work queues.
  Queue-backed handoff callbacks now give native message handlers a sync entry
  point that captures async work for later drain. Source and bundled bridge
  loop adapters now package the runtime, queue, callback, pending diagnostics,
  and drain operation for platform event loops, with async message-turn results
  that normalize immediate scripts and drained completions. Launch-session JSON
  now advertises that adapter/delivery/drain boundary as a `bridgeLoop`
  contract. Native launch packets now carry the target window label, and source
  plus bundled bridge-loop callback bundles bind queue-backed handoff, async
  drain delivery, and executable drain-script payloads to that launched window
  for platform runners.
  WebView launch contexts now carry the byte packet plus scheduler, executor,
  and bridge-loop contracts into platform runner code. Platform packages now
  declare `NativeLaunchCapability` for WebView creation, sync bridge response
  evaluation, and async bridge drain/evaluate support. Scheduler, launch
  capability, and bridge-loop JSON now expose the concrete async drain strategy
  (`unavailable` or `event-loop`) plus a platform-specific
  `asyncBridgeDrainMessage`, so readiness can distinguish route scheduling from
  the packetized event-loop drain contract. Source and packaged run plans
  now build capability-aware launch sessions for open-window runners before
  they pass the queue-backed handoff callback into native message handlers.
  Source and bundled bridge adapters now expose a structured
  length-prefixed handoff-packet callback with executable-operation JSON, and
  macOS/Linux/Windows C handlers parse that packet so immediate scripts are evaluated
  while deferred async work remains explicit as a typed `drain-bridge-window`
  operation in the same packet.
  Source and bundled bridge callback bundles now expose a first-class
  `drain-bridge-window` executable operation pointing at the packet-drain
  callback, giving platform loops a typed scheduler hook for queued async bridge
  windows. macOS, Linux, and Windows C loops now parse that operation, retain
  the target window, issue `lepusa-drain-v1` requests through the existing
  handoff callback, and evaluate returned `lepusa-ops-v3` drain packets.
  Approved `window.*` dispatches now lower official plugin response payloads
  into `window-control` executable operations, and macOS, Linux, and Windows
  WebView loops now consume the sync window control set for title, size,
  position, fullscreen, show/hide/focus, minimize/maximize/unmaximize, and
  close, plus `navigate-window` operations from approved bridge handoff
  packets.
  Runtime sessions now own a dynamic window lifecycle contract:
  `open_window` resolves a new `WindowConfig` into session assets, services,
  bridge/webview boot data, and an `open-window` operation, while
  `request_window_close` and `close_window` separate close-request hooks from
  final asset/listener cleanup and the `close-window` operation. The official
  `window.open` plugin route now gives source and packaged frontend code the
  same app-facing bridge boundary, lowering approved dispatches into
  `open-window` executable operations, and approved source or packaged
  `window.close` dispatches now emit the matching `close-window` lifecycle
  cleanup operation beside the current native frame close control, and the
  macOS/Linux loops consume that typed close operation from bridge packets.
  Source runtime hosts now retain the updated dynamic-window session for later
  asset resolution, and platform runners pass URL-routed asset resolvers into
  native loops instead of first-window-scoped resolvers.
  Bridge handoff packets now use `lepusa-ops-v3` records that carry the
  dynamic `open-window` URL, title, size, resizable flag, bridge source, native
  hook, asset protocol, and `evaluate-script` payloads needed by native WebView
  handlers. macOS, Linux, and Windows now consume those `open-window` records by
  creating labeled WKWebView/WebKitGTK/WebView2 windows with target-window
  response evaluation and URL-routed asset resolution, and they consume
  packetized `evaluate-script` and `navigate-window` records in the target
  WebView. Source and bundled macOS/Linux/Windows launches now feed additional
  initial WebViews through the same native open-window consumer before entering
  the platform event loop, so static multi-window plans and later dynamic
  windows share one creation boundary. macOS and Linux now track native window
  lifetime across dynamic windows and quit service supervision only after the
  last native window closes.
  `NativeOperationExecutor` now gives platform loops one typed execution report
  boundary for startup, lifecycle, bridge-drain, dynamic window, and desktop
  shell operations,
  and canonical `RunReport` values expose those execution counts for source and
  packaged native plans. Platform packages now expose operation executors for
  their current WebView script-evaluation, window-control, and desktop-shell
  support, with app show/hide/setTheme/exit/restart reported as executed,
  native restart relaunching the current command line before exit, macOS dock
  visibility, native macOS/Linux/Windows app-menu and window-menu bars,
  macOS/Linux/Windows tray operations and menu accelerators, and
  macOS/Linux/Windows menu and tray item click dispatch reported as executed.
  Native loops now execute retained async bridge drain requests through packetized
  `lepusa-drain-v1` callbacks from the platform event loop. macOS, Linux, and
  Windows now route normal bridge handoffs and drain handoffs through one
  native packet-application path and drain bounded follow-up work until the
  queue is empty.
- Support `Source::html`, `Source::local_path`, `Source::packaged`,
  `Source::url`, and `Source::localhost` source modes.
- Validate native link behavior on each supported platform.

## Milestone 3: Typed IPC And Capabilities

- Stabilize `Plugin::command`, `command_sync`, async command behavior, and
  backend-to-frontend events.
- Stabilize the app-facing official plugin kit so desktop APIs can be enabled
  without hand-syncing manifest routes, capabilities, and native handlers.
- Add capability manifests and runtime permission checks: launch and bundled
  runtime manifests now carry capability grants, and dispatch already enforces
  those permissions.
- Generate a small JavaScript bridge under `window.lepusa`.
- Keep denied-command, malformed-payload, and plugin namespace collision tests
  in the IPC boundary suite as the bridge grows.

## Milestone 4: CLI

CLI command coverage:

| Command | Summary |
| --- | --- |
| `lepusa doctor [--strict] [--json]` | Validates public planning boundaries and reports target native launch gate, bundle contract checks, signing prerequisites, and backend preflight diagnostics, with one machine-readable health report for tooling and a strict CI gate for missing handlers, bundle contract failures, release-readiness issues, package-readiness blockers, and selected-target native launch blockers. |
| `lepusa plan` | Prints a runtime plan summary. |
| `lepusa manifest` | Prints the native-runner launch manifest JSON. |
| `lepusa native-plan` | Prints backend bootstrap JSON for platform runners. |
| `lepusa run [--json]` | Prints a no-window native runner smoke summary with target launch readiness and the canonical `RunReport` for tooling. |
| `lepusa bridge` | Prints the generated frontend IPC bridge. |
| `lepusa asset` | Prints the runtime asset protocol JSON envelope. |
| `lepusa lifecycle` | Prints runtime lifecycle step JSON. |
| `lepusa bridge-task` | Reports source bridge task scheduling metadata. |
| `lepusa bridge-handoff` | Reports source immediate/deferred native bridge handoff. |
| `lepusa bridge-complete` | Executes source deferred bridge completion and reports the native completion envelope. |
| `lepusa bridge-dispatch` | Executes source bridge messages and reports the native callback envelope. |
| `lepusa bridge-loop` | Feeds one source bridge message through the adapter loop and reports the window delivery envelope with immediate scripts, async completions, evaluation scripts, and executable evaluation operations. Runtime adapters also expose `drain_window` for async work captured by native message-handler callbacks. |
| `lepusa bridge-drain` | Probes the source split native path by running the handoff callback before draining pending async bridge work into a window delivery envelope. |
| `lepusa launch-session [--async-bridge]` | Emits a target-aware source launch readiness envelope with session JSON, backend preflight, launch capability, requested versus effective bridge mode, and optional async-capable bridge scheduler metadata. |
| `lepusa verify [macos\|windows\|linux] [--json]` | Runs the no-write project proof across runtime plan, dev plan, manifest assets, handler coverage, native launch session, bundle contracts, release-readiness, and package-readiness, with machine-readable output for CI. |
| `lepusa bundle-plan [--json]` | Prints a target bundle plan, with a machine-readable artifact/resource/signing/file report for tooling. |
| `lepusa bundle-inspect [--json]` | Parses packaged `lepusa/distribution.json` and reports installer-facing artifact, resource, dependency, runtime executable, and signing metadata. |
| `lepusa bundle-release-plan [--json]` | Lowers packaged distribution metadata into ordered release steps for dependency validation, resource staging, signing, and artifact collection. |
| `lepusa bundle-package-plan [--json]` | Lowers packaged distribution metadata into target-aware packaging commands, expected outputs, and blockers. |
| `lepusa bundle-package-write [--json]` | Writes `package-plan.json`, `package-checklist.md`, and a target package script for release automation. |
| `lepusa bundle-install-smoke-plan [--json]` | Lowers packaged distribution metadata into clean-machine installed-file checks and `lepusa-runtime` smoke commands. |
| `lepusa bundle-install-smoke-write [--json]` | Writes `install-smoke-plan.json`, `install-smoke-checklist.md`, and a target install-smoke script for post-install validation. |
| `lepusa publish-plan [--json]` | Derives the target-aware third-party project ship path from `lepusa.json`, including strict verification, bundle materialization, distribution manifest path, release/package/install-smoke handoff roots, final package script command, and release/package/install-smoke readiness. |
| `lepusa bundle-write` | Writes planned platform bundle files. |
| `lepusa init` | Writes a standalone MoonBit project skeleton, with `--workspace <lepusa-root>` for local pre-publish development against a checkout. |
| `lepusa build` | Alias for materializing the current bundle plan. |
| `lepusa bundle` | Alias for materializing the current bundle plan. |
| `lepusa plugin new` | Writes a standalone plugin package skeleton, with `--workspace <lepusa-root>` for local pre-publish development against a checkout. |
| `lepusa dev [--json]` | Lowers the project to a runtime development plan, with a `devSession` source/reload/supervision contract for native runners and external tooling. |
| `lepusa-runtime --manifest` | Summarizes bundled runtime data for diagnostics. |
| `lepusa-runtime run` | Prepares target-aware bundled runtime launch plans and reports launch readiness without opening windows. |
| `lepusa-runtime launch` | Opens bundled macOS WKWebViews, Linux WebKitGTK windows when GTK3/WebKit2GTK are available, and Windows WebView2 windows when `WebView2Loader.dll` and the WebView2 Runtime are available. |
| `lepusa-runtime bootstrap` | Emits target-aware bundled bootstrap JSON for native loops. |
| `lepusa-runtime asset` | Resolves bundled runtime assets for protocol handlers. |
| `lepusa-runtime lifecycle` | Selects bundled lifecycle services and actions. |
| `lepusa-runtime bridge-task` | Reports packaged bridge task scheduling metadata. |
| `lepusa-runtime bridge-handoff` | Reports packaged immediate/deferred native bridge handoff. |
| `lepusa-runtime bridge-complete` | Executes packaged deferred bridge completion and reports the native completion envelope. |
| `lepusa-runtime bridge-dispatch` | Executes packaged bridge messages and reports the native callback envelope. |
| `lepusa-runtime bridge-loop` | Feeds one packaged bridge message through the adapter loop and reports the window delivery envelope with immediate scripts, async completions, evaluation scripts, and executable evaluation operations. Bundled runtime adapters also expose `drain_window` for async work captured by native message-handler callbacks. |
| `lepusa-runtime bridge-drain` | Probes the packaged split native path by running the handoff callback before draining pending async bridge work into a window delivery envelope. |
| `lepusa-runtime launch-session [--async-bridge]` | Emits a packaged native-loop launch readiness envelope with session JSON, backend preflight, launch capability, requested versus effective bridge mode, and optional async-capable bridge scheduler metadata. |
| `lepusa-runtime invoke` | Dispatches packaged bridge calls through registered official native handlers. |

Other CLI milestones:
- Consume standalone `lepusa.json` project manifests for planning, manifest
  generation, and bundle materialization.
- Extract `@lepusa/project` as the reusable parser for standalone
  `lepusa.json` manifests, keeping CLI file loading separate from project
  semantics.
- Extract `@lepusa/bundle` as the reusable native bundle writer over
  `BundlePlan`, keeping filesystem materialization separate from CLI commands.
- Extract `@lepusa/scaffold` as reusable app/plugin skeleton generation,
  keeping ecosystem project creation separate from CLI commands: reusable app
  and plugin writers now support both publish-ready registry dependencies and
  local `moon.work` manifests for pre-publish development, and app scaffolds
  now start from the routable `UiProgram` plus `DesktopProject` source-app
  pattern.
- Lower `lepusa.json` startup and lifecycle command trees into runtime actions.
- Support MoonBit-authored UI apps and prebuilt frontend assets.
- Make `doctor` report platform WebView dependencies, target launch gate,
  bundle contract checks, and signing prerequisites.

## Milestone 5: Official Plugins

Stabilize the cross-platform core set first:

- dialog: initial platform-neutral command contract and portable async handlers
  exist
- opener: platform-neutral command contract plus native open/reveal handlers
  exist for macOS, Linux, and Windows
- fs: scoped permission contract, runtime scope manifest, and async scoped
  text/bytes/list/metadata/delete/exists/create-directory handlers exist
- fileDialog: initial scoped default-directory contract, delegated picker
  handlers, and native macOS/Linux/Windows picker handlers exist
- shell: initial platform-neutral command contract and delegated process-table
  handlers exist
- process: initial explicit process permission contract exists
- clipboard: platform-neutral command contract, native system clipboard stubs,
  and in-process sync text handlers for deterministic tests exist
- notification: platform-neutral command contract, macOS/Linux native delivery,
  and in-process sync permission/show handlers for deterministic tests exist
- log: initial pure command-registry package exists
- store: initial pure command-registry package exists
- localhost: initial local service lifecycle contract and portable metadata
  handlers exist
- deepLink: initial app URL scheme contract and portable sync URL state handlers
  exist
- singleInstance: initial app lock/launch handoff contract and portable
  sync primary-state handlers exist
- tray/menu/app shell: initial status icon/menu/app control contracts,
  delegated sync state handlers, typed `desktop-shell` executable operations
  from approved bridge dispatches, native macOS/Linux/Windows packet consumers
  for app show/hide/setTheme/exit/restart including current-command relaunch
  for restart, macOS dock visibility, macOS/Linux/Windows app-menu and
  window-menu bars, macOS/Linux/Windows menu accelerators, and
  macOS/Linux/Windows status-item tray handling exist
- window: initial sync window control contract and delegated operation recording
  handlers exist
- autoLaunch: launch-at-login contract, portable enablement state handlers, and
  native macOS/Linux/Windows registration handlers exist
- windowState: initial window geometry persistence contract, sync runtime state
  handlers, and durable file-backed storage exist
- updater: initial update lifecycle contract and delegated lifecycle handlers
  exist
- serviceDiscovery: initial service lookup/status contract and portable
  metadata handlers exist

Plugins with mobile-only or platform-specific behavior can follow after the
desktop core is reliable.

## Milestone 6: Bundling

- macOS `.app` and DMG artifact paths are represented in `BundlePlan`.
- Windows native launcher executable and installer artifact paths are
  represented in `BundlePlan`. `BundlePlan::files()` emits generated launcher C
  source plus a `.cmd` smoke fallback for package generators and local checks.
- Linux desktop integration and portable bundle artifact paths are represented
  in `BundlePlan`.
- `BundlePlan::files()` emits platform metadata, launcher stubs, one runtime
  manifest with per-window bridge initialization scripts, and one distribution
  manifest for installer-facing artifact, dependency, resource, and signing
  metadata.
- `BundlePlan::resources()` emits target resource mappings for app icons and
  packaged asset directories.
- `BundlePlan::runtime_dependencies()` emits target WebView/runtime loader
  requirements, including Windows WebView2 Runtime plus `WebView2Loader.dll`
  placement beside the packaged Lepusa runtime. File-backed dependencies can
  declare source paths that `bundle-write` copies before verification, and
  standalone `lepusa.json` projects can override those sources through
  `runtimeDependencies`.
- `BundlePlan::signing_prerequisites()` emits target signing, notarization, and
  package validation requirements.
- App metadata manifest: id, product name, version, icons, capabilities,
  assets, sidecars, typed signing options, and target-aware signing steps now
  flow into bundle manifests.
- `@lepusa/bundle` verifies materialized bundle files, resources, runtime
  manifests, runtime dependencies, nonblank initial WebView content,
  built-in packaged bridge dispatch smoke, host-compatible runtime executable
  copies, and target launch-session contract after `bundle-write` as the
  pre-install smoke boundary. Host/runtime dependency availability is reported
  separately, so cross-target Windows bundles can pass structural launch
  verification while `WebView2Loader.dll` placement remains an explicit
  dependency check. `bundle-write --json` exposes the same checks as a
  machine-readable CI report.
- `BundleReleasePlan` now emits required/optional release step counts, item
  counts, readiness state, and missing required steps so `bundle-release-plan`
  can act as a compact CI gate before platform-specific installer tooling.
- `BundlePackagePlan` now lowers the distribution manifest into target-aware
  package outputs and command scripts. `bundle-package-write` persists
  `package-plan.json`, `package-checklist.md`, and `package.sh`/`package.ps1`
  handoff artifacts so release automation has one package contract before it
  executes external signing or installer tools.
- `BundleInstallSmokePlan` now lowers the same distribution manifest into a
  post-install validation contract: installed runtime manifest, required bundle
  files, runtime dependency files when they have paths, runtime dry-run,
  async-bridge launch-session, bridge asset resolution, and optional GUI launch.
  `bundle-install-smoke-write` persists that contract as JSON, checklist, and a
  target shell/PowerShell script for clean-machine validation.
- Clean-machine install tests per platform.

## Milestone 7: Foundation Proof

- Build at least three example apps:
  - MoonBit-authored Rabbita-style UI app exists under `examples/rabbita`.
  - Static asset app from a local `dist/` directory exists under
    `examples/static`.
  - Localhost gateway app with sidecar/service readiness exists under
    `examples/gateway`.
- Verify each example can run in dev mode and bundle mode: CLI smoke tests
  cover dev, verify, and bundle mode for the foundation examples.
- Document how third-party MoonBit projects create, bundle, sign, and publish
  desktop apps: `lepusa publish-plan` now turns a standalone `lepusa.json` into
  the target-specific strict verify, bundle, release, package, and package-script
  command sequence, with JSON for CI and release tooling.
