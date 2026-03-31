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
- [Troubleshooting](#troubleshooting)

See [[On-Device Test Plan]] for the full manual test checklist to run after deploying to hardware.

---

## Prerequisites

| Tool | Version | Notes |
|------|---------|-------|
| Node.js | v16.14+ | Required for frontend build |
| pnpm | v9 | **Must be v9** — other versions break Decky CI |
| Python | 3.x | For backend and tests |
| uv | latest | Python environment/package manager |
| Docker | any | Only needed for compiled backends (C/Rust/Go) — not required for this plugin |
| SSH access | — | Required for on-device testing |

### Install pnpm v9

```bash
sudo npm i -g pnpm@9
```

Verify:
```bash
pnpm --version   # must be 9.x
node --version   # must be v16.14+
```

### Install uv (Python)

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
make setup   # pnpm i + uv sync
make build   # compile frontend → dist/index.js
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
   - **setup** — full initial setup
   - **build** — compile frontend
   - **builddeploy** — build + deploy to Deck in one step
   - **restartdecky** — SSH into Deck and restart `plugin_loader`

---

## Project Structure

```
decky-proton-pulse/
├── src/
│   ├── index.tsx           # Plugin entry — sidebar, badge injection, modal trigger
│   ├── components/
│   │   ├── Modal.tsx       # Ranked report modal with GPU filter + Apply
│   │   ├── ReportCard.tsx  # Individual report card
│   │   ├── Badge.tsx       # Game page badge (injected right of ProtonDB badge)
│   │   └── LogViewer.tsx   # Auto-scrolling log viewer
│   ├── lib/
│   │   └── scoring.ts      # Weighted scoring engine (pure TS, fully unit-tested)
│   └── types.ts            # Shared TypeScript types
├── main.py                 # Python backend — system detection, ProtonDB fetcher, logger
├── tests/
│   ├── conftest.py         # Mock for decky module (required for pytest without Steam SDK)
│   ├── test_logger.py
│   ├── test_system_info.py
│   └── test_protondb.py
├── scripts/
│   ├── dev-setup.sh        # One-command dev environment setup
│   └── deploy.sh           # Package + SCP deploy to Steam Deck
├── dist/                   # Built output (generated, not committed)
├── plugin.json             # Decky plugin manifest
└── package.json
```

**Architecture boundary:** Python owns all I/O (system detection, HTTP, logging). TypeScript owns all scoring, UI, and the Apply action (which calls `SteamClient.Apps.SetAppLaunchOptions` directly — it's a CEF-only JavaScript API).

---

## Building the Plugin

### Frontend (TypeScript/React)

```bash
make build
```

This produces `dist/index.js`. **You must rebuild after every frontend change** — Decky loads the compiled JS, not the source.

To watch for changes during active development:
```bash
make watch
```

If you get library errors, update Decky UI:
```bash
pnpm update @decky/ui --latest
```

### Backend (Python)

No build step needed — Python files are loaded directly by Decky Loader at runtime.

### Clean build output

```bash
make clean   # removes dist/
```

---

## Running Tests

```bash
make test       # Python + TypeScript
make test-py    # Python only  (uv run pytest)
make test-ts    # TypeScript only  (vitest)
```

### TypeScript Tests (vitest)

Tests live in `src/lib/scoring.test.ts` and cover the scoring engine.

Expected output: **9 tests passing**.

### Python Tests (pytest)

Tests live in `tests/` and cover logger, system detection, and ProtonDB fetcher (with mocked HTTP).

Expected output: **17 tests passing**.

The `tests/conftest.py` file mocks the `decky` module, which is only available inside the Steam Deck's Decky runtime — this allows pytest to import `main.py` without a real Steam install.

### Running All Tests

```bash
uv run pytest tests/ -v && pnpm test
```

---

## Deploying to a Steam Deck

Deploying requires SSH access to your Deck. Enable it on the Deck:

**Desktop mode → System Settings → SSH** (or via Konsole: `sudo systemctl enable --now sshd`)

### Option 1: Make (recommended)

```bash
DECK_IP=192.168.1.x make deploy
```

Optional overrides:
```bash
DECK_IP=192.168.1.x DECK_USER=deck TARGET=stable make deploy
```

This runs `make build` first, then calls `scripts/deploy.sh` and SCPs the files to `/home/deck/homebrew/plugins/decky-proton-pulse/` on your Deck.

**To avoid typing `DECK_IP` every time**, set it persistently using one of these approaches:

```bash
# ~/.deckip — just the IP address, loaded automatically by the Makefile
echo '192.168.1.x' > ~/.deckip

# or your shell config (loaded for all commands)
echo 'export DECK_IP=192.168.1.x' >> ~/.zshenv   # zsh
echo 'export DECK_IP=192.168.1.x' >> ~/.bashrc    # bash
```

After setting `~/.deckip` or sourcing your shell config, `make deploy` works with no extra arguments.

### Option 2: Deploy Script directly

```bash
bash scripts/deploy.sh --target stable --deck-ip 192.168.1.x
```

Run `bash scripts/deploy.sh -h` for all options.

After deploying, restart Decky Loader on the Deck:
```bash
ssh deck@192.168.1.x "sudo systemctl restart plugin_loader"
```

Or from the Deck's Decky UI: **Quick Access Menu → Decky → Settings → Reload**.

### Option 2: Manual SCP

```bash
DECK=192.168.1.x   # set once for this session

pnpm build

ssh deck@$DECK "mkdir -p /home/deck/homebrew/plugins/decky-proton-pulse/dist"

scp dist/index.js deck@$DECK:/home/deck/homebrew/plugins/decky-proton-pulse/dist/
scp main.py plugin.json package.json deck@$DECK:/home/deck/homebrew/plugins/decky-proton-pulse/

ssh deck@$DECK "sudo systemctl restart plugin_loader"
```

### Option 3: VSCode Task

With `.vscode/settings.json` configured, use `Ctrl+Shift+B` → **builddeploy**.

### Verifying the Deploy

Check that the plugin loaded without errors:
```bash
ssh deck@192.168.1.x "journalctl -u plugin_loader -n 50 --no-pager"
```

Look for `Proton Pulse initializing` in the output.

---

## Live Reload & Hot Reload

### Python Backend — Always Hot-Reloads

Changes to `main.py` on the Deck take effect on the next plugin reload (restart `plugin_loader` or use Decky's reload). No special setup needed.

### Frontend — Live Reload (Optional)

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

With `LIVE_RELOAD=1`, redeploying `dist/index.js` triggers an automatic reload — **but only when the plugin UI is not currently open**. Close the plugin panel first, then redeploy.

### Iterating Quickly

Typical fast iteration loop:

```bash
DECK=192.168.1.x   # set once for this session

# On dev machine — edit, rebuild, deploy
pnpm build && scp dist/index.js deck@$DECK:/home/deck/homebrew/plugins/decky-proton-pulse/dist/

# On Deck (with LIVE_RELOAD=1) — close plugin panel, wait ~2s for auto-reload
# OR restart manually:
ssh deck@$DECK "sudo systemctl restart plugin_loader"
```

---

## Remote CEF Debugging

The Steam Deck runs a full Chromium Embedded Framework (CEF) context. You can debug the plugin frontend with Chrome DevTools over the network.

### Enable Remote Debugging

**Via Decky UI (easiest):**
Decky Settings → Enable "Allow Remote CEF Debugging"

**Via SSH (manual):**
```bash
ssh deck@192.168.1.x "touch ~/.steam/steam/.cef-enable-remote-debugging"
# Restart Steam for it to take effect
ssh deck@192.168.1.x "sudo systemctl restart steam"
```

### Access DevTools

Open a Chromium-based browser on your dev machine and navigate to:
```
http://192.168.1.x:8081
```

Or use `chrome://inspect` → Configure → add `192.168.1.x:8081`.

You'll see a list of CEF pages. Find the Steam page and click **inspect**.

### Using the Console

In the DevTools console:
- The `SteamClient` global is available for testing CEF APIs directly
- `window.SteamClient.Apps.GetAppOverviewByAppID(appId)` — test game lookups
- `window.SteamClient.Apps.SetAppLaunchOptions(appId, "")` — test Apply/Clear
- `window.SteamClient.GameSessions.GetRunningApps()` — test game-running detection

### Viewing Plugin Logs

The Python backend logs to `/tmp/decky-proton-pulse.log`. View live:
```bash
ssh deck@192.168.1.x "tail -f /tmp/decky-proton-pulse.log"
```

Or enable **Debug Logs** in the Proton Pulse sidebar panel — the log viewer shows the last 200 lines and auto-scrolls.

Plugin loader logs (Python errors, uncaught exceptions):
```bash
ssh deck@192.168.1.x "journalctl -u plugin_loader -f"
```

---

## Troubleshooting

### "Plugin not appearing in Decky"

- Check `journalctl -u plugin_loader -n 50` for import errors in `main.py`
- Ensure `plugin.json` has `"_root"` in the `flags` array (required for CEF access)
- Verify `dist/index.js` was built and deployed

### "SteamClient is not defined"

`SteamClient` is a CEF global — it only exists inside the Steam Deck's CEF context, not in your dev machine's browser or Node. This is expected. Tests that need to mock it should not test CEF-specific code directly.

### "Check ProtonDB button is disabled / always grayed out"

- The button requires navigating to a game page in the Steam library first (it reads the `appid` from the route)
- The button also disables while a game is running

### "ProtonDB reports endpoint returns 404"

The full reports endpoint (`/api/v1/reports/app/{id}`) may be rate-limited or temporarily unavailable. The plugin handles this gracefully with a toast. Try a different `app_id` or wait a few minutes.

### TypeScript build errors after updating `@decky/ui`

```bash
pnpm update @decky/ui --latest
pnpm build
```

Some `SteamClient` sub-APIs (e.g., `GameSessions.GetRunningApps`) have incomplete type stubs in `@decky/ui`. Cast to `any` where necessary — this is a known limitation of the unofficial API.

### Python tests fail with "ModuleNotFoundError: No module named 'decky'"

The `decky` module is only available in the Decky Loader runtime. The `tests/conftest.py` mock handles this for pytest. If you're seeing this error, ensure you're running tests via `uv run pytest` (not bare `python -m pytest`), which uses the project's virtual environment.
