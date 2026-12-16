# QuantaPit

QuantaPit is a local-first Android and browser app for quantitative reasoning, market games and interview practice. Built with React and TypeScript, it stores completed sessions locally with IndexedDB.

[![PitVerse](https://img.shields.io/badge/PitVerse-suite-75dbca)](https://giacomo-manfucci.pages.dev/pitverse/)
[![Release](https://img.shields.io/github/v/release/ManfuG/QuantaPit)](https://github.com/ManfuG/QuantaPit/releases/latest)

## Try and download

**[Download QuantaPit for Android — QuantaPit-Android.apk](https://github.com/ManfuG/QuantaPit/releases/latest/download/QuantaPit-Android.apk)**

[Try the web demo](https://giacomo-manfucci.pages.dev/projects/quantapit/) · [Latest release and checksums](https://github.com/ManfuG/QuantaPit/releases/latest)

Current release: **[1.0.3](https://github.com/ManfuG/QuantaPit/releases/tag/v1.0.3)** (Android version code 4). This APK retains the orbital icon. The website and Android source use the new [Q framing a market skyline](public/favicon.svg). Ten games, interview questions, local statistics and JSON backup transfer are available; there is no account or cloud synchronization. Android bundles offline startup assets; the website needs network access to load initially.

## Demo

[![QuantaPit desktop demo: home, Quick Math, Venue Gap, interview questions and local statistics](./assets/quantapit-demo.gif)](https://github.com/ManfuG/QuantaPit/raw/refs/heads/main/assets/quantapit-demo.mp4)

**[Watch or download the desktop demo (MP4, 46 seconds, no audio)](https://github.com/ManfuG/QuantaPit/raw/refs/heads/main/assets/quantapit-demo.mp4)**

The production-build recording documents the earlier interface and existing flows: Home and game catalogues, a correct Quick Math answer, a profitable Venue Gap trade, an interview answer, and saved-session charts/details at 1440×1000. It predates the website-only visual refresh, Android packaging and latest icon/tooling updates; it does not demonstrate Android-specific entry, keyboards or file pickers.

## Android

Install the APK on Android **8.0+** with Android System WebView **119+**. Android may ask you to allow installation from your browser or file manager. The app bundles its games, questions, artwork and fonts and works offline from first launch; no account, server or initial download is required.

Android opens with the portfolio's orbital/botanical scene, branded **QuantaPit** in the app's plum, peach and sage palette. Swipe up or activate the arrow to enter Home. The opening appears once per app document, not on ordinary background/resume; motion respects reduced-motion settings and pauses in the background.

Portrait game screens use compact layouts for prompts, timers, market data and actions. Long interview answers and round history can scroll within their content areas. Short landscape windows and enlarged accessibility text retain scrolling rather than clipping essential information. The hosted website has its own browser-only theme.

Numeric game answers open a numeric keyboard on Android; Quick Math and Sequences retain signed-number entry. Home refers to app storage and includes Guide after Statistics.

Completed sessions remain in app-private IndexedDB, separate from the website. In **Statistics**, Export sessions uses Android's system save picker; Import sessions accepts the same JSON backups as the web app and adds sessions without replacing existing history. Choose local storage for offline backups. Android cloud backup/device transfer is disabled; uninstalling the app or clearing its storage deletes its local history. Install same-key updates over the existing app to preserve it.

### Build Android

Use Node **22.23.4+ (22.x)**, **24.22.1+ (24.x)**, or **26.12.1+ (26.x)**, JDK **21**, Android SDK platform **36** and build-tools **36.0.0**. Set `JAVA_HOME` and `ANDROID_HOME`, or configure the SDK in Android Studio.

```sh
npm ci
npm run android:sync
cd android
./gradlew lintDebug assembleDebug
```

The debug APK is `android/app/build/outputs/apk/debug/app-debug.apk`. Run `npx cap open android` from the repository root to open Android Studio. `android:sync` rebuilds and bundles the local web app; do not configure a remote `server.url`.

For a signed release, set `QUANTAPIT_KEYSTORE_PATH` (absolute path), `QUANTAPIT_KEYSTORE_PASSWORD`, `QUANTAPIT_KEY_ALIAS` and `QUANTAPIT_KEY_PASSWORD`, then run `npm run android:build`. Missing signing configuration fails rather than producing a debug-signed release. Keep the release key backed up outside Git: a different key cannot update installed copies.

GitHub Actions checks the web tests/build and Android lint/build, including bundled-asset integrity. A `v<package-version>` tag publishes the signed `QuantaPit-Android.apk`, checksums and public signing-certificate fingerprint using encrypted Actions secrets. Increment npm/native versions and native `versionCode` for future releases. This does not publish a Play Store listing or deploy the website.

Historical Android 1.0.1 verification on an Android 16/API 36 emulator with WebView 133 in airplane mode: all ten games completed, both Hidden Spread roles, interview answer/finish, native backup export/import, process restart and same-key signed updates. Ten sessions and fourteen items survived restore/update with identical exported contents. Portrait layouts were also exercised at 320×740, 360×640 and 390×844; short landscape and 200% text retain access through scrolling. The then-existing 364 tests, TypeScript/Vite build, Android debug/release lint/build and APK asset-integrity checks passed. These are historical results, not a new full Android campaign for 1.0.3. Emulator checks do not replace physical-device/OEM testing.

The development-tool advisories historically tracked in [issue #13](https://github.com/ManfuG/QuantaPit/issues/13) were resolved in **1.0.3**, and the issue is closed. The current release's scoped verification is recorded below; the earlier advisory inventory is not the current status.

Historical [Android 1.0.2 release](https://github.com/ManfuG/QuantaPit/releases/tag/v1.0.2): numeric-keyboard and Home/Guide fixes were verified with the TypeScript/Vite/signed APK build and one focused Android smoke covering Home wording, Guide placement/navigation, numeric keyboards and signed-decimal submission; the full test suite was not rerun for that update. Latest release assets include `SHA256SUMS` and public signing-certificate details. Install same-key updates over the existing app to preserve history.

## Features

- Logic and quantitative games:
  - Quick Math
  - Sequences
  - Radix Rush
  - Tape Recall
  - FoldSight
  - Magnitude Forge
- Market games:
  - Hidden Spread
  - Basket Edge
  - Venue Gap
  - Delta Shield
- Open-ended interview question practice
- In-app Guide with objectives, setup, controls, session endings and scoring for all ten games and interview practice
- Local session persistence with IndexedDB
- Portable local JSON export and import of completed session history
- Compact per-game charts: accuracy for answer-based games, score for Magnitude Forge and Delta Shield, and P&L for trading games
- Last-five trend medians and ten-session comparisons
- Expandable session details with response time, completion, duration, and secondary accuracy where recorded
- Consecutive-day activity streak
- Responsive desktop and mobile UI
- Custom session durations, question targets, and round clocks with validated game-specific limits
- No account, backend, cloud storage, telemetry, or external runtime service

## Design continuity

The hosted website follows the portfolio and PitVerse visual language with its own copper/clay palette: warm paper (`#f3e9e1`), dark ink (`#382b25`), copper actions (`#80452b`) and a dark brown navigation bar. Syne headings, system reading text, flat controls and ruled navigation replace decorative panels and botanical chrome. Arithmetic, quotes, clocks and performance data retain monospaced numerals. No new font or runtime dependency is added.

The redesign covers navigation, catalogues, every game's setup/live/results screens, interview practice, statistics, and local-history transfer. Existing routes, rules, timers, configurable limits, scoring, and IndexedDB records are unchanged. Positive and negative feedback stay visually distinct; keyboard focus, disabled states, and reduced-motion preferences are supported.

The website homepage has no orbital illustration. Vite's explicit `website` mode removes that artwork and its motion listener; Android and ordinary production builds retain the existing plum/peach/sage interface, orbital entry and Home illustration. The portfolio selects website mode for development and publication; preview it independently with `npm run dev -- --mode website`. Existing routes, game rules, timers, scoring and stored sessions are unchanged; no APK or release tag changes.

The website uses the standard 100% interface scale and leaves browser zoom user-controlled. Android and ordinary production builds retain their existing 110% base scale.

The web header retains its [PitVerse](https://giacomo-manfucci.pages.dev/pitverse/) return link. Home presents the same five destinations as full-width ruled links rather than equal cards, with responsive stacking on narrow screens.

Website refresh verification: TypeScript/Vite builds and the combined 12,580-file publication audit passed. Seventeen routes were checked at 320/390/768/1440px; all ten live games were checked at 320/1440px without horizontal overflow or clipped controls. One real Quick Math session completed with 100% accuracy, remained in Statistics after reload, and exposed its session details; interview answer reveal also worked. Keyboard focus, reduced motion and forced-color selection outlines were checked. FoldSight retains six distinct color identities with darker website-only strokes for the paper canvas. The ordinary production build's fourteen output files matched their pre-change SHA-256 hashes exactly. These are scoped website checks, not a new full test-suite or Android campaign.

Historical verification of the preceding interface: TypeScript/Vite production build and real Chromium sessions completing all ten games plus interview practice at 320px, including all five Hidden Spread roles. Statistics survived a reload. Home layouts were checked at 320, 390, 528, 768, 880, 980, 1280, 1440 and 1920px; Hard live screens at 320 and 1440px had no horizontal page overflow or clipped controls. The mobile FoldSight net uses its natural height so all faces remain separate from the answer cubes.

Bundled Syne and Fraunces fonts are licensed under the SIL Open Font License 1.1; their copyright notices and full licenses are included in [`public/fonts/Syne-OFL.txt`](./public/fonts/Syne-OFL.txt) and [`public/fonts/Fraunces-OFL.txt`](./public/fonts/Fraunces-OFL.txt).

## Technology

- React
- TypeScript
- Vite
- React Router
- IndexedDB
- Vitest
- jsdom
- fake-indexeddb for persistence tests

## Getting started

### Requirements

Use **Node.js 24 LTS, version 24.22.1 or newer on 24.x**, with npm. The locked dependencies also support **22.23.4+ on 22.x** or **26.12.1+ on 26.x**. These floors include the October 2026 security fixes.

The `.nvmrc` file selects Node.js 24.22.1. If you use [nvm](https://github.com/nvm-sh/nvm#installing-and-updating), run `nvm install` and `nvm use` from the repository root before installing dependencies.

### Install dependencies

```bash
npm ci
```

### Start the development server

```bash
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

### Ubuntu / Linux

QuantaPit runs as a local web application, not a native desktop executable. It needs Node.js/npm for the server and a modern browser with IndexedDB enabled; no backend service or OS-specific setup is required.

With Node.js 24 LTS and npm installed, run from the repository root:

```bash
node --version
npm --version
npm ci
npm run dev
```

Open the URL printed by Vite in Firefox, usually `http://localhost:5173`. Keep the terminal running; press `Ctrl+C` to stop the server. Do not open `index.html` directly using `file://`, and do not run npm with `sudo`.

Historical compatibility verification for [issue #10](https://github.com/ManfuG/QuantaPit/issues/10) used **Ubuntu 26.04.1 LTS x64**, **Node.js 24.21.0**, **npm 11.19.0**, and **Firefox 156.0.1**. This predates the current patched Node floors; use the versions required above for new installations:

- Clean dependency installation using `npm ci`.
- The full Vitest suite and the TypeScript/Vite production build.
- The development server and production preview in Firefox, including client-side navigation.
- A completed Quick Math session, IndexedDB persistence, and statistics still visible after reloading.

No Linux-specific application defect was found in these checks. Other Linux distributions, architectures, and browsers were not exercised in this verification.

### Run tests

```bash
npm test -- --run
```

### Create a production build

```bash
npm run build
```

### Preview the production build

```bash
npm run preview
```

### Hosting under a subpath

The router follows Vite’s `BASE_URL`, so QuantaPit can run at `/` or beneath a site prefix without changing game routes. For example:

```bash
npm run build -- --base /projects/quantapit/
npm run preview -- --base /projects/quantapit/
```

The build emits Cloudflare Pages `_redirects` for supported application routes, including trailing slashes, and an `app.html` entry alias. Rewrites target its extensionless `app` URL to avoid Pages' `index.html` rewrite loops and `.html` canonical redirects; asset URLs are not wildcard-rewritten.

The sibling `giacomo-portfolio/` project serves this original checkout at `/projects/quantapit/` during development and builds it into its own output for deployment. Its documented Cloudflare publisher combines the suite apps, generates full runtime license notices and audits the final static output. Use that publisher for the combined public site; standalone builds also emit `_bundled-packages.json` as the included-library inventory. Source updates are picked up without a duplicate app directory; published static builds must be rebuilt after checkout updates. Browser history is origin-local: export completed sessions before changing host/domain, then import the backup on the new site. The main routes below are relative to the configured base.


## Main routes

- `/` — Home
- `/logic-and-math-games` — Logic and quantitative games
- `/market-games` — Market games
- `/open-questions` — Interview question practice
- `/statistics` — Local performance overview and activity streak
- `/statistics/:gameId` — Per-game performance detail
- `/guide` — How to play every game, with an index and direct practice links

Questions setup uses the shared page alignment and `03 / QUESTIONS` label. Guide covers all six logic/math games, all four market games and untimed interview practice, including how each game's displayed budget or score is calculated.

Current refinement checks: all 364 existing tests passed and the portfolio production build compiled QuantaPit at its embedded base. Chromium exercised all eleven Guide practice destinations, a complete Questions reveal/finish flow, and home/Guide/Questions layouts at desktop and 390px. Four orbital bodies were sampled at six animation times against their rendered paths; reduced-motion positions also lie on the tracks. A real completed Quick Math session was exported and imported into the embedded application.

### Configuring practice

Presets remain available alongside custom inputs, with aligned fields on desktop and stacked controls on mobile. FoldSight's question target is directly editable without an extra toggle.

| Games | Custom settings | Default |
| --- | --- | --- |
| Quick Math, Sequences, Radix Rush, Tape Recall | Duration in minutes (fractions allowed), positive whole-number question target | 1 minute, 10 questions, Medium |
| FoldSight | Duration in minutes (fractions allowed), positive whole-number question target | 1 minute, 10 questions |
| Magnitude Forge | Distinct questions up to the available bank, whole seconds per question | 5 questions, 60 seconds each |
| Basket Edge, Venue Gap, Delta Shield | Positive whole-number rounds and seconds per round | 5 rounds, 60 seconds each, Easy |
| Hidden Spread | Positive whole-number rounds, seconds to trade, seconds to quote | 5 rounds, 60 seconds to trade, 30 to quote, Easy |

Timed drills stop at the first limit reached; Tape Recall includes memorization in the session clock. Durations must be at least one second (`0.5` minutes means 30 seconds). Per-question and per-round clocks reset for each item. Hidden Spread repeats its shuffled five-player quoting order every five rounds, so shorter sessions can omit some roles. Generated drills create questions as needed rather than allocating the entire target at startup.

Counts and clocks must stay within JavaScript's safe numeric range; round-count/time combinations that exceed safe total milliseconds are rejected. Invalid inputs show the field and allowed range without starting an attempt. Results show the selected configuration; local records retain planned targets, clocks, and actual completion. Existing session records remain readable.

Interview question practice remains untimed, with its existing count bounded by the selected category/difficulty bank.

### Reading game statistics

Use the Easy, Medium, and Hard buttons to switch between difficulty-specific charts, summaries, and history. Each view shows its latest twenty sessions: connected points run oldest to newest, while expandable history runs newest first. The latest session's difficulty is selected initially. FoldSight and Magnitude Forge have no difficulty levels and keep a single view; legacy sessions without a difficulty remain accessible under Unspecified.

Accuracy and score use fixed 0–100 scales; P&L includes a zero baseline and preserves losses. Missing measurements leave gaps in the line rather than estimated values. A single session has no comparison; small samples are labelled as initial. Trends retain their last-five median windows and never combine games or difficulty levels in game detail. Completion is recorded items divided by the planned target, including skipped and timed-out rounds; sessions without an item target show `N/D`.

## Local data and privacy

QuantaPit is designed to run locally. Completed sessions and session items are stored in the browser's IndexedDB database named `quantapit-performance`.

The application does not require an account or a remote API. Local browser data is not synchronized between devices. Clearing browser storage removes the locally stored sessions.

Do not commit credentials, `.env` files, browser exports, or private notes. Personal project notes are intentionally excluded from the repository through `.gitignore`.

### Exporting and importing performance history

Open **Statistics** and use **Export sessions** to download a JSON backup. Export includes all completed sessions and their granular session items, even beyond the latest twenty shown in each game chart. Empty history produces a valid empty backup. Active/abandoned attempts and browser preferences are not exported.

On another browser or device, open QuantaPit → **Statistics** → **Import sessions** and select the backup file. No account, upload, or server request is involved. The overview refreshes after a successful import and reports imported sessions and skipped duplicates.

Imports are additive and atomic:

- New session IDs are added with their items and completed attempt markers.
- Identical session IDs already stored or repeated in the file are skipped. Object-key order, item-array order, and JSON-omitted optional properties do not create conflicts.
- A session ID with different content rejects the entire file. Existing sessions are never replaced.
- IDs colliding with active/abandoned attempts or orphaned stored items also reject the entire file.
- Malformed JSON, unsupported versions/games, invalid field types, invalid configurations, mismatched item references/counts, and duplicate item indexes are rejected before storage changes.
- Storage write failures roll back the whole import. Export refuses invalid local records rather than silently omitting them.

#### Backup format, version 1

```json
{
  "format": "quantapit-performance",
  "version": 1,
  "exportedAt": "2026-10-01T00:00:00.000Z",
  "sessions": []
}
```

`exportedAt` is an ISO 8601 timestamp. Each `sessions` entry contains `{ "session": <SessionResult>, "items": <SessionItem[]> }`, using the existing performance schema:

- `session` has `schemaVersion: 1`, a nonempty `sessionId`, a supported `gameId`, ISO start/completion timestamps, `status: "completed"`, a termination reason, configuration, duration/count metadata, and a summary. Optional difficulty, mode, planned limits, and score are preserved.
- Each item has `payloadVersion: 1`, the same session/game IDs, a unique nonnegative `index`, a terminal item status, and its game-specific JSON `payload`. Optional outcome, timestamps, and response time are preserved.
- All recorded question/round data, answers, trading decisions, and metrics remain in their original payloads. Files with unknown backup, session, or payload versions are not imported.

The backup version is independent of the IndexedDB database version. The existing database and stores are unchanged. Legacy local sessions already supported by the repository are normalized to the current session schema when exported.

Keep backup files private: they contain your complete exported practice history. Clearing browser storage still removes local history; restore it by importing a previously exported file.


## Development workflow

The project was developed through an iterative, agent-assisted **vibe coding** workflow. OpenAI Codex, running through the Oh My Pi/AgenticOS harness, was used for conversational prototyping, code exploration, refactoring, test creation, documentation, and UI iteration.

Vibe coding accelerated the feedback loop, but changes were kept under human direction and checked with:

- focused and full Vitest runs;
- TypeScript and Vite production builds;
- browser-based smoke tests of the real application surface;
- repository and secret audits before publication.

## Current limitations

- The project is still an early prototype.
- The game catalogue and scoring rules may change substantially.
- Browser-local data has no automatic synchronization; backups must be exported manually.
- Some UI, accessibility, and responsive edge cases remain to be improved.
- Statistics are intentionally limited to locally completed sessions.
- There is no authentication, shared leaderboard, or server-side persistence.

## License

QuantaPit is released under the [MIT License](./LICENSE). You are free to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, provided that the copyright notice and license text are included in substantial portions of the software.

The software is provided "as is", without warranty of any kind. See [`LICENSE`](./LICENSE) for the complete terms.

Dependencies and assets are not relicensed as project code; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). The combined portfolio deployment delivers complete browser-package notices and both font licenses alongside the app.

## [1.0.3](https://github.com/ManfuG/QuantaPit/releases/tag/v1.0.3) — suite alignment and security

Adds NotePit-style tilted orbital favicon and Android launcher variants without changing games, colors or stored history. Targeted Vite, Vitest/mocker, nanoid, source-map-js and undici development-tool fixes resolve [issue #13](https://github.com/ManfuG/QuantaPit/issues/13); Node floors include the [October security releases](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases). Clean install/npm audit reports zero known vulnerabilities. All 364 tests, standalone/embedded builds, signed Android assembly and the 8-source/14-build asset audit passed. Embedded Quick Math and the same-key API 36 update/launcher were exercised. The locally verified APK is published directly, avoiding duplicate hosted CI.
