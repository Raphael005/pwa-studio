# Error Handling & Telemetry Patterns in PWA Studio Remote Service Calls

## Overview

PWA Studio delegates all store packaging to four remote PWABuilder cloud services. This document
catalogues the error handling and telemetry patterns (or lack thereof) applied consistently across
those calls, along with the icon generation service and the local toolchain invocations.

---

## Remote Service Inventory

| Feature | Service Host | File |
|---|---|---|
| Windows packaging | `pwabuilder-winserver.centralus.cloudapp.azure.com` | `src/library/package-utils.ts` |
| Android packaging | `pwabuilder-cloudapk.azurewebsites.net` | `src/library/package-utils.ts` |
| iOS packaging | `pwabuilder-ios.azurewebsites.net` | `src/library/package-utils.ts` |
| Meta Quest packaging | `pwabuilder-oculus-linux-docker-app.azurewebsites.net` | `src/library/package-utils.ts` |
| Icon generation | `appimagegenerator-prod.azurewebsites.net` | `src/views/icons-view.ts` (webview) |
| Manifest fetch (Android/iOS/Meta) | User-supplied URL | `src/library/package-utils.ts` |

---

## Error Handling Patterns

### 1. Package API Calls (Windows, Android, iOS, Meta)

All four packaging fetch calls follow an identical pattern:

```typescript
let response: Response | undefined;
try {
  response = await fetch(url, { method: "POST", body: JSON.stringify(options), ... });
} catch (err) {
  vscode.window.showErrorMessage(`There was an error packaging for <Platform>: ${err}`);
}
return response;
```

**What this catches:** Network-level failures only — DNS resolution failures, connection
refused, request timeouts, and other `fetch()` rejections.

**What this does NOT catch:**
- HTTP error status codes (`4xx`, `5xx`). The response object is returned regardless of
  `response.ok` or `response.status`. The caller then unconditionally calls `.blob()` on
  whatever came back, meaning an error response body (e.g. a JSON error message from the
  server) is silently treated as valid package data and written to disk as a `.zip` file.
- Malformed or empty response bodies.
- Timeouts — there is no `AbortController` or timeout configuration on any fetch call.

**Caller error handling (`package-app.ts`):** Each platform branch is wrapped in its own
`try/catch` that surfaces a generic error message:

```typescript
} catch (err: any) {
  vscode.window.showErrorMessage(
    `There was an error packaging your app: ${err && err.message ? err.message : err}`
  );
}
```

This catch block is only reachable if `fetch()` itself throws (network error) or if
`.blob()` / `.arrayBuffer()` throw — not for HTTP-level failures.

---

### 2. Live Manifest Fetch (Android, iOS, Meta)

When building options for Android, iOS, and Meta Quest, the manifest is fetched live from a
user-entered URL rather than read from the local workspace:

```typescript
try {
  manifestData = await (await fetch(manifestUrl)).json();
  if (manifestData) { manifest = manifestData; }
} catch (err) {
  vscode.window.showErrorMessage(
    `Error generating package: The Web Manifest could not be found at the URL entered. ...`
  );
}
```

**What this catches:** Network failures and JSON parse errors.

**What this does NOT catch:** After the catch block, execution **continues** regardless of
whether `manifest` was successfully assigned. The subsequent icon extraction and
`packageResults` assembly only execute inside `if (manifest && icon)` guards, but no
explicit return or early exit follows the catch — meaning the function silently returns
`undefined` if the fetch fails, which `package-app.ts` checks with a falsy guard:

```typescript
const options = await getAndroidPackageOptions();
if (options) { ... }   // silently does nothing if manifest fetch failed
```

The user receives the error message but no explicit "packaging cancelled" feedback.

---

### 3. Client-Side Validation (pre-API)

Validation depth varies significantly by platform:

