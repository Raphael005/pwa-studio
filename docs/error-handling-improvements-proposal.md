# Proposal: Error Handling & Telemetry Improvements

## Background

An audit of the remote service call layer (`src/library/package-utils.ts`,
`src/services/package/package-app.ts`, `src/views/icons-view.ts`, and
`src/services/usage-analytics.ts`) identified ten gaps ranging in severity from high to
low. This proposal describes concrete, incremental fixes for each, grouped into four
workstreams that can be implemented independently.

The findings document is at `docs/error-handling-and-telemetry.md`.

---

## Workstream 1 — HTTP Response Handling

### Problem

All four packaging API calls (`packageForWindows`, `buildAndroidPackage`, `buildIOSPackage`,
`packageForMeta`) return the raw `Response` object without inspecting its status. The callers
in `package-app.ts` unconditionally call `.blob()` on whatever was returned. When a remote
service returns an HTTP error, the error body (often a plain-text or JSON message) is
treated as valid binary data and written to disk as a corrupted `.zip` file — with no
feedback to the user.

### Proposed Fix

Introduce a shared fetch wrapper that enforces `response.ok` and adds a configurable
timeout via `AbortController`. Replace all four direct `fetch()` calls in `package-utils.ts`
with it.

```typescript
// src/library/package-utils.ts

const PACKAGE_REQUEST_TIMEOUT_MS = 120_000; // 2 minutes

async function fetchPackage(
  url: string,
  options: RequestInit,
  platformName: string
): Promise<Response> {
  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort(), PACKAGE_REQUEST_TIMEOUT_MS);

  let response: Response;
  try {
    response = await fetch(url, { ...options, signal: controller.signal });
  } catch (err: any) {
    const isTimeout = err?.name === "AbortError";
    throw new Error(
      isTimeout
        ? `Packaging for ${platformName} timed out after ${PACKAGE_REQUEST_TIMEOUT_MS / 1000}s.`
        : `Network error while packaging for ${platformName}: ${err?.message ?? err}`
    );
  } finally {
    clearTimeout(timeoutId);
  }

  if (!response.ok) {
    // Attempt to extract a human-readable message from the response body.
    let detail = "";
    try {
      const text = await response.text();
      detail = text.length > 0 ? ` — ${text.substring(0, 300)}` : "";
    } catch {
      // Ignore body read failure; the status code message is sufficient.
    }
    throw new Error(
      `The ${platformName} packaging service returned an error ` +
      `(HTTP ${response.status})${detail}`
    );
  }

  return response;
}
```

Each existing fetch function becomes a thin call to `fetchPackage`:

```typescript
export async function packageForWindows(options: MsixInfo): Promise<Response> {
  return fetchPackage(
    "https://pwabuilder-winserver.centralus.cloudapp.azure.com/msix/generatezip",
    { method: "POST", body: JSON.stringify(options), headers: { "content-type": "application/json" } },
    "Windows"
  );
}
```

The callers in `package-app.ts` already have a `try/catch` around the full platform block
that calls `vscode.window.showErrorMessage` — errors thrown by `fetchPackage` will surface
there cleanly with no further changes required at the call site.

**Impact:** Eliminates silent corrupted zip writes. Adds timeout protection. No changes to
calling code in `package-app.ts` required.

---

## Workstream 2 — Manifest Fetch & Silent No-Op Packaging

### Problem

In `buildAndroidOptions`, `buildIOSOptions`, and `buildMetaOptions`, a failed manifest fetch
shows an error message but execution continues. The function returns `undefined`, and
`package-app.ts` silently exits the packaging flow with no further feedback:

```typescript
// Current behaviour — user sees error then... nothing
const options = await getAndroidPackageOptions();
if (options) { /* proceeds */ }
// No else branch — user left wondering why packaging stopped
```

Additionally, execution continues past the `catch` block even when `manifest` was not
assigned, meaning the `if (manifest && icon)` guard silently swallows the failure.

### Proposed Fix

**In `package-utils.ts`:** Return `undefined` explicitly from the `catch` block using an
early return, and add a clear guard that returns `undefined` with a console warning when
the manifest is null after the fetch:

```typescript
export async function buildAndroidOptions(): Promise<AndroidPackageOptions | undefined> {
  // ... input collection ...

  let manifest: Manifest | undefined;
  try {
    manifest = await (await fetch(manifestUrl)).json() as Manifest;
  } catch (err) {
    vscode.window.showErrorMessage(
      `Could not fetch your Web Manifest from ${manifestUrl}. ` +
      `Ensure it is publicly accessible and served as application/json. Details: ${err}`
    );
    return undefined; // explicit early return
  }

  if (!manifest) {
    vscode.window.showErrorMessage("The manifest at the provided URL was empty or invalid.");
    return undefined;
  }

  // ... rest of function
}
```

**In `package-app.ts`:** Add an explicit `else` branch so the user is never left in silence:

```typescript
const options = await getAndroidPackageOptions();
if (!options) {
  // Error was already shown by buildAndroidOptions; just confirm cancellation.
  vscode.window.showWarningMessage("Android packaging was cancelled.");
  return;
}
// proceed with options...
```

Apply the same pattern to `buildIOSOptions` and `buildMetaOptions`.

**Impact:** Eliminates silent no-op. Users always know whether packaging is proceeding or
was cancelled, and why.

---

## Workstream 3 — File Write & Icon Overwrite Safety

### Problem A — `writeMSIXToFile` errors are console-only

```typescript
} catch (err) {
  console.error(`There was an error packaging your app: ${err}`);
  // user sees nothing
}
```

### Problem B — Icon manifest overwrite has no error handling

```typescript
await writeFile(manifest.fsPath, JSON.stringify(manifestObject, null, 2));
// no try/catch; an ENOSPC or EACCES silently crashes the flow
```

Additionally, the icon write is a full replacement of `manifestObject.icons` — all existing
icon entries are discarded without warning.

### Proposed Fix A — Promote write errors to user notifications

```typescript
async function writeMSIXToFile(responseData: any, name: string): Promise<void> {
  const saveUri = await vscode.window.showSaveDialog({
    title: "Save your package",
    defaultUri: vscode.workspace.workspaceFolders
      ? vscode.Uri.file(`${vscode.workspace.workspaceFolders[0].uri.fsPath}/${name}.zip`)
      : undefined,
  });

  if (!saveUri) return; // user cancelled

  try {
    await writeFile(saveUri.fsPath, Buffer.from(await responseData.arrayBuffer()));
    vscode.window.showInformationMessage(`Package saved to ${saveUri.fsPath}`);
  } catch (err: any) {
    vscode.window.showErrorMessage(
      `Failed to save package to ${saveUri.fsPath}: ${err?.message ?? err}. ` +
      `Check available disk space and write permissions.`
    );
  }
}
```

### Proposed Fix B — Warn before replacing icons, wrap write in try/catch

```typescript
// icons-view.ts — extension host message handler
case "prompt": {
  trackEvent("generate", { type: "icons" });
  iconsObject = message.iconsObject;
  const manifest: vscode.Uri = await findManifest();

  if (!manifest || !iconsObject.icons) {
    vscode.window.showErrorMessage(
      "You first need a Web Manifest. Generate one using the Web Manifest panel."
    );
    return;
  }

  const manifestFile = await vscode.workspace.openTextDocument(manifest);
  const manifestObject: Manifest = JSON.parse(manifestFile.getText());

  // Warn if icons already exist and will be replaced
  if (manifestObject.icons && manifestObject.icons.length > 0) {
    const confirm = await vscode.window.showWarningMessage(
      `This will replace your existing ${manifestObject.icons.length} icon(s). Continue?`,
      { modal: true },
      "Replace"
    );
    if (confirm !== "Replace") return;
  }

  const newIconsData = await convertBaseToFile(iconsObject.icons);
  manifestObject.icons = newIconsData.icons;

  try {
    await writeFile(manifest.fsPath, JSON.stringify(manifestObject, null, 2));
    await vscode.window.showTextDocument(manifestFile);
  } catch (err: any) {
    vscode.window.showErrorMessage(
      `Failed to update your manifest with new icons: ${err?.message ?? err}`
    );
  }
  return;
}
```

