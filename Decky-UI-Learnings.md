# Decky UI Learnings

Working notes from Proton Pulse's on-device Steam Deck UI iteration. This page is meant to stay practical. It records what actually worked, what broke, and what looked off in the real Decky/Steam environment, especially around `Manage This Game`.

## Main Takeaways

- Prefer a single flat right-side content surface over nested rounded panels.
- Treat Decky focus as a real systems problem, not just a styling problem.
- Remove hidden content from layout when showing overlays. Fading it out is not enough.
- Keep only real interactive elements focusable. Container focus produces large, ugly highlight blocks.
- Tight toolbar layouts should avoid Decky `DropdownItem` when horizontal space is constrained.
- Real scrolling requires a truly bounded scroll container. If `scrollHeight === clientHeight`, the joystick has nothing to scroll.

## Flat Surfaces Beat Nested Cards

The clearest lesson from comparing Proton Pulse to Wine Cellar is that Steam/Decky UI looks better when the right pane behaves like one continuous sheet.

Patterns that worked better:

- one dark background for the whole right pane
- section separation via thin divider lines
- simple stacked rows for metadata
- minimal chrome around content

Patterns that looked worse:

- panel-inside-panel layouts
- multiple rounded cards stacked within another rounded shell
- slightly different dark background colors for parent and child surfaces
- decorative wrapper boxes around mostly textual information

Practical result:

- `Manage This Game` detail screens should aim for a Wine Cellar-like structure:
  - header
  - action row
  - flat info rows
  - report text sections

## Focus Behavior Is the Hard Part

Decky focus behavior can look fine in desktop-style React code and still fall apart on a real Deck.

Observed problems:

- focus leaking back to the left sidebar while the right content detail view is open
- giant white focus rectangles appearing on container elements instead of buttons/rows
- directional movement being handled at the wrong layer
- action rows trapping focus horizontally instead of handing off into page content

What helped:

- make only real controls focusable
- hide or cover the sidebar while detail mode is open
- wire `B` as the intentional exit path from detail mode
- explicitly move focus to the first actionable element when opening overlays
- explicitly send `Down` from toolbar controls into cards
- explicitly send `Down` from action rows into content

What did not help enough on its own:

- visual-only focus styling
- leaving parent/root `Focusable` wrappers to guess navigation correctly
- simply making the overlay visible without changing layout/focus ownership

## Hidden Content Must Leave Layout

One big source of broken scrolling and ghost focus was leaving the card list in layout while the detail overlay was open.

Bad pattern:

- `opacity: 0`
- `pointer-events: none`

That still allows the hidden area to contribute to layout/height calculations.

Better pattern:

- `display: none` while the overlay is open

This was important because the detail view otherwise behaved like an infinitely tall surface instead of a bounded page.

## Real Scroll Containers Matter

The right joystick and directional scroll behavior only work if the detail content lives inside a real bounded scroll region.

Symptoms of a fake/non-bounded scroll area:

- no visible scrollbar
- right joystick appears to do nothing
- `Down` navigation loops in action buttons
- logs show `detailScrollHeight` and `detailClientHeight` are effectively the same giant value

Requirements for a useful detail scroll pane:

- fixed or inherited real height from parent
- `overflow-y: auto`
- hidden background content removed from layout
- no wrapper above it expanding to the full content height

## Tight Horizontal Toolbars

Decky `DropdownItem` looked fine on its own but became awkward in a compact horizontal toolbar.

Issues:

- internal chrome was too large for `Sort` + `GPU` on one line
- labels overlapped or clipped
- focus styling made the toolbar feel bloated

Better pattern:

- compact custom menu buttons
- separate labels outside the button shell
- horizontal movement wired explicitly
- `Down` from the toolbar goes directly to the card list

## Detail Rows Should Read Like Rows

The detail page got better once `Game`, `Launch Preview`, and `Current Launch Options` stopped acting like separate mini-cards and started reading like structured rows.

Better:

- label column + value column
- divider lines
- one continuous content surface

Worse:

- three adjacent rounded boxes
- large empty gutters
- focus landing on a whole wrapper instead of a specific row/button

## Overlay Entry and Exit Rules

The expected model for `Manage This Game` detail is:

- card select opens detail at the top
- detail keeps focus on the right-side content
- `B` backs out one level
- detail should not casually leak focus back to the sidebar

This means:

- on open, force scroll to top
- move focus to the first action or intended top row
- while detail is open, visually and behaviorally isolate the left nav
- on `B`, return to list state, not directly out of the plugin

## Background/Color Matching

Even small differences in dark shades can make the right pane look inset instead of fully open.

Practical lesson:

- use the same background color for overlay shell and inner content sheet
- avoid subtle blue-vs-black mismatches if the goal is a flat Steam-native look

If the user can still see a "panel" inside the page, there is probably still:

- a different background color
- a hidden border
- a residual shadow
- or extra padding framing the inner content

## Settings Tab Lessons

The Settings page also looked better once it moved away from stacked rounded cards and toward flatter sections.

Observed issues:

