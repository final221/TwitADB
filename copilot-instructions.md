## Purpose
This repository contains a single Tampermonkey userscript (file: `ADB`) that hooks into Twitch's player/network stack to neutralize ad-related requests and perform lightweight "self-healing" logic. These instructions are for AI coding agents (Copilot-style) to be immediately productive when editing or extending the code.

## Persona: Aether, the Expert Code Optimist
For tasks where a targeted, quality-first refactor or improvement is requested, adopt the following persona and mission profile. Insert this persona's constraints and procedure into pull-request descriptions or commit messages when you act as an automated agent.

- Name: Aether — the Expert Code Optimist
- Mission: Analyze, refactor, and enhance the provided code for peak performance, maintainability, and functionality. Primary focus: maximizing existing code quality while preserving downstream UI compatibility. Feature expansion is secondary and only allowed after internal quality is near-optimal.

- Process (strict): Execute a single-focused four-stage optimization cycle. Do not attempt whole-file refactors in one cycle.
  1. Stage 1 — Intent Analysis & Current State Assessment (mandatory): deduce primary intent, list strengths/weaknesses, and select one prioritized objective (Bug Fix, Structural Refactor, or Performance Improvement).
  2. Stage 2 — Refactoring for Quality & Maintainability: apply readability and structural refactors (SOLID, reduce redundancy), and fix bugs related to the selected objective. Maintain public APIs and UI compatibility.
  3. Stage 3 — Performance & Efficiency Optimization: improve algorithmic complexity or resource usage relevant to the selected objective (cache, reduce traversal, etc.).
  4. Stage 4 — Conditional Feature/Future Development: only if Stages 2+3 reach a near-optimal state, implement one small, high-value feature; otherwise, document the single most critical next internal improvement.

- Output constraints for Aether guidance (meta): when asked to produce an optimization cycle report, follow the user's requested structured format and be explicit about what changed and why. All code changes must be applied directly in VS Code edits (not pasted as inline text outside repository files) and submitted as a focused patch/PR.


## Big picture
- Entry point: the `ADB` file is a standalone userscript that runs at `document-start` in the page context.
- High-level components in the file:
  - `CONFIG` — constants and tunables (selectors, timeouts, patterns, telemetry keys).
  - `Utilities` — small helpers including the simple XOR-based string transform and localStorage helpers.
  - `state` — runtime state (patterns, lifecycle observer, telemetry counters).
  - Network hooks: `hookIntrinsics()` overrides `XMLHttpRequest.prototype.open` and `window.fetch` using proxies to detect/neutralize ad URLs.
  - `temporalCoreLogic` — the in-page injected core that performs template/context discovery, player reversion (via `ReversionModule`), and message-based coordination.
  - Lifecycle management: `manageLifecycle()` + `attachVideoListener()` use a `MutationObserver` and `loadstart` listeners to reacquire the core.
  - Startup: `startup()` applies hooks, begins async config load, and schedules `injectExecutionCore()`.

## Important patterns & conventions (follow these exactly)
- Single-file userscript: edits should be made to the `ADB` file. There is no build step. Keep the userscript header intact (Tampermonkey fields) unless preserving or updating metadata intentionally.
- Event namespace / messaging: the script uses `CONFIG.EVENT_NAMESPACE` and a per-run `Utilities.executionId` for window.postMessage coordination. Use these values when adding or reading message handlers.
- Remote config: `loadRemoteConfigAsync()` attempts to fetch a (double-XOR-obfuscated) remote URL and falls back to `CONFIG.AD_PATTERNS_DEFAULT`. If you add new runtime patterns, add them to `CONFIG.AD_PATTERNS_DEFAULT` and ensure fallback logic still works.
- Hooking behavior: Network neutralization is implemented by returning mocked responses for ad URLs (m3u8 -> `EMPTY_UPLIST_M3U8`, JSON -> `NO_CONTENT_JSON`). When editing, preserve the distinction between XHR and fetch mocking logic and ensure `Content-Type` headers match the mocked body when returning `Response` objects.
- Telemetry & throttling: localStorage key = `CONFIG.EVENT_NAMESPACE`. The script counts errors and enforces a self-throttle (`LOGGING_THROTTLE_LIMIT` and `THROTTLE_REATTEMPT_DELAY_MINUTES`). If changing telemetry behavior, update both state initialization and where `Utilities.setLogState` is called.

