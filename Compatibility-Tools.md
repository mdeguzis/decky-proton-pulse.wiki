# Compatibility Tools

How the plugin installs Proton builds, keeps the rolling Latest slots pointed at the newest build, tells Steam which tool a game should use, and why it never writes `PROTON_VERSION` into launch options. Everything on this page was checked on a Steam Deck running the October 2026 Steam client, not taken from docs.

Issues: [#92](https://github.com/mdeguzis/decky-proton-pulse/issues/92) (applying a tool to a game), [#116](https://github.com/mdeguzis/decky-proton-pulse/issues/116) (rolling slots), [#133](https://github.com/mdeguzis/decky-proton-pulse/issues/133) (usage counts and auto-trim), [#134](https://github.com/mdeguzis/decky-proton-pulse/issues/134) (launch options wiped on apply), [#135](https://github.com/mdeguzis/decky-proton-pulse/issues/135) and [proton-pulse-web#564](https://github.com/mdeguzis/proton-pulse-web/issues/564) (switch support data).

## When Steam needs a restart

Steam builds its list of compatibility tools when it starts and does not rescan `compatibilitytools.d` while running (measured on the October 2026 client, see [#137](https://github.com/mdeguzis/decky-proton-pulse/issues/137)):

- **A newly installed tool** (any version that wasn't on disk when Steam started) can't be selected until Steam restarts. `SpecifyCompatTool` with its name silently resets the game to the Steam default; the plugin's verified switch catches that, puts the previous tool back and shows a toast.
- **A deleted tool** stays in Steam's list until the next restart, so a game can keep pointing at a build that is no longer on disk.
- **The rolling Latest slots** (`proton_ge_latest`, `proton_cachyos_latest`) existed when Steam started, and an update only repoints the links inside them, so games on a slot are expected to pick up the new build without a restart. Not yet measured: confirm by updating GE Latest, then launching a game mapped to Proton-GE-Latest without restarting and checking the Proton log for the new build. The slot's display name in Steam's picker does need a restart to change (the #116 toast says so).

## Rolling Latest slots

`Proton-GE-Latest` and `Proton-CachyOS-Latest` are small directories in `compatibilitytools.d`, about 64K each. Each one holds its own `compatibilitytool.vdf` (internal names `proton_ge_latest` and `proton_cachyos_latest`), a `.proton-pulse-managed` marker with the path of the build it points at, and one symlink per top-level entry of that build. Games mapped to the slot run whatever build it points at, the same way Proton Experimental works, so a game never has to be moved to a new version by hand.

`ensure_rolling_slot` in `lib/compat_tools.py` rebuilds the slot whenever a newer versioned build is installed, and on every plugin load.

## Installing as latest

An install through the latest process (auto-update, or Install as latest) extracts the build to its versioned directory, for example `GE-Proton11-11-x86_64`, and then lets `ensure_rolling_slot` repoint the slot.

Until #133 it extracted the build into the slot directory itself. A normal update to a new version got moved back out to its versioned name, so it looked fine. A Reinstall on the Latest row did not: the versioned directory already existed, so the move was refused and the slot stayed a full 1.5 GB copy. That copy brought the build's own `compatibilitytool.vdf` with it, so the slot's internal name stopped being `proton_ge_latest` and every game mapped to the slot lost its tool. The plugin now removes such a duplicate copy on load (it runs as root, and it checks both directories hold the same version first) and rebuilds the slot.

Every build the latest process installs itself gets a `.proton-pulse-latest-install` marker. A build it only adopts, because it was already installed, does not.

## Which games use a tool

Steam keeps each game's tool choice in `config/config.vdf`:

```
"CompatToolMapping"
{
    "257510" { "name" "GE-Proton8-30" "config" "" "priority" "250" }
    "0"      { "name" "proton_experimental" ... }
}
```

Keys are app ids (non-Steam shortcuts use their 32-bit shortcut id). `name` is the tool's internal name, and app id `0` is the Steam Play default for every game without its own choice. Steam leaves entries behind for uninstalled games and removed tools, so the list is a superset of what is really in use. That is the safe direction when deciding what not to delete.

`compatibilitytool.vdf` has no `internal_name` field. The internal name is the key of the block under `compat_tools`:

```
"compat_tools" { "proton_ge_latest" { "display_name" "Proton-GE-Latest" ... } }
```

`lib/compat_usage.py` reads that key (`tool_vdf_internal_name`) and matches it, plus the directory name and Valve's short names such as `proton_11`, against the mapping. The Compatibility Tools page shows the result as `11-11-x86_64 | used by 2 games` on each installed row, and the Info modal lists the games by name. When `config.vdf` can't be read, usage is reported as unknown and the label is hidden rather than showing a false zero.

Steam writes `config.vdf` when it saves settings, not on every change, so a game switched a moment ago may not show yet.

## Auto-trim

Settings > Compatibility Tools > "Auto-trim unused older Proton tool versions installed from latest rolling release mechanisms". It is off by default because it deletes builds.

When it is on, an install through the latest process removes older builds of the same tool that:

- carry the `.proton-pulse-latest-install` marker (builds you installed yourself, or from before the marker existed, are never touched)
- are not the build the slot points at
- are not mapped to any game, and are not the Steam default

If `config.vdf` can't be read, nothing is removed. Turning the setting on runs one trim straight away and toasts what it removed.

## Applying a tool to a game

The only way to choose a game's tool is `SteamClient.Apps.SpecifyCompatTool(appId, internalName)`, the same call the game's Properties > Compatibility page makes. Verified on the October 2026 client:

- `Apps.GetAvailableCompatTools` and `Settings.GetGlobalCompatTools` no longer exist. The plugin's earlier fix listed tools with the first one, so on this client it never reached `SpecifyCompatTool`. The plugin now asks its backend (`get_compat_tool_choices`) for the installed tools and their exact internal names.
- `SpecifyCompatTool` returns nothing. The new tool shows up in `RegisterForAppDetails` as `strCompatToolName` / `strCompatToolDisplayName` within about 1.5 seconds.
- A name Steam doesn't know does not throw. Steam quietly resets the game to the Steam default. So `src/lib/compatToolSelect.ts` reads the tool back after every switch, and if Steam didn't take it, puts the previous tool back and shows a toast.

### Matching a config's version to an installed tool

Configs and reports name versions the way releases are tagged (`GE-Proton11-11`, `Proton 11.0-2`, or a bare `11.0-2` for Valve stable on ProtonDB). Steam knows the installed tools by other names: newer GE builds as `GE-Proton11-11-x86_64` (internal and display name), Valve builds by short names such as `proton_11`. `matchCompatToolWithRule` in `src/lib/compatToolSelect.ts` tries, in order: exact internal name, exact display name, both with spaces, dashes and underscores ignored, the same ignoring a CPU-target suffix (`-x86_64`, `-x86_64_v3`, `-aarch64`), then a Valve stable version mapped to Valve's short name (Steam keeps one build per Valve major version). Nothing looser. The rule that matched is logged as `matchRule`.

### When the version isn't installed

| Apply from | What happens |
|---|---|
| Configure tab (a report) | GE-Proton versions: a dialog offers install, closest installed, latest installed, or pick |
| Config Editor version dropdown | A not-installed GE-Proton version installs straight away; CachyOS is only logged for now |
| Manage tab Reapply | No install; the switch fails and shows the "not set" toast |
| Valve versions | Never installed by the plugin; Steam provides them |

Choosing Install in the Configure tab dialog installs the version inside the dialog, with the same progress line as the Compatibility Tools tab, and only applies the config once the build exists. `install_proton_ge` just queues a background install, so applying right after queueing used to switch to a tool that wasn't there yet (`src/lib/compatInstallWait.ts` now waits for that run to finish).

Steam only knows the compatibility tools that existed when it started, so a tool installed while Steam is running can't be used until Steam restarts. Measured on the October 2026 client: GE-Proton11-10 was extracted into `compatibilitytools.d` with Steam already running, and `SpecifyCompatTool` with its name reset the game to the Steam default; the same call with `proton_11` worked. An earlier test that seemed to show no restart was needed used GE-Proton11-5, which had been on disk when Steam started, so Steam already knew it. Steam also keeps tools it knew at startup after they are deleted, so a game can keep pointing at a build that is gone until the next restart.

When Steam rejects a fresh tool, the verified switch puts the game back on its previous tool and shows the toast. Since d866cbc ([#137](https://github.com/mdeguzis/decky-proton-pulse/issues/137)) every fresh install, from the Configure dialog or the Compatibility Tools tab, ends with a "Restart Steam to use <tool>" prompt offering Restart Steam (`SteamClient.User.StartRestart`) or Close (`promptSteamRestartForTool` in `src/lib/steamRestartPrompt.ts`). The unattended startup auto-update does not prompt.

## PROTON_VERSION does nothing

Older versions of the plugin wrote `PROTON_VERSION="GE-Proton10-1" %command%` into launch options as if it selected the tool. Nothing in Steam's launch path reads it:

- it is not in the `proton` script of GE-Proton 11-11, Proton-CachyOS, Proton Experimental or Proton 11.0, or in the Steam Linux Runtime
- it is in none of the 597 commits to Valve's `proton` script since January 2018, or the 663 commits to GE-Proton's
- Steam picks the tool before it expands launch options, so no launch option can choose it

The variable is real in [protontricks](https://github.com/Matoking/protontricks), which reads `$PROTON_VERSION` to choose which Proton install winetricks runs against (`PROTON_VERSION="Proton 10.0" protontricks 3139440 -q msxml6`). That's the likely source of the idea. In the public ProtonDB dump from September 2026, 2 of 58,839 reports with launch options contain it, and both are protontricks commands.

It entered the plugin on 2026-03-30 (commit d7bff0b) from an AI-written plan, together with `STEAM_COMPAT_TOOL_INSTALL_PATH`, which doesn't exist either (the real variables are `STEAM_COMPAT_INSTALL_PATH` and `STEAM_COMPAT_TOOL_PATHS`). Since #92 the plugin never writes it, stores the version in the saved config, and strips a leftover copy on the next Apply.

The practical damage: a config built for GE-Proton was applied while Steam kept the game on Valve Proton, and Valve Proton ignores the GE-only switches the report relied on. That matches the crashes reported in #92.

## Launch options

- Applying a report's Proton version from the Configure tab only switches the tool. It touches launch options only to drop a leftover `PROTON_VERSION`. Before #134 it replaced the game's whole launch options with `PROTON_VERSION="..." %command%`.
- Non-Steam shortcuts are written with `SetShortcutLaunchOptions` and read from `strShortcutLaunchOptions`; Steam games use `SetAppLaunchOptions` and `strLaunchOptions` (`setSteamLaunchOptions` in `src/lib/steamApps.ts`). The current client fills both fields for a shortcut, but the shortcut field is the one the shortcut setter writes.
- Deleting a profile in Manage Configurations clears the game's launch options only when they are exactly what that profile applied, and never deletes the published report (bd65ac1, #118, #134; `src/lib/configDelete.ts`).

## Which switches each Proton build reads

Generated from [`src/data/proton-env-support.json`](https://github.com/mdeguzis/decky-proton-pulse/blob/dev/src/data/proton-env-support.json), which `scripts/extract-proton-env-support.py` builds from the `check_environment("PROTON_X", "option")` calls (both `self.` and module-level `g_session.` forms) in each build's upstream `proton` script. Each tool's `source` block in the JSON names the exact repo and release tag, and those upstream files are byte-identical to the ones installed on a Deck. A switch a build doesn't list is silently ignored by that build. Setting a switch to `0` actively turns the option off, even when the game's own fix in Proton turned it on.

| Switch | GE-Proton (GE-Proton11-11) | Proton-CachyOS (cachyos-11.0-20260702-slr) | Proton Experimental (experimental-11.0-20261014) | Proton (stable) (proton-11.0-2c) |
|---|:-:|:-:|:-:|:-:|
| `DXVK_NVAPI_VKREFLEX` | yes | yes |  |  |
| `ENABLE_VKBASALT` | yes | yes |  |  |
| `LOW_LATENCY_LAYER` | yes | yes |  |  |
| `PROTON_D7VK_DDRAW` |  | yes |  |  |
| `PROTON_DISABLE_NVAPI` | yes | yes | yes | yes |
| `PROTON_DLSS_INDICATOR` | yes | yes |  |  |
| `PROTON_DLSS_UPGRADE` | yes | yes |  |  |
| `PROTON_DXVK_D3D8` | yes | yes | yes | yes |
| `PROTON_DXVK_LOWLATENCY` |  | yes |  |  |
| `PROTON_DXVK_SAREK` |  | yes |  |  |
| `PROTON_ENABLE_HDR` | yes |  |  |  |
| `PROTON_ENABLE_MEDIACONV` |  | yes |  |  |
| `PROTON_ENABLE_WAYLAND` | yes | yes |  |  |
| `PROTON_ENABLE_WINEBTH` | yes |  |  |  |
| `PROTON_FORCE_LARGE_ADDRESS_AWARE` | yes | yes | yes | yes |
| `PROTON_FORCE_NVAPI` | yes | yes | yes | yes |
| `PROTON_FSR3_UPGRADE` | yes | yes |  |  |
| `PROTON_FSR4_INDICATOR` | yes | yes |  |  |
| `PROTON_FSR4_UPGRADE` | yes | yes |  |  |
| `PROTON_HEAP_DELAY_FREE` | yes | yes | yes | yes |
| `PROTON_HEAP_ZERO_MEMORY` | yes | yes | yes | yes |
| `PROTON_HIDE_APU` | yes | yes | yes | yes |
| `PROTON_HIDE_INTEL_GPU` | yes | yes | yes | yes |
| `PROTON_HIDE_NVIDIA_GPU` | yes | yes | yes | yes |
| `PROTON_HIDE_VANGOGH_GPU` | yes | yes | yes | yes |
| `PROTON_LOCAL_SHADER_CACHE` | yes | yes |  |  |
| `PROTON_MLFG_UPGRADE` | yes | yes |  |  |
| `PROTON_NATIVE_AGS` | yes | yes |  |  |
| `PROTON_NO_D3D10` | yes | yes | yes | yes |
| `PROTON_NO_D3D11` | yes | yes | yes | yes |
| `PROTON_NO_ESYNC` | yes | yes |  |  |
| `PROTON_NO_FSYNC` | yes | yes | yes | yes |
| `PROTON_NO_NTSYNC` | yes |  |  |  |
| `PROTON_NO_WM_DECORATION` | yes | yes |  |  |
| `PROTON_NO_XIM` | yes | yes | yes | yes |
| `PROTON_NVIDIA_LIBS` | yes | yes |  |  |
| `PROTON_NVIDIA_LIBS_NO_32BIT` | yes | yes |  |  |
| `PROTON_NVIDIA_NVCUDA` | yes | yes |  |  |
| `PROTON_NVIDIA_NVENC` | yes | yes |  |  |
| `PROTON_NVIDIA_NVML` | yes | yes |  |  |
| `PROTON_NVIDIA_NVOPTIX` | yes | yes |  |  |
| `PROTON_OLD_GL_STRING` | yes | yes | yes | yes |
| `PROTON_PREFER_SDL` | yes | yes |  |  |
| `PROTON_SET_GAME_DRIVE` | yes | yes | yes | yes |
| `PROTON_SET_STEAM_DRIVE` | yes | yes | yes | yes |
| `PROTON_USE_HDR` | yes |  |  |  |
| `PROTON_USE_OPTISCALER` | yes | yes |  |  |
| `PROTON_USE_PIPEWIRE` |  | yes |  |  |
| `PROTON_USE_SDL` | yes | yes |  |  |
| `PROTON_USE_WAYLAND` | yes | yes |  |  |
| `PROTON_USE_WINED3D` | yes | yes | yes | yes |
| `PROTON_USE_WINED3D11` | yes | yes | yes | yes |
| `PROTON_USE_WOW64` | yes | yes |  |  |
| `PROTON_USE_WRITECOPY` | yes |  |  |  |
| `PROTON_XESS_UPGRADE` | yes | yes |  |  |
| `PYROVEIL` | yes | yes |  |  |

Besides these switches, GE reads 131 other environment variables, CachyOS 114, Proton Experimental 87 and Proton 11.0 84. Only GE reads `PROTON_ENABLE_HDR`, `PROTON_NO_NTSYNC`, `PROTON_ENABLE_WINEBTH`, `PROTON_USE_D7VK` and the `PROTON_SONY_*` controller options. It refreshes itself now. The `proton-env-support.yml` workflow runs daily and calls the generator with `--latest`, which asks GitHub for each family's newest build: the latest GE-Proton and Proton-CachyOS release, and for Valve the highest `proton-X.Y-N` point tag and newest `experimental-X.Y-YYYYMMDD` tag (Valve's own "latest release" lags behind its lettered point builds). If any tag changed it re-extracts the switches and opens a PR into `dev`, so a person reviews the switch diff before it ships. If nothing changed it does nothing. Opening that PR needs the repo setting "Allow GitHub Actions to create and approve pull requests", turned on for this on 2026-10-29. The default workflow token is still read-only, and only this job asks for write access. The web pipeline publishes the file from the plugin's `main` branch to Cloudflare (proton-pulse-web#564), so it goes live with the plugin release that carries it. You can still refresh by hand with `python3 scripts/extract-proton-env-support.py --tag ge=GE-Proton11-12`. #135 tracks the Config Editor graying out switches the chosen tool ignores.

## Code map

Backend calls (`main.py`, called from the frontend with `callable`):

| Call | What it returns |
|---|---|
| `get_compat_manager_state(tool_id, force_refresh)` | Releases, installed tools (each with `used_by_app_ids` and `is_steam_default`), `usage_available`, install status |
| `get_compat_tool_details(directory_name)` | Info modal data, including the VDF internal name and the games using the tool |
| `get_compat_tool_choices()` | Installed tools as `{tool_name, display_name, directory_name, source}`, where `tool_name` is the exact name `SpecifyCompatTool` takes |
| `install_compat_tool(tool_id, version, install_as_latest, force_reinstall, prune_unused)` | Queues an install; `prune_unused` mirrors the auto-trim setting |
| `trim_unused_compat_versions()` | Runs auto-trim now for every rolling tool; per-tool `{ok, removed, failed, reason?}` |

Modules:

- `lib/compat_tools.py`: tool discovery, rolling slots, duplicate slot self-heal
- `lib/compat_usage.py`: `config.vdf` parsing, usage, auto-trim selection, `steam_tool_choices`
- `lib/proton_ge.py`: download, extract, install marker, post-install slot refresh and trim
- `src/lib/compatToolSelect.ts`: verified `SpecifyCompatTool` with rollback
- `src/lib/compatUsage.ts`: the "used by N games" label and the game names list
- `src/lib/steamApps.ts`: `setSteamLaunchOptions` / `getLaunchOptionsFromDetails` for Steam games and shortcuts
- `src/data/proton-env-support.json` and `scripts/extract-proton-env-support.py`: the switch support data

## Checking things on a Deck

The facts above were measured over the Steam client's CEF debug port, not read from documentation:

```bash
ssh -fN -L 18080:127.0.0.1:8080 deck@$(cat ~/.deckip)   # forward the CEF port
# then send Runtime.evaluate (awaitPromise: true) to the "SharedJSContext" target
# listed at http://127.0.0.1:18080/json/list
```

Useful probes: list `SteamClient.Apps` keys matching `/compat/i` to see which APIs exist, read `strCompatToolName` through `RegisterForAppDetails`, and for layout questions call `getBoundingClientRect` on elements in the "Steam Big Picture Mode" target. Always put a game's original tool back after testing a switch.
