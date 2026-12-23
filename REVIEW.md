# SutureSight adversarial review (30 Nov 2026)

Scope: the built site at https://nityjr-ctrl.github.io/ (v0.2), tested in headless Chrome at 844x390, 390x844 and 1366x768 using the demo pad, plus a read of the shipped bundle. The private source repo was not available, so every fix on this branch is a patch to built files and must be ported to source before the next deploy.

Not tested: a real phone camera, iOS Safari, live hand tracking, the critique server function.

## Findings, worst first

### 1. The headline score could be gamed, and rewarded doing less (fixed here)
- 6 stitches marked against 20 guide targets, on a "wound" drawn 99 mm long across a 25 mm incision and off the edge of the pad, scored **7.9 / 10**. Same input now scores **2.4 / 10**.
- Cause: overall = plain mean of five geometry bands. No term for how much of the wound was closed.
- With 1 or 2 stitches, spacing regularity had no gaps to measure, defaulted to CV 0 and awarded 10 / 10.
- Fix: overall = geometry mean x (stitches marked / guide targets); Score disabled below 3 stitches; scorecard shows the completion line.

### 2. The app does not see stitches. The user reports them (not fixed, design limit)
- Every geometry number comes from the user tapping entry and exit points afterwards. Tap error on a phone is easily 1 to 2 mm, the same size as the differences being scored (deviation band runs 0.5 to 4 mm).
- Taps are accepted anywhere on the frame, including off the pad.
- The name and copy imply vision. Now stated plainly in `about.html`. Real fix: detect suture entry points from the still, or at minimum snap and zoom while tapping.

### 3. Nothing sanity-checks calibration or the wound (not fixed)
- Two arbitrary taps nowhere near the card were accepted as an 85.6 mm reference. Every mm value downstream inherits that.
- Suggested guards: reject px/mm outside a plausible range for the frame, warn if tilt is not enabled or exceeds a few degrees, warn when the wound line is longer than the pad or the guide has an unusual number of targets.

### 4. "Get critique" is dead on this host and leaked developer text (message fixed, feature not)
- The button POSTs the frame to `/.netlify/functions/critique`, which does not exist on GitHub Pages. Users saw "Configure VISION_API_KEY on Netlify".
- The first-run notice tells users a frame "is sent for critique" without saying to whom. Name the processor, or hide the card when the function is absent.
- Still to do in source: feature-detect the endpoint and hide the card, rather than sending an image to a 405.

### 5. Zeros presented as measurements (fixed here)
- Demo sessions showed "0.0 FPS, 0 mm path, 0 movements, analysed 0 frames" as if measured. Now shows NOT RECORDED.
- Needle hand is hard-coded to right. Needs a setting.

### 6. Mobile ergonomics (partly fixed)
- Every control was 29 px tall, the tilt pill 23 px. Minimum is now 44 px on touch devices (40 px in short landscape).
- The reference width field clipped "85.6" to "85.". Widened.
- Pinch zoom was disabled site-wide (`user-scalable=no`). Removed; the canvas already blocks gestures itself.
- Portrait: the pad occupies about a quarter of the screen and the instruction was truncated. Added a rotate hint and let the banner wrap. iOS ignores the manifest's landscape lock, so a proper portrait layout is still owed.
- Secondary text was #737b8c on #25313d, about 3:1. Lifted to about 6:1. Added visible keyboard focus.

### 7. No explanation anywhere of what the score means (fixed here)
- The site opened straight into a camera tool. No thresholds, no limits, no instructions beyond one-line prompts.
- Added `about.html` (set-up, steps, the exact thresholds from the bundle, limits, data handling, credit), linked from the first-run notice and the no-JavaScript fallback. Service worker updated so the page is not swallowed by the app shell.

### 8. Practice log is fragile (not fixed)
- Sessions live only in IndexedDB with no export. Safari can evict script-written storage for sites not used for a period, and nothing syncs between phone and laptop. A training log that can vanish undermines the trend chart, which is the retention hook.
- Add JSON/CSV export and import, and call `navigator.storage.persist()`.

### 9. Weight (not fixed)
- About 19 MB before hand tracking works (11 MB WASM precached on first visit, 7.8 MB model on demand), plus a 10.5 MB non-SIMD fallback in the repo. Heavy on hospital wifi or mobile data.
- Precache only the app shell; fetch WASM and model when the live camera is first used, with a progress indicator.

### 10. Smaller items
- Fixed: em dashes and US spelling in UI copy; scale card said v0.1 while the app says v0.2; no Open Graph tags, canonical or noscript; `lang` now en-GB; manifest gained `id`.
- Not fixed: pattern shown as the raw slug "simple-interrupted"; no way to re-open the notice or reach About from inside the app after first run; `deviceorientation` permission only offered as a tiny optional pill although tilt is the main threat to scale accuracy; a user site root (`nityjr-ctrl.github.io`) is spent on one product, so consider `uroref.com/suturesight`.
- To check, could not verify from the build: licences for the bundled Genova and GC Robuto Mono fonts on a public site; what the critique function does with the frame.

## What held up
- The privacy claim is true on this build: no third-party requests at all during a full session. Fonts, model and WASM are self-hosted.
- First-run notice has correct dialog semantics; icons are hidden from screen readers.
- The geometry maths (arc-length spacing, perpendicularity against the fitted curve normal) is sound for what it measures.
- The 50 mm check line is a good idea. It should be mandatory rather than a prompt.

## Handover: port these to the private source repo
Hand edits in this repo are lost on the next build. In source:
1. Scoring function (returns `stitchCount, metrics, bands, overallBand`): add `targetCount`, `geometryBand`, and multiply by `min(1, stitches / guidePoints.length)`. Update unit tests.
2. Score button: disabled when fewer than 3 stitches; HUD hint added.
3. Review template: completion line; hand metrics card branches on `framesAnalyzed === 0`.
4. Critique client: two user-facing error strings; then add endpoint detection.
5. Copy changes listed in section 10; first-run notice gains the About link.
6. CSS: the block at the end of `assets/index-sr2a.css` marked "review pass".
7. `index.html`: viewport, meta, noscript. Keep `404.html` identical.
8. `public/about.html`; add it to the PWA plugin's precache and to `navigateFallbackDenylist`.
9. `manifest`: `id`, description, categories. Scale card footer text.
10. `index.html` and `404.html`: "Looking for UroRef?" link above `#app`, with its small style block.
11. Service worker: in the PWA plugin, set `workbox.navigateFallbackAllowlist` to `[/^\/(index\.html)?(\?.*)?$/]` in place of the denylist. Without it, anyone who has opened SutureSight gets SutureSight at `/uroref-privacy/` and every other page on this domain.

Asset files were renamed to `index-sr2a.js` and `index-sr2a.css` so installed copies pick up the change through the service worker.
