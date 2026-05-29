# Developer Guide

This page covers everything you need to build, test, and deploy Decky Proton Pulse during development. It's based on the [official Decky plugin development documentation](https://wiki.deckbrew.xyz).

## Contents

- [Prerequisites](#prerequisites)
- [Initial Setup](#initial-setup)
- [Project Structure](#project-structure)
- [Building the Plugin](#building-the-plugin)
- [Running Tests](#running-tests)
- [Deploying to a Steam Deck](#deploying-to-a-steam-deck)
- [Live Reload & Hot Reload](#live-reload--hot-reload)
- [Remote CEF Debugging](#remote-cef-debugging)
- [UI Screenshot Flow](#ui-screenshot-flow)
- [Log Locations](#log-locations)
- [Troubleshooting](#troubleshooting)

See [[On-Device Test Plan]] for the full manual test checklist to run after deploying to hardware.

---

## Prerequisites

| Tool | Version | Notes |
|------|---------|-------|
| Node.js | 24 | Required for frontend build; pinned in `mise.toml` and GitHub Actions |
| pnpm | v9+ | CI installs pnpm 9 explicitly; newer local pnpm versions are fine with the current lockfile |
| Python | 3.x | For backend and tests |
| uv | latest | Python environment/package manager |
| Docker | any | Only needed for compiled backends (C/Rust/Go) - not required for this plugin |
| SSH access | - | Required for on-device testing |

### Install the pinned toolchain

```bash
make setup
```

That uses `mise.toml` for Node/Python/uv, installs frontend dependencies, and syncs Python dev dependencies.

Verify:

```bash
node --version   # should be v24.x
pnpm --version   # should be 9.x or newer
uv --version
```

If you need to force a command through the pinned Node runtime:

```bash
mise exec node@24 -- corepack pnpm build
```

### Optional manual uv install

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

---

## Initial Setup

```bash
git clone https://github.com/mdeguzis/decky-proton-pulse.git
cd decky-proton-pulse
```

Install dependencies and do an initial build:

```bash
make setup   # pinned toolchain, pnpm deps, and Python deps
make build   # compile frontend -> dist/index.js
```

Or use the helper script if you want version checks for Node/pnpm first:

```bash
bash scripts/dev-setup.sh
```

### VSCode / VSCodium Setup

The template includes pre-configured VSCode tasks. To use them:

1. Copy the default settings file:
   ```bash
   cp .vscode/defsettings.json .vscode/settings.json
   ```
2. Edit `.vscode/settings.json` with your Deck's details:
   ```json
   {
     "deckip": "192.168.1.x",
     "deckpass": "your-deck-password",
     "deckkey": "~/.ssh/id_rsa",
     "deckuser": "deck"
   }
   ```
3. Available tasks (`Ctrl+Shift+B`):
   - **setup** - full initial setup
   - **build** - compile frontend
   - **builddeploy** - build + deploy to Deck in one step
   - **restartdecky** - SSH into Deck and restart `plugin_loader`

---

## Project Structure

```
decky-proton-pulse/
|-- src/
|   |-- index.tsx           # Plugin entry - sidebar, badge injection, modal trigger
|   |-- components/
|   |   |-- Modal.tsx       # Ranked report modal with GPU filter + Apply
|   |   |-- ReportCard.tsx  # Individual report card
|   |   |-- Badge.tsx       # Game page badge (injected right of ProtonDB badge)
|   |   \-- LogViewer.tsx   # Auto-scrolling log viewer
|   |-- lib/
|   |   \-- scoring.ts      # Weighted scoring engine (pure TS, fully unit-tested)
|   \-- types.ts            # Shared TypeScript types
|-- main.py                 # Python backend - system detection, ProtonDB fetcher, logger
|-- tests/
|   |-- conftest.py         # Mock for decky module (required for pytest without Steam SDK)
|   |-- test_logger.py
|   |-- test_system_info.py
|   \-- test_protondb.py
|-- scripts/
|   |-- dev-setup.sh        # One-command dev environment setup
|   |-- deploy.sh           # Package + rsync deploy to Steam Deck
|   \-- sync-version.mjs    # Sync VERSION into package.json + pyproject.toml
|-- dist/                   # Built output (generated, not committed)
|-- VERSION                 # Single source of truth for plugin version
|-- plugin.json             # Decky plugin manifest
|-- package.json            # Node metadata; version is synced from VERSION
\-- pyproject.toml          # Python metadata; version is synced from VERSION
```

**Architecture boundary:** Python owns all I/O (system detection, HTTP, logging). TypeScript owns all scoring, UI, and the Apply action (which calls `SteamClient.Apps.SetAppLaunchOptions` directly - it's a CEF-only JavaScript API).

---

## Building the Plugin

### Versioning

Proton Pulse now keeps its release version in one place:

- `VERSION`

The normal developer flow reads from that file and syncs the value into the metadata Decky and Python tooling still expect:

- `package.json`
- `pyproject.toml`

That sync runs automatically during the usual commands:

- `pnpm run sync-version`
- `make check-translations`
- `pnpm build`
- `make build`
- `scripts/deploy.sh`

If you need to bump the plugin version, edit `VERSION` and then run a normal build or deploy command. You should not hand-edit the version fields in `package.json` or `pyproject.toml`.

### Frontend (TypeScript/React)

```bash
make build
```

This produces `dist/index.js`. **You must rebuild after every frontend change** - Decky loads the compiled JS, not the source.

To watch for changes during active development:
```bash
make watch
```

If you get library errors, update Decky UI:
```bash
pnpm update @decky/ui --latest
```

### Backend (Python)

No build step needed - Python files are loaded directly by Decky Loader at runtime.

### Clean build output

```bash
make clean   # removes dist/
```

---

## Running Tests

```bash
make test       # Python + TypeScript
make test-py    # Python only  (uv run --group dev python -m pytest)
make test-ts    # TypeScript only  (vitest)
make coverage   # full coverage gate and badge generation
```

### TypeScript Tests (vitest)

Tests live beside the TypeScript modules they cover.

Current baseline: **511 tests passing**.

### Python Tests (pytest)

Tests live in `tests/` and cover logger, system detection, and ProtonDB fetcher (with mocked HTTP).

Current baseline: **139 tests passing**.

The `tests/conftest.py` file mocks the `decky` module, which is only available inside the Steam Deck's Decky runtime - this allows pytest to import `main.py` without a real Steam install.

### CI

GitHub Actions builds use Node 24 and set:

```yaml
FORCE_JAVASCRIPT_ACTIONS_TO_NODE24: true
```

That keeps both our build runtime and GitHub JavaScript actions on Node 24 before GitHub flips the hosted runner default.

Coverage rules:

- Overall TypeScript coverage: `90%`
- Overall Python coverage: `90%`
- Pull request changed-line coverage: `95%`

---

## Deploying to a Steam Deck

Deploying requires SSH access to your Deck. Enable it on the Deck:

**Desktop mode -> System Settings -> SSH** (or via Konsole: `sudo systemctl enable --now sshd`)

### SSH Key Setup (recommended - avoids password prompts)

The deploy script uses `rsync` over SSH, but the destination on the Deck stays root-owned. Setting up an SSH key avoids password prompts for the SSH connection itself:

```bash
# Generate a key if you don't have one
ssh-keygen -t ed25519 -C "decky-dev"

# Copy it to the Deck
ssh-copy-id deck@192.168.1.x
```

To keep `/home/deck/homebrew/plugins/decky-proton-pulse/` root-owned and still allow passwordless deploys and reloads, add a narrow sudoers rule on the Deck:
```bash
cat <<'EOF' | sudo tee /etc/sudoers.d/zz-decky-proton-pulse
deck ALL=(root) NOPASSWD: /usr/bin/mkdir, /usr/bin/rsync, /usr/bin/systemctl
EOF
sudo chmod 440 /etc/sudoers.d/zz-decky-proton-pulse
sudo visudo -cf /etc/sudoers
```

After that, verify:
```bash
ssh deck@192.168.1.x "sudo -n mkdir -p /home/deck/homebrew/plugins/decky-proton-pulse"
ssh deck@192.168.1.x "sudo -n systemctl restart plugin_loader"
```

### Option 1: Make (recommended)

```bash
make deploy
```

Or with an explicit IP:
```bash
DECK_IP=192.168.1.x make deploy
```

Optional overrides:
```bash
DECK_IP=192.168.1.x DECK_USER=deck TARGET=stable make deploy
```

**To avoid typing `DECK_IP` every time**, set it persistently:

```bash
# ~/.deckip - just the IP address, loaded automatically by the Makefile
echo '192.168.1.x' > ~/.deckip

# or your shell config (loaded for all commands)
echo 'export DECK_IP=192.168.1.x' >> ~/.zshenv   # zsh
echo 'export DECK_IP=192.168.1.x' >> ~/.bashrc    # bash
```

For a clean build + full test run before deploying:
```bash
make build-and-deploy
```

### Option 2: Deploy Script directly

```bash
bash scripts/deploy.sh --target stable --deck-ip 192.168.1.x
```

Run `bash scripts/deploy.sh -h` for all options.

### Option 3: Manual rsync

```bash
DECK=192.168.1.x   # set once for this session

make build

ssh deck@$DECK "sudo -n mkdir -p /home/deck/homebrew/plugins/decky-proton-pulse/dist"
rsync -az --delete --chown=root:root --rsync-path="sudo -n rsync" \
  dist/index.js main.py plugin.json package.json README.md LICENSE \
  deck@$DECK:/home/deck/homebrew/plugins/decky-proton-pulse/
```

### Option 4: VSCode Task

With `.vscode/settings.json` configured, use `Ctrl+Shift+B` -> **builddeploy**.

### After Deploying

Restart Decky Loader to load the new version:
```bash
ssh deck@192.168.1.x "sudo systemctl restart plugin_loader"
```

Or from the Deck: **Quick Access Menu -> Decky -> Settings -> Reload**.

Verify it loaded:
```bash
ssh deck@192.168.1.x "journalctl -u plugin_loader -n 50 --no-pager | grep -i 'proton\|error'"
```

---

## Live Reload & Hot Reload

### Python Backend - Always Hot-Reloads

Changes to `main.py` on the Deck take effect on the next plugin reload (restart `plugin_loader` or use Decky's reload). No special setup needed.

### Frontend - Live Reload (Optional)

To avoid a full `plugin_loader` restart on every frontend change:

1. SSH into the Deck and edit the plugin_loader service:
   ```bash
   sudo systemctl edit plugin_loader.service
   ```
2. Add this override:
   ```ini
   [Service]
   Environment="LIVE_RELOAD=1"
   ```
3. Apply:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart plugin_loader
   ```

With `LIVE_RELOAD=1`, redeploying `dist/index.js` triggers an automatic reload - **but only when the plugin UI is not currently open**. Close the plugin panel first, then redeploy.

### Iterating Quickly

```bash
DECK=192.168.1.x   # set once for this session

# Edit, rebuild, push just the frontend
make build && \
  ssh deck@$DECK "sudo -n mkdir -p /home/deck/homebrew/plugins/decky-proton-pulse/dist" && \
  rsync -az --chown=root:root --rsync-path="sudo -n rsync" \
    dist/index.js deck@$DECK:/home/deck/homebrew/plugins/decky-proton-pulse/dist/

# Then on the Deck: close plugin panel -> auto-reload (with LIVE_RELOAD=1)
# OR restart manually:
ssh deck@$DECK "sudo systemctl restart plugin_loader"
```

---

## Capturing Store Page Screenshots

To take a screenshot of the Steam store page for a specific game (e.g., to verify the store page badge), pass `STORE_URL=` to `make take-screenshot`:

```bash
STORE_URL=https://store.steampowered.com/app/848480 make take-screenshot
```

**What happens under the hood:**

1. The Makefile passes `--store-url` to `scripts/take_cef_screenshot.py`.
2. The script connects to `SharedJSContext` via CDP (Chrome DevTools Protocol at `localhost:8080`).
3. It calls `SteamClient.URL.ExecuteSteamURL('steam://store/<appId>')` from within the Steam JS context - this is the only reliable way to navigate the embedded store browser from outside the UI. Direct `Page.navigate` CDP calls are blocked by Steam.
4. It polls `localhost:8080/json` for up to 5 seconds until a new CEF target with a `store.steampowered.com/app/<id>` URL appears.
5. `choose_capture_target()` runs with `prefer_steamweb=True`, which selects the actual store page target over the default BPM target.
6. A screenshot of the store page frame is saved to `$HOME/storage/screenshots/`.

**Notes:**
- Pass only the base store URL; the app ID is extracted automatically.
- The screenshot captures the store page CEF frame directly (the raw page without the Steam UI overlay). The Proton Pulse badge is injected into the Steam UI overlay (SharedJSContext), so it will not appear in the store page frame screenshot.
- To verify badge visibility you need a screenshot of SharedJSContext's DOM, which requires a separate capture or a phone screenshot of the screen.

---

## UI Screenshot Flow

The wiki gallery is intended to read like a guided product walkthrough, not an alphabetical asset dump.

Current gallery order:

1. `manage-game`
2. `manage-configurations`
3. `compatibility-tools`
4. `logs`
5. `settings`
6. `issue-reporting`
7. `about`

The source of truth for that order is `config/ui_screenshot_manifest.json`. Publishing now filters the gallery to the live manifest and preserves manifest order, so retired screenshot slots should disappear automatically on the next publish.

Useful commands:

```bash
cd decky-proton-pulse
DECK_IP=$(cat ~/.deckip) make capture-project-screenshots
```

Capture a smaller slice:

```bash
DECK_IP=$(cat ~/.deckip) SCREENSHOT_MATCH=manage-game make capture-project-screenshots
```

Republish the gallery without taking new screenshots:

```bash
UV_CACHE_DIR=/tmp/uv-cache uv run python scripts/publish_screenshots_to_wiki.py --screenshots-dir ../screenshots --wiki-dir ../decky-proton-pulse.wiki
```

### Current Coverage

- Manage Game default and key report-detail flows
- Manage Configurations default list view
- Compatibility Tools main tab and release picker
- Logs viewer modal
- Settings general view, cache manager modal, and language selector
- Issue Reporting template selector
- About tab

### Major Screenshot Gaps Worth Wiring Next

- Manage Configurations config editor modal
  Reason: this is the main authoring surface for saved launch-option profiles, but the gallery only shows the list page.
- Manage Configurations ProtonDB submit modal
  Reason: it is a distinct user-facing workflow from the actions menu and currently undocumented visually.
- Manage Game missing-version decision modal
  Reason: this is the most important exception path in the apply flow and explains how missing Proton-GE versions are handled.
- Manage Game installed-version picker modal
  Reason: it is the follow-up branch after the missing-version dialog and is a separate decision surface.
- Compatibility Tools install-from-ZIP modal
  Reason: it is a primary install path and recently regressed from visibility in the version browser.
- Logs tab base view
  Reason: the gallery only shows the full-screen viewer, but not the tab users land on first.
- Settings advanced cache/performance section
  Reason: the current gallery shows the settings shell and cache manager, but not the metrics box and cache coverage stats that now matter operationally.

## Remote CEF Debugging

The Steam Deck runs a full Chromium Embedded Framework (CEF) context. You can debug the plugin frontend with Chrome DevTools over the network.

### Bootstrap Remote Dev Helpers

Run this once per Deck:

```bash
make setup-remote-dev DECK_IP=$(cat ~/.deckip)
```

That installs a narrow sudoers rule, enables CEF remote debugging, enables Decky live reload, and restarts `plugin_loader`.

After this, deploy/reload and CEF helper targets should not ask for a Deck sudo password.

### Enable Remote Debugging

```bash
DECK_IP=$(cat ~/.deckip) make cef-debug-enable
```

### Access DevTools

Open a Chromium-based browser on your dev machine and navigate to:
```
http://192.168.1.x:8081
```

Or use `chrome://inspect` -> Configure -> add `192.168.1.x:8081`.

You'll see a list of CEF pages. Find the Steam page and click **inspect**.

### Save A CEF Capture Pack

```bash
DECK_IP=$(cat ~/.deckip) make get-cef-capture
```

The capture lands under `../cef-captures/<timestamp>` and updates `../cef-captures/latest`. Use it with `make get-logs`; the capture shows what CEF exposed, while the logs show what the plugin did.

### Using the Console

In the DevTools console:
- The `SteamClient` global is available for testing CEF APIs directly
- `window.SteamClient.Apps.GetAppOverviewByAppID(appId)` - test game lookups
- `window.SteamClient.Apps.SetAppLaunchOptions(appId, "")` - test Apply/Clear
- `window.SteamClient.GameSessions.GetRunningApps()` - test game-running detection

---

## Log Locations

All relevant log files when debugging on a real Steam Deck:

| Log | Location | How to view |
|-----|----------|-------------|
| Plugin app log | `/tmp/decky-proton-pulse.log` | `tail -f /tmp/decky-proton-pulse.log` |
| Plugin loader service | `journalctl -u plugin_loader` | `journalctl -u plugin_loader -f` |
| Plugin loader (last 100 lines) | `journalctl -u plugin_loader` | `journalctl -u plugin_loader -n 100 --no-pager` |
| Steam / CEF | `~/.steam/steam/logs/` | `ls ~/.steam/steam/logs/` |
| Plugin files on Deck | `/home/deck/homebrew/plugins/decky-proton-pulse/` | `ls -la /home/deck/homebrew/plugins/decky-proton-pulse/` |

### Plugin App Log (most useful for day-to-day debugging)

```bash
# Follow live
ssh deck@192.168.1.x "tail -f /tmp/decky-proton-pulse.log"

# Dump last 50 lines
ssh deck@192.168.1.x "tail -50 /tmp/decky-proton-pulse.log"

# Search for errors
ssh deck@192.168.1.x "grep -i 'error\|warn\|exception' /tmp/decky-proton-pulse.log"
```

The log rotates at 5MB (2 backups: `pp.log.1`, `pp.log.2`). Enable **Debug Logs** in the Proton Pulse sidebar to increase verbosity without restarting.

### Plugin Loader Log (for import errors, crashes, Python exceptions)

```bash
# Follow live
ssh deck@192.168.1.x "journalctl -u plugin_loader -f"

# Since last boot
ssh deck@192.168.1.x "journalctl -u plugin_loader -b --no-pager"

# Filter to this plugin only
ssh deck@192.168.1.x "journalctl -u plugin_loader -b --no-pager | grep -i 'proton\|pulse'"
```

### Viewing Logs Without SSH

The **Logs** section in the Proton Pulse sidebar panel shows the last 200 lines of the plugin app log, auto-scrolling to the bottom. Enable **Debug Logs** in the same panel to capture verbose output without leaving the Deck.

---

## Troubleshooting

### Plugin doesn't appear in Decky after deploy

1. Check the plugin loader log for Python import errors:
   ```bash
   ssh deck@192.168.1.x "journalctl -u plugin_loader -n 50 --no-pager"
   ```
2. Confirm `dist/index.js` was deployed:
   ```bash
   ssh deck@192.168.1.x "ls -la /home/deck/homebrew/plugins/decky-proton-pulse/dist/"
   ```
3. Ensure `plugin.json` has `"_root"` in the `flags` array - required for CEF access
4. Try a full restart: `sudo systemctl restart plugin_loader`

### "Permission denied" when deploying

The deploy flow uses `rsync` with remote `sudo` so the plugin directory can stay root-owned. If it still fails, the usual cause is that the passwordless sudo rule for `mkdir`/`rsync` is missing or not matching:

```bash
# Check the sudoers file on the Deck
ssh deck@192.168.1.x "sudo cat /etc/sudoers.d/zz-decky-proton-pulse"
ssh deck@192.168.1.x "sudo visudo -cf /etc/sudoers"

# Confirm the non-interactive commands work
ssh deck@192.168.1.x "sudo -n mkdir -p /home/deck/homebrew/plugins/decky-proton-pulse"
ssh deck@192.168.1.x "sudo -n systemctl restart plugin_loader"
```

### `make deploy-reload` still asks for a sudo password

If SSH works but `make deploy-reload` still prompts, test the non-interactive sudo commands manually. If either of these asks for a password, the Deck's sudoers rule is missing or not being matched:

```bash
ssh deck@192.168.1.x "sudo -n mkdir -p /home/deck/homebrew/plugins/decky-proton-pulse"
ssh deck@192.168.1.x "sudo -n systemctl restart plugin_loader"
```

### "Check ProtonDB button" is always grayed out

- Navigate to a game's library page first - the button reads the `appid` from the route
- If on a game page but still grayed out, check `journalctl -u plugin_loader` for JavaScript errors
- The button also disables while a game is running

### Plugin log not updating / empty log viewer

- Confirm the log file exists: `ssh deck@192.168.1.x "ls -la /tmp/decky-proton-pulse.log"`
- If missing, the plugin hasn't run yet - check the plugin loader journal for startup errors
- The log viewer polls every 3 seconds; it shows "No logs yet." until the file exists

### Game page button or injected UI patch is missing

When a button, badge, or shortcut patch does not show up on a Steam game page, check these together:

1. the current Steam route
2. the live DOM in CEF DevTools
3. Proton Pulse frontend logs

Start with:

```bash
DECK_IP=192.168.1.x make cef-debug-enable
DECK_IP=192.168.1.x make get-logs
```

Then:

1. Open the target game page on the Deck.
2. On your desktop, open `http://192.168.1.x:8081`.
3. Pick the Steam CEF target and open DevTools.
4. In the Elements panel, inspect the action row near the controller and gear icons.
5. In the Console, verify the current route:

```js
window.location.pathname
```

6. Check whether Proton Pulse's injected node already exists:

```js
document.getElementById('proton-pulse-game-page-shortcut')
```

7. If it does not exist, inspect the nearby buttons manually:

```js
[...document.querySelectorAll('button,[role="button"]')]
  .filter((node) => node instanceof HTMLElement && node.offsetParent !== null)
  .map((node) => {
    const rect = node.getBoundingClientRect();
    return {
      text: node.textContent?.trim() ?? '',
      className: node.className,
      left: Math.round(rect.left),
      right: Math.round(rect.right),
      top: Math.round(rect.top),
      width: Math.round(rect.width),
      height: Math.round(rect.height),
    };
  });
```

This usually shows whether Steam changed the action row layout or button sizing in a recent client update.

Frontend log lines to look for in `make get-logs` output:

- `Observed focused library app route`
- `Experimental game page shortcut toggled`
- `Syncing experimental game page shortcut button`
- `Experimental game page shortcut anchor not found`
- `Experimental game page shortcut anchor found`
- `Experimental game page shortcut inserted`

Interpretation:

- If you never see `Syncing experimental game page shortcut button`, the route hook is not firing.
- If you see `anchor not found`, Steam's current DOM layout no longer matches the injected-button heuristics.
- If you see `inserted` but nothing is visible, Steam may be restyling or removing the injected node after insertion.

For that last case, keep DevTools open and watch the Elements panel while moving between game pages.

### ProtonDB reports endpoint returns 404

The full reports endpoint (`/api/v1/reports/app/{id}`) may be rate-limited or temporarily unavailable from your network. The plugin handles this gracefully with a toast. Try:
- A different `app_id` (Elden Ring: `1245620`, Cyberpunk 2077: `1091500`)
- Running the curl from the Deck itself rather than your dev machine
- Waiting a few minutes if rate-limited

### Python tests fail with "ModuleNotFoundError: No module named 'decky'"

The `decky` module is only available in the Decky Loader runtime. Run tests via `make test-py` or `uv run --group dev python -m pytest` so the project environment and test dependencies are active.

### TypeScript build errors after updating `@decky/ui`

```bash
pnpm update @decky/ui --latest
make build
```

Some `SteamClient` sub-APIs (e.g., `GameSessions.GetRunningApps`) have incomplete type stubs in `@decky/ui`. Cast to `any` where necessary - this is a known limitation of the unofficial API.

### "SteamClient is not defined" in tests or local browser

`SteamClient` is a CEF global injected by Steam - it only exists inside the Steam Deck's CEF context. It won't be available in Node (for tests) or a regular browser. This is expected; don't try to test CEF-specific code paths outside of on-device testing.
# Developer Guide

Related pages:

- [Plugin Maintenance](Plugin-Maintenance)

## Self-Update System

### Why the plugin uses the `root` flag

The `plugin.json` file includes `"flags": ["root"]` which tells Decky Loader to run the plugin's Python backend with root privileges. This is required for the self-update feature to work.

**The problem:** Decky Loader creates plugin directories owned by `root:root`. When a plugin wants to update itself (download a new release zip and replace its own files), the Python backend needs write access to that directory. Without root privileges, the backend process runs as the `deck` user and gets `Permission denied` on every write attempt.

**What `flags: ["root"]` does:** Decky Loader itself runs as root via a systemd service. When it spawns a plugin's backend process, it normally drops privileges to the `deck` user. The `"root"` flag tells Decky to skip that privilege drop, so the plugin's `main.py` and all its `callable()` endpoints execute as root. This lets the updater's `shutil.rmtree()` + `shutil.move()` calls succeed when replacing the plugin directory.

### Alternatives we evaluated

We investigated several approaches before settling on the root flag:

1. **Direct Python file replacement (`shutil`)** - fails with `PermissionError` because the plugin dir is root-owned and the process runs as `deck`

2. **`sudo -n` (passwordless sudo)** - only works if the user has run `make setup-remote-dev` which configures a sudoers rule. Not available by default on SteamOS

3. **`rsync --delete` over the existing directory** - fails because rsync can't create or remove files in a root-owned parent directory

4. **Decky Loader's internal WebSocket API (`browser/request_plugin_install`)** - deprecated in Decky v3.x. The old store-based install endpoint is no longer exposed to plugins

5. **Decky Loader's HTTP API (`localhost:1337`)** - requires CSRF token auth via WebSocket query params, not accessible from the plugin backend. All HTTP endpoints return 403 Forbidden even with the token from `/auth/token`

6. **`serverAPI.callPluginMethod("settings/install_plugin_from_zip")`** - undocumented internal Decky route that could break between versions

7. **Changing file ownership to `deck`** during deploy - would work for self-update but breaks Decky Loader's assumption that plugin dirs are root-owned. Other plugins and the Loader itself expect root ownership

The `root` flag is the standard pattern used by other GitHub-hosted plugins that implement self-updating (outside the Decky Plugin Store). It's the only approach that works reliably without requiring manual user setup or depending on undocumented internal APIs.

### Security considerations

Running as root means all backend `callable()` functions execute with full system privileges. We mitigate this by:

- Not accepting arbitrary file paths from the frontend (the update URL comes from the GitHub API response, not user input)
- Extracting to `/tmp` first and validating the zip structure before moving to the plugin dir
- Only using root privileges for the file swap operation, not for everyday plugin functionality

### Reverting the root flag

If the plugin is ever accepted to the Decky Plugin Store, the store handles updates centrally via its own root-privileged flow. At that point:

1. Remove `"root"` from `plugin.json` flags (revert to `[""]`)
2. Remove the self-update UI from `GeneralSettingsTab.tsx`
3. Remove `plugin_updater.py` and the `apply_update` / `check_for_update` backend methods
4. The store's update mechanism takes over entirely

### Update channels

The plugin's Settings tab exposes three update channels:

1. **Release** - the latest stable GitHub release on `mdeguzis/decky-proton-pulse`. Skips prereleases.
2. **Pre-release** - the first entry from `/releases?per_page=10`, which includes prereleases. Useful for trying release candidates.
3. **Developer (rolling)** - the rolling `developer` tag, refreshed by `make github-dev-release` after every push to `main`. Always offers an update since it's a moving target.

### Refreshing the developer channel

Use `make github-dev-release` to push a fresh build to the rolling `developer` tag. The target:

1. Builds the current HEAD via `make package` (produces `decky-proton-pulse-vX.Y.Z.zip`).
2. Calls `scripts/deploy.sh --skip-build --github-dev-release --no-dry-run`.
3. The script deletes the existing GitHub release at the `developer` tag (with `--cleanup-tag` so the tag goes too).
4. Recreates the release at the current commit with title `Developer build (sha)`, marked as a prerelease, with the zip attached.

The plugin's "Developer (rolling)" channel polls `/releases/tags/developer` and downloads whatever zip is currently attached, so users can re-install on demand without waiting for a versioned release.

### When to run github-dev-release

Run it any time you push plugin code to `main` that you want the user to be able to test by tapping Update on the Deck. This avoids the local-deploy step (no SSH, no rsync, no setup-remote-dev) at the cost of one CI-skipping `make` invocation per push.

Don't run it for:

- Doc-only commits (no code change)
- Feature branches (the developer tag should track `main` only)
- Pushes where you're already doing a versioned `github-release` or `github-pre-release`
