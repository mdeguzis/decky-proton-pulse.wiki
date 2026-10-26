# API Reference

This page covers all APIs used by Proton Pulse: the JavaScript module API for `proton-pulse-web`, the Supabase REST layer, the plugin's Python callables, and the Steam CEF APIs. The JS Modules section documents exported functions organized by source file; trivial getters, plain constants, and unexported helpers are omitted.

---

Plugin backend calls for compatibility tools (install, usage, auto-trim, setting a game's tool) are listed in the code map on [[Compatibility Tools]].

## JS Modules

## js/shared/scoring.js

Scoring logic and report tiering shared across multiple pages. All public concepts derive from `scoring-info.json`, which is itself exported from the plugin's `src/lib/scoring.ts` (single source of truth). Loaded as a classic script before page modules so its exports are available globally.

### `loadScoringInfo()`

```js
async function loadScoringInfo(): Promise<object|null>
```

Fetches and caches the scoring config from `scoring-info.json`. Subsequent calls return the cached value without re-fetching.

**Parameters:** none

**Returns:** `Promise<object|null>` - Parsed config object on success, or `null` if the fetch fails.

---

### `deriveRatingFromState(s)`

```js
function deriveRatingFromState(s): 'platinum'|'gold'|'silver'|'bronze'|'borked'|null
```

Derives a Pulse tier string from a report form state object. Counts active fault keys to pick between bronze/silver/gold, then uses tinkering method presence to distinguish gold from platinum.

| Name | Type | Description |
|------|------|-------------|
| `s` | `object` | Form state with `canInstall`, `canStart`, `canPlay`, `verdict`, `faults`, `tinkeringMethods`, `verdictOob`. |

**Returns:** `'platinum'|'gold'|'silver'|'bronze'|'borked'|null` - Derived tier string, or `null` if a rating cannot be inferred from the current state.

---

### `inferProtonType(version)`

```js
function inferProtonType(version): 'ge'|'native'|'current'|null
```

Classifies a Proton version string as `'ge'`, `'native'`, `'current'`, or `null`.

| Name | Type | Description |
|------|------|-------------|
| `version` | `string` | Raw Proton version string from a report. |

**Returns:** `'ge'|'native'|'current'|null`

---

### `populateScoringTooltip(el)`

```js
async function populateScoringTooltip(el): Promise<void>
```

Populates the `#rating-info-content` element inside `el` with scoring methodology HTML. Idempotent - sets `dataset.loaded` to skip re-renders.

| Name | Type | Description |
|------|------|-------------|
| `el` | `HTMLElement` | Container element that holds `#rating-info-content`. |

**Returns:** `Promise<void>`

---

### `tierFromReports(reports)`

```js
function tierFromReports(reports): 'platinum'|'gold'|'silver'|'bronze'|'borked'|'pending'
```

Returns the highest tier present in a set of reports using the canonical `platinum > gold > silver > bronze > borked` order. Returns `'pending'` if the array is empty.

| Name | Type | Description |
|------|------|-------------|
| `reports` | `Array<{rating: string}>` | Report objects with a `rating` field. |

**Returns:** `'platinum'|'gold'|'silver'|'bronze'|'borked'|'pending'`

---

### `pulseTierFromReports(nativeReports, protonDbCount?)`

```js
function pulseTierFromReports(
  nativeReports: Array<{rating: string, timestamp: number}>,
  protonDbCount?: number
): { tier: string, count: number, confidence: string, confidencePct?: number, confidenceNote: string }
```

Computes a weighted aggregate tier and confidence level for a game. Pulse reports are recency-weighted and ProtonDB report count contributes fractionally (0.2x) to the confidence calculation.

| Name | Type | Description |
|------|------|-------------|
| `nativeReports` | `Array<{rating: string, timestamp: number}>` | Pulse reports for the game. |
| `protonDbCount` | `number` (optional, default `0`) | Number of ProtonDB reports for the game (count only). |

**Returns:** Object with `tier`, `count`, `confidence` (`'high'|'medium'|'low'|'none'`), `confidencePct` (0-100), and `confidenceNote` string.

---

### `estimateScore(r)`

```js
function estimateScore(r): number
```

Returns a single numeric relevance score (0-100) for a report. Convenience wrapper around `estimateScoreBreakdown`.

| Name | Type | Description |
|------|------|-------------|
| `r` | `object` | Report object with at least `.rating` and `.timestamp`. |

**Returns:** `number` - Score from 0 to 100.

---

### `estimateScoreBreakdown(r)`

```js
function estimateScoreBreakdown(r): { total: number, factors: Array<{label: string, detail: string, value: number}>, meta: object }
```

Same math as `estimateScore` but also returns per-factor contributions. Runs a simplified subset of the plugin's `computeConfidence` without GPU/OS/kernel matching (the web viewer lacks local hardware info).

| Name | Type | Description |
|------|------|-------------|
| `r` | `object` | Report object with at least `.rating` and `.timestamp`. |

**Returns:** Object with `total` score, `factors` array (label, detail, value per factor), and `meta` (raw pre-cap value, days old, cappedAtZero flag).

---

## js/lib/scoring/gameStats.js

Per-game stats engine shared between the web UI and the Decky plugin (synced via `make sync-scoring`). Pure functions only - no DOM, no fetch. All functions accept `allReports` as an array of objects with `.rating`, `.timestamp`, and optional `.protonVersion` / `.launchOptions`.

### `isPositive(rating)`

```js
function isPositive(rating): boolean
```

Returns `true` if `rating` is a positive compatibility outcome (platinum, gold, or silver).

| Name | Type | Description |
|------|------|-------------|
| `rating` | `string` | Tier string to check. |

**Returns:** `boolean`

---

### `isNegative(rating)`

```js
function isNegative(rating): boolean
```

Returns `true` if `rating` is a negative compatibility outcome (bronze or borked).

| Name | Type | Description |
|------|------|-------------|
| `rating` | `string` | Tier string to check. |

**Returns:** `boolean`

---

### `ageDays(ts, now)`

```js
function ageDays(ts: number|null, now: number): number|null
```

Returns the age of a Unix timestamp in whole days relative to `now`, or `null` if `ts` is falsy.

| Name | Type | Description |
|------|------|-------------|
| `ts` | `number\|null` | Unix timestamp in seconds. |
| `now` | `number` | Current time in seconds. |

**Returns:** `number|null`

---

### `computeMonthlyReports(allReports)`

```js
function computeMonthlyReports(allReports): Array<{month: string, positive: number, negative: number}>
```

Buckets reports by calendar month and counts positive vs negative ratings. Returns an array sorted chronologically, one entry per month that has at least one report.

| Name | Type | Description |
|------|------|-------------|
| `allReports` | `Array<{rating: string, timestamp: number}>` | All report objects for the game. |

**Returns:** `Array<{month: string, positive: number, negative: number}>` - Month keys are `'YYYY-MM'` strings.

---

### `computeWorkingStatus(allReports, now)`

```js
function computeWorkingStatus(
  allReports: Array<{rating: string, timestamp: number}>,
  now: number
): { status: 'working'|'not_working'|'mixed'|'unknown', confidence: 'high'|'medium'|'low', recently_broken: boolean, timeframe_days: number, last_positive_report_age: number|null }
```

Determines whether a game is currently working based on reports from the last 90 days. Sets `recently_broken` if the last 30 days flipped negative while the broader 90-day window was mostly positive.

| Name | Type | Description |
|------|------|-------------|
| `allReports` | `Array<{rating: string, timestamp: number}>` | All report objects for the game. |
| `now` | `number` | Current time in seconds. |

**Returns:** Object with `status`, `confidence`, `recently_broken`, `timeframe_days`, and `last_positive_report_age` (days, across all reports).

---

### `computeFreshness(allReports, now)`

```js
function computeFreshness(
  allReports: Array<{timestamp: number}>,
  now: number
): { label: string, latest_report_age: number|null, is_stale: boolean }
```

Returns a human-readable freshness label and the age of the most recent report. Labels: `'Very fresh'` (<30d), `'Fresh'` (<90d), `'Aging'` (<180d), `'Old'` (<365d), `'Stale'` (>=365d).

| Name | Type | Description |
|------|------|-------------|
| `allReports` | `Array<{timestamp: number}>` | All report objects for the game. |
| `now` | `number` | Current time in seconds. |

**Returns:** `{ label: string, latest_report_age: number|null, is_stale: boolean }`

---

### `computeSettingsTips(allReports, configs)`

```js
function computeSettingsTips(
  allReports: Array<{rating: string, launchOptions?: string}>,
  configs: Array<{launchOptions?: string, launch_options?: string}>
): Array<{flag: string, cnt: number, pct: number}>
```

Extracts the most common launch option flags from positive (platinum/gold/silver) reports and configs. Returns at most 15 entries sorted by frequency.

| Name | Type | Description |
|------|------|-------------|
| `allReports` | `Array<{rating: string, launchOptions?: string}>` | All report objects for the game. |
| `configs` | `Array<{launchOptions?: string, launch_options?: string}>` | Saved launch configs for the game. |

**Returns:** `Array<{flag: string, cnt: number, pct: number}>` - Sorted descending by count.

---

### `computeGameStats(allReports, configs)`

```js
function computeGameStats(allReports, configs): object
```

Main entry point. Computes the full per-game compatibility stats object including rating distribution, confidence score, trend direction, per-Proton-version success percentages, launch flag frequency, working status, freshness, monthly chart data, and settings tips.

| Name | Type | Description |
|------|------|-------------|
| `allReports` | `Array<{rating: string, timestamp: number, protonVersion?: string, launchOptions?: string}>` | All report objects for the game. |
| `configs` | `Array<{launchOptions?: string, launch_options?: string}>` | Saved launch configs for the game. |

**Returns:** Object with the following fields:

| Field | Type | Description |
|-------|------|-------------|
| `confidencePct` | `number` | 0-95 score (sample size 45% + consistency 35% + freshness 20%). |
| `confFactors` | `Array` | Per-factor breakdown for the confidence score. |
| `trendDir` | `string` | `'improving'|'declining'|'stable'|'insufficient'` |
| `trendDiff` | `number` | Average rating delta between recent (0-90d) and prior (90-270d) windows. |
| `recentPositiveRatio` | `number\|null` | Fraction of recent reports that are positive. |
| `olderPositiveRatio` | `number\|null` | Fraction of prior-window reports that are positive. |
| `recentCount` | `number` | Report count in the 0-90d window. |
| `priorCount` | `number` | Report count in the 90-270d window. |
| `versionStats` | `Array<{ver, total, pct}>` | Per-Proton-version success rates, top 8. |
| `launchFlags` | `Array<{flag, cnt, pct}>` | Launch flag frequency across all sources, top 10. |
| `ratingCounts` | `object` | Raw count per tier (`platinum`, `gold`, `silver`, `bronze`, `borked`). |
| `totalReports` | `number` | Total number of reports. |
| `monthly` | `Array` | Output of `computeMonthlyReports`. |
| `workingStatus` | `object` | Output of `computeWorkingStatus`. |
| `freshness` | `object` | Output of `computeFreshness`. |
| `settingsTips` | `Array` | Output of `computeSettingsTips`. |

---

## js/app/utils.js

Pure helper functions for formatting, escaping, deduplication, and data shaping used across the app page. No DOM writes or network calls.

### `normalizeOs(raw)`

```js
function normalizeOs(raw: string|null|undefined): string
```

Normalizes a raw OS version string into a short human-readable label. Strips parenthetical suffixes, edition words (LTS, Holo, Core, etc.), and trailing patch numbers.

| Name | Type | Description |
|------|------|-------------|
| `raw` | `string\|null\|undefined` | Raw OS string from a report or sysinfo dump. |

**Returns:** `string` - Cleaned OS label, or `''` if nothing useful remains.

---

### `latestPerApp(rows)`

```js
function latestPerApp(rows: Array<Object>): Array<Object>
```

Reduces a list of report rows to one row per app, keeping the most recently updated entry. Accepts both `snake_case` (`app_id`) and `camelCase` (`appId`) keys.

| Name | Type | Description |
|------|------|-------------|
| `rows` | `Array<Object>` | Report rows, each with an app identifier and timestamp fields. |

**Returns:** `Array<Object>` - Deduplicated rows, one per unique app ID.

---

### `withTimeout(promise, ms, fallback)`

```js
function withTimeout<T>(promise: Promise<T>, ms: number, fallback: T): Promise<T>
```

Races a promise against a timer, resolving with `fallback` if the timer fires first.

| Name | Type | Description |
|------|------|-------------|
| `promise` | `Promise<T>` | The operation to race. |
| `ms` | `number` | Timeout in milliseconds. |
| `fallback` | `T` | Value returned when the timeout fires first. |

**Returns:** `Promise<T>`

---

### `latestPerClient(rows)`

```js
function latestPerClient(rows: Array<Object>): Array<Object>
```

Reduces a list of vote/config rows to one row per voter/client, keeping the most recently updated entry. Falls back to a random key for rows without a stable `voter_id` or `clientId`.

| Name | Type | Description |
|------|------|-------------|
| `rows` | `Array<Object>` | Rows with optional `voter_id`, `config.clientId`, and `updated_at`. |

**Returns:** `Array<Object>` - Deduplicated rows, one per client.

---

### `fmtDuration(d)`

```js
function fmtDuration(d: string): string|null
```

Converts a ProtonDB play-duration enum value to a human-readable string.

| Name | Type | Description |
|------|------|-------------|
| `d` | `string` | Enum value: `'underOneHour'`, `'oneToFourHours'`, `'fourToTenHours'`, or `'overTenHours'`. |

**Returns:** `string|null` - Display label, or the raw value if unrecognized, or `null` if falsy.

---

### `fmtMinutes(m)`

```js
function fmtMinutes(m: number): string
```

Formats a playtime value in minutes to a short display string. Returns `'< 1 min'` for zero/falsy, minutes for values under 60, and hours for larger values.

| Name | Type | Description |
|------|------|-------------|
| `m` | `number` | Playtime in minutes. |

**Returns:** `string` - e.g. `'42 min'`, `'2.5 hr'`, `'14 hr'`.

---

### `reportKey(r)`

```js
function reportKey(r: Object): string
```

Builds a short deduplication key for a ProtonDB report object by combining timestamp, GPU prefix, and Proton version prefix.

| Name | Type | Description |
|------|------|-------------|
| `r` | `Object` | Report object with `timestamp`, `gpu`, and `protonVersion` fields. |

**Returns:** `string`

---

### `daysAgo(ts)`

```js
function daysAgo(ts: number): string
```

Returns a human-readable relative time string for a Unix timestamp.

| Name | Type | Description |
|------|------|-------------|
| `ts` | `number` | Unix timestamp in seconds. |

**Returns:** `string` - `'today'`, `'1 day ago'`, or `'N days ago'`.

---

### `utcStamp(ts)`

```js
function utcStamp(ts: number): string
```

Formats a Unix timestamp as a UTC datetime string.

| Name | Type | Description |
|------|------|-------------|
| `ts` | `number` | Unix timestamp in seconds. |

**Returns:** `string` - Format: `'YYYY-MM-DD HH:MM:SS UTC'`.

---

### `confColor(s)`

```js
function confColor(s: number): string
```

Returns a background color for a confidence score badge. Colors stay in the Steam cyan/blue family so they never conflict with tier badge colors.

| Name | Type | Description |
|------|------|-------------|
| `s` | `number` | Confidence score (0-10). |

**Returns:** `string` - CSS hex color.

---

### `confTextColor(s)`

```js
function confTextColor(s: number): string
```

Returns an accessible text color to pair with `confColor` at a given score. Dark text on bright cyan (score >= 7); light text on darker shades below that.

| Name | Type | Description |
|------|------|-------------|
| `s` | `number` | Confidence score (0-10). |

**Returns:** `string` - CSS hex color.

---

### `truncate(s, n)`

```js
function truncate(s: string, n: number): string
```

Truncates a string to `n` characters, appending `'...'` if it was cut.

| Name | Type | Description |
|------|------|-------------|
| `s` | `string` | Input string. |
| `n` | `number` | Max character length before truncation. |

**Returns:** `string`

---

### `esc(s)`

```js
function esc(s: string): string
```

HTML-escapes a string using the browser's built-in text encoder. Safe for inserting untrusted content into `innerHTML` contexts.

| Name | Type | Description |
|------|------|-------------|
| `s` | `string` | Input string to escape. |

**Returns:** `string` - HTML-escaped string.

---

### `cfgNa(s)`

```js
function cfgNa(s: string|null|undefined): string
```

Returns `s` if truthy, or the `NA_SPAN` placeholder HTML (`<span>Not available</span>`).

| Name | Type | Description |
|------|------|-------------|
| `s` | `string\|null\|undefined` | Value to check. |

**Returns:** `string` - The value or the NA placeholder HTML.

---

### `downloadJson(obj, prefix)`

```js
function downloadJson(obj: Object, prefix: string): void
```

Triggers a browser download of `obj` serialized as pretty-printed JSON. The filename is `<prefix>.json` with non-filename-safe characters replaced by `_`.

| Name | Type | Description |
|------|------|-------------|
| `obj` | `Object` | Data to serialize. |
| `prefix` | `string` | Base name for the downloaded file (without extension). |

**Returns:** `void`

---

### `configKey(c)`

```js
function configKey(c: Object): string
```

Derives a stable string key for a config object, preferring `configId` over `clientId`.

| Name | Type | Description |
|------|------|-------------|
| `c` | `Object` | Config object with optional `configId` and `clientId` fields. |

**Returns:** `string` - Key in the form `'cfg:<id>'`.

---

### `hashReportKey(s)`

```js
function hashReportKey(s: string): string
```

Hashes a string to a short 7-char hex identifier using the djb2 algorithm. Used to generate stable, URL-safe IDs from report key strings without a crypto dependency.

| Name | Type | Description |
|------|------|-------------|
| `s` | `string` | Input string (typically from `reportKey`). |

**Returns:** `string` - `'h'` followed by up to 7 lowercase hex characters.

---

## js/profile/utils.js

Pure helpers for the profile page: session readers, Steam sysinfo parsing, system label inference, localStorage persistence, HTML escaping, and report row shaping. No DOM writes or network calls.

### `getSteamIdFromSession(session)`

```js
function getSteamIdFromSession(session: Object|null): string|null
```

Extracts the Steam ID from a Supabase session object. Checks `user_metadata.steam_id` first, then `provider_id` and `sub` as fallbacks.

| Name | Type | Description |
|------|------|-------------|
| `session` | `Object\|null` | Supabase session object. |

**Returns:** `string|null` - Steam ID string, or `null` if not found.

---

### `getProtonPulseUserIdFromSession(session)`

```js
function getProtonPulseUserIdFromSession(session: Object|null): string|null
```

Returns the Proton Pulse (Supabase) user UUID from a session object.

| Name | Type | Description |
|------|------|-------------|
| `session` | `Object\|null` | Supabase session object. |

**Returns:** `string|null` - UUID string, or `null`.

---

### `getShowUsername()`

```js
function getShowUsername(): boolean
```

Reads the show-username preference from localStorage. Defaults to `true` when the key is absent (a linked Steam account is assumed to want their username visible).

**Parameters:** none

**Returns:** `boolean`

---

### `setShowUsername(val)`

```js
function setShowUsername(val: boolean): void
```

Persists the show-username preference to localStorage.

| Name | Type | Description |
|------|------|-------------|
| `val` | `boolean` | Whether to show the username. |

**Returns:** `void`

---

### `parseSteamSystemInfo(text)`

```js
function parseSteamSystemInfo(text: string): Object
```

Parses a Steam "System Information" text dump (Steam > Help > System Information) into structured hardware fields. Compatible with the ProtonDB browser extension's input format. Intentionally lenient: partial matches populate whatever fields are present.

| Name | Type | Description |
|------|------|-------------|
| `text` | `string` | Raw Steam System Information text. |

**Returns:** `Object` - Parsed hardware fields. Possible keys: `cpu`, `os`, `manufacturer`, `model`, `kernel`, `gpu`, `gpuDriver`, `vramMb` (number), `ram` (string).

---

### `inferGpuVendor(gpuString)`

```js
function inferGpuVendor(gpuString: string): 'nvidia'|'amd'|'intel'|''
```

Infers GPU vendor from a free-text GPU string. Priority order: NVIDIA > AMD > Intel, because some Linux sysinfo outputs mention multiple vendors.

| Name | Type | Description |
|------|------|-------------|
| `gpuString` | `string` | Free-text GPU description. |

**Returns:** `'nvidia'|'amd'|'intel'|''` - Vendor key, or `''` if unrecognized.

---

### `parseUploadedSystem(row)`

```js
function parseUploadedSystem(row: Object): Object
```

Parses a hardware row's `sysinfo_text` field and backfills `gpuVendor` if absent.

| Name | Type | Description |
|------|------|-------------|
| `row` | `Object` | Row object with an optional `sysinfo_text` string. |

**Returns:** `Object` - Parsed hardware fields (same shape as `parseSteamSystemInfo`).

---

### `isGenericSystemLabel(label)`

```js
function isGenericSystemLabel(label: string|null|undefined): boolean
```

Returns `true` when a system label is a generic placeholder (empty, `'unknown'`, `'unnamed'`, `'system'`, `'uploaded system'`, etc.) rather than a meaningful name.

| Name | Type | Description |
|------|------|-------------|
| `label` | `string\|null\|undefined` | System label to check. |

**Returns:** `boolean`

---

### `inferSystemLabel(rowOrParsed)`

```js
function inferSystemLabel(rowOrParsed: Object): string
```

Infers a short human-readable label for a hardware system. Accepts either a raw DB row (with `sysinfo_text`) or an already-parsed object.

Priority order:
1. Steam Deck model name (LCD/OLED) via board manufacturer+model, or APU chipset hints.
2. `'OS-VENDOR-GPU'` dash-joined fallback using available parsed fields.
3. `'Uploaded system'` when nothing parseable is found.

| Name | Type | Description |
|------|------|-------------|
| `rowOrParsed` | `Object` | DB row or pre-parsed hardware object. |

**Returns:** `string` - Short system label.

---

### `summarizeSystem(parsed)`

```js
function summarizeSystem(parsed: Object): string
```

Builds a one-line bullet-separated hardware summary from parsed system fields.

| Name | Type | Description |
|------|------|-------------|
| `parsed` | `Object` | Parsed hardware object (from `parseSteamSystemInfo`). |

**Returns:** `string` - e.g. `'Arch Linux • AMD Ryzen 7 5800X3D • 32 GB'`, or a fallback message when no fields are present.

---

### `getMyHwSourceMeta()`

```js
function getMyHwSourceMeta(): Object|null
```

Reads the hardware-source metadata object from localStorage. Returns `null` on missing key or parse failure.

**Parameters:** none

**Returns:** `Object|null`

---

### `setMyHwSourceMeta(meta)`

```js
function setMyHwSourceMeta(meta: Object|null): void
```

Persists hardware-source metadata to localStorage, or removes the key when `meta` is null/undefined.

| Name | Type | Description |
|------|------|-------------|
| `meta` | `Object\|null` | Metadata object to store, or `null` to clear. |

**Returns:** `void`

---

### `getMyHwFieldOrigins()`

```js
function getMyHwFieldOrigins(): Object
```

Reads the per-field origin map from localStorage. Returns an empty object on missing key or parse failure.

**Parameters:** none

**Returns:** `Object` - Map of field name to origin string.

---

### `setMyHwFieldOrigins(origins)`

```js
function setMyHwFieldOrigins(origins: Object|null): void
```

Persists the full field-origins map to localStorage, or removes the key when the map is empty or falsy.

| Name | Type | Description |
|------|------|-------------|
| `origins` | `Object\|null` | Map of field name to origin, or `null` to clear. |

**Returns:** `void`

---

### `setMyHwFieldOrigin(field, origin)`

```js
function setMyHwFieldOrigin(field: string, origin: string|null|undefined): void
```

Sets or clears the origin for a single hardware field in the persisted map. Passing a falsy `origin` removes the field from the map.

| Name | Type | Description |
|------|------|-------------|
| `field` | `string` | Field name key. |
| `origin` | `string\|null\|undefined` | Origin label, or falsy to delete. |

**Returns:** `void`

---

### `formatSystemUpdated(ts)`

```js
function formatSystemUpdated(ts: string|null|undefined): string
```

Formats an ISO timestamp string for display using the user's locale. Returns `'-'` for falsy input, the raw string if it cannot be parsed, and a locale-formatted datetime string otherwise. Never throws.

| Name | Type | Description |
|------|------|-------------|
| `ts` | `string\|null\|undefined` | ISO 8601 timestamp string. |

**Returns:** `string`

---

### `getWebClientIdProfile()`

```js
function getWebClientIdProfile(): string
```

Returns a stable web client UUID for the profile page, generating and persisting one via localStorage if none exists yet.

**Parameters:** none

**Returns:** `string` - UUID string.

---

### `enabledVarsToText(vars)`

```js
function enabledVarsToText(vars: Object|null): string
```

Serializes an environment-variable map to a newline-delimited `'KEY=VALUE'` string for display in a textarea.

| Name | Type | Description |
|------|------|-------------|
| `vars` | `Object\|null` | Map of env var names to values. |

**Returns:** `string`

---

### `textToEnabledVars(text)`

```js
function textToEnabledVars(text: string): Object
```

Parses a newline-delimited `'KEY=VALUE'` string back into an object. Lines without an `'='` or with an empty key are skipped.

| Name | Type | Description |
|------|------|-------------|
| `text` | `string` | Multi-line textarea content. |

**Returns:** `Object` - Map of env var names to values.

---

### `getMyReportBadges(row)`

```js
function getMyReportBadges(row: Object): Array<{label: string, tone: string}>
```

Derives the list of status badge descriptors for a user's report row.

| Name | Type | Description |
|------|------|-------------|
| `row` | `Object` | Report row with boolean flags: `cloud`, `published`, `unpublished`, `flagged`. |

**Returns:** `Array<{label: string, tone: string}>` - Badge descriptors in display order.

---

### `flaggedMessageHtml(flaggedReason)`

```js
function flaggedMessageHtml(flaggedReason: string|null): string
```

Returns an HTML string explaining why a report was flagged, tailored to the flag reason prefix. Handles `'wordlist:<word> in <field>'` and `'openai:<category>'` prefixes.

| Name | Type | Description |
|------|------|-------------|
| `flaggedReason` | `string\|null` | The `flagged_reason` value from the report row. |

**Returns:** `string` - HTML message string (may contain anchor tags).

---

### `mergeMyReportRows(publishedRows, cloudRows)`

```js
function mergeMyReportRows(
  publishedRows: Array<Object>,
  cloudRows: Array<Object>
): Array<Object>
```

Merges published report rows and cloud-saved rows into a single deduplicated list keyed by `app_id`. Each merged row carries combined status flags: `cloud`, `published`, `unpublished` (cloud-saved but never published), and `flagged`. The result is sorted by `updated_at` descending.

| Name | Type | Description |
|------|------|-------------|
| `publishedRows` | `Array<Object>` | Rows from the published-reports source. |
| `cloudRows` | `Array<Object>` | Rows from the cloud-saves source. |

**Returns:** `Array<Object>` - Merged, deduplicated, sorted report rows.

---

### `getPluginLinkCodeFromLocation(loc?)`

```js
function getPluginLinkCodeFromLocation(loc?: Location): string|null
```

Extracts the `pluginLinkCode` query param from a location object. Checks both the normal query string and the query string embedded inside the hash fragment (e.g. `#/path?pluginLinkCode=abc`).

| Name | Type | Description |
|------|------|-------------|
| `loc` | `Location` (optional, default `window.location`) | Location object to parse. |

**Returns:** `string|null` - The link code, or `null` if absent.

---

## js/app/api/protondb.js

Data-fetching functions for ProtonDB CDN and live API calls. Results are cached in session-scoped Maps or plain objects so repeat page renders do not re-hit the network.

### `fetchCdn(appId)`

```js
async function fetchCdn(appId: string|number): Promise<Array<object>>
```

Fetches the latest ProtonDB CDN report bundle for a game from `${CDN}/${appId}/latest.json`.

| Name | Type | Description |
|------|------|-------------|
| `appId` | `string\|number` | Steam app ID. |

**Returns:** `Promise<Array<object>>` - Array of report objects, or empty array on failure.

---

### `fetchProtonDbLive(appId)`

```js
async function fetchProtonDbLive(appId: string|number): Promise<Array<object>>
```

Fetches a live ProtonDB summary for a single game from the public ProtonDB API. Results are cached in `_protonDbLiveCache` for the session lifetime. Must be user-triggered (e.g. a button click) to avoid rate-limiting the ProtonDB API.

| Name | Type | Description |
|------|------|-------------|
| `appId` | `string\|number` | Steam app ID. |

**Returns:** `Promise<Array<{appId, tier, total, trendingTier, score, source, _liveOnly}>>` - Single-element array with the summary, or empty array on failure or missing data.

---

## js/app/api/reports.js

Supabase-backed functions for fetching Pulse compatibility reports and launch configs.

### `fetchRecentPulseReports()`

```js
async function fetchRecentPulseReports(): Promise<Array<object>>
```

Fetches the 200 most recent Pulse compatibility reports from the `user_configs` table, then deduplicates to one entry per app (most recent per `app_id`), sorted descending by `created_at`.

**Parameters:** none

**Returns:** `Promise<Array<object>>` - Deduplicated report rows sorted by newest first, or empty array on failure.

---

### `fetchMatchingPulseConfigs(query)`

```js
async function fetchMatchingPulseConfigs(
  query: string
): Promise<Array<{appId: number, appName: string, profileName: string, protonVersion: string, updatedAt: string, source: string}>>
```

Searches published Pulse launch configs from the `user_proton_configs` table. Matches by exact `app_id` when `query` is numeric, or by `app_name` ilike otherwise. Deduplicates to one config per app.

| Name | Type | Description |
|------|------|-------------|
| `query` | `string` | Search string (game name or numeric app ID). |

**Returns:** `Promise<Array<object>>` - Matched configs (up to 60, deduplicated), or empty array on failure or empty query.

---

### `fetchMatchingPulseReportAppIds(query)`

```js
async function fetchMatchingPulseReportAppIds(query: string): Promise<Set<string>>
```

Returns the set of `app_id` values from `user_configs` that match the search query. Used to badge search results with the Pulse indicator even when no launch profile exists.

| Name | Type | Description |
|------|------|-------------|
| `query` | `string` | Search string (game name or numeric app ID). |

**Returns:** `Promise<Set<string>>` - Set of matching app IDs as strings, or empty Set on failure or empty query.

---

## js/app/api/deck-status.js

Functions for fetching Steam Deck compatibility status and system requirements from the Steam store API. Results are cached by `appId` in module-level objects for the page lifetime.

### `fetchDeckStatusForApp(appId)`

```js
async function fetchDeckStatusForApp(appId: string|number): Promise<{status: string, criteria: Array<boolean|null>|null}>
```

Fetches the Steam Deck compatibility status for a game from the Steam store API.

| Name | Type | Description |
|------|------|-------------|
| `appId` | `string\|number` | Steam app ID. |

**Returns:** Object with:
- `status`: `'unknown'|'unsupported'|'playable'|'verified'`
- `criteria`: array of 4 pass/fail/info values (`true`, `false`, or `null`) mapped from `resolved_items`, or `null` if unavailable.

---

### `getDeckStatusForApp(appId)`

```js
function getDeckStatusForApp(appId: string|number): {status: string, criteria: Array<boolean|null>|null}
```

Synchronous cache read for Deck compatibility status. Returns cached data if available, or a default `'unknown'` result if the async fetch has not yet completed.

| Name | Type | Description |
|------|------|-------------|
| `appId` | `string\|number` | Steam app ID. |

**Returns:** `{status: string, criteria: Array<boolean|null>|null}`

---

### `fetchMinRequirements(appId)`

```js
async function fetchMinRequirements(appId: string|number): Promise<{minimum: string|null, recommended: string|null}|null>
```

Fetches the PC minimum and recommended system requirements for a game from the Steam store API.

| Name | Type | Description |
|------|------|-------------|
| `appId` | `string\|number` | Steam app ID. |

**Returns:** `Promise<{minimum: string|null, recommended: string|null}|null>` - Requirement strings (raw HTML from Steam), or `null` if unavailable or on failure.

---

## js/shared/hardware.js

Shared hardware helper module. Provides localStorage-backed hardware reading with a Steam Deck OLED preview fallback for pages that personalize confidence scores to the viewer's specs.

### `loadMyHardware()`

```js
function loadMyHardware(): {cpu: string, gpu: string, gpuVendor: string, os: string, kernel: string, _isPreview: boolean}
```

Reads the viewer's saved hardware specs from localStorage. Falls back to `STEAM_DECK_HW` (with `_isPreview: true`) if no specs are saved or if `localStorage` is unavailable. Requires at least `gpu` or `os` to be present to consider the profile saved.

**Parameters:** none

**Returns:** Hardware object. `_isPreview` is `true` when the Steam Deck fallback is active.

---

### `isPreviewHardware(hw)`

```js
function isPreviewHardware(hw: {_isPreview?: boolean}): boolean
```

Checks whether a hardware object is the Steam Deck preview fallback rather than the user's own saved specs.

| Name | Type | Description |
|------|------|-------------|
| `hw` | `Object` | Hardware object returned by `loadMyHardware`. |

**Returns:** `boolean` - `true` if `hw._isPreview` is set.

---

### `renderPreviewHardwareBanner()`

```js
function renderPreviewHardwareBanner(): string
```

Renders an inline info banner shown when the page is using the Steam Deck preview hardware fallback. Includes a link to the profile page so the user can save their own specs.

**Parameters:** none

**Returns:** `string` - HTML string for the banner element.

---

## js/shared/submit.js

Form submission logic and the submit-form renderer. Shared across `app.html` and `submit.html`. Depends on `FAULT_KEYS_WEB`, `deriveRatingFromState`, and `inferProtonType` from `js/shared/scoring.js`.

### `parseSteamSystemInfo(text)` (submit variant)

```js
function parseSteamSystemInfo(text: string): {cpu?: string, gpu?: string, gpuDriver?: string, ram?: string, vramMb?: number, os?: string, kernel?: string, gpuVendor?: string, gpuArch?: string}
```

Lightweight sysinfo parser for the submit form's system picker. Parses a Steam system info text block into structured hardware fields. Also infers `gpuVendor` from GPU name patterns and `gpuArch` via `detectGpuArch`. Functionally similar to `js/profile/utils.js#parseSteamSystemInfo` but self-contained so the submit form works without loading profile.js.

| Name | Type | Description |
|------|------|-------------|
| `text` | `string` | Raw text from Steam's "Help > System Information" dialog. |

**Returns:** `Object` - Parsed hardware fields including `gpuVendor` and `gpuArch`.

---

### `getWebClientId()`

```js
function getWebClientId(): string
```

Gets or creates a persistent anonymous client ID stored in localStorage. Used to deduplicate reports from the same browser when no user account exists.

**Parameters:** none

**Returns:** `string` - UUID string from localStorage key `'proton-pulse:web-client-id'`.

---

### `getProtonPulseUserIdFromSession(session)` (submit variant)

```js
function getProtonPulseUserIdFromSession(session: object|null): string|null
```

Extracts the Supabase user ID from a Supabase auth session object.

| Name | Type | Description |
|------|------|-------------|
| `session` | `object\|null` | Supabase session returned by `SupaAuth.getSession()`. |

**Returns:** `string|null` - The user's UUID, or `null` if not authenticated.

---

### `getWebSource()`

```js
function getWebSource(): 'web-steamdeck'|'web-linux'|'web-windows'|'web-macos'|'web'
```

Detects the platform the user is submitting from based on the browser user agent.

**Parameters:** none

**Returns:** `'web-steamdeck'|'web-linux'|'web-windows'|'web-macos'|'web'`

---

### `loadFormSchema()`

```js
async function loadFormSchema(): Promise<object|null>
```

Loads and caches the form schema from `form-schema.json`. Subsequent calls return the cached value without a network request.

**Parameters:** none

**Returns:** `Promise<object|null>` - Parsed schema object, or `null` if the fetch fails.

---

### `normalizeRam(raw)`

```js
function normalizeRam(raw: string): string
```

Normalizes a RAM string to a canonical `'N GB'` format. Strips non-digit characters, parses the number, and appends `' GB'`. Returns the trimmed raw string unchanged if parsing fails.

| Name | Type | Description |
|------|------|-------------|
| `raw` | `string` | Raw RAM value (e.g. `'16 GB'`, `'32'`). |

**Returns:** `string` - Normalized string like `'16 GB'`, or the original trimmed string on parse failure.

---

### `submitReport(appId, title, form, editReportId?)`

```js
async function submitReport(
  appId: number|string,
  title: string,
  form: HTMLFormElement & {_formState?: object},
  editReportId?: string|null
): Promise<{ok: true}|{ok: false, error: string}>
```

Validates and submits (or updates) a Pulse compatibility report to the `user_configs` Supabase table. Requires an active Supabase session. Uses `PATCH` for edits (`editReportId` set) or `POST` with `on_conflict=client_id,app_id` for new reports. Derives the rating from form state via `deriveRatingFromState` and rejects if a rating cannot be inferred.

| Name | Type | Description |
|------|------|-------------|
| `appId` | `number\|string` | Steam app ID. |
| `title` | `string` | Game title fallback (used if the form's `gameTitle` field is empty). |
| `form` | `HTMLFormElement` | The submit form element with `_formState` attached. |
| `editReportId` | `string\|null` (optional) | Existing report ID to update, or `null` for a new submission. |

**Returns:** `Promise<{ok: true}|{ok: false, error: string}>`

---

### `prefillSubmitFormFromMyHardware(el)`

```js
function prefillSubmitFormFromMyHardware(el: Element): void
```

Pre-fills hardware fields in the submit form from the user's saved My Hardware localStorage values. Only fills fields that are currently empty, so in-progress drafts are not overwritten. Reads from localStorage keys defined in `MYHW_FORM_MAP`.

| Name | Type | Description |
|------|------|-------------|
| `el` | `Element` | Container element that holds `#submit-report-form`. |

**Returns:** `void`

---

### `populateSubmitForm(el)`

```js
async function populateSubmitForm(el: Element): Promise<void>
```

Renders and wires the full "Submit a Pulse Report" form into a container element. Loads `form-schema.json` for OS list, GPU vendors, and known Proton versions, then fetches recent GE-Proton and official Proton releases from GitHub to extend the datalist. Populates the system picker from `user_systems` (Supabase) if the user is signed in. Attaches all progressive-reveal radio/checkbox listeners and the live rating badge. No-ops if the container already has `data-loaded="1"`.

| Name | Type | Description |
|------|------|-------------|
| `el` | `Element` | Wrapper element containing `#submit-form-content`. |

**Returns:** `Promise<void>`

---

## Supabase REST API

**Base URL:** `https://ilsgdshkaocrmibwdezk.supabase.co/rest/v1`  
**Anon key:** `sb_publishable_3Oqhm4JneafJNQw9BuUaxw_L9qZa-5V` (safe to embed in client)

All requests carry:
```
apikey: <anon key>
Authorization: Bearer <anon key>   (or Bearer <session.access_token> for authenticated web requests)
```

---

### `user_configs` — Pulse native reports (web)

One row per `client_id + app_id`. Source of truth for reports submitted via the web app.

#### GET — fetch reports for a game
```
GET /user_configs
  ?app_id=eq.{appId}
  &select=id,client_id,app_id,title,cpu,gpu,gpu_driver,gpu_vendor,ram,os,kernel,
          proton_version,rating,duration,notes,vram_mb,created_at,source
  &order=created_at.desc
```
Used by: `app.js → fetchNativeReports()`

#### GET — report count (home stat)
```
GET /user_configs?select=count
Headers: Prefer: count=exact
```
Used by: `index.js → loadPulseStats()`

#### POST — submit / upsert report
```
POST /user_configs?on_conflict=client_id,app_id
Headers: Prefer: resolution=merge-duplicates,return=minimal
         Authorization: Bearer {session.access_token}
Body: {
  client_id, app_id, title,
  cpu, gpu, gpu_driver, gpu_vendor, ram, os, kernel,
  proton_version, duration, rating, notes, launch_options,
  enabled_vars, confidence_score, source, vram_mb
}
```
Used by: `app.js → submitReport()` (web, authenticated)  
Used by: `src/lib/userConfigs.ts → submitUserConfig()` (plugin, adds `cpu_cores`, `display_resolution`, `steam_deck_model`)

#### DELETE — user deletes own report
```
DELETE /user_configs
  ?client_id=eq.{clientId}&app_id=eq.{appId}
Headers: x-client-id: {clientId}
```
Used by: `app.js` delete-report-btn, `src/lib/userConfigs.ts → deleteMyReport()`. Not called when a plugin profile is deleted: since bd65ac1 (#118) the Manage Configurations delete keeps the published report

---

### `user_proton_configs` — plugin-synced configs

One row per `voter_id + app_id`. Stores the full `TrackedConfig` JSON blob.

#### GET — home page recent configs
```
GET /user_proton_configs
  ?select=id,voter_id,app_id,app_name,config,updated_at
  &order=updated_at.desc
```
Used by: `app.js → renderHomePage()`

#### GET — search configs
```
GET /user_proton_configs
  ?select=id,voter_id,app_id,app_name,config,updated_at
  &order=updated_at.desc&limit=60
  &or=(app_id.eq.{q},app_name.ilike.*{q}*)   // numeric query
  &app_name=ilike.*{q}*                        // text query
```
Used by: `app.js → fetchMatchingPulseConfigs()`

#### GET — configs for a specific game
```
GET /user_proton_configs
  ?app_id=eq.{appId}
  &select=id,voter_id,app_id,app_name,config,updated_at
  &order=updated_at.desc
```
Used by: `app.js → fetchSupabase()`

#### GET — fetch own configs (plugin)
```
GET /user_proton_configs
  ?select=voter_id,app_id,app_name,config,updated_at
  &voter_id=eq.{voterId}
```
Used by: `src/lib/cloudSync.ts → fetchCloudConfigs()`

#### GET — check cloud backup exists (plugin)
```
GET /user_proton_configs
  ?select=app_id&voter_id=eq.{voterId}&limit=1
Headers: Range: 0-0
```
Used by: `src/lib/cloudSync.ts → checkHasCloudBackup()`

#### POST — push / upsert config (plugin)
```
POST /user_proton_configs?on_conflict=voter_id,app_id
Headers: Prefer: resolution=merge-duplicates,return=minimal
Body: { voter_id, app_id, app_name, config: TrackedConfig, updated_at }
```
Used by: `src/lib/cloudSync.ts → pushConfig()`

#### DELETE — user deletes own config
```
DELETE /user_proton_configs
  ?voter_id=eq.{voterId}&app_id=eq.{cfgAppId}
Headers: x-client-id: {voterId}
```
Used by: `app.js` delete-cfg-btn

---

### `report_votes` — per-user votes on reports/configs

One row per `voter_id + app_id + report_key`.

`report_key` format:
- Reports: `{timestamp}:{gpu.slice(0,20)}:{protonVersion.slice(0,15)}`
- Configs: `cfg:{configId}`

#### GET — fetch user's votes for a game
```
GET /report_votes
  ?voter_id=eq.{voterId}&app_id=eq.{appId}
  &select=report_key,vote
```
Used by: `app.js → fetchUserVotes()`

#### GET — fetch single existing vote (plugin)
```
GET /report_votes
  ?select=vote&voter_id=eq.{voterId}&app_id=eq.{appId}&report_key=eq.{reportKey}
Headers: Accept: application/vnd.pgrst.object+json
```
Used by: `src/lib/voting.ts → fetchExistingVote()`

#### POST — create new vote
```
POST /report_votes?on_conflict=voter_id,app_id,report_key
Headers: Prefer: resolution=merge-duplicates,return=minimal
Body: { voter_id, app_id: string, report_key, vote: 1 | -1 }
```
Used by: `app.js → castVote()`, `src/lib/voting.ts → submitVote()`

#### PATCH — change existing vote
```
PATCH /report_votes
  ?voter_id=eq.{voterId}&app_id=eq.{appId}&report_key=eq.{reportKey}
Headers: Prefer: return=minimal
Body: { vote: 1 | -1 }
```
Used by: `app.js → castVote()`, `src/lib/voting.ts → submitVote()`

---

### `report_vote_totals` — aggregated vote counts (read-only view)

#### GET — vote totals for a game
```
GET /report_vote_totals
  ?app_id=eq.{appId}
  &select=report_key,upvotes,downvotes
```
Used by: `app.js → fetchVotes()`, `src/lib/voting.ts → getVoteTotals()`

---

### `user_plugin_settings` — per-user plugin settings backup

One row per `voter_id + plugin_id`.

#### POST — push settings
```
POST /user_plugin_settings?on_conflict=voter_id,plugin_id
Headers: Prefer: resolution=merge-duplicates,return=minimal
Body: { voter_id, plugin_id: "proton-pulse", payload: LocalDataBackupPayload, updated_at }
```
Used by: `src/lib/cloudSync.ts → pushPluginSettings()`

#### GET — fetch settings
```
GET /user_plugin_settings
  ?select=voter_id,plugin_id,payload,updated_at
  &voter_id=eq.{voterId}&plugin_id=eq.proton-pulse&limit=1
Headers: Range: 0-0
```
Used by: `src/lib/cloudSync.ts → fetchCloudPluginSettings()`

---

### `config_playtime` — per-session playtime tracking (plugin)

#### POST — record session start
```
POST /config_playtime
Headers: Prefer: return=representation
Query: ?select=id
Body: {
  voter_id, app_id, config_key, proton_version, source,
  session_start: ISO8601, duration_minutes: 0
}
```

#### PATCH — update session end
```
PATCH /config_playtime?id=eq.{rowId}
Headers: Prefer: return=minimal
Body: { session_end: ISO8601, duration_minutes: number }
```

#### POST — insert completed session (fallback, no row ID)
```
POST /config_playtime
Headers: Prefer: return=minimal
Body: { voter_id, app_id, config_key, proton_version, source,
        session_start, session_end, duration_minutes }
```

Used by: `src/lib/playtime.ts`

---

### `config_playtime_totals` — aggregated playtime (read-only view)

```
GET /config_playtime_totals
  ?app_id=eq.{appId}
  &select=config_key,total_minutes,session_count,unique_players
```
Used by: `src/lib/playtime.ts → getConfigPlaytimeTotals()`

---

### Edge Function: `steam-callback`

**URL:** `https://ilsgdshkaocrmibwdezk.supabase.co/functions/v1/steam-callback`

Handles the Steam OpenID return leg:
1. Verifies the OpenID assertion against `https://steamcommunity.com/openid/login`
2. Fetches the Steam profile from the Steam Web API
3. Uses the **service role key** (server-side only) to upsert a Supabase Auth user keyed by `steam_{steamId}@steam.protonpulse.local`
4. Returns `access_token` + `refresh_token` in the redirect URL fragment

Auth level: service role (never expose this key client-side).

---

## Table Summary

| Table | GET | POST | PATCH | DELETE | Who |
|---|---|---|---|---|---|
| `user_configs` | ✓ | ✓ | — | ✓ | Web + Plugin |
| `user_proton_configs` | ✓ | ✓ | — | ✓ | Web + Plugin |
| `report_votes` | ✓ | ✓ | ✓ | — | Web + Plugin |
| `report_vote_totals` | ✓ | — | — | — | Web + Plugin |
| `user_plugin_settings` | ✓ | ✓ | — | — | Plugin |
| `config_playtime` | — | ✓ | ✓ | — | Plugin |
| `config_playtime_totals` | ✓ | — | — | — | Plugin |

---

## Running Supabase Commands Locally

The Supabase CLI binary does not run on Android/Termux (requires a non-PIE Linux environment). Use the REST API directly via `curl` or the `psql`/`pg_dump` tools installed by `make install-pg`.

**Ad-hoc REST queries:**
```bash
SB="https://ilsgdshkaocrmibwdezk.supabase.co/rest/v1"
KEY="sb_publishable_3Oqhm4JneafJNQw9BuUaxw_L9qZa-5V"

# count reports
curl -s -H "apikey: $KEY" -H "Prefer: count=exact" "$SB/user_configs?select=count"

# fetch configs for a game
curl -s -H "apikey: $KEY" "$SB/user_proton_configs?app_id=eq.1245620&select=app_name,config"
```

**Database backup** (`SUPABASE_DB_URL` from Supabase dashboard → Settings → Database → URI):
```bash
SUPABASE_DB_URL='postgresql://...' make backup-supabase
```

---

## Python Callables

These methods are defined in `main.py` and callable from TypeScript via `callable()` from `@decky/api`.

### `get_system_info() -> SystemInfo`

Returns detected system specs. Called once on mount; result cached in state.

```typescript
const getSystemInfo = callable<[], SystemInfo>('get_system_info');
```

Returns:
```typescript
{
  cpu: string | null;
  ram_gb: number | null;
  gpu: string | null;
  gpu_vendor: 'nvidia' | 'amd' | 'intel' | 'other' | null;
  driver_version: string | null;
  kernel: string | null;
  distro: string | null;
  proton_custom: string | null;
}
```

---

### `fetch_protondb_summary(app_id: string) -> ProtonDBSummary | {}`

Fetches the ProtonDB summary for a game. Returns `{}` on 404 or network error. Cached per `app_id`.

```typescript
interface ProtonDBSummary {
  score: number;
  tier: ProtonRating;
  total: number;
  trendingTier: ProtonRating;
  bestReportedTier: ProtonRating;
  confidence: string;
}
```

---

### `fetch_protondb_reports(app_id: string) -> ProtonDBReport[]`

Returns `[]` on error. Retries on 429 with exponential backoff (2s, 4s, 8s × 3). Cached per `app_id`.

---

### `is_game_running() -> bool`

Returns `true` if any game is running (`pgrep -f SteamLaunch`). Polled every 5 s.

---

### `set_log_level(level: string) -> bool`

Accepted values: `"DEBUG"`, `"INFO"`, `"WARNING"`, `"ERROR"`.

---

### `get_log_contents() -> str`

Returns last 200 lines of `/tmp/decky-proton-pulse.log`. Called by `LogViewer` every 3 s.

---

## CEF APIs Used

| API | Usage |
|---|---|
| `SteamClient.Apps.SetAppLaunchOptions(appId, options)` | Apply or clear launch options |
| `SteamClient.Apps.GetAppOverviewByAppID(appId)` | Get game display name |
| `SteamClient.GameSessions.GetRunningApps()` | Check if a game is running |

These are unofficial Steam-internal APIs. Type stubs in `@decky/ui` may be incomplete — use `as any` where the compiler complains.
