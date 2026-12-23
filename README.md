# AVALANCHE — NEXUS MAGAZINES (nexuslogistics.life · v7 Split Scroll-Lock & Wall Scroll Galleria)

Deploy all files flat to the root of your GitHub Pages repository (`main` branch, `/ (root)`).

Ubuntu Yaru palette (`#300a24`, `#e95420`) with domain-guarded AdSense (`ca-pub-3924225541112336`) and Adsterra strictly on `nexuslogistics.life` / `www.nexuslogistics.life`, plus `ads.txt`.

## Dual Separated Scroll-Lock Architecture — Reference Point for `GUNDAMS.JS`
In **v7**, outer page scrolling and inner magazine page scrolling are **completely separated** so neither lock ever traps the other. This is documented explicitly as the **reference point for `GUNDAMS.JS`**:

1. **Outer Page Scroll Lock (`pgSlk` / `html.nl-page-scroll-locked` / `#nl-page-scroll-btn`)**
   - **Default on load:** `pgSlk = 1` (`Page Scroll: Locked` — outer page blocked until the user pushes the white **`#nl-page-scroll-btn`** button).
   - **Scope:** Applies **only** when the event target is **outside** `#nl-rd-body` (and outside `.nv`, `.nl-rv`, and `input[type="range"]`).
   - **White button:** `#nl-page-scroll-btn` in the header toggles `pgSlk` between `1` (`Page Scroll: Locked`) and `0` (`Page Scroll: Free`) with synced `aria-pressed`.

2. **Magazine Reader Page Scroll Lock (`mgSlk` / `#nl-rd-body.nl-mag-scroll-locked` / `#nl-mag-scroll-btn`)**
   - **Default on load:** `mgSlk = 0` (`Mag Scroll: Free` — readers can always scroll up and down smoothly inside an open magazine page immediately, even when the outer page scroll is locked).
   - **Unlocked CSS:** `#nl-rd-body` uses `max-height: 74vh; overflow-y: auto; -webkit-overflow-scrolling: touch; touch-action: pan-y; overscroll-behavior: contain;`.
   - **White button:** `#nl-mag-scroll-btn` inside the magazine reader toolbar toggles `mgSlk` between `0` (`Mag Scroll: Free`) and `1` (`Mag Scroll: Locked`) with synced `aria-pressed`.

3. **Event Delegation Separation (`IN_MAG` vs. `SLK_EX`):**
   - `wheel`, `touchmove`, and `keydown` (`ArrowUp`, `ArrowDown`, `PageUp`, `PageDown`, `Space`, `Home`, `End`) check **`IN_MAG(target)`** (`Boolean(target.closest("#nl-rd-body"))`) first.
   - Events **inside** `#nl-rd-body` consult **only `mgSlk`** and return immediately — `pgSlk` never swallows magazine-page scrolling.
   - Events **outside** `#nl-rd-body` consult **only `pgSlk`** (exempting horizontal strips `.nv`, `.nl-rv`, and `input[type="range"]` sliders).
   - **`#nl-pg-pv` / `#nl-pg-nx` (white `◀ Prev Page` / `Next Page ▶` buttons):** Always work regardless of either lock state, keep `Page X / N` synced 1-to-1, and reset `#nl-rd-body.scrollTop = 0` cleanly on page turn.

4. **Alignment Note for `GUNDAMS.JS`:**
   - Reuse the separated **`pgSlk` / `html.nl-page-scroll-locked`** vs. **`mgSlk` / `#nl-rd-body.nl-mag-scroll-locked`** pattern and **`IN_MAG()`** guard inside **`GUNDAMS.JS`** so inner scrollable viewports never get blocked by an outer page scroll lock.

## Preserved Features (v6 → v7)
- 1-to-1 single-page reader (`pm = "pg"`, no inline Drive `/preview` iframe desync, external **`Open Full PDF ↗`** button).
- **Wall Scroll Galleria (01–13)** using all 13 verified public Drive image IDs with `thumbnail?id=<ID>&sz=w960` → `lh3.googleusercontent.com` → CSS grid fallback.
- 13 magazines, 62 pages, 6 lighting modes, TV/Desktop/Mobile views, 900 ms Lo-Fi scroll, clean Schema.org JSON-LD, MIT + CC BY 3.0 licenses.
