# Decky UI Learnings

Working notes from Proton Pulse's on-device Steam Deck UI iteration. This page is intentionally practical: it captures what actually behaved well or poorly in the real Decky/Steam environment, especially for `Manage This Game`.

## Main Takeaways

- Prefer a single flat right-side content surface over nested rounded panels.
- Treat Decky focus as a first-class systems problem, not just a styling problem.
- Remove hidden content from layout when showing overlays. Fading it out is not enough.
- Keep only real interactive elements focusable. Container focus produces large, ugly highlight blocks.
- Tight toolbar layouts should avoid Decky `DropdownItem` when horizontal space is constrained.
- Real scrolling requires a truly bounded scroll container. If `scrollHeight === clientHeight`, the joystick has nothing to scroll.

## Flat Surfaces Beat Nested Cards

The most consistent lesson from comparing Proton Pulse to Wine Cellar is that Steam/Decky UI looks cleaner when the right pane behaves like one continuous sheet.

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

Decky focus behavior can feel acceptable in desktop-style React code while still breaking badly on a real Deck.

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

One major source of broken scrolling and ghost focus was leaving the card list in layout while the detail overlay was open.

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

Decky `DropdownItem` looked reasonable in isolation but became hard to control in a compact horizontal toolbar.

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

The detail page improved once `Game`, `Launch Preview`, and `Current Launch Options` stopped behaving like independent mini-cards and started behaving like structured rows.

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

Even small differences in dark shades make a right pane look inset rather than maximized.

Practical lesson:

- use the same background color for overlay shell and inner content sheet
- avoid subtle blue-vs-black mismatches if the goal is a flat Steam-native look

If the user can still see a "panel" inside the page, there is probably still:

- a different background color
- a hidden border
- a residual shadow
- or extra padding framing the inner content

## Settings Tab Lessons

The Settings page also looked better when it moved away from stacked rounded cards and toward flatter sections.

Observed issues:

- native `ToggleField` focus surfaces can bleed wider than the intended visual row
- nested cards in Compatibility Tools looked unlike Wine Cellar
- inner blocks needed to flatten into divider-based sections

Helpful adjustments:

- clip wide toggle focus surfaces inside narrower wrappers
- flatten inner compatibility sections
- keep the whole right pane visually consistent

## Proton Tooling Lessons

The Settings UI itself was not the only source of failure. On-device logs showed that release fetching was failing independently of layout.

Important findings:

- installed Proton compatibility tools can still be detected even when available release fetching fails
- Deck Python `urllib` hit `SSL: CERTIFICATE_VERIFY_FAILED`
- a fallback path is needed for real Deck reliability
- Wine Cellar uses a separate Rust backend with `reqwest`, plus caching

Implication:

- UI should distinguish between:
  - installed tools detected successfully
  - remote release feed unavailable

## Good Defaults for Future Work

- Build future major screens as one flat content surface first.
- Add decorative panel styling only if the information hierarchy truly needs it.
- Assume Steam focus will do the wrong thing unless explicitly guided.
- Test horizontal toolbars on the real Deck early.
- Use logs to confirm whether a "scroll problem" is actually a sizing/layout problem.
- Keep a screenshot history during iteration. The Deck often reveals issues that are not obvious in source or desktop assumptions.

