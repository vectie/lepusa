# Lepusa Product Contract

## Component Class And Maturity

- Component class: Standalone MoonBit desktop application framework and native runtime/packaging toolchain (`vectie/lepusa`, version `0.1.7`, Apache-2.0).
- Target platforms: macOS (WKWebView), Windows (WebView2), and Linux (WebKitGTK).
- Current maturity: Active pre-1.0 implementation. Core app authoring contracts, `lepusa.json` project loading, capability-scoped IPC routing, official plugin contracts, native runtime plans, bundle materialization, release/package/install-smoke plan generators, and native CLI probes are implemented and tested. Full clean-machine GUI screenshot smoke and cross-compiled runtime binary distribution remain ongoing platform work.

## Owned Responsibilities

Lepusa owns the product-neutral desktop framework layer:

- App authoring primitives: Rabbita-style `cell_with_emit`, `new(cell)`, startup/shutdown hooks, `WindowConfig`, `Source` (`html`, `packaged`, `localhost`, and virtual/local sources), `Cmd`, `Event`, and optional `@lepusa/ui` helpers (`UiProgram` and HTML constructors).
- Typed IPC and capability enforcement: `Plugin`, `Capability`, `CommandRegistry`, schema validation, permission manifests, security profiles, and sync/async bridge message dispatch checked before handler execution.
- Project configuration and scaffolding: `@lepusa/project` (`lepusa.json` parsing, official plugin expansion, manifest validation) and `@lepusa/scaffold` (app and plugin project skeleton generation).
- Official desktop plugin kit and contracts: `@lepusa/desktop` (`DesktopKit`, `DesktopProject`) and `plugins/*` covering `app`, `auto_launch`, `browser_host`, `catalog`, `clipboard`, `deep_link`, `dialog`, `file_dialog`, `fs`, `localhost`, `log`, `menu`, `notification`, `opener`, `process`, `service_discovery`, `shell`, `single_instance`, `store`, `tray`, `updater`, `window`, and `window_state`.
- Native runtime planning and backend execution: `@lepusa/runtime` (`NativeRuntime`, `NativeOperationExecutor`, `RuntimePlan`, `RuntimeSession`, `RuntimeServicePlan`), `@lepusa/runtime/bundled` (`BundledRuntime` for `lepusa/runtime.json`), and platform packages `@lepusa/runtime/macos`, `@lepusa/runtime/windows`, and `@lepusa/runtime/linux`, including custom `lepusa://` asset protocol resolution and localhost sidecar process supervision.
- Packaging and release handoff: `@lepusa/bundle` (`BundlePlan`, `BundleDistributionManifest`, `write_plan`, `write_release_plan`, `write_package_plan`, `write_install_smoke_plan`) plus deployment transaction helpers in `deployment/`.
- Developer and runtime CLIs: `cmd/main` (`doctor`, `plan`, `manifest`, `native-plan`, `launch-session`, `run`, `verify`, `dev`, `init`, `plugin new`, `asset`, `lifecycle`, `bridge-*`, `bundle-*`, `publish-plan`) and `cmd/runtime` (`run`, `launch`, `bootstrap`, `launch-session`, `asset`, `lifecycle`, `bridge-*`, `invoke`).

## Excluded Responsibilities

Lepusa does not own consumer product logic:

- Product business workflows, domain routes, database schemas, workspaces, dashboards, and product-specific state or UI copy belong to consumer applications (such as Moondesk, MoonGate, or MoonRobo).
- Lepusa does not embed or require Tauri or Lepus as runtime layers for consumer applications.
- Lepusa does not bundle proprietary signing credentials, Apple notarization accounts, or distribution hosting infrastructure.
- Consumer desktop projects depend on published Lepusa package interfaces and should not rely on sibling local worktrees.

## Current Capability Matrix

| Area | Package / Entry | Current Status | Notes |
| --- | --- | --- | --- |
| App & Manifest Contracts | `vectie/lepusa` | Implemented | `App`, `ProjectManifest`, `LaunchPlan`, `RuntimePlan`, `BundlePlan`, capability/security policies |
| Optional UI Helpers | `@lepusa/ui` | Implemented | `UiProgram` model/update/view flow and HTML helpers returning `@lepusa.Html` |
| File-Backed Projects | `@lepusa/project` | Implemented | `lepusa.json` loading, plugin expansion, and route/capability lowering |
| Official Plugin Contracts | `@lepusa/desktop`, `plugins/*` | Implemented | 23 plugin subpackages plus unified `DesktopProject` / `DesktopKit` wiring |
| Native Runtime Core | `@lepusa/runtime`, `@lepusa/runtime/bundled` | Implemented | Source and packaged bootstrap, asset envelopes, sync/async bridge dispatch, sidecar service plans |
| Platform WebView Backends | `@lepusa/runtime/macos`, `linux`, `windows` | Implemented (host-gated) | WKWebView, WebKitGTK, and WebView2 loops, `lepusa://` protocol handlers, sidecar cleanup, and preflight diagnostics |
| Bundle & Release Tooling | `@lepusa/bundle`, `deployment/` | Implemented | Bundle materialization, `runtime.json` and `distribution.json`, macOS DMG/signing scripts, Windows launcher C source and `installer.nsi`, install-smoke scripts |
| CLI & Examples | `cmd/main`, `cmd/runtime`, `examples/*` | Implemented | Source and packaged inspection, verification, launch, scaffolding, and `static`, `rabbita`, `gateway` examples |

## Quick Start And Verification Commands

Check and test the MoonBit packages:

```bash
moon check
moon test
moon test --target native
```

Run representative CLI verification against included examples:

```bash
moon run cmd/main --target native -- doctor macos
moon run cmd/main --target native -- plan --project examples/static/lepusa.json
moon run cmd/main --target native -- verify linux --project examples/static/lepusa.json
moon run cmd/main --target native -- bundle-plan macos --json
moon run cmd/main --target native -- bundle-write linux _build/lepusa-bundle --project examples/static/lepusa.json
moon run cmd/runtime --target native -- run --manifest _build/lepusa-bundle/lepusa-app/lepusa/runtime.json
```

## Boundaries And Limitations

- Host WebView dependencies are external to Lepusa: macOS requires system WKWebView, Linux requires GTK3 and WebKit2GTK, and Windows requires `WebView2Loader.dll`, Ole32 COM support, and an installed WebView2 Runtime. `lepusa doctor` reports missing dependencies via `NativeBackendPreflight` before launch.
- Cross-target bundle materialization generates target-valid manifests and launcher artifacts, while embedding a target-named `lepusa-runtime` binary only occurs when the selected target matches an available host backend binary (otherwise launchers fall back to `lepusa-runtime` on `PATH` or require `LEPUSA_RUNTIME_EXECUTABLE`).
- Packaged bridge dispatch smoke covers built-in sync routes allowed by a bundled WebView. Custom application routes require application-supplied generated handlers.
- Local ad-hoc macOS signing (`-`) validates local bundle integrity and does not substitute for Developer ID signing and Apple notarization.
- Nonblank asset verification checks resolvable initial WebView assets statically. Automated clean-machine GUI screenshot verification across all three operating systems remains future release validation work.
