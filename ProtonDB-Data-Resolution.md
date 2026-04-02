# ProtonDB Data Resolution

Current reference for how Proton Pulse resolves a game, chooses a ProtonDB data source, and explains failures in logs and UI.

## Executive Summary

There were two separate classes of problems behind "No ProtonDB reports found for this game."

1. Steam context resolution could surface an unexpected app ID.
2. Even when the app ID was correct, the Proton Pulse mirror could still be missing that game.

The current state is much clearer now:

- `2561580` is the correct ProtonDB / Steam app for the Horizon remaster case.
- the Proton Pulse mirror can still miss valid games
- ProtonDB live summary can confirm that reports exist
- ProtonDB live detailed reports can now be fetched as a real fallback

That means the plugin no longer stops at "summary exists but no cards" for mirror-miss games that also have live detailed ProtonDB data.

---

## Current Lookup Strategy

### 1. Resolve the game context from Steam

File:

- `src/patches/gameContextMenu.tsx`

Behavior:

- injects `ProtonDB Config` into Steam's game context menu
- follows the same general context-menu strategy as decky-steamgriddb
- logs multiple app-ID sources so we can see whether Steam itself is stale or inconsistent

Logged context includes:

- `initialAppId`
- `focusedAppId`
- `routeAppId`
- `treeAppId`
- `itemApp`
- `itemOverview`
- `outerOverview`
- `steamOverview`

Important finding:

- for Horizon Zero Dawn Remastered, the app ID consistently resolves to `2561580`
- this is now considered correct
- the bug is no longer "wrong app ID" for that case

---

### 2. Try the Proton Pulse mirror first

File:

- `src/lib/protondb.ts`

Primary mirror URLs:

- `https://mdeguzis.github.io/proton-pulse-data/data/{appId}/index.json`
- `https://mdeguzis.github.io/proton-pulse-data/data/{appId}/{year}.json`
- `https://mdeguzis.github.io/proton-pulse-data/data/{appId}/votes.json`

If this path succeeds:

- `diagnostics.source = "mirror"`
- detailed cards are rendered from the mirrored data

---

### 3. Fall back to live ProtonDB detailed reports

If the mirror:

- returns `404`
- returns an empty index
- or yields zero report rows after year fetches

then Proton Pulse now falls back to ProtonDB's live detailed report data.

Live detailed lookup flow:

1. fetch `https://www.protondb.com/data/counts.json`
2. compute the hashed app report path using ProtonDB's bundle-derived hash logic
3. fetch:
   `https://www.protondb.com/data/reports/all-devices/app/{hash}.json`
4. normalize the live payload into the plugin's `CdnReport` shape

If this path succeeds:

- `diagnostics.source = "live-detailed"`
- cards are rendered from live ProtonDB data

Important note:

- this is not a scrape of the visible HTML page
- it uses the same live data files the ProtonDB frontend bundle references

---

### 4. Fall back to live ProtonDB summary last

If live detailed reports still fail, Proton Pulse falls back again to:

- `https://www.protondb.com/api/v1/reports/summaries/{appId}.json`

If this path succeeds:

- `diagnostics.source = "live-summary"`
- we know ProtonDB has report activity for the app
- but there are still no detailed card rows available from either the mirror or live detailed endpoint

This is now the true last-resort fallback, not the main fallback.

---

## Current Diagnostics Model

### In logs

`src/lib/protondb.ts` now logs:

- mirror index request / status
- year file request / status
- counts request / status
- live detailed hashed URL and status
- live detailed normalized row count
- live summary request / status
- which fallback reason triggered each step

### In the UI

`Manage This Game` diagnostics now show:

- `Tried App ID ...`
- `Primary source: mirror | live-detailed | live-summary | none`
- `Report index response: ...`
- `Live detailed fallback: ...`
- `Live ProtonDB summary: ...`
- `Votes response: ...`

Interpretation:

- `mirror`
  The GitHub Pages mirror worked and supplied report cards.

