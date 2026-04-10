# Decky Plugin Loader Submission

![Proton Pulse Logo](https://raw.githubusercontent.com/mdeguzis/decky-proton-pulse/main/assets/logo.png)

This is an unlisted working page for the Decky Loader submission write-up.

...-- This is a passion project that I'll use no matter what --...

Proton Pulse exists because using ProtonDB well on a Steam Deck still takes too much bouncing around. The usual routine is familiar to anyone who cares about Linux gaming: open a browser, search for the game, skim a pile of reports, guess which ones are close to your hardware, then go back into Steam and type launch options by hand. It works, but it is clunky, and it breaks the flow of just sitting down with your Deck and playing something.

The goal of this project is simple: bring that whole loop into the Steam UI itself. Proton Pulse pulls ProtonDB reports for the game in front of you, scores them against your system, and lets you apply useful launch options without making you leave game mode or copy flags around manually (CEF control). The main aim was to provide a similar experience to Steam's controller templates interface, complete with a voting system as well, allowing us to use ProtonDB the way it was meant to.

I built it from the perspective of somebody who genuinely likes Linux gaming, likes what Proton and ProtonDB have made possible, and wants the Steam Deck experience to feel tighter, faster, and a little less duct-taped together.

BUILDING STUFF and more cool stuff

The project has careful unit and integ tests, with smoke testing done for every release on my Steam deck. The Makfile is also very thought out, with building, releasing, and on-device debugging flows (bc Makefiles rule). The build also will fail if the language support drops below 90%, ensuring additional quality checks. The automated screenshot suite via `LANG=all make capture-project-screenshots` auto uploads to the project wiki, providing screenshots for international users to point towards if there is gaps in translations. 

## Table of Contents

- [What Makes The Data Side Work](#what-makes-the-data-side-work)
- [Why The Data Pipeline Matters](#why-the-data-pipeline-matters)
- [Main User Flow On Steam Deck](#main-user-flow-on-steam-deck)
- [1. Open Proton Pulse From A Game](#1-open-proton-pulse-from-a-game)
- [2. Review The Best-Matching Reports](#2-review-the-best-matching-reports)
- [3. Open A Full Report And Compare Hardware](#3-open-a-full-report-and-compare-hardware)
- [4. Apply Or Adjust Launch Options](#4-apply-or-adjust-launch-options)
- [5. Save A Reusable Configuration](#5-save-a-reusable-configuration)
- [6. Manage Proton And Proton-GE Builds](#6-manage-proton-and-proton-ge-builds)
- [7. Logs, Cache, And Translation-Aware Settings](#7-logs-cache-and-translation-aware-settings)
- [8. Submitting Feedback And Helping The Ecosystem](#8-submitting-feedback-and-helping-the-ecosystem)
- [Useful Links](#useful-links)

## What Makes The Data Side Work

Proton Pulse wouldn't work the way it does without careful data processing around ProtonDB reports. This is done via a companion data system: [`proton-pulse-data`](https://github.com/mdeguzis/proton-pulse-data).

That repo publishes a GitHub Pages mirror and coverage view for the report data the plugin uses via a data pipeline (GitHub actions):

- Main index: <https://mdeguzis.github.io/proton-pulse-data/>
- Coverage report: <https://mdeguzis.github.io/proton-pulse-data/coverage.html>
- Example endpoint pattern:
  - `https://mdeguzis.github.io/proton-pulse-data/data/{appId}/index.json`
  - `https://mdeguzis.github.io/proton-pulse-data/data/{appId}/latest.json`

The idea is to keep Proton Pulse feeling fast and reliable on-device while still respecting the messy reality of ProtonDB coverage:

- some games are present in the monthly upstream dump
- some are missing there but available through live ProtonDB detailed data
- some only show summary-level truth that the page exists
- some are visible in Steam but still need better ProtonDB-side discovery

So the project is built as a unified system:

1. `proton-pulse-data` mirrors and normalizes report data into CDN-friendly JSON.
2. The plugin uses that mirror first because it is fast and already shaped for the UI.
3. If the mirror misses, Proton Pulse falls back to live ProtonDB detailed data.
4. If detailed data still is not available, the plugin can still use live summary data as a truth check and diagnostic trail.

That layered approach is what makes the plugin more than “just open ProtonDB in a sidebar.” It is trying to be a dependable Steam Deck tool, not a thin wrapper around a website. Eventually, I would like to implement an additional Supabase DB/table for an anonymous/or authenticated open-source reports system (due to the closed nature of ProtonDB).

## Why The Data Pipeline Matters

There are really two sides to the project:

- the on-Deck experience inside Decky Loader
- the data pipeline that keeps the on-Deck experience useful when upstream data is incomplete

The pipeline currently supports:

- monthly upstream dump processing from [`bdefore/protondb-data`](https://github.com/bdefore/protondb-data)
- live backfills for games that are missing from the monthly dump
- coverage reporting so missing or suspicious cases are visible instead of silent
- index pages and per-app JSON published through GitHub Pages

Useful reference pages:

- [ProtonDB Data Resolution](ProtonDB-Data-Resolution)
- [System Design](System-Design)
- [UI Screenshot Gallery](UI-Screenshot-Gallery)
- [`proton-pulse-data` repository](https://github.com/mdeguzis/proton-pulse-data)

For me, this is one of the most coolest parts of the project and why I really believe in this. ProtonDB is incredibly valuable to Linux players, but the data is not always shaped in a way that makes Deck-native UX easy. Proton Pulse tries to bridge that gap without pretending the data is cleaner than it is.

## Main User Flow On Steam Deck

The main path is not “open the plugin and browse settings.” The main path is:

1. turn on your steam deck
1. go to a game you actually want to play or use the context menu item "ProtonDB Config" to open Proton Pulse from that game
1. The main "managed this game" tab in the main UI automatically parses your system information, matching as closely as possible, sorting Proton configs (much like Steam > Controller templates, which inspired this bit), and presenting filterable cards with a short summary, rating, and vote count
1. The user can open up the config, with a live current/proposed launch config, including a "our system" button that does a side-by-side to to show how the config matches up to the user's system. If the user chooses the edit button, They can modify any field, include the proton version, which if chosen (beyond the default), it will automatically start downloading the required proton version. These versions are labeled and sourced from the system as well, you know if it's an "unmodifable / should not touch" Valve version of Proton. Clear/reset buttons to return to the original state. This area also allows you do submit the edited config to ProtonDB (disabled if no edits made). Submitting will allow the user to copy the formatted info and submit to protonDB
1. If the user wants to come back to an old config, they can use the Manage configurations tab that will allow them to create their own config (proton selection as well), + toggle common options. A floating preview line at the top shows exactly what is going to be applied. This allows also non-steam games to be handled.
1. If the user wants to, they can to to the compatibility tools tab to managed Proton/ProtonGE, including a "rolling release / latest" pseudo "Proton-GE-Latest". At the bottom are overflow versions and the option to install a custom Proton/Wine from a ZIP file via a file picker. 
1. If they get any errors, the logs view tab shows a snippet, plus a button to open up a scroll-able modal to view the entire log. This modal also allows you to jump to the bottom, or directly copy logs (see later on that)
1. The settings menu for them holds the language selection (10 languages fully translated, change on the fly/update automatically, no refresh needed), Debug log toggle, toast notification control, and advanced settings to control the active/loaded CDN (backend data) cache. 
1. get back to playing
1. If the user has an issue, they can use the about tab to jump to github / select a prefilled issue template, which includes a log snippet and their system information. This allows them to easily connect with me and show what is going on without the need to open up their laptop. 

That is the heart of the plugin. The rest of the UI exists to support that loop.

Current screenshot walkthrough:

- [English UI Screenshot Gallery](UI-Screenshot-Gallery)
- localized galleries are linked at the top of that page when captured

# A more detailed play by play of things...

## 1. Open Proton Pulse From A Game

A user can reach Proton Pulse in the two places that make the most sense during normal Steam Deck use:

- from the game context menu in the library
- from the game page through the gear/settings flow

That matters because the plugin is supposed to feel like part of game management, not a detached dashboard.

Once opened from a game, Proton Pulse lands directly on **Manage This Game**.

![Manage Game Default](assets/screenshots/manage-game/default.png)

What this screen is doing:

- resolving the game from Steam context
- looking up ProtonDB data through the mirror and fallback layers
- scoring reports against the current system
- surfacing a useful launch-preview path instead of making the user hunt for one

## 2. Review The Best-Matching Reports

This is where the plugin starts paying off. Instead of reading ProtonDB in a browser and mentally filtering for “people with roughly my hardware,” the plugin tries to do that work up front.

Reports are ranked using things like:

- GPU vendor match
- driver information
- Proton version
- report age
- compatibility tier

I am still working on this weighted system a bit, but it's mostly all there.
The point is not to replace judgment. It is to cut down the amount of noise before the user ever presses A on a report card.

## 3. Open A Full Report And Compare Hardware

When a report looks promising, the user can drill into it and see the details.

![Manage Game Report Detail](assets/screenshots/manage-game/report-detail.png)

From there, the hardware compare view makes the “does this actually look like my setup?” question much easier to answer.

![Manage Game Hardware Compare](assets/screenshots/manage-game/hardware-compare.png)

This is one of my favorite parts of the flow because it keeps the spirit of ProtonDB intact. You are still looking at real community reports. The plugin is just making them easier to use from the couch, on the Deck, without a second device nearby.

## 4. Apply Or Adjust Launch Options

Once the user settles on a report, Proton Pulse can apply the launch options directly through Steam's CEF-side APIs.

If needed, the user can also adjust the derived settings before applying.

![Manage Game Edit Modal](assets/screenshots/manage-game/edit-modal.png)

This is the moment where the plugin saves the most friction. No retyping. No copying a launch string from a phone. No bouncing in and out of Steam properties menus trying to remember exactly what the report said.

## 5. Save A Reusable Configuration

Some players do not want a one-off report-based apply. They want a reusable setup they can revisit later, tweak, or reapply after updates.

That is what **Manage Configurations** is for.

![Manage Configurations Default](assets/screenshots/manage-configurations/default.png)

This is adjacent to the main flow rather than the main flow itself, but it is still valuable for people who like to keep a clean launch setup per game.

## 6. Manage Proton And Proton-GE Builds

Compatibility tool management is another area where Linux gaming on Deck can still feel a little awkward, especially if you keep an eye on Proton-GE releases.

Proton Pulse brings that into the same plugin:

![Compatibility Tools Tab](assets/screenshots/compatibility-tools/tab.png)

And for deeper version selection:

![Compatibility Tools Release Picker](assets/screenshots/compatibility-tools/release-picker.png)

This is not the first thing every user will touch, but it fits naturally beside the report workflow. If a report points toward a specific Proton version, the user should be able to act on that without leaving the plugin.

## 7. Logs, Cache, And Translation-Aware Settings

Most users should not need to camp in the utility screens, but they matter for support, iteration, and trust.

### Logs

![Logs Viewer](assets/screenshots/logs/tab.png)

The built-in logs make it much easier to debug bad app resolution, missing ProtonDB data, live fallback behavior, and Deck-specific oddities without making the user SSH in immediately.

### Settings

![Settings General](assets/screenshots/settings/general.png)

There is also a cache manager and performance area:

![Cache Manager Modal](assets/screenshots/settings/cache-manager-modal.png)

And language handling:

![Settings Language Selector](assets/screenshots/settings/language-selector.png)

This part of the project has gotten more important over time. Proton Pulse now supports ten languages, and the screenshot/gallery workflow is also used as a translation-audit tool so the UI can be checked in context instead of only by staring at locale files.

## 8. Submitting Feedback And Helping The Ecosystem

There is a final layer to the plugin that I care about a lot: giving something back.

Proton Pulse is not only a consumer of ProtonDB data. It also helps people contribute better feedback and issue details when something is wrong.

The issue-reporting flow starts here:

![Issue Reporting Template Selector](assets/screenshots/issue-reporting/template-selector.png)

And the About page ties the project together:

![About Tab](assets/screenshots/about/tab.png)

This is also where the “human” part of the project really lives for me. Proton Pulse only exists because Linux players keep testing weird combinations of hardware, kernels, drivers, and Proton builds, then take the time to write down what happened. The plugin tries to respect that work, surface it better, and make it easier for the next person.

## Useful Links

- [Project README](https://github.com/mdeguzis/decky-proton-pulse/blob/main/README.md)
- [UI Screenshot Gallery](UI-Screenshot-Gallery)
- [Developer Guide](Developer-Guide)
- [System Design](System-Design)
- [ProtonDB Data Resolution](ProtonDB-Data-Resolution)
- [Architecture](Architecture)
- [`proton-pulse-data` repository](https://github.com/mdeguzis/proton-pulse-data)
- [`proton-pulse-data` coverage report](https://mdeguzis.github.io/proton-pulse-data/coverage.html)

## Notes For Submission Polish

This page is intentionally focused on the main user journey first. The deeper maintenance pieces, rough edges, and future expansion points are real, but they are not the first thing a new user should have to parse.

I will fill in the remaining gaps from here, but this should already give a strong picture of what Proton Pulse is trying to be:

- a Steam Deck-native ProtonDB workflow
- a practical Linux gaming tool
- and a project that treats the data pipeline and the Decky UI as one connected system

## Future stuff....

FUuuutuuurrrr....

* I'd like to also start building out a CDN-backed (not github pages ha) open system for submissions (only custom allowed, or copies of ProtonDB reports to avoid conflicts), much like https://www.steaminputdb.com/. The goal is a completely open system that all can use.