| Platform | Validator | Checks |
|---|---|---|
| Android | `validateAndroidOptions()` | ~18 rules: packageId format, `.if.` segment ban, name length (3–50), launcher name (3–30), version code (≤ 2,100,000,000), display mode enum, fallback type enum, host URL validity, icon URL validity, signing fields by mode, country code length, splash duration ≥ 0, start URL validity, theme color presence |
| iOS | `validateIOSOptions()` | 10 rules: bundleId presence/length/no-asterisk, imageUrl, manifest object, manifestUrl, name length ≥ 3, progressBarColor, splashColor, statusBarColor, url |
| Meta Quest | `validateMetaOptions()` | 8 rules: name, versionCode, versionName, manifestUrl, manifest object, packageId, url, signingMode |
| Windows | _(none)_ | No client-side validation. Raw `MsixInfo` is sent directly to the API. |

When validation fails, packaging is halted and errors are joined into a single message:

```typescript
await vscode.window.showErrorMessage(
  `There are some problems with your manifest that have prevented us from packaging: ${optionsValidation.join("\n")}`
);
return;
```

---

### 4. Icon Generation (Webview)

The icon generation fetch runs inside the webview's browser context, not in the extension host:

```javascript
try {
  const response = await fetch(url, { method: "POST", body: form });
  const data = await response.json();
  resolve(data);
} catch (err) {
  console.error("error", err);
  reject(err);
}
```

**What this catches:** Network failures and JSON parse errors — logged to the webview's
developer console, not surfaced to the user via any VSCode notification.

**What this does NOT catch:** HTTP error status codes. A failed generation is silently
propagated as a rejected Promise from `generateIcons()`, but the `handleSubmit` caller has
no `.catch()` or try/catch — an uncaught rejection in the webview results in a silent failure
with the button text stuck on "Generating...".

When the extension host receives a `prompt` message, it checks for `manifest && iconsObject.icons`:

```typescript
} else {
  vscode.window.showErrorMessage(
    "You first need a Web Manifest. Tap the Generate Manifest button..."
  );
}
```

This error path only fires if the manifest is missing — not if the icon API call failed.

---

### 5. File Write Operations

All writes use `fs/promises.writeFile` directly:

```typescript
// package-app.ts
await writeFile(test.fsPath, Buffer.from(await responseData.arrayBuffer()));
```

This is wrapped in a try/catch in `writeMSIXToFile`:

```typescript
} catch (err) {
  console.error(`There was an error packaging your app: ${err}`);
}
```

Errors are logged to console only — **not surfaced to the user via `showErrorMessage`**. A
disk-full error or permission error would fail silently from the user's perspective.

The manifest overwrite in `icons-view.ts` has no error handling at all:

```typescript
await writeFile(manifest.fsPath, JSON.stringify(manifestObject, null, 2));
```

---

### 6. Precondition Gate

Before any packaging attempt, `packageApp()` checks three state values and gates execution:

```typescript
const url = getURL();       // from vscode.Memento (persists across restarts)
const sw = getWorker();     // module-level variable (lost on restart)
const manifest = getManifest(); // module-level variable (lost on restart)
```

When a value is missing, the user is shown an error with an action button. This is the most
user-friendly error handling in the packaging flow. However, `sw` and `manifest` being
ephemeral module globals means the gate can trigger spuriously after an extension reload even
when both files exist on disk — the user must trigger tree view population to re-establish them.

---

## Telemetry Patterns

### Infrastructure

Telemetry is implemented via the `applicationinsights` package (Azure Application Insights),
initialized in `usage-analytics.ts`:

```typescript
export function initAnalytics() {
  try {
    if (getFlag("analytics") === true) {
      setup("#{ANALYTICS_CODE}#")
        .setAutoDependencyCorrelation(false)
        .setAutoCollectRequests(false)
        .setAutoCollectPerformance(false, false)
        .setAutoCollectExceptions(false)
        .setAutoCollectDependencies(false)
        .setAutoCollectConsole(false)
        .setUseDiskRetryCaching(false)
        .setSendLiveMetrics(false)
        .start();
    }
  } catch (err) {
    console.error("Error initializing analytics", err);
  }
}
```

