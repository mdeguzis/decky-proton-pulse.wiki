# Scoring Algorithm

Each report (ProtonDB CDN/live or native Pulse) is scored against your system specs using a weighted formula. Reports are sorted descending by score within GPU tier buckets (NVIDIA / AMD / Other).

## Canonical Location

**All scoring and rating derivation logic lives in one place:**

```
src/lib/scoring.ts
```

- `WEIGHTS` - all tunable constants
- `deriveRating(responses)` - converts form answers to a rating (ProtonDB-compatible)
- `scoreReport(report, sysInfo)` - scores a report against the current system
- `FAULT_KEYS` - the 8 technical fault questions used by both ProtonDB and Pulse

The full table of weights and thresholds is mirrored in `src/data/scoring-info.json` for use by external tools and the proton-pulse-data web app.

## Rating Derivation

`deriveRating()` mirrors ProtonDB's `inferLiveRating` exactly. Rating is **never set manually** -- it is always derived from structured form answers:

| Input | Result |
|-------|--------|
| canInstall=no OR canStart=no OR canPlay=no | borked |
| verdict=no | borked |
| 3+ fault keys = yes | bronze |
| 2 fault keys = yes | silver |
| 1 fault key = yes | gold |
| 0 faults + verdictOob=yes | platinum |
| 0 faults + verdictOob=no | gold |

**Fault keys** (8 total, same as ProtonDB Technical Details):
`performanceFaults`, `graphicalFaults`, `windowingFaults`, `audioFaults`, `inputFaults`, `stabilityFaults`, `saveGameFaults`, `significantBugs`

Tinkering (GE Proton, winetricks, etc.) does **not** cap the rating by itself. A tinker report can still reach platinum if `verdictOob=yes`.

Both `protondb.ts:inferLiveRating` (for live ProtonDB API reports) and `NativePulseReportModal` import and call `deriveRating` from `scoring.ts`.

## Scoring Weights

| Factor | Value |
|--------|-------|
| Base rating (platinum=1.0 ... borked=0.0) | x 60 pts max |
| Recency < 3 months | +15 pts |
| Recency 3-12 months | +5 pts |
| Recency > 12 months | -5 pts |
| Custom Proton (GE, CachyOS, etc.) | +10 pts |
| Same Proton major version as user | +8 pts |
| Adjacent Proton major version | +4 pts |
| GPU vendor matches | x 1.0 multiplier |
| GPU vendor mismatches | x 0.5 multiplier |
| GPU vendor unknown | x 0.75 multiplier |
| Same GPU driver major version | x 1.3 multiplier |
| GPU driver within 2 major versions | x 1.1 multiplier |
| Same OS distro family | x 1.04-1.08 multiplier |
| Matching kernel version | x 1.04-1.12 multiplier |
| Notes sentiment (positive keywords) | up to +10 pts |
| Notes sentiment (negative keywords) | down to -10 pts |
| Native Pulse report penalty (see below) | -5 pts |

**Maximum possible score:** ~100+ pts

## Native Pulse Report Penalty

Native Pulse reports (`source='user'`) receive a **-5 point penalty** relative to ProtonDB CDN and live reports.

**Why:** ProtonDB has a much larger report base (millions of reports) and higher aggregate confidence. Native Pulse reports are newer and fewer, so hedging them slightly below ProtonDB ensures ProtonDB data is surfaced first while both systems remain visible.

**When this will change:** Once the Pulse report base grows and confidence-scoring improves (matching hardware, recent playtime, etc.), this penalty will be reduced or removed. The penalty is intentional and temporary -- it is not a quality judgment on Pulse reports.

**Adjustment:** Change `WEIGHTS.SOURCE_PULSE_PENALTY` in `src/lib/scoring.ts`. Set to `0` to give Pulse and ProtonDB reports equal weight.

## GPU Tier Buckets

Reports are separated into three buckets before scoring:

- **nvidia** - reports where GPU contains "nvidia"
- **amd** - reports where GPU contains "amd" or "radeon"
- **other** - all others (intel, unknown, no GPU field)

The modal defaults to showing your GPU's bucket. You can switch buckets with the filter tabs.

## Implementation

```typescript
// src/lib/scoring.ts -- canonical location for all scoring and rating logic

export const WEIGHTS = { BASE_MAX, RECENCY_*, GPU_*, SOURCE_PULSE_PENALTY, ... }

export type YesNo = 'yes' | 'no';
export type FaultKey = 'performanceFaults' | 'graphicalFaults' | ...;
export interface ReportResponses { canInstall?, verdict?, verdictOob?, ...faultKeys }

export function deriveRating(responses: ReportResponses): ProtonRating | null
export function scoreReport(report: CdnReport, sysInfo: SystemInfo): ScoredReport
export function bucketByGpuTier(reports: ScoredReport[]): TieredReports
```

Unit tests: `src/lib/scoring.test.ts`
