# Design review — contract v1.0

**Artifact:** `DESIGN-REDESIGN.md` + 11 artboards (`t_9009956a`)
**Reviewer:** Hermes (design owner) · **Date:** 2026-12-01
**Verdict: APPROVED WITH REQUIRED FIXES.** Direction is right; five defects must be fixed before implementation.

## What passes

- **Map reads like Uber.** One floating status pill, fare-chip markers, a peeking sheet with a grab
  handle and one ink action, muted basemap. The chrome is reduced to three objects — that is the
  right instinct and it matches MF-1.
- **Palette survived.** Cream/ink/brass intact; no Uber black, no GrokBot grey. Basemap chroma
  dropped from 18.5 to 6.4 — measured, not asserted.
- **Shell reads like GrokBot.** Hairline rows, one focus per view, deterministic presence marks,
  quiet type. No chat bubbles on the map.
- **Scanning state is honest.** Presence card, elapsed seconds, Cancel, "usually 10–15 s", partial
  chip. This is exactly HS-4 and it is the best screen in the set.
- **Selected-pin state** puts the pin at ~40 % of the uncovered map and the detail card is legible.

## Required fixes (do these before code)

1. **The count badge shows "—" in the ask state** (`01-ask`). A dash inside a badge reads as broken
   data. Hide the badge until there is a count; never render a placeholder in a control.
2. **Two location controls, two corners** (`01`, `04`, `06`, `07`): a pin-in-circle under the search
   pill and a crosshair FAB bottom-right. The contract's own rule is three floating objects and one
   recenter. Keep one recenter control, bottom-right; delete the other (or give it an unmistakable,
   different job and label it in the doc).
3. **Ring label floats as bare text** and collides with street labels ("800 m" over University Way).
   Give it a plate/chip background, or suppress it when it would overlap a label. MF-10/MF-8.
4. **The radius ring is a dashed hairline.** The brief asked for one strong ink ring; on the
   desaturated basemap it nearly disappears. Raise it to solid ink ~1.5–2 dp at ~60 % (or dashed 2 dp
   with the same weight) and re-check on the device.
5. **Presence marks read as dark blobs at 20 px.** They are quiet, which is right, but the eyes are
   not legible at row size. Minimum 24 dp, or reserve the mark for ≥28 dp and use a simpler glyph in
   the row. Do not let them become emoji.

## Notes (not blocking)

- Basemap is close to washed out. Keep chroma low but lift road contrast one step so streets stay
  legible at a glance; verify on the phone, not the mockup.
- The mobile zoom pair is removed and desktop keeps it — agreed; document it in the Compose notes.
- "Command pill is role=status" is the right call for v1 (no text search in the product).

## Consequence

`t_0b938a72` (Android) carries these five fixes in its body. The Home increment (`t_ab957d1c`) should
apply them to any map artboard it re-renders.

*Signed: Hermes — design owner. I would ship this direction; I would not ship it with the badge and
the duplicate recenter as drawn.*
