# AGENTS.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

PWA Studio is a VS Code extension (publisher: `PWABuilder`) that helps developers build, validate, and package Progressive Web Apps. It is **not** a standalone web app — all code runs inside VS Code's extension host process via the VS Code API.

The canonical upstream is now the [PWABuilder monorepo](https://github.com/pwa-builder/PWABuilder); this repo is an archived standalone version.

## Commands

### Build
```bash
# Development build with source maps (output: out/main.js)
npm run esbuild

# Watch mode for active development
npm run esbuild-watch

# Type-check only (no bundle output, catches TS errors)
npm run test-compile

# Full compile: type-check + copy .env to out/
npm run compile

# Production/publish build (minified)
npm run esbuild-base -- --minify
```

### Lint
```bash
npm run lint
```

### Test
```bash
# Runs pretest (compile + lint) then launches the VS Code test runner
npm test
```
Tests use Mocha via `@vscode/test-electron`. The runner entry point is `src/test/runTest.ts`; suites live in `src/test/suite/`. Tests require a compiled `out/` directory and a running display (they spawn a VS Code Extension Development Host).

To run a single test file, modify `src/test/suite/index.ts` to narrow the glob, or use Mocha's `--grep` flag.

## Architecture

### Extension lifecycle
`src/extension.ts` is the single entry point. Its `activate()` function:
1. Instantiates `LocalStorageService` (wraps `vscode.Memento`)
2. Calls `initAnalytics()`
3. Creates three `TreeDataProvider` instances and registers them as tree views
4. Registers every VS Code command defined in `package.json`

All feature logic lives in `src/services/`; `extension.ts` is only wiring.

### State management — important gotcha
There are two tiers of state:
- **Persisted** (`vscode.Memento` via `LocalStorageService`): the app's published URL (`web-publish.ts`)
- **Ephemeral module globals**: the resolved manifest URI and service-worker URI are held as module-level variables in `manifest-service.ts` and `service-worker.ts`. These are lost on extension reload/restart and must be re-populated by triggering the tree view (which calls `findManifest()` / `findWorker()`). This is why `packageApp()` can spuriously gate even when the files exist on disk.

### Manifest validation pipeline
`src/manifest-utils.ts` exports the `maniTests` array — the single source of truth for all manifest field rules (category, default value, test function, error string, docs link). This array is consumed by two separate paths:
1. **Inline diagnostics** (`src/services/validation/validation.ts`): watches open manifest files and pushes `vscode.Diagnostic` entries in real time
2. **Tree view** (`src/services/validation/validation-view.ts`): `PWAValidationProvider` reads + tests the manifest to populate the "Web Manifest" sidebar panel

When adding a new manifest field rule, update `maniTests` only — both paths pick it up automatically.

### Packaging flow
`src/services/package/package-app.ts` → `packageApp()` orchestrates all platforms. It gates on three preconditions (URL, service worker, manifest) before proceeding. Platform branches call option-builder functions (in `src/library/package-utils.ts`) that prompt the user via VS Code input boxes, fetch the live manifest from the user-supplied URL, then call the appropriate PWABuilder cloud API.

All HTTP calls to packaging APIs go through `fetchPackage()` in `src/library/package-utils.ts`. This function handles:
- 120-second timeout via `AbortController`
- HTTP error status codes (throws with status + truncated body)
- Network-level errors (throws with descriptive message)

Android, iOS, and Meta Quest packaging fetches the manifest from a **live URL** at option-build time, not from the local workspace file.

When an option-builder (`buildAndroidOptions`, `buildIOSOptions`, `buildMetaOptions`) returns `undefined` (e.g. manifest fetch failure or user cancellation), `packageApp()` shows a cancellation warning and returns early. The option-builders themselves still have some silent no-op paths on manifest fetch failure — see `docs/error-handling-improvements-proposal.md` WS2 for the proposed fix.

### Telemetry
`src/services/usage-analytics.ts` wraps Azure Application Insights. Key points:
- The connection string is `"#{ANALYTICS_CODE}#"` — a CI token-substitution placeholder. It is never replaced in local/dev builds, so `initAnalytics()` configures the SDK with an invalid key. This is expected and harmless in development.
- The `analytics` feature flag in `src/flags.ts` is hardcoded to `true`. There is no runtime toggle.
- Two invocation styles exist inconsistently: calling `trackEvent()` (the wrapper, which re-throws on error) vs. calling `getAnalyticsClient().trackEvent()` directly (does not re-throw). Prefer the direct client style for new code to avoid propagating telemetry failures into user-facing features.

### Tree views
Three views are registered in `package.json` under the `pwabuilder-view` activity bar container:
- `validationPanel` → `PWAValidationProvider` (manifest health)
- `serviceWorkerPanel` → `ServiceWorkerProvider`
- `packagePanel` → `PackageViewProvider`

Each provider has a `refresh()` method fired via its corresponding `pwa-studio.refresh*` command. These refresh commands are what re-populate the ephemeral state globals described above.

### Snippets
`snippets/` contains VS Code snippet files contributed for `json`, `javascript`, and `typescript` languages. These are declared in `package.json` and loaded directly by VS Code — no build step needed.

## Key files quick-reference

| File | Purpose |
|---|---|
| `src/extension.ts` | Activation, command + tree-view wiring |
| `src/manifest-utils.ts` | `maniTests` — shared manifest validation rules |
| `src/interfaces.ts` | `Manifest`, `MsixInfo`, icon/screenshot types |
| `src/flags.ts` | Feature flags (`analytics`) |
| `src/services/validation/validation.ts` | Inline diagnostics + `testManifest()` |
| `src/services/validation/validation-view.ts` | Manifest tree-view provider |
| `src/services/manifest/manifest-service.ts` | Manifest generation, discovery (`findManifest`) |
| `src/services/service-worker.ts` | SW generation (Workbox wizard / injectManifest) |
| `src/services/package/package-app.ts` | Packaging orchestration (all platforms) |
| `src/library/package-utils.ts` | `fetchPackage()` HTTP wrapper + option builders |
| `src/services/usage-analytics.ts` | Application Insights telemetry |
| `src/library/local-storage.ts` | `LocalStorageService` (Memento wrapper) |

## Open work documented in `docs/`
`docs/error-handling-and-telemetry.md` — detailed audit of the ten identified gaps in error handling and telemetry (HTTP status codes, timeouts, file writes, webview propagation, telemetry correctness, etc.).

`docs/error-handling-improvements-proposal.md` — actionable six-workstream proposal for fixing those gaps. WS1 (HTTP response handling + timeout via `fetchPackage()`) is **done**. WS2–WS6 (manifest fetch no-op, file write safety, webview error propagation, telemetry correctness, Windows validation parity) are **still open**.

Refer to both documents before working on packaging, telemetry, icon generation, or error-surfacing code.