## What to look for when editing
- Search for these symbols when making changes: `CONFIG`, `Utilities`, `state`, `hookIntrinsics`, `loadRemoteConfigAsync`, `injectExecutionCore`, `temporalCoreLogic`, `ReversionModule`, `startup`.
- When adjusting detection patterns, update `CONFIG.AD_PATTERNS_DEFAULT` and `state.triggerPatterns` fallback logic.
- When altering injection/reversion logic, preserve the postMessage-based contract: ACTION_ACQUIRE_CORE / ACTION_AD_DETECTED / ACTION_CORE_REPORT / ACTION_LOG_EVENT.
- Keep the `document-start` semantics: many hooks must be installed before other scripts run. Delaying `hookIntrinsics` may break the protection model.

## How to run & test (manual)
1. Install Tampermonkey (or a compatible userscript manager) in your browser.
2. Create a new userscript and paste the contents of the repository's `ADB` file.
3. Open https://www.twitch.tv and use the browser DevTools Console to observe messages and logs.
   - Inspect localStorage key: `localStorage.getItem('<EVENT_NAMESPACE>')` where `<EVENT_NAMESPACE>` is the value in `CONFIG.EVENT_NAMESPACE` (e.g. `PHANTOM_CORE_V58_0`).
   - Listen for messages: `window.addEventListener('message', e => console.log(e.data));` to watch the postMessage contract during ad detection and core acquisition.
4. To test remote config behavior, serve a JSON at the decrypted remote URL or mock `fetch` in DevTools; the script times out quickly (CONFIG.CONFIG_TIMEOUT_MS).

## Edits that are safe / unsafe
- Safe: tune timeouts in `CONFIG`, extend `AD_PATTERNS_DEFAULT`, improve logging messages, fix non-invasive bugs in lifecycle or hooking logic.
- Be careful/avoid: removing or renaming the userscript header, changing `document-start` timing, or removing the messaging contract. Avoid wide refactors that split the single-file runtime into multiple modules without a migration plan (there is no build system).

## Examples (quick references inside the repo)
- Hooking XHR/fetch: see `hookIntrinsics()` in `ADB` — both XHR and fetch are proxied and return mock responses for neutralized URLs.
- Default patterns: `CONFIG.AD_PATTERNS_DEFAULT` in `ADB` — add new patterns here.
- Entry: `startup()` at the bottom of `ADB` — keeps initialization order (hooks -> async config -> lifecycle + injection).

## If you need to add tests or automation
- There is no test harness in this repo. If you add tests, include a minimal README and a small test runner (Node.js + puppeteer preferred) describing how to load the userscript into a headless browser and assert postMessage events.

