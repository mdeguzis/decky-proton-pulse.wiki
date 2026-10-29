# Security

The plugin's threat model is small but real. It writes launch options to Steam, talks to a Supabase backend, and self-updates from GitHub releases. This page documents the gates that keep those paths safe and links to where the enforcement code lives.

## Reporting a vulnerability

Do **not** open a public GitHub issue for a security finding. Use one of these:

- **Preferred:** private GitHub security advisory: <https://github.com/mdeguzis/decky-proton-pulse/security/advisories/new>
- **Email fallback:** <mdeguzis@gmail.com> with subject `[SECURITY] Decky Proton Pulse: ...`

Full policy (scope, SLA, safe harbor, coordinated-disclosure default): [`SECURITY.md`](https://github.com/mdeguzis/decky-proton-pulse/blob/main/SECURITY.md) at the repo root.

## Shared gates (Supabase backend)

The plugin's cloud sync + submit paths flow through the same Supabase backend that the [Proton Pulse web app](https://github.com/mdeguzis/proton-pulse-web) runs. That means the plugin inherits every gate documented in the [Security Guardrails wiki](https://github.com/mdeguzis/proton-pulse-web/wiki/Security-Guardrails) over there:

- **CodeQL** static analysis on every push and pull request (JavaScript surfaces).
- **Semgrep** SAST for the Deno TypeScript edge functions (planned, [proton-pulse-web#316](https://github.com/mdeguzis/proton-pulse-web/issues/316)).
- **Dependabot** for dependency CVEs.
- **npm audit** gate on high / critical in `.github/workflows/security-scan.yml`.
- **SBOM** generation + **Grype** vulnerability scan (planned, [proton-pulse-web#317](https://github.com/mdeguzis/proton-pulse-web/issues/317)).
- **Supabase Row-Level Security** so a user can only read and modify their own rows in `user_configs`, `user_proton_configs`, `user_systems`.
- **RLS regression test suite** (`tests/rlsRegression.test.js` in the web repo). Since 2026-10-29 it also checks that nobody but the owner can edit a report. Flagging goes through the `submit_flag` RPC instead of writing the report row. See [Report writes and flagging](https://github.com/mdeguzis/proton-pulse-web/wiki/Security-Guardrails#report-writes-and-flagging-rls-2026-10-29).
- **VirusTotal** attachment scanner on issue and PR comments.
- **Content moderation** on user-submitted free-text via OpenAI's moderation API.
- **Per-IP rate limits** on public edge functions.
- **Rate-limit abuse alerts** to Discord (planned, [proton-pulse-web#320](https://github.com/mdeguzis/proton-pulse-web/issues/320)).
- **HMAC-SHA256** signed internal auth tokens between plugin and backend.
- **Vulnerability disclosure policy** with private-advisory-first channel and 72-hour ack SLA.

Both repos mirror the disclosure policy so a researcher only has to read one file regardless of which repo they were investigating.

## Plugin-specific paths worth calling out

- **Launch-option writes.** The plugin writes strings to `SteamClient.Apps.SetAppLaunchOptions` on the local Steam client. Anything sent by the cloud (a report the user pulls down, a config restored from another device) is validated against a launch-option catalog in `src/lib/launchVars.ts` before being applied. The plugin never blindly executes an arbitrary string from a remote source.
- **Self-updater.** `lib/plugin_updater.py` fetches release ZIPs from GitHub, validates the download against the release manifest, and installs into the plugin directory. The plugin can only self-update from GitHub releases owned by `mdeguzis/decky-proton-pulse`.
- **Plugin-link handshake.** The `plugin-link-*` edge functions rotate a short-lived pairing code so a browser session can bind to a local plugin without either side exposing a durable secret. See the Supabase Voting page in the web wiki for the schema.
- **Cloud sync.** Configs the user marks as public sync to `user_proton_configs`. Ownership is enforced at the database via Row-Level Security; the plugin never writes with a service-role key.

## Local pinning tests

- The web repo's [`tests/securityMd.test.js`](https://github.com/mdeguzis/proton-pulse-web/blob/main/tests/securityMd.test.js) pins the shared disclosure content (scope, SLA, safe-harbor language).
- Backend Python tests under `tests/test_plugin_updater.py` cover the self-updater's tarball validation.

## Docs mirror

Any change to a security gate here or in the [web Security Guardrails](https://github.com/mdeguzis/proton-pulse-web/wiki/Security-Guardrails) is mirrored to the other page in the same session so plugin users see the same posture web users do. This is the "docs mirror" clause of the security-first rule.
