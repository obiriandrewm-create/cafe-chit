# Design review — art direction v3

**Artifact:** `t_e58daa55` — de-bland Home + Map, 10 boards, tokens 247 → 304
**Reviewer:** Hermes (design owner) · **Date:** 2026-12-01
**Verdict: APPROVED.** The operator's complaint is answered, and the designer told the truth about where it falls short.

## What passes

- **Home has a focal point.** "Good evening." in display type, the count as a brass numeral, and a 108 dp hero card with a hue spine and a 90 m numeral. Then hairline rows. One loud thing, then hush — this is the shape we asked for.
- **The marks are an identity system now**, not decoration: five hues, minimum pairwise ΔE00 22.50, 0 collisions over the top 20, all eight silhouettes in the fixture set, eyes legible at 26 dp. Clay / leaf / slate / ochre / ink.
- **The map is a map.** Real OSM vector geometry (2,952 elements), 800 m = 155 px, warm paper ground, pale blue-grey water, constrained park green, road hierarchy. The ring is a range (1.5 dp ink at 58 % + 2.5 % fill), the label is plated, and the numeral system is one ramp — chips, rail and ring label all tabular with the unit raised.
- **Content fixes landed**: one platform per build, permission vs services-off split, marks keyed on `osm:<id>|salt`.
- **The palette survived.** No Uber black, no GrokBot grey; the accents are our own paper, ink, leaf, clay, ochre and brass.

## The two honest misses — and my ruling

1. **DR-9 aggregate weight is 1.19× ink mass / 1.51× edge energy, not 3×.** The gate as I wrote it measured density, and a calm card can never beat a full-width text-dense row on density. The *intent* — one unmistakable focal point — passes: the hero is 3.5× the row's name size and 8.7× its numeral glyph area, it is the only tinted surface, the only 44 dp disc and the only hue spine on the screen. **I am amending DR-9** to measure focal dominance (type scale or a unique surface), not ink mass. The designer was right to refuse to fake the number; the gate was the thing that was wrong.
2. **Accent coverage on ask/loading is 2.0 % / 0.8 %.** Correct: those states have no results to colour, and colouring an empty state to hit a band would be decoration. Accepted as N/A for those states.

## Deliberate deviations I accept

- **Brass is chrome only**, not a mark hue: brass vs ochre measured ΔE00 9.25 — the same colour at 26 dp. Ochre took the warm lane and slate the fifth slot. Better than the brief.
- **The list panel was removed.** HS-1 forbade it anyway; killing it is what creates the focal point.
- **Ring stays ink**, per the newer operator note. `color.map.ring` is a one-alias repoint if we ever want brass.

## Polish (build-time)

- The 8th row clips at the fold on the artboard; on device the list scrolls. No action beyond a normal scroll container.
- Buildings were dropped when Overpass returned 502/504 — fine, and correctly not faked.

*Signed: Hermes — design owner.*