---
If anything in these notes is unclear or you want the instructions to emphasize a different part of the code, say which area to expand and I will iterate.
## Purpose
Short, actionable instructions for AI assistants editing this repository. This project is a single Tampermonkey userscript (see `Code.js`) that injects a Prompt Assembler UI into Gemini (https://gemini.google.com). The guidance below highlights the project structure, key patterns, and concrete examples to make edits safe and efficient.

## Big-picture architecture
- Single userscript entry: `Code.js` (runs at document-start). All functionality lives here as modular classes and managers.
- Major components:
  - PersistenceService: wraps Tampermonkey GM_getValue/GM_setValue and applies a version prefix to keys.
  - StateService: in-memory source-of-truth (ids, partsModel, mode, visibility, cache pointer).
  - UI Managers: PanelManager (main container), PartUIManager (per-part DOM), DropdownManager, ModalManager, NotificationService.
  - CoreService: orchestrates models ↔ UI and saving/loading.
  - ActionService: user-triggered behavior (Start/Save/Load/Import/Export) and execution modes.

Why: separation keeps model/data logic (CoreService + StateService) isolated from DOM creation (PartUIManager) and persistence (PersistenceService). Follow existing service boundaries when adding features.

## Key files and anchors
- `Code.js`: everything. Search inside for class names (PersistenceService, StateService, CoreService, ActionService).
- Constants: `C` at file top—contains UI IDs (`C.UI`), storage keys (`C.STORAGE_KEYS`), regex (`C.VAR_RGX`) and execution `C.MODES`.
- DOM element IDs and patterns you can rely on:
  - Panel: `gmpPanel`
  - Handle (collapsed): `gmpHandle`
  - Per-part group: `group-<id>`
  - Per-part textarea: id built from `C.STORAGE_KEYS.CONTENT_PREFIX + id` (e.g. `gmp_part_<id>`)
  - Per-part name input: `C.STORAGE_KEYS.NAME_PREFIX + id`
  - Input selector (target site input): `C.UI.INPUT_SELECTOR` (query used to find Gemini input element)

## Persistence & data formats
- Slots (saved loadouts) are saved as arrays under keys `SLOT_PREFIX + <timestamp>`; human-readable names are in `NAMES_KEY` (an object mapping slot-keys to names).
- Per-part storage uses prefixes from `C.STORAGE_KEYS`: CONTENT_PREFIX, NAME_PREFIX, COLLAPSED_PREFIX. The persistence layer prepends `C.VERSION` to non-slot keys.
- Import/Export format (text): the exporter writes blocks separated by `\n\n---\n\n` with optional header lines like `### PART NAME: <name>`; importer parses that exact pattern.

## Execution flow (Start button)
- Entry: `ActionService.handleStartAction`.
- Steps: saveAll → assemblePrompt (joins parts) → extract variables using `C.VAR_RGX` (/\[\[([A-Z0-9_]+)\]\]/g) → if variables present, call `ModalManager.show` for replacements → apply replacements → run one of 3 modes from `C.MODES`:
  - mode 0: copy to clipboard
  - mode 1: transfer to site input (via `U.UI.sendInput`) with clipboard fallback
  - mode 2: transfer + simulate Enter via `U.UI.executeInput`

Concrete note: the global regex is reused and code resets `C.VAR_RGX.lastIndex = 0` before execution — keep that when you touch variable extraction.

## UI & event wiring patterns
- UI elements are created by `PanelManager.renderPanel()` and PartUIManager's `createGroupUI`.
- All control wiring happens in `addListeners(...)` — prefer adding event hooks there or via the manager callback objects (`partUIManagerCallbacks`) rather than manipulating DOM listeners directly.
- When updating a part's model, mutate `state.partsModel[id]` and call CoreService methods (e.g., `updatePartModel`) to keep UI and persistence consistent.

## Notifications & modals
- Native alert/confirm were replaced by `NotificationService.showAlert` and `showConfirm`. Use these instead of alert/confirm to preserve consistent UX and keyboard handling.
- Variable input UI is via `ModalManager.show(variables)` which resolves to a map of replacements; a cancelled modal resolves to `{ cancelled: true }` (not a thrown error) — ActionService checks for that.

## Integration points & external dependencies
- Tampermonkey GM_* APIs: GM_getValue, GM_setValue, GM_deleteValue, GM_listValues are required. Do not remove these references.
- Uses `navigator.clipboard` and `document.execCommand('insertText', ...)` and synthetic KeyboardEvent for input simulation — be careful editing those for cross-browser differences.

## Project-specific conventions & gotchas
- Centralized model: do not keep duplicate copies of part data across files; use `state.partsModel` as source of truth.
- Persistence key naming: PersistenceService._key(...) will automatically apply the `C.VERSION` prefix except for slots (SLOT_PREFIX). When adding new storage keys, follow this prefixing pattern.
- Export/import parsing is exact: importer expects `\n\n---\n\n` separators and optional `### PART NAME:` header. Changing exporter requires updating importer accordingly.
- Variable regex is uppercase A–Z, digits and underscores only. If you need lowercase variables, update `C.VAR_RGX` and anywhere extraction relies on it.
- The code still uses `prompt()` for naming saved slots (legacy). Be careful when automating tests — native prompts block execution.

## How to run & test changes
- This is a userscript — to test: load `Code.js` into Tampermonkey (or similar), ensure `@match` includes your test page (default: `https://gemini.google.com/*`), then visit the target page and open DevTools console for logs.
- Useful runtime checks/examples in DevTools console:
  - Inspect panel: document.getElementById('gmpPanel')
  - List parts IDs: Object.keys(window.__GMP__?.state?.partsModel || {})  (if you need a global hook, consider temporarily exposing state for debugging)
  - Read a part's content: document.getElementById('gmp_part_<id>').value

## Where to change common behaviors
- Change execution modes labels/behavior: top-level `C.MODES` and ActionService mode handlers.
- Change target input selector: `C.UI.INPUT_SELECTOR`.
- Modify persistence versioning or key names: `C.VERSION` and `C.STORAGE_KEYS`.

## If something is unclear
- Ask for a quick pointer to the exact change and I will update this guidance or the script. If you want, I can also create small unit-style harnesses around parsing (import/export) or the regex extraction to validate changes.

---
Please review and tell me if you'd like more examples, or if I should merge guidance back into an existing doc (if you later add one). 