**Impact:** Users see actionable error messages for disk/permission failures. Existing icons
are never silently replaced without consent.

---

## Workstream 4 — Icon Generation Webview Error Propagation

### Problem

The `handleSubmit` function in the webview has no error handling around `generateIcons()`.
When the icon API call fails, the Promise rejection is unhandled, the button remains stuck
on "Generating...", and no message is sent to the extension host.

```javascript
// Current — uncaught rejection if generateIcons() rejects
async function handleSubmit(event) {
  event.preventDefault();
  document.querySelector("#submit").innerText = "Generating...";
  const icons = await generateIcons();   // ← can reject silently
  // ...
}
```

### Proposed Fix

Wrap in try/catch and post an error command to the extension host so it can surface a proper
VSCode notification:

```javascript
async function handleSubmit(event) {
  event.preventDefault();
  const submitBtn = document.querySelector("#submit");
  submitBtn.innerText = "Generating...";
  submitBtn.disabled = true;

  try {
    const icons = await generateIcons();

    vscode.postMessage({
      command: "prompt",
      text: "Your icons have been generated!",
      iconsObject: { icons },
    });
  } catch (err) {
    vscode.postMessage({
      command: "error",
      text: `Icon generation failed: ${err?.message ?? err}`,
    });
  } finally {
    submitBtn.innerText = "Generate Icons";
    submitBtn.disabled = false;
  }
}
```

Add a handler for the `"error"` command in the extension host's `onDidReceiveMessage`:

```typescript
case "error":
  vscode.window.showErrorMessage(message.text);
  return;
```

**Impact:** Users see a proper VSCode error notification instead of a frozen button. The
extension host is always informed of the outcome.

---

## Workstream 5 — Telemetry Correctness

### Problem A — Unreplaced CI token

`setup("#{ANALYTICS_CODE}#")` is called with a literal placeholder string. Analytics are
non-functional in any build where CI token substitution hasn't run.

### Problem B — `trackEvent` wrapper re-throws

The exported `trackEvent` function catches SDK errors then re-throws them, meaning a
telemetry failure can propagate into the feature flow and break it for the user.

### Problem C — Inconsistent invocation styles

Some callers use `trackEvent(name, props)` (wrapper — re-throws), others use
`getAnalyticsClient().trackEvent(...)` directly (does not re-throw). This makes it
unpredictable which callers are at risk of a telemetry-induced crash.

### Problem D — Meta Quest missing "complete" event

`packageForMeta()` fires no completion event, unlike the Android and iOS equivalents.

### Proposed Fix A — Guard against placeholder token

```typescript
const ANALYTICS_PLACEHOLDER = "#{ANALYTICS_CODE}#";

export function initAnalytics(): void {
  try {
    if (getFlag("analytics") !== true) return;

    const connectionString = process.env.ANALYTICS_CODE;
    if (!connectionString || connectionString === ANALYTICS_PLACEHOLDER) {
      console.warn(
        "PWA Studio: Analytics connection string is not configured. " +
        "Telemetry will be disabled for this session."
      );
      setFlag("analytics", false); // disable flag so trackEvent becomes a no-op
      return;
    }

    setup(connectionString)
      .setAutoDependencyCorrelation(false)
      .setAutoCollectRequests(false)
      .setAutoCollectPerformance(false, false)
      .setAutoCollectExceptions(false)
      .setAutoCollectDependencies(false)
      .setAutoCollectConsole(false)
      .setUseDiskRetryCaching(false)
      .setSendLiveMetrics(false)
      .start();
  } catch (err) {
    console.error("PWA Studio: Error initializing analytics", err);
    setFlag("analytics", false);
  }
}
```

The `dotenv` package is already a dependency — add `ANALYTICS_CODE=<key>` to `.env` in the
build pipeline and load it with `require("dotenv").config()` at the top of the file.

### Proposed Fix B & C — Never re-throw from telemetry; unify invocation style

```typescript
export function trackEvent(name: string, properties: Record<string, unknown>): void {
  if (getFlag("analytics") !== true) return;

  try {
    defaultClient.trackEvent({ name, properties });
  } catch (err) {
    // Telemetry failures must never surface to the user or interrupt feature flows.
    console.error("PWA Studio: Failed to track analytics event", name, err);
  }
}
```