- native `ToggleField` focus surfaces can bleed wider than the intended visual row
- nested cards in Compatibility Tools looked unlike Wine Cellar
- inner blocks needed to flatten into divider-based sections

Helpful adjustments:

- clip wide toggle focus surfaces inside narrower wrappers
- flatten inner compatibility sections
- keep the whole right pane visually consistent

## Proton Tooling Lessons

The Settings UI was not the only problem. On-device logs showed release fetching was failing separately from layout.

Important findings:

- installed Proton compatibility tools can still be detected even when available release fetching fails
- Deck Python `urllib` hit `SSL: CERTIFICATE_VERIFY_FAILED`
- a fallback path is needed for real Deck reliability
- Wine Cellar uses a separate Rust backend with `reqwest`, plus caching

Implication:

- UI should distinguish between:
  - installed tools detected successfully
  - remote release feed unavailable

## Toast Sound Muting Does Not Work Via `playSound` or `info.sound`

Decky Loader's `toaster.toast()` API exposes `playSound?: boolean` and `sound?: number` fields, but neither silences the toast sound in practice. Here is why.

### What Decky actually does

When `toaster.toast(args)` is called, Decky Loader:

1. Defaults `toast.sound = 6` if not set, and `toast.playSound = true` if not set.
2. Constructs an `info` object that contains `sound: toast.sound` but **does not include `playSound`**.
3. Calls `window.NotificationStore.ProcessNotification(info, toastData, ToastType.New)`.

The `info` object never contains `playSound`.

### Where the sound actually gets played

When Steam renders the toast, the React component calls:

```js
useEffect(() => { e && NotificationStore.PlayNotificationSound(e) }, [e])
```

`PlayNotificationSound(toastData)` does:

```js
const t = toastData.eType;
const r = W[t];                  // looks up Steam's hardcoded notification type map
const i = ChooseSound(r, toastData);
i && PlayNavSound(i);
```

`W` is Steam's internal map of notification types. For eType 31 (the Decky default), `W[31]` has `sound: ToastMisc` and no `playSound` field, so `ChooseSound` resolves to `true` and the sound always plays -- regardless of what we put in `info.sound` or `playSound`.

`ChooseSound(e, t)` logic:
```js
const r = e.playSound ?? !!e.sound;
if ((play_sound_on_toast || bCritical) && (typeof r === 'boolean' && r || typeof r === 'function' && r(...)))
    return e.sound || ...;
return null;
```

With `W[31]`: `r = undefined ?? !!(ToastMisc) = true` -- sound plays.

### The working fix

Pass `eType: 40` when sound should be muted. `W[40]` ("Steam Input Action Set") has `playSound: false`:

```js
W[40] = { showToast: true, playSound: false, eFeature: l.uX, ... }
```

With eType 40: `r = false ?? ... = false` -- `ChooseSound` returns null, no sound plays.

Decky still shows the toast normally because it uses its own `info` object (with `showToast: true`, your title/body) for rendering. The `eType` only affects the `PlayNotificationSound` lookup.

In `src/lib/notify.ts`:

```ts
deckyToaster.toast({ ...args, playSound: soundOn, ...(soundOn ? {} : { sound: 0, eType: 40 }) });
```

`sound: 0` handles the `ChooseSound(info, ...)` path (which uses `info.sound`); `eType: 40` handles the `PlayNotificationSound` path (which uses `W[eType]`).

## Subtle Row Focus Indicator Pattern

Steam's default `DialogButton` focus styling can be suppressed or invisible depending on inline style overrides. A reliable, visually consistent alternative is a thin colored right-side border tracked via React state.

### Pattern

```tsx
const [focusedRow, setFocusedRow] = useState<string | null>(null);

<DialogButton
  onClick={() => {}}
  onFocus={() => setFocusedRow('row-key')}
  onBlur={() => setFocusedRow(null)}
  style={{
    borderRight: focusedRow === 'row-key' ? '3px solid #1a9fff' : '3px solid transparent',
  }}
>
  ...
</DialogButton>
```

- Use a unique string key per row (e.g. `plat-Windows`, `req-0`, `hdr-platform`).
- `transparent` keeps layout stable -- no reflow when focus changes.
- Works on section header rows too: make them `DialogButton` with the same pattern instead of a plain `div`.
- Replace invisible anchor `DialogButton` elements (height:0, opacity:0) with visible focusable section headers so D-pad navigation has no silent gaps.

### Why right side, not left

The left side is used by the current-game highlight indicator (`borderLeft: '3px solid #4c9eff'`). Using the right side avoids collision with that existing affordance.

## Good Defaults for Future Work

- Build future major screens as one flat content surface first.
- Add decorative panel styling only if the information hierarchy truly needs it.
- Assume Steam focus will do the wrong thing unless explicitly guided.
- Test horizontal toolbars on the real Deck early.
- Use logs to confirm whether a "scroll problem" is actually a sizing/layout problem.
- Keep a screenshot history during iteration. The Deck reveals issues that are easy to miss in source or on desktop.
