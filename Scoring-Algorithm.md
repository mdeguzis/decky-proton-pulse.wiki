# Scoring algorithm

Full documentation lives on the proton-pulse-web wiki:

**https://github.com/mdeguzis/proton-pulse-web/wiki/Scoring-Algorithm**

That page covers the complete confidence formula, all weights, the report schema, per-game aggregation, GPU/OS/kernel multipliers, and how this compares to competing plugins.

## Quick reference

All scoring logic is in `src/lib/scoring.ts`.

Key exports:

```typescript
WEIGHTS                             // all tunable constants
deriveRating(responses)             // converts form answers to a ProtonDB-compatible tier
computeConfidence(report, sysInfo)  // scores a report against the current system
aggregatePerGame(reports)           // collapses scored reports to one (tier, confidence)
bucketByGpuTier(reports)            // splits reports into nvidia/amd/other buckets
```

Weights are also mirrored in `src/data/scoring-info.json` for use by external tools.

Unit tests: `src/lib/scoring.test.ts`

## Two-metric system

Proton Pulse shows two things: the **tier** (platinum/gold/silver/bronze/borked), which is a pure function of structured form answers and never changes, and the **confidence %**, which reflects how much to trust that tier for your specific hardware and Proton version.

The confidence score is computed fresh on every game page open -- not stored. It accounts for GPU vendor and driver, OS family, kernel version, Proton version, recency, playtime, and notes sentiment.
