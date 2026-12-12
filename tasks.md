# Tasks

The open work on PenguinSki: gameplay, technical debt, and findings from the
May 2026 code audit that are still open.

Completed work is not listed here: an item is removed when it is done, never
ticked. The git history and the pull requests are the record. IDs stay fixed
once given, so a removed item leaves a gap.

## A. Fix first

- [ ] **A1. Release signing passwords are in a tracked file.**
  `android/android/gradle.properties` holds `RELEASE_STORE_PASSWORD` and
  `RELEASE_KEY_PASSWORD` in plain text, and the repo is public. The keystore
  (`penguinski-release.jks`) is gitignored and no APK carries the private key,
  so the passwords alone cannot sign a build. Fix: move the three
  `RELEASE_*` secrets to a gitignored file (`~/.gradle/gradle.properties`, or a
  local properties file `build.gradle` reads), keep a placeholder in the
  tracked file, and update "Release signing" in `AGENTS.md`. Changing the
  passwords (`keytool -storepasswd`, `-keypasswd`) and removing them from git
  history (a force push) are separate decisions for the maintainer.
- [ ] **A2. The PWA has no drums offline.** The workbox glob in
  `vite.config.ts` has no `wav`, so the service worker does not precache the
  23 TR-909 samples in `public/samples/`, and `AGENTS.md` says it precaches
  all assets. The APK is unaffected: it bundles everything. Fix: add `wav` to
  `globPatterns`, rebuild, check that `dist/sw.js` lists every sample, then
  reload the deployed game offline.

## B. Gameplay and features

Each changes scoring or game feel: agree the design before building it.

- [ ] **B1. Music polish.** The arrangement in `src/core/music.ts` has the
  idea and needs variation and refinement. When the post-solo groove
  (level 15) settles, update its description under "Music" in `AGENTS.md`,
  which says "bass4 + drums".
- [ ] **B2. Balance tuning:** scoring, obstacle density, storm difficulty.
- [ ] **B3. Share button for scores** on the game-over menu.
- [ ] **B4. Combo decay.** A combo lasts until a crash or a tree hit; a
  timeout (say 5 seconds) would add tension and reward aggressive play.
- [ ] **B5. First-run tutorial.** A short overlay on first launch showing
  steer, tuck and trick controls.
- [ ] **B6. Distance milestones.** 1000m, 2000m and on pass without notice;
  add a bonus and a visual and audio moment.
- [ ] **B7. Visual variety over distance:** biome changes (forest, alpine,
  glacier), day and night, or palette shifts, so long runs stay fresh.
- [ ] **B8. Achievements** ("land 5 tricks in a row", "reach 3000m on hard").
- [ ] **B9. Power-ups:** fish magnet, shield (one free hit), score
  multiplier.
- [ ] **B10. Local leaderboard:** a top 10 per difficulty in place of the one
  best run `src/core/storage.ts` keeps.
- [ ] **B11. Fullscreen button** in the menu.

## C. Technical

- [ ] **C1. Unit tests for `src/core/`.** Its modules are pure (no Phaser)
  and untested. Needs a test runner, which is a new dependency: ask first.
- [ ] **C2. Trail gaps at high speed.** The trail in
  `src/engine/systems/Effects.ts` is a chain of rectangles that breaks up at
  speed (the TODO there); a continuous line or Graphics path would not.
- [ ] **C3. Quality setting** (low / high) that cuts particles and effects on
  weaker phones.
- [ ] **C4. Strudel init failure is swallowed.** `Music.init()` logs a
  warning and every later music call does nothing. Surface it: for example,
  show the music toggle as unavailable on the boot screen.
- [ ] **C5. Dead code.**
  - `getBaseSpeed` and the `accel` field of `SPEED_PROFILES` in
    `src/core/difficulty.ts`, left from before the force model.
  - `calcTrickScore` in `src/core/tricks.ts`: `RunScene` scores tricks
    inline, with a multi-trick bonus that grows (50, 100, 150), where the
    helper adds a flat 50. Also `canQueueTrick`'s two unused parameters.
  - `setGameOverTapHandler`, `bindRestart` and `anyKeyDown` in
    `src/engine/systems/Input.ts`.
  - `fling()` in `SFX.ts` and in `Haptics.ts`.
  - The `gold-particle` and `red-particle` textures in
    `src/engine/Textures.ts`: the emitters of those names use
    `snow-particle`.

## D. Polish

- [ ] **D1. Page metadata.** A descriptive `<title>`, a meta description and
  a canonical link in `index.html`. Open Graph and X card tags, with a
  1200x630 preview image, wait for a launch push.
- [ ] **D2. Reduced motion.** Read `prefers-reduced-motion` once at scene
  start and soften camera shake, the death tumble and the camera bump; gate
  the splash pulse in `index.html` the same way.
- [ ] **D3. Accessible page shell.** `role="application"` and an
  `aria-label` on `#game-container`; an `<h1>` for the splash title;
  `role="status"` on the rotate overlay. Zoom is blocked by the viewport
  meta: keep that and say why in `AGENTS.md`, or relax it.
- [ ] **D4. Web hardening.** SRI (`integrity`, `crossorigin`) on the
  analytics script, and a CSP meta tag.
- [ ] **D5. Android hardening.** An `android` block in
  `android/capacitor.config.json` (`webContentsDebuggingEnabled: false`,
  `allowMixedContent: false`), and `android:allowBackup="false"` in
  `AndroidManifest.xml`.
- [ ] **D6. Small fixes.**
  - `set -euo pipefail` and `curl --fail` in `scripts/download-samples.sh`.
  - A `maskable` icon in the PWA manifest.
  - CSS in `index.html`: a `box-sizing` reset in place of `* { margin: 0;
    padding: 0; }`, `color-scheme: dark`, `rem` for the splash type.
  - Drop the deprecated `apple-mobile-web-app-capable` meta.
  - `-> None` and a module docstring in `scripts/build-sprites.py`.
  - `AGENTS.md` lists `src/platform/` as planned, but it does not exist:
    drop the line or create it.
