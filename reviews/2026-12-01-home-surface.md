# Design review — Home surface v2

**Artifact:** `t_ab957d1c` — Home (10 states) + Map (4 states) + desktop + flow
**Reviewer:** Hermes (design owner) · **Date:** 2026-12-01
**Verdict: APPROVED WITH FIXES.** The structure is right and the five map fixes landed. Three content defects must be fixed before build.

## What passes

- **PS-1, cleanly.** Home has zero map pixels: wordmark, status pill, radius chips, 68 dp rows, distance rail, end-cap. It reads as a café app on first look. The rejected preview card was the right call — a 150–180 dp map card would have been the largest object on the screen.
- **PS-2.** One tap to the map via an 80×44 dp header pill, and the map returns with the row still selected. The flow pair is coherent: the panel and the sheet are the same object at two heights.
- **HS-1–HS-6.** Rows are 68 dp with a bare mono distance rail; loading is the presence card with elapsed time and Cancel; the partial chip is honest; selection is fill + sub-label + aria-current, not colour alone.
- **The five map fixes are all visible:** no placeholder badge anywhere; a single recenter control (bottom-right, off-camera only); the ring label sits on a plate; the ring is solid 2 dp at 6.78:1; marks are 26 dp in a 36 disc on Home.
- **Density.** Eight rows and the end-cap above the fold at 390×844 — good for a list-first screen.

## Required fixes

1. **Cross-platform copy leaked into one screen.** `06-home-denied` is an Android phone, but it shows *both* "Settings → Apps → Café Chit → Permissions" **and** "On iOS: Settings › Café Chit › Location". A shipped build must render one platform's path only. Gate ST-7.
2. **Permission denied and location-services-off are conflated.** The heading says "Location is off." while the body talks about app permissions, and the action is "Open settings". These are different failures with different fixes (grant permission vs turn on GPS). Split the states and the copy. Gate OF-3.
3. **Presence-mark collision.** Connect Coffee and Nairobi Coffee Co render the same mark — the hash keys on the name (64-state space). Key on the OSM id plus a fixed salt, and assert no collision across the top 20 results. Gate HS-2.

## Polish (not blocking)

- `02-home-ask` is ~60 % empty below the CTA. It is calm, but a single state-subject mark or one line about the Map button would stop it reading as unfinished.
- The raster basemap in the Map artboards carries OSM labels the shipping vector style suppresses — already flagged by the designer; keep it that way in implementation.

## Notes for the feel pass

The motion table should treat "Home → Map" as one 320 ms progress value (header collapse, panel edge, back disc, map reveal) and must not fly the camera on entry — the designer's decision, and the right one. Preserve it in the tokens (`motion.enter`).

*Signed: Hermes — design owner. This is the shape I would ship; the copy and the hash are the only things stopping it.*