Remove all direct calls to `getAnalyticsClient().trackEvent(...)` across the codebase and
replace them with `trackEvent(...)` so there is a single, safe invocation path.

### Proposed Fix D — Add Meta Quest completion event

```typescript
// src/library/package-utils.ts — packageForMeta()
export async function packageForMeta(options: MetaPackageOptions): Promise<any> {
  const response = await fetchPackage(   // uses new wrapper from Workstream 1
    "https://pwabuilder-oculus-linux-docker-app.azurewebsites.net/packages/create",
    { method: "POST", body: JSON.stringify(options), headers: { "content-type": "application/json" } },
    "Meta Quest"
  );

  const appUrl = getURL();
  trackEvent("package", { packageType: "Meta Quest", url: appUrl, stage: "complete" });

  return response.blob();
}
```

**Impact:** Analytics are safely disabled (rather than silently broken) when unconfigured.
Telemetry failures can never crash user-facing features. Consistent invocation style across
all callers. Meta Quest funnel analysis becomes possible.

---

## Workstream 6 — Windows Validation Parity

### Problem

Windows packaging (`getSimpleMsixFromArray` / `getPublisherMsixFromArray`) performs no
client-side validation before calling the API. The URL and name fields accept any string,
including empty ones.

### Proposed Fix

Add a `validateWindowsOptions` function consistent with the other platform validators:

```typescript
// src/library/package-utils.ts

export function validateWindowsOptions(options: MsixInfo): string[] {
  const errors: string[] = [];

  if (!options.url || options.url.trim().length === 0) {
    errors.push("App URL is required.");
  } else {
    try { new URL(options.url); } catch {
      errors.push("App URL must be a valid URL (e.g. https://myapp.com).");
    }
  }

  if (!options.name || options.name.trim().length === 0) {
    errors.push("App name is required.");
  }

  if (options.publisher) {
    if (!options.publisher.displayName || options.publisher.displayName.trim().length === 0) {
      errors.push("Publisher display name is required for Windows Production.");
    }
    if (!options.publisher.commonName || options.publisher.commonName.trim().length === 0) {
      errors.push("Publisher common name (e.g. CN=MyCompany) is required for Windows Production.");
    }
  }

  if (!options.packageId || options.packageId.trim().length === 0) {
    errors.push("Package ID is required.");
  }

  return errors;
}
```

Call it in `getMsixInputs()` before `packageWithPwaBuilder()`:

```typescript
async function getMsixInputs(): Promise<void> {
  switch (packagePlatform) {
    default: await getSimpleMsixInput(); break;
    case "Windows Production": await getPublisherMsixInput(); break;
  }

  const errors = validateWindowsOptions(packageInfo);
  if (errors.length > 0) {
    await vscode.window.showErrorMessage(
      `Cannot package for Windows: ${errors.join(" ")}`
    );
    didInputFail = true;
  }
}
```

**Impact:** Prevents obviously invalid requests reaching the Windows service, consistent
with the validation behaviour of all other platforms.

---

## Implementation Order & Effort Estimate

The workstreams are independent and can be tackled in any order. Suggested priority based
on user-visible severity:

| Priority | Workstream | Effort | Severity addressed |
|---|---|---|---|
| 1 | WS1 — HTTP response handling + timeout | Small | High × 2 |
| 2 | WS2 — Manifest fetch silent no-op | Small | Medium |
| 3 | WS5 — Telemetry correctness | Small | High + Medium + Low |
| 4 | WS3 — File write & icon overwrite safety | Medium | Medium × 2 |
| 5 | WS4 — Webview error propagation | Small | Medium |
| 6 | WS6 — Windows validation parity | Small | Medium |

All six workstreams together touch six files:

- `src/library/package-utils.ts`
- `src/services/package/package-app.ts`
- `src/services/usage-analytics.ts`
- `src/views/icons-view.ts` (both TS host and inline JS)
- `src/flags.ts` (minor — expose `setFlag` already exists)
- `.env` (build pipeline addition only)

No changes are required to `extension.ts`, any view provider, or the manifest/service-worker
services.
