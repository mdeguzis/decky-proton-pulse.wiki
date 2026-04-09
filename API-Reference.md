# API Reference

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
  cpu: string | null;           // e.g. "AMD Ryzen 9 9950X3D"
  ram_gb: number | null;        // e.g. 64
  gpu: string | null;           // e.g. "NVIDIA GeForce RTX 5080"
  gpu_vendor: 'nvidia' | 'amd' | 'intel' | 'other' | null;
  driver_version: string | null;
  kernel: string | null;
  distro: string | null;
  proton_custom: string | null; // name of custom Proton tool if detected
}
```

Any field that fails detection is `null`. Never throws.

---

### `fetch_protondb_summary(app_id: string) -> ProtonDBSummary | {}`

Fetches the ProtonDB summary for a game. Used for the badge.

```typescript
const fetchSummary = callable<[app_id: string], ProtonDBSummary>('fetch_protondb_summary');
```

Returns empty object `{}` on 404 or network error. Cached per `app_id` for the session.

```typescript
interface ProtonDBSummary {
  score: number;                // float 0.0-1.0
  tier: ProtonRating;           // e.g. "platinum"
  total: number;                // total report count
  trendingTier: ProtonRating;
  bestReportedTier: ProtonRating;
  confidence: string;
}
```

---

### `fetch_protondb_reports(app_id: string) -> ProtonDBReport[]`

Fetches full reports for a game. Used when the modal opens.

```typescript
const fetchReports = callable<[app_id: string], ProtonDBReport[]>('fetch_protondb_reports');
```

Returns `[]` on 404 or error. Retries on 429 with exponential backoff (2s, 4s, 8s × 3). Cached per `app_id` for the session.

```typescript
interface ProtonDBReport {
  timestamp: number;      // Unix seconds
  rating: ProtonRating;
  protonVersion: string;  // e.g. "GE-Proton9-7", "Proton 9.0"
  notes: string;
  responses: {
    gpu?: string;
    gpuDriver?: string;
    os?: string;
    ram?: number;
    kernel?: string;
    cpu?: string;
  };
}
```

> **Note:** Field names were verified against the live ProtonDB API during Phase 1 development. The full reports endpoint (`/api/v1/reports/app/{id}`) was unavailable during automated testing - verify on-device before release.

---

### `is_game_running() -> bool`

Returns `true` if any game is currently running (checked via `pgrep -f SteamLaunch`).

```typescript
const isGameRunning = callable<[], boolean>('is_game_running');
```

Polled every 5 seconds by the `Content` component to update button state.

---

### `set_log_level(level: string) -> bool`

Sets the Python logger level at runtime. Accepted values: `"DEBUG"`, `"INFO"`, `"WARNING"`, `"ERROR"`.

```typescript
const setLogLevel = callable<[level: string], boolean>('set_log_level');
```

---

### `get_log_contents() -> str`

Returns the last 200 lines of `/tmp/decky-proton-pulse.log` as a single string. Returns `""` if the log file doesn't exist.

Called internally by `LogViewer` every 3 seconds.

---

## TypeScript Types

All types are in `src/types.ts`.

```typescript
type GpuVendor = 'nvidia' | 'amd' | 'intel' | 'other';
type ProtonRating = 'platinum' | 'gold' | 'silver' | 'bronze' | 'borked' | 'pending';
type GpuTier = 'nvidia' | 'amd' | 'intel' | 'unknown';

interface ScoredReport extends ProtonDBReport {
  score: number;
  gpuTier: GpuTier;
  recencyDays: number;
}

interface TieredReports {
  nvidia: ScoredReport[];
  amd: ScoredReport[];
  other: ScoredReport[];  // intel + unknown combined
}
```

## CEF APIs Used

These are Steam-internal JavaScript APIs available in the CEF context. They are not imported - they exist on the `SteamClient` global provided by `@decky/ui`.

| API | Usage |
|-----|-------|
| `SteamClient.Apps.SetAppLaunchOptions(appId, options)` | Apply or clear launch options |
| `SteamClient.Apps.GetAppOverviewByAppID(appId)` | Get game display name from appId |
| `SteamClient.GameSessions.GetRunningApps()` | Check if any game is running |

> These APIs are unofficial and may change between Steam updates. Type stubs in `@decky/ui` may be incomplete - use `as any` casts where the TypeScript compiler complains.