**Critical issue:** The connection string `"#{ANALYTICS_CODE}#"` is a CI token substitution
placeholder that is never replaced in the source repository. This means Application Insights
is initialized with an invalid key in all development builds. The `setup()` call will not
throw immediately, but subsequent `trackEvent()` calls will fail when the SDK attempts to
flush events to an invalid endpoint.

The `analytics` feature flag in `flags.ts` is hardcoded to `true` — there is no mechanism
to disable telemetry at runtime or via user settings.

### Event Taxonomy

All telemetry uses two event names: `"generate"` and `"package"`. The `type` and `stage`
properties distinguish sub-events.

| Event name | Properties | Trigger location | File |
|---|---|---|---|
| `generate` | `{ type: "starter" }` | `setUpLocalPwaStarterRepository()` | `new-pwa-starter.ts` |
| `generate` | `{ type: "manifest" }` | `generateManifest()` | `manifest-service.ts` |
| `generate` | `{ type: "service-worker" }` | `handleServiceWorkerCommand()` | `service-worker.ts` |
| `generate` | `{ type: "icons" }` | webview `prompt` message handler | `icons-view.ts` |
| `package` | `{ packageType, url, stage: "init" }` | `packageApp()` after platform selected | `package-app.ts` |
| `package` | `{ packageType: "Windows", url, stage: "complete" }` | `packageWithPwaBuilder()` | `package-app.ts` |
| `package` | `{ packageType: "Android", url, stage: "complete" }` | `packageForAndroid()` | `package-android-app.ts` |
| `package` | `{ packageType: "iOS", url, stage: "complete" }` | `packageForIOS()` | `package-utils.ts` |

**Meta Quest is missing a "complete" event.** The init event fires in `packageApp()` for all
platforms, but `packageForMeta()` in `package-utils.ts` has no `trackEvent` call — unlike
the Android and iOS equivalents which each fire a completion event.

### Telemetry Error Handling

The `trackEvent` wrapper catches and re-throws:

```typescript
export function trackEvent(name: string, properties: any) {
  try {
    if (getFlag("analytics") === true) {
      defaultClient.trackEvent({ name, properties });
    }
  } catch (err) {
    console.error("Error tracking event", err);
    throw new Error(`Error tracking event: ${err}`);  // ← re-throws
  }
}
```

Re-throwing from a telemetry utility is dangerous — a telemetry failure (e.g. the SDK not
initializing correctly due to the invalid connection string) can propagate up and interrupt
the feature the user was actually trying to use. Callers that use `getAnalyticsClient()` and
call `.trackEvent()` directly do not have this problem since they bypass the wrapper.

There are two invocation styles in use inconsistently:

```typescript
// Style A — via wrapper (re-throws on error)
trackEvent("generate", { type: "icons" });

// Style B — via client directly (exceptions not re-thrown)
const analyticsClient = getAnalyticsClient();
analyticsClient.trackEvent({ name: "generate", properties: { type: "manifest" } });
```

---

## Summary of Gaps

| Gap | Severity | Location |
|---|---|---|
| HTTP status codes never checked on packaging API responses | High | `package-utils.ts` |
| API error bodies written to disk as zip files | High | `package-app.ts` → `writeMSIXToFile` |
| No request timeout on any fetch call | Medium | `package-utils.ts` |
| File write errors not surfaced to user | Medium | `package-app.ts` → `writeMSIXToFile` |
| Icon generation webview failures silent to user | Medium | `icons-view.ts` (webview JS) |
| Analytics connection string is unreplaced CI placeholder | High | `usage-analytics.ts` |
| Meta Quest missing "complete" telemetry event | Low | `package-utils.ts` |
| `trackEvent` wrapper re-throws, can break calling features | Medium | `usage-analytics.ts` |
| Manifest fetch failure allows silent no-op packaging | Medium | `package-utils.ts` (buildAndroidOptions etc.) |
| Windows packaging has no client-side validation | Medium | `package-utils.ts` / `package-app.ts` |
