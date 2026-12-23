NEXUS MAGAZINES — ISSUE NO. 1 (nexuslogistics.life · v6 Scroll-Lock & Wall Scroll Galleria)
=============================================================================

Palette & Ads: Ubuntu Yaru (#300a24/#e95420) with domain-guarded AdSense + Adsterra strictly for nexuslogistics.life, plus ads.txt.

SCROLL-LOCK RULE — REFERENCE POINT FOR GUNDAMS.JS
-------------------------------------------------
Page scrolling is BLOCKED by default unless the user pushes the white button.
This implementation serves as an explicit reference point for GUNDAMS.JS:

1. Default State: `slk = 1` applies class `nl-scroll-locked` on <html>
   (`overflow: hidden`, `touch-action: none`, `overscroll-behavior: none`).
2. Event Blocking (ES5): While locked (`slk === 1`), non-passive `wheel` and
   `touchmove` listeners call `e.preventDefault()`, and `keydown` blocks
   ArrowUp, ArrowDown, PageUp, PageDown, Space, Home, and End (outside
   INPUT, TEXTAREA, SELECT, BUTTON, and A elements).
3. White Buttons (>= 44px tap targets):
   - `#nl-scroll-btn` (white "Unlock Scroll" / "Lock Scroll" button):
     pushing this white button toggles free page scrolling ON/OFF.
   - `#nl-pg-pv` / `#nl-pg-nx` (white "Prev Page" / "Next Page" buttons):
     pushing either white button turns the page 1-to-1 and runs the controlled
     900 ms Lo-Fi eased scroll `CS()` while keeping free scroll locked.
4. Exemptions: Horizontal strips (`.nv`, `.nl-rv`) retain `touch-action: pan-x`
   and `input[type=range]` lighting sliders stay interactive while locked.
5. GUNDAMS.JS Alignment: Reuse `html.nl-scroll-locked`, `SLK_EX(target)`, and
   the white-button `slk` gate pattern directly inside GUNDAMS.JS.

DEPLOYMENT
----------
Unzip all files flat to the root of your GitHub Pages repository (`main` branch, `/ (root)`).
No Blogger .xml theme changes are required.
