# FAQ -- Frequently Asked Questions

## General

### What is Proton Pulse?

Proton Pulse is a compatibility database for Steam games on Linux. Two parts:

- The website ([proton-pulse.com](https://www.proton-pulse.com/)) -- browse and filter reports by GPU or driver, vote on configs, see the actual hardware specs behind each report
- The Decky Loader plugin -- runs on Steam Deck, scores reports against your real hardware, and writes launch options straight into your Steam game entry

GPL-3.0. Fully open source. No cost.

---

### How is Proton Pulse different from ProtonDB?

ProtonDB is a report aggregator -- it collects community compatibility reports and shows a flat tier (Platinum/Gold/Silver/Borked). Proton Pulse builds on that foundation and adds things ProtonDB does not have:

| What you get with Proton Pulse | ProtonDB |
|---|---|
| Edit or delete your own reports any time | Reports are permanent -- only an admin can remove them |
| Hardware-aware scoring (GPU, driver, Proton version, age) | Flat tier only -- no hardware context |
| Filter reports by your specific GPU or driver | Not available |
| Vote on configs (upvote / downvote best launch options) | Not available |
| Full open data / JSON API -- no key required | Closed |
| Source code fully public (GPL-3.0) | Closed source |
| Apply launch options directly to Steam -- no copy/paste | Not available |
| Submit reports without leaving game (via Decky plugin) | Requires opening the browser |
| Playtime tracking per config | Not available |
| Non-Steam game support (Heroic, GOG, Lutris, etc.) | Not available |

ProtonDB has a much larger historical report archive, and Proton Pulse imports that data as a baseline. The two are complementary -- Proton Pulse is what you use when you want more control over your data and hardware-specific answers.

---

### Is Proton Pulse replacing ProtonDB?

No. Proton Pulse imports ProtonDB data as a foundation and credits it accordingly. The goal is to build a richer, more user-controlled layer on top of the community data that already exists, not to fragment the ecosystem.

---

## Reports and Data

### Can I edit or delete my own reports?

Yes. On ProtonDB, submitted reports are locked. Wrong Proton version, wrong hardware -- you contact an admin and wait. On Proton Pulse you can fix or delete your own reports at any point.

Stale reports are a real problem in compatibility databases. Letting users clean up their own entries is the only way the data stays usable.

---

### Where does the compatibility data come from?

Three sources, merged in priority order:

1. **Pulse Reports** -- reports submitted natively through the Decky plugin or the website, with full hardware capture (GPU, driver, Proton version, kernel, distro, playtime)
2. **ProtonDB mirror** -- a daily snapshot of ProtonDB reports, cached as static JSON at `https://proton-pulse.com/data/{appId}/`
3. **ProtonDB live API** -- real-time fallback for games not yet in the mirror

All data is exposed as static JSON files under `/data/{appId}/`. No API key required. Scriptable, forkable, self-hostable.

---

### What is hardware-aware scoring?

Standard ProtonDB tiers treat all reports equally regardless of hardware. A Platinum report from a 2018 iGPU is weighted the same as one from a Steam Deck OLED.

Proton Pulse scores each report based on how closely the reporter's hardware matches yours:

- **GPU match** -- same vendor (AMD/Nvidia/Intel) scores higher; exact model match scores highest
- **Driver proximity** -- closer driver version scores higher; very old drivers score lower
- **Proton version** -- more recent builds score higher; very old builds are discounted
- **Report age** -- recent reports are weighted more than old ones
- **Tier** -- Platinum/Gold reports start with a higher base weight

The result is a ranked list of reports most relevant to *your* setup, not the average of all hardware.

The full algorithm is documented on the [Scoring Algorithm](Scoring-Algorithm) wiki page and in the [scoring explainer](https://www.proton-pulse.com/scoring.html) on the site.

---

### Is Pulse report data public?

Yes, completely. Every Pulse Report is available as static JSON:

```
https://proton-pulse.com/data/{appId}/pulse-reports.json
```

The data pipeline that generates and updates these files is open source at [github.com/mdeguzis/proton-pulse-data](https://github.com/mdeguzis/proton-pulse-data). No API key, no rate limit, no authentication required to read data.

---

## The Decky Plugin

### What does the Decky plugin do that the website doesn't?

The plugin runs natively on Steam Deck in Gaming Mode and adds things that only work at the OS level:

- **Hardware auto-detection** -- reads your actual GPU, driver, kernel, and Proton version so scores are computed against your real setup, not a manually entered profile
- **Direct launch option writes** -- applies configs directly to the Steam game entry; no clipboard, no copy/paste, no browser
- **In-game submission** -- submit a Pulse Report without leaving the game or switching to Desktop Mode
- **Playtime tracking** -- tracks how long you played under each config so you can see which ones actually work long-term
- **Compatibility tool management** -- install and switch Proton/GE versions from inside the plugin

---

### Why isn't the plugin in the Decky store yet?

The store submission process requires a stable release with a clean build pipeline and no known critical bugs. Proton Pulse is actively maintained and the store submission is on the roadmap. In the meantime, installation via the Decky manual install method takes under a minute -- see the [README](https://github.com/mdeguzis/decky-proton-pulse#installation) for steps.

---

### How does the plugin pick the Proton version for a game?

The same way the game's Properties > Compatibility page does. When you apply a config, the plugin tells Steam which compatibility tool to use, then checks that Steam actually switched. If Steam didn't, the game goes back to the tool it had and you get a toast saying so.

Your launch options are left alone. Older versions wrote `PROTON_VERSION="..."` into them, but nothing in Steam or Proton reads that variable. It belongs to protontricks, where it picks which Proton install winetricks uses. The plugin no longer writes it and removes a leftover one the next time you apply a config. The details are on the [[Compatibility Tools]] page.

---

### Do I need to restart Steam after installing a Proton version?

Yes. Steam only picks up compatibility tools when it starts, so a version you install while Steam is running can't be used until you restart Steam. If you apply a config that needs it before restarting, the plugin leaves the game on the tool it had and tells you the version wasn't set. After an install the plugin asks whether to restart Steam now; once Steam is back, apply the config again.

Games set to Proton-GE-Latest or Proton-CachyOS-Latest are the exception we expect: Steam already knows those, and an update only changes which build they point to.

---

### What does auto-trim delete?

Auto-trim is off unless you turn it on in Settings > Compatibility Tools. When it's on and Proton-GE-Latest or Proton-CachyOS-Latest updates, the plugin removes older versions of that tool that it installed itself through the Latest updates and that no game is set to use. The newest version, anything a game uses, Steam's default tool, and any version you installed yourself are always kept.

---

### Does the plugin work with non-Steam games?

Yes. Games added to Steam via Heroic, Lutris, Bottles, itch.io, and other launchers are resolved to their matching Steam store app ID so ProtonDB and Pulse data load correctly.

---

## Account and Privacy

### Do I need an account to browse reports?

No. You can browse all compatibility reports, filter by hardware, and read configs without an account.

An account (Steam login via OAuth) is required to submit reports and vote on configs.

---

### What data does Proton Pulse collect?

When you submit a Pulse Report, the following is stored:

- Game app ID and title
- Your hardware profile (GPU, driver version, Proton version, kernel, distro)
- Launch options used
- Outcome (working / partial / broken)
- Playtime under this config (optional)
- Your Steam account ID (for report ownership -- edit/delete)

No personal identifiers beyond your Steam ID are stored. Reports are attributed to a Steam ID, not a display name, by default. Full details are in the [Privacy Policy](https://www.proton-pulse.com/privacy.html).

---

## Contributing

### How do I contribute reports?

Install the Decky plugin and submit a Pulse Report from Gaming Mode after playing a game. Reports are reviewed and published to the public JSON API within minutes.

---

### How do I contribute code?

Both repos are open:

- [proton-pulse-data](https://github.com/mdeguzis/proton-pulse-data) -- data pipeline, website, JSON API
- [decky-proton-pulse](https://github.com/mdeguzis/decky-proton-pulse) -- Decky Loader plugin (TypeScript frontend + Python backend)

See the [Developer Guide](Developer-Guide) for environment setup, build steps, and how to test changes on a real Steam Deck.

---

### Can I self-host the data or fork the project?

Yes. The entire stack is GPL-3.0. The static site, data pipeline, and Decky plugin can all be forked and self-hosted. If you self-host the data pipeline, point the plugin's CDN URL at your own host in the plugin settings.
