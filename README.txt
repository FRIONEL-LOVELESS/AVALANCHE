NEXUS MAGAZINES — ISSUE NO. 1 (nexuslogistics.life · v7 Split Scroll-Lock & Wall Scroll Galleria)
===================================================================================

Palette & Ads: Ubuntu Yaru (#300a24/#e95420) with domain-guarded AdSense + Adsterra strictly for nexuslogistics.life, plus ads.txt.

DUAL SEPARATED SCROLL-LOCK — REFERENCE POINT FOR GUNDAMS.JS
-----------------------------------------------------------
v7 separates OUTER PAGE scroll lock from MAGAZINE READER PAGE scroll lock so
one lock NEVER blocks the other. Explicit reference point for GUNDAMS.JS:

1. Outer Page Scroll Lock:
   - Flag/Class: `pgSlk` / `html.nl-page-scroll-locked`
   - White Button: `#nl-page-scroll-btn` ("Page Scroll: Locked" / "Page Scroll: Free")
   - Default: `pgSlk = 1` (outer page locked until white button is pushed).
   - Scope: ONLY events outside `#nl-rd-body` (and outside `.nv`, `.nl-rv`, `input[type=range]`).

2. Magazine Reader Page Scroll Lock:
   - Flag/Class: `mgSlk` / `#nl-rd-body.nl-mag-scroll-locked`
   - White Button: `#nl-mag-scroll-btn` ("Mag Scroll: Free" / "Mag Scroll: Locked")
   - Default: `mgSlk = 0` (FREE by default so magazine pages scroll immediately!).
   - Unlocked CSS: `max-height: 74vh; overflow-y: auto; -webkit-overflow-scrolling: touch; touch-action: pan-y; overscroll-behavior: contain;`.

3. Event Delegation (`IN_MAG` vs `SLK_EX`):
   - `wheel`, `touchmove`, and `keydown` check `IN_MAG(target)` (`target.closest("#nl-rd-body")`) first.
   - Inside `#nl-rd-body`: ONLY `mgSlk` applies.
   - Outside `#nl-rd-body`: ONLY `pgSlk` applies (exempting `.nv`, `.nl-rv`, `input[type=range]`).
   - `#nl-pg-pv` / `#nl-pg-nx` (white Prev/Next Page buttons) ALWAYS work regardless
     of lock state and reset `#nl-rd-body.scrollTop = 0` on page turn.

4. GUNDAMS.JS Alignment:
   - Mirror the two independent flags (`pgSlk` vs `mgSlk`), classes
     (`html.nl-page-scroll-locked` vs `#nl-rd-body.nl-mag-scroll-locked`),
     and `IN_MAG()` guard directly inside GUNDAMS.JS.

DEPLOYMENT
----------
Unzip all files flat to the root of your GitHub Pages repository (`main` branch, `/ (root)`).
No Blogger .xml theme changes are required.
