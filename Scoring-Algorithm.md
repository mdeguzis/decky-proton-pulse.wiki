# Scoring algorithm

Full documentation lives on the proton-pulse-web wiki:

**https://github.com/mdeguzis/proton-pulse-web/wiki/Scoring-Algorithm**

That page covers the complete confidence formula, all weights, the report schema, per-game aggregation, GPU/OS/kernel multipliers, and how this compares to competing plugins.

## Canonical source (do not fork)

**`src/lib/scoring.ts` in decky-proton-pulse is the ONE source of truth for tier + confidence math.** The proton-pulse-web frontend mirrors what it needs via:

- `src/data/scoring-info.json` -- weights + constants exported alongside the TS. Web loads this at runtime for the confidence breakdown page.
- `js/shared/scoring.js` in proton-pulse-web -- a slim JS mirror of the TS aggregation functions (`pulseTierFromReports`, `tierFromReports`, `ratingMix`, `estimateScore`). Read-only rendering only; never edit scoring logic here.

Rule: if you change tier / confidence / weighting behaviour, edit the TS here. The JS mirror stays behavioural-parity only. When touching `RATING_SCORES` or per-rating branching, normalize `rating.toLowerCase()` at the lookup site -- ProtonDB CDN emits Capitalized ratings ("Borked", "Gold") while Supabase / plugin-native use lowercase, and the mirror on the web already lowercases everywhere (#427).

Cross-link: proton-pulse-web wiki's [Scoring-Algorithm](https://github.com/mdeguzis/proton-pulse-web/wiki/Scoring-Algorithm) page tells contributors the same.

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

The confidence score is computed fresh on every game page open -- not stored. It accounts for GPU vendor and driver, OS family, kernel version, Proton version, recency, playtime, notes sentiment, and (since #433) whether the report needed tinker steps.

## Tinker penalty (#433)

Reports that needed tinker steps (custom launch options, `isTinker='yes'`, or an explicit `tinkeringMethods` array) drop per-report confidence by `WEIGHTS.TINKER_PENALTY = -5`. Detection: `hasTinkerSteps(report)` in `src/lib/scoring.ts`.

Rationale (from Rhedox on Discord, #433): tinker steps invite cargo-culting. Users copy launch options from strangers without knowing why the flags work, so a stack of tinker reports is less trustworthy per-report than a stack of clean out-of-the-box reports. **The rating itself is unchanged.** A tinker gold report still reads gold; a tinker platinum (verdictOob=yes) still reads platinum. Only per-report confidence drops.

At the per-game level, the web aggregate also multiplies overall confidence by `tinkerFactor = 1 - (tinkerShare * 0.15)`. A game where every held report needed tinker steps loses 15% off its raw confidence; a game where none did keeps 100%.

Applied at both `computeConfidence` sites in `src/lib/scoring.ts` (per-report scoring, plugin and web mirror). See `src/data/scoring-info.json` -> `tinkerPenaltyNote` for the machine-readable version.
