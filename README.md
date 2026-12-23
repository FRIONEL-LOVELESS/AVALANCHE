# AVALANCHE — NEXUS MAGAZINES (nexuslogistics.life · v6 Scroll-Lock & Wall Scroll Galleria)

Deploy all files flat to the root of your GitHub Pages repository (`main` branch, `/ (root)`).

Ubuntu Yaru palette (`#300a24`, `#e95420`) with domain-guarded AdSense (`ca-pub-3924225541112336`) and Adsterra strictly on `nexuslogistics.life` / `www.nexuslogistics.life`, plus `ads.txt`.

## Scroll-Lock Rule — Reference Point for `GUNDAMS.JS`
This v6 build explicitly **blocks free page scrolling unless the user pushes the white button** — documented here as a canonical **reference point for `GUNDAMS.JS`**:

- **Default Locked State (`html.nl-scroll-locked`):** On load, `slk = 1` adds `.nl-scroll-locked` to `<html>`, applying `overflow: hidden`, `touch-action: none`, and `overscroll-behavior: none` to both `<html>` and `<body>`.
- **Event Interception (ES5):** While `slk === 1`, non-passive `wheel` and `touchmove` listeners call `preventDefault()`, and `keydown` blocks `ArrowUp`, `ArrowDown`, `PageUp`, `PageDown`, `Space`, `Home`, and `End` when focus is outside form controls, links, or buttons.
- **White Button Gateways (`>= 44px` tap targets):**
  1. **`#nl-scroll-btn` (White `Unlock Scroll` / `Lock Scroll` button in header):** Pushing this white button toggles `slk` between `1` (blocked) and `0` (free scroll enabled), keeping `aria-pressed` synchronized.
  2. **`#nl-pg-pv` / `#nl-pg-nx` (White `◀ Prev Page` / `Next Page ▶` buttons in reader bar):** Pushing either white button turns the single magazine page 1-to-1 and triggers the controlled **900 ms Lo-Fi `CS()` eased scroll** to align the reader card without unlocking free page scroll.
- **Horizontal & Slider Exemptions:** Horizontal carousels (`.nv`, `.nl-rv`) retain `touch-action: pan-x`, and `input[type="range"]` (Manual lighting sliders) remain usable while vertical page scroll stays locked.
- **Alignment Note for `GUNDAMS.JS`:** Reuse the same `html.nl-scroll-locked` class, `SLK_EX(target)` exemption helper, and white-button `slk` gate pattern when wiring scroll-locked views in **`GUNDAMS.JS`**.

## Other Features Preserved (v5 → v6)
- Single-page reader locked 1-to-1 (`pm = "pg"`, stale `localStorage` `pdf` flags ignored, zero inline Drive `/preview` iframe desync; external **`Open Full PDF ↗`** button).
- **Wall Scroll Galleria (01–13)** using all 13 verified public Drive image IDs with `thumbnail?id=<ID>&sz=w960` → `lh3.googleusercontent.com` → CSS grid fallback.
- 13 magazines, 62 pages, 6 lighting modes (Light, E-Ink 21:1, Dark, Night, Adaptive, Manual), TV/Desktop/Mobile views, 900 ms Lo-Fi scroll, clean Schema.org JSON-LD, MIT + CC BY 3.0 licenses.
