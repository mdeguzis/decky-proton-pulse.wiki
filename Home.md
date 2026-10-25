# Decky Proton Pulse - Developer Wiki

Decky Proton Pulse is a [Decky Loader](https://github.com/SteamDeckHomebrew/decky-loader) plugin for the Steam Deck. It fetches from the full Proton Pulse pipeline (native Pulse Reports, [ProtonDB](https://www.protondb.com) reports, Steam Web API metadata, Deck / Machine / SteamOS verification, GOG + Epic via Heroic and Junk Store), re-scores every report against your local hardware, syncs configs across devices, and writes launch options directly via the Steam CEF API. ProtonDB is one of several inputs that feed the pipeline, not the whole story -- see the [About page](https://www.proton-pulse.com/about.html#data-sources) for the full data-source list.

## Wiki Pages

| Page | Description |
|------|-------------|
| [[Developer Guide]] | Full setup, build, and testing workflow |
| [[On-Device Test Plan]] | Manual test checklist for hardware validation |
| [[Architecture]] | File-by-file code breakdown and ownership boundaries |
| [[System Design]] | End-to-end flow diagrams, data ownership split, scoring model |
| [[Scoring Algorithm]] | How reports are weighted and ranked |
| [[API Reference]] | Python callables and TypeScript interfaces |
| [[Supabase Voting]] | Current Supabase table, grants, RLS, and client-key setup for report voting |
| [[Steam Auth Flow]] | GitHub Pages Steam sign-in flow, callback behavior, regression notes, and deployment checklist |
| [[ProtonDB Data Resolution]] | Current findings on app ID resolution, mirror misses, and live ProtonDB fallback |
| [[Compatibility Tools]] | Rolling Latest slots, install and auto-trim, how a game's tool is set, why `PROTON_VERSION` does nothing, which switches each Proton build reads |
| [[Data Cache and Metrics]] | Local data caching, startup prefetch, and performance instrumentation |
| [[Data Pipeline]] | CI/CD architecture for the proton-pulse-web GitHub Pages mirror, probe-backfill performance bug and fix |
| [proton-pulse-web wiki](https://github.com/mdeguzis/proton-pulse-web/wiki) | Web app docs: deploy workflow, data pipeline, API reference, Supabase schema, Steam auth, content moderation |
| [[UI Screenshot Gallery]] | Visual walkthrough of the plugin in navigation order, with major modal states |
| [[Phase 1 Status]] | Current implementation status and pending items |

## UI Flow Docs

- [[UI Screenshot Gallery]] is the visual walkthrough of the current product flow.
- [[Developer Guide]] documents the screenshot automation workflow and the current coverage gaps.
- [[On-Device Test Plan]] includes the verification checklist to use when refreshing the gallery on real hardware.

## Quick Start

```bash
git clone https://github.com/mdeguzis/decky-proton-pulse.git
cd decky-proton-pulse
bash scripts/dev-setup.sh
```

See [[Developer Guide]] for full instructions including deploying to your Steam Deck.

## Project Links

- [GitHub Repository](https://github.com/mdeguzis/decky-proton-pulse)
- [Decky Loader](https://github.com/SteamDeckHomebrew/decky-loader)
- [ProtonDB](https://www.protondb.com)
- [Decky Plugin Template](https://github.com/SteamDeckHomebrew/decky-plugin-template)
- [Deckbrew Wiki](https://wiki.deckbrew.xyz)
