# Scoring Algorithm

Each ProtonDB report is scored against your system specs using a weighted formula. Reports are then sorted descending by score within GPU tier buckets (NVIDIA / AMD / Other).

## Weights

| Factor | Value |
|--------|-------|
| Base rating (platinum=1.0 ... borked=0.0) | × 60 pts max |
| Recency < 3 months | +15 pts |
| Recency 3-12 months | +5 pts |
| Recency > 12 months | −5 pts |
| Custom Proton (GE, CachyOS, etc.) | +10 pts |
| GPU vendor matches your GPU | × 1.0 multiplier |
| GPU vendor mismatches your GPU | × 0.5 multiplier |
| GPU vendor unknown | × 0.75 multiplier |

**Maximum possible score:** ~100 pts

## Rating Scale

| ProtonDB Rating | Base Score |
|-----------------|------------|
| platinum | 1.0 × 60 = 60 |
| gold | 0.75 × 60 = 45 |
| silver | 0.5 × 60 = 30 |
| bronze | 0.25 × 60 = 15 |
| borked | 0.0 × 60 = 0 |

## GPU Multiplier

The GPU multiplier is applied after all additive bonuses are summed. If the report's reporter GPU vendor (`responses.gpu` field, parsed) matches your system's `gpu_vendor`, the full score is kept. A mismatch halves it - ensuring NVIDIA reports float to the top for NVIDIA users.

```
finalScore = max(0, baseScore + recencyBonus + customProtonBonus) × gpuMultiplier
```

Scores are never negative (clamped to 0).

## GPU Tier Buckets

Reports are separated into three buckets:

- **nvidia** - reports where `responses.gpu` contains "nvidia" (case-insensitive)
- **amd** - reports where `responses.gpu` contains "amd" or "radeon"
- **other** - all others (intel, unknown, no GPU field)

The modal defaults to showing your GPU's bucket. You can switch buckets with the filter tabs.

## Implementation

The scoring engine is a pure TypeScript module with no side effects:

```typescript
// src/lib/scoring.ts
export function scoreReport(report: ProtonDBReport, sysInfo: SystemInfo): ScoredReport
export function bucketByGpuTier(reports: ScoredReport[]): TieredReports
```

Weights are exported as constants for easy tuning:

```typescript
export const WEIGHTS = {
  BASE_MAX: 60,
  RECENCY_RECENT: 15,    // < 90 days
  RECENCY_MID: 5,        // 90-365 days
  RECENCY_OLD: -5,       // > 365 days
  CUSTOM_PROTON: 10,
  GPU_MATCH: 1.0,
  GPU_MISMATCH: 0.5,
  GPU_UNKNOWN: 0.75,
} as const;
```

All 9 unit tests live in `src/lib/scoring.test.ts`.
