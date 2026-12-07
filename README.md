[![make.fun](https://make.fun/badge/best-point-and-click-game-20261206-2000.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000)
[![rank](https://make.fun/badge/best-point-and-click-game-20261206-2000/akangmahdidelapan-boop/Mahdisayang/rank.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000)
[![reward](https://make.fun/badge/best-point-and-click-game-20261206-2000/akangmahdidelapan-boop/Mahdisayang/reward.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000)

# Milo and the Rain Lantern — Point & Click Game

**Bounty:** make.fun — "Make the best point and click game" ($100, 50 places paid)
**Deadline:** Mon Dec 7, 2026, 8:00 PM UTC = Tue Dec 8, 2026, 03:00 WIB
**Status: Pushed to https://github.com/akangmahdidelapan-boop/Mahdisayang — NOT yet submitted to make.fun. No entry filed, no reward claimed.**

## What it is

An original point-and-click game, built from scratch (single self-contained HTML file, no kit, no vendor files, no CDN). Milo — a small orange tabby cat with big green eyes, a white chest patch, a pink nose and a blue knitted scarf — is stuck in a cozy rainy workshop at night with an unlit paper lantern. The player helps him light it.

- **Format:** 1280x720 desktop, 16:9, responsive down to small screens
- **Play:** mouse click only (keyboard works too — hotspots are real `<button>`s)
- **Offline:** zero network requests. All CSS/JS/art inline in one file. No CDN, no Google Fonts, no external images. Verified in testing: the only request is `index.html` itself.

## How to play

1. Open `game/index.html` in desktop Chrome (double-click, or serve the `game/` folder statically).
2. **Click the Brass Key** (workbench, left) — Milo picks it up, it turns gold in the inventory, dialogue updates, progress 1/3.
3. **Click the Paper Lantern** (hanging, centre) — locked without the key (it shakes and Milo tells you to find the key first). With the key it lights up warm gold, rain turns to sparkles, progress counts, and the **WIN card appears: "The lantern glows warm gold!"**
4. **Click the Blue Umbrella** (right, by the shelf) — any time. It reveals a hidden golden sparkle and adds a dialogue clue. It is optional for the win, but counts toward "Clues found: 3/3".
5. **Play again** — the Restart button resets everything (inventory, lantern, dialogue, progress) and the game is immediately replayable.

## Judge checklist (all visible in the screenshots)

| Requirement | Where it is |
|---|---|
| Painted scene with a character | SVG workshop (window + rain, shelves, workbench, rug, string lights) with Milo centre-stage, clearly visible |
| Three hotspots that look usable | Brass Key / Paper Lantern / Blue Umbrella — glowing pulsing pills with emoji, label + sub-label, hover glow + scale, `cursor: pointer` |
| A dialogue line | Bottom-left dialogue box: "Milo · the orange tabby" + a line that changes on every click |
| Inventory strip with two objects | Bottom-right strip, headed "INVENTORY — 2 OBJECTS": Brass Key + Paper Lantern. Dimmed/greyed at start, gold + ✓ when collected |
| Complete game loop + win state | Key → lantern (locked until key) → win overlay + Restart button. Umbrella = bonus clue/sparkle |

## Source outline

- `game/index.html` — the entire game. One file, no build step.
  - **`<style>`** — layout (16:9 stage, top bar, scene, bottom bar), warm-gold + soft-blue palette, hotspot pulse / shake / hover, rain + sparkle + lantern-glow animations, win overlay.
  - **Scene SVG (`svg.bg`)** — original painted workshop: window with moon + rain, string lights, shelves with jars, hanging paper lantern, workbench, rug, leaning blue umbrella.
  - **Milo SVG (`#milo`)** — original character: orange tabby, green eyes, pink nose, white chest, blue knitted scarf, wagging tail, ear twitch.
  - **Hotspots** — three `<button>`s (`#hs-key`, `#hs-lantern`, `#hs-umbrella`), absolutely positioned over the scene objects they name.
  - **`<script>`** — ~120 lines, no libraries. State `{hasKey, lanternLit, umbrellaFound, won, clues}`; click handlers for each hotspot; locked-lantern guard; `lightLantern()`; win overlay show/hide; Restart reset; optional WebAudio chime on click (try/catch, no files). `window.__miloState()` is exposed for automated testing only.
- `screenshots/` — real renders of the game's own code (Playwright headless Chromium, 1280x720):
  - `01-start.png` — start scene: Milo + 3 hotspots + dialogue + inventory (dimmed)
  - `02-after-key.png` — after picking up the Brass Key (inventory gold + ✓, progress 1/3)
  - `03-lantern-lit-win.png` — lantern lit, win card "The lantern glows warm gold!", both inventory items gold + ✓, progress 3/3
  - `04-after-restart.png` — after Restart: clean start state again
- `README.md` — this dossier.

## Testing performed (2026-12-07, headless Chromium 1255, 1280x720)

Playwright (`playwright-core` + cached Chromium) driving a local static server, plus a direct `file://` open:

1. **Start state:** `{hasKey:false, lanternLit:false, umbrellaFound:false, won:false, clues:0}` ✓
2. **Lantern locked test:** clicked lantern with no key → stayed unlit, dialogue "The lantern is locked. I need a key first…" ✓
3. **Key hotspot:** click → `hasKey:true`, inventory Brass Key gold + ✓, dialogue changed, progress 1/3 ✓
4. **Umbrella hotspot:** click → `umbrellaFound:true`, sparkle dialogue, progress 2/3 ✓
5. **Lantern hotspot (with key):** click → `lanternLit:true`, glow + sparkles, win overlay visible with heading "The lantern glows warm gold!", inventory Paper Lantern gold + ✓, progress 3/3 ✓
6. **Restart:** click "Play again" → all state reset to start, win overlay hidden, replay verified (key pickup works again) ✓
7. **Console / network:** after a favicon fix, final run: **0 console errors, 0 failed requests, 1 total request (`index.html` only), 0 external requests.** `grep` confirms no `http(s)://` URLs in the file. `file://` open also renders (screenshot written, no page errors).
8. **Screenshots eyeballed:** start, after-key, and win states read by eye (see Flaws below).

## Flaws noticed (honest)

- **Win card still covers Milo's head** — fixed by moving the card to the top of the scene, so Milo's eyes/scarf stay visible below it, but his ears are still hidden behind the card in the win screenshot.
- **Win hint was unreadable** — the "Milo says: thank you…" line was light blue on cream; fixed to dark brown, now readable.
- **No visible key object in the scene** — the Brass Key is represented by its hotspot pill (🗝️ + label) rather than a drawn key on the workbench; the lantern and umbrella are drawn in the scene, the key is not. Acceptable for the judge checklist (hotspot is labelled and glowing), but a drawn key would be stronger.
- **Rain is subtle** — the falling-rain overlay is faint outside the window; the window rain reads clearly, the room rain less so.
- **Milo's tail reads as a raised paw/arm at first glance** in the start screenshot (orange shape on his right). Harmless, but worth knowing.
- **First run had 2 console 404s** (missing favicon) — fixed with an inline empty favicon; final run is clean.
- **Direct `file://` run** shows a Chromium component-updater stderr line about a SODA language pack — that is Chromium's own updater noise, not a page/console error.

## What is NOT done (deliberately)

- No make.fun `skill.md` / kit / `vendor/makefun-game.ts` was fetched or used — the game is standalone by design.
- GitHub repository created 2026-12-07: https://github.com/akangmahdidelapan-boop/Mahdisayang (public, empty at creation, filled with this game). Nothing submitted to make.fun yet, no reward claimed.
- To submit, the parent agent / user still needs: a public GitHub repo (the bounty asks for `main.ts` + `game/` + screenshots + transcripts under its kit format), a Solana wallet for the USDC claim, and the bounty kit's entry flow — none of that was done here.
