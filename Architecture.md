# Architecture

## Overview

Decky Proton Pulse is split into a Python backend and a TypeScript/React frontend, following the standard Decky Loader plugin pattern. The boundary between them is strict: Python handles all I/O, TypeScript handles all scoring and UI.

```
┌─────────────────────────────────────────────────┐
│  Steam Client (CEF)                             │
│  ┌─────────────────┐   ┌──────────────────────┐ │
│  │  Game Page      │   │  Decky Sidebar       │ │
│  │  [PP Badge]     │   │  [Check ProtonDB]    │ │
│  │                 │   │  [Debug toggle]      │ │
│  └─────────────────┘   │  [Log viewer]        │ │
│                        └──────────┬───────────┘ │
│                React/TS           │             │
│           ┌───────────────────────▼──────┐      │
│           │   Scoring Engine (TS)        │      │
│           │   Modal + Badge + LogViewer  │      │
│           └──────────────┬──────────────┘      │
│                          │ @decky/api callable  │
└──────────────────────────┼──────────────────────┘
                           │
         ┌─────────────────▼──────────────────┐
         │  Python Backend (main.py)           │
         │  - System spec detection            │
         │  - ProtonDB API fetcher + cache     │
         │  - File logger → /tmp/pp.log        │
         │  - Game-running guard               │
         └─────────────────────────────────────┘
```

## Ownership Boundaries

| Concern | Owner | Reason |
|---------|-------|--------|
| System spec detection (CPU, GPU, RAM, driver) | Python | Requires `/proc`, `lspci`, `uname` — system I/O |
| ProtonDB HTTP fetching | Python | Network I/O, retry logic, in-memory cache |
| File logging | Python | Disk I/O |
| Game-running guard | Python + TypeScript | Defense-in-depth: frontend checks first, backend confirms |
| Weighted scoring | TypeScript | Pure function, easily unit-tested without Steam runtime |
| GPU tier bucketing | TypeScript | Pure function, depends on scoring output |
| All React UI | TypeScript | CEF/React context |
| Apply launch options | TypeScript | `SteamClient.Apps.SetAppLaunchOptions` is a JavaScript-only CEF API — not callable from Python |

## Data Flow

```
User focuses game in library
         │
         ▼
routerHook.addPatch fires → extracts appId
         │
         ▼
fetch_protondb_summary(appId) → Python (HTTP GET summary endpoint)
         │
         ▼
Badge updated in sidebar and game page
         │
         ▼
User opens Decky panel → clicks "Check ProtonDB"
         │
         ▼
fetch_protondb_reports(appId) → Python (cache miss: HTTP GET; hit: return cached)
         │
         ▼
scoreReport() on each report → sorted ScoredReport[]
bucketByGpuTier() → { nvidia: [], amd: [], other: [] }
         │
         ▼
Modal opens with ranked card list (default: user's GPU tier)
         │
         ▼
User selects report → clicks Apply
         │
         ▼
SteamClient.Apps.SetAppLaunchOptions(appId, launchOptionsString)
(TypeScript only — no Python round-trip)
         │
         ▼
Toast: "Launch options applied for [Game Name]"
```

## Key Design Decisions

### Why scoring lives in TypeScript

Scoring is a pure function: `(ProtonDBReport, SystemInfo) → ScoredReport`. Keeping it in TypeScript makes it trivially unit-testable with vitest, without mocking any Decky or Steam runtime dependencies.

### Why Apply doesn't go through Python

`SteamClient.Apps.SetAppLaunchOptions` is a JavaScript API that only exists inside Steam's CEF context. There's no way to call it from Python. The TypeScript frontend calls it directly.

### Why the in-memory cache lives in Python

Reports are fetched once per `app_id` per session (no disk cache in Phase 1). Caching in Python keeps the network layer isolated from the React component lifecycle — React components may mount/unmount, but the cache persists as long as the plugin is loaded.

## Frontend Component Tree

```
definePlugin()
├── routerHook.addPatch('/library/app/:appid')  → updates pendingAppId
├── addEventListener('game_start')              → updates gameRunning state
│
└── Content (sidebar panel)
    ├── Badge preview (ProtonPulseBadge)
    ├── ButtonItem "Check ProtonDB"
    │   └── → showModal(ProtonPulseModal)
    │           ├── GPU filter tabs
    │           ├── ReportCard × N (sorted by score)
    │           └── Apply / Clear / Exit buttons
    ├── ToggleField "Debug Logs"
    └── LogViewer (polls get_log_contents every 3s)
```
