# Phase 1 Status

Phase 1 covers: ProtonDB fetcher + weighted ranker + modal UI + badge injection + CEF apply.

## Implementation Status

| Component | Status | Notes |
|-----------|--------|-------|
| Plugin metadata (`plugin.json`, `package.json`) | ✅ Done | |
| TypeScript types (`src/types.ts`) | ✅ Done | Verified against live ProtonDB API |
| Python test infrastructure | ✅ Done | 17 tests passing |
| Python logger + game guard | ✅ Done | Rotating file handler, pgrep guard |
| Python system detection | ✅ Done | CPU, RAM, GPU, driver, kernel, distro, custom Proton |
| Python ProtonDB fetcher | ✅ Done | Summary + reports endpoints, retry, cache |
| Scoring engine (`src/lib/scoring.ts`) | ✅ Done | 9 unit tests passing |
| ReportCard component | ✅ Done | |
| Badge component | ✅ Done | |
| LogViewer component | ✅ Done | Auto-scroll, 3s poll |
| Modal component | ✅ Done | GPU filter, Apply/Clear/Exit |
| Plugin entry point (`src/index.tsx`) | ✅ Done | Sidebar, routerHook, game_start listener |
| Helper scripts | ✅ Done | `dev-setup.sh`, `deploy.sh` |
| Live API field verification | ✅ Done | Summary endpoint verified; reports endpoint pending on-device |
| On-device smoke test | ⬜ Pending | Requires Steam Deck hardware |
| Badge injection tuning | ⬜ Pending | Requires live Steam DOM inspection |

## Known Pending Items (Pre-Deploy)

### Badge injection position
The badge is injected via `routerHook.addPatch('/library/app/:appid')`. Positioning it to the right of the existing ProtonDB badge requires inspecting the live Steam DOM with CEF DevTools - the exact component path and CSS are Steam-version-dependent. See [[Developer Guide#Remote CEF Debugging]].

### ProtonDB reports endpoint on-device verification
The full reports endpoint (`/api/v1/reports/app/{id}`) returned 404 during automated smoke testing, likely due to rate limiting or geo-restriction. Field names in `ProtonDBReport` should be verified against a live response on a real device.

### `showModal` closeModal signature
`showModal` from `@decky/ui` returns `{ Close, Update }`. The `closeModal` prop on `ProtonPulseModal` is wired via the `modalRef` pattern. Verify this works correctly on the target `@decky/ui` version during on-device testing.

## Deferred to Phase 2

- Local SQLite thumbs-up/down database
- Score adjustment from local user ratings
- Settings overrides for detected system specs