- `live-detailed`
  The mirror missed, but ProtonDB live detailed report data succeeded and supplied report cards.

- `live-summary`
  The mirror and live detailed lookup both failed, but ProtonDB summary still proved the app has report activity.

- `none`
  None of the lookup paths succeeded.

---

## Confirmed Cases

### Horizon Zero Dawn Remastered

Observed app ID:

- `2561580`

Confirmed facts:

- Steam context resolution points to `2561580`
- Steam store page and ProtonDB app page both confirm `2561580`
- Proton Pulse mirror returns `404`
- ProtonDB live summary succeeds
- ProtonDB live detailed report data exists for this app

Conclusion:

- `2561580` is correct
- the original blocker was the missing mirror data, not the selected app ID
- this app is the canonical example for why the live detailed fallback exists

### Hades II

Observed app ID:

- `1145350`

Confirmed facts:

- Steam route and menu object resolve to `1145350`
- the Proton Pulse mirror misses
- local upstream mirror checks also showed this app missing from split output
- ProtonDB live summary exists

Conclusion:

- Hades II is another mirror-coverage problem
- it helped prove the issue was broader than one remaster-specific case

---

## What We Learned From SteamGridDB

SteamGridDB was useful as a reference for context-menu injection, but it did not solve the ProtonDB data problem.

Relevant files in SteamGridDB:

- `src/patches/contextMenuPatch.tsx`
- `src/components/plugin-pages/SGDBPage.tsx`
- `src/utils/getAppOverview.ts`
- `src/utils/getAppDetails.ts`

Takeaways:

- it patches the same menu surface
- it uses the same general stale-`overview.appid` workaround pattern
- it navigates with the app ID Steam surfaces
- it does not appear to add a hidden canonical ProtonDB-style fallback layer

So SteamGridDB helped validate the context-menu pattern, but the real Proton Pulse issue was downstream in data sourcing.

---

## Mirror / Upstream Data Findings

Mirror tooling:

- `make fetch-protondb`
- `make check-protondb-data APP_ID=...`

Splitter:

- `proton-pulse-data/scripts/split_reports.py`

Important findings:

- the current splitter does not drop games because of a low report count during parse
- the key skip condition is records missing `appId`
- apps missing from the mirror can still exist on live ProtonDB

That means the live detailed fallback is not just a convenience. It covers a real mismatch between:

- the mirrored dataset we host
- and the current live ProtonDB data surface

---

## Live Detailed Endpoint Notes

Derived from ProtonDB's production bundle:

- token source: `/data/counts.json`
- detailed app reports:
  `/data/reports/{device}/app/{hash}.json`

Current plugin implementation uses:

- device bucket: `all-devices`
- page selector: `all`

This is enough to retrieve real report rows for known mirror-miss cases like Horizon.

Normalized live fields currently mapped into `CdnReport` include:

- `responses.protonVersion`
- `responses.verdict`
- `responses.notes`
- inferred Steam hardware / OS info
- contributor playtime -> duration bucket
- timestamp

Rating normalization:

- live `verdict: "no"` maps to `borked`
- live `verdict: "yes"` maps to a report rating based on fault flags and OOB indicators

This keeps the existing scoring / card UI working without creating a second render model.

---

## Relationship To Architecture

For the stable architecture-level summary of this lookup order, see:

- [[Architecture]]

The architecture page documents the long-lived strategy:

- Steam context resolution
- mirror-first lookup
- live-detailed fallback
- live-summary fallback

This page is the deeper operational / investigative companion to that architecture summary.

---

## Retest Checklist

After changing ProtonDB lookup logic:

1. Deploy the plugin.
2. Open `Game > Settings > ProtonDB Config`.
3. Verify the header shows the expected app and AppID.
4. Check whether cards render.
5. If cards do not render, open `Logs`.
6. Run `make get-logs`.
7. Check whether the source was:
   - `mirror`
   - `live-detailed`
   - `live-summary`

Expected healthy mirror-miss fallback for Horizon now:

- `Primary source: live-detailed`
- non-empty report cards below the summary header
