# Café Chit — Design Brief v1.0

The contract for what the app is and how it should read. Everything below is verifiable against
`QUALITY-GATES.md`. If a build disagrees with this document, the document wins.

## The product

A café finder: where can I sit down with coffee, right now, nearest first. Zero accounts, zero
keys, location used on-device. Android and iOS, native.

## Two surfaces (operator decision, 2026-12-01)

The map is **not** the main screen. It is a clean, dedicated feature that closely resembles Uber
when opened. The app itself is list-first.

### Home — GrokBot shell
- Header, pill search/command bar, radius chips (400 / 800 / 1500 m), then the list.
- Café rows: deterministic presence mark, name, distance, open state, one line of address.
- States: `ask`, `locating`, `loading` (presence scanning card), `ready`, `empty`, `denied`,
  `partial/cached`.
- One quiet entry point to the Map (compact preview card **or** a Map button — the designer picks
  one and justifies it in a line). Never a full-bleed map here.
- Read: quiet, precise, one focus per view, no chrome. Café app, not map app.

### Map — Uber language
- Full-bleed MapLibre surface, all controls floating.
- Sheet with three anchors, camera padding coupled to the drag, spring snapping.
- Pins as map symbols (distance chips), collision declutter, selection offset above the sheet.
- Recenter FAB, "Search this area" after a pan, radius chips that animate circle + camera.
- North-up, rotation and tilt off. Desaturated cream basemap, labels suppressed.
- Back returns to Home with the selection preserved.

## References — and what we take from each

| Reference | Take | Do not take |
|---|---|---|
| **Uber** (map in the ride flow) | Map-first *within the Map screen*, floating pill controls, sheet/camera coupling, label chips, muted basemap, recenter, north-up | Their black, their typeface, their logo, car markers, trip flow |
| **GrokBot** (xAI, `x.ai/news/designing-grok-bot`) | One focus per view, disappearing chrome, presence as interface, quiet rows, pill composer, honest status | Their near-black/grey palette, chat bubbles on the map |
| **Café Chit** (existing) | The palette, the type, the presence idea, the copy tone | The WebView, the spinner, the map-first screen |

## Palette — locked

| Token | Value | Use |
|---|---|---|
| paper-000 | `#FDF8F0` | cards, sheets |
| paper-100 | `#F5EDDE` | app ground |
| paper-200 | `#EADEC9` | sunken |
| ink-900 | `#1F1511` | primary text, primary action |
| ink-500 | `#6B5546` | secondary text |
| brass-600 | `#8A6A2F` | focus, live pulse |
| leaf-600 | `#435C36` | open now |
| stamp-600 | `#9A3B2A` | errors |

Type: Darker Grotesque (display) / Archivo (UI) / DM Mono (data). Space: 4 pt base. Radius: cards
2–3 dp; pills only for map controls, search and composer. Motion: 90/140/220/320/600 ms.

## Presence mark

Every café gets a small mark generated deterministically from its id/name: one flat shape, one
palette colour, two expressive eyes. 6–8 silhouettes. Used in rows and the sheet header — never on
the map (the map uses distance chips). It is the app's one bit of character; keep it quiet.

## Interaction contract (Map)

1. Sheet drag updates camera bottom padding every frame; selected pin never covered.
2. Pan >150 m and settle ~400 ms → "Search this area".
3. Recenter FAB when >200 m from the user.
4. Tap pin/row → camera offsets pin to ~40% of visible height, scale, highlight.
5. Radius change animates circle + camera.
6. Previous pins stay while a new search runs.
7. Offline keeps cached pins; quiet chip.

## Non-goals

No accounts, no reviews, no photos, no ordering, no turn-by-turn, no social, no analytics, no ads,
no keys that need a credit card. No web version of the mobile app.

## What "done" means

`QUALITY-GATES.md` all BLOCKERs pass with evidence, the design read passes, and the final
`ACCEPTANCE-RUN.md` is signed by Hermes.

## Handoff

The design → build handoff is **`design-tokens.json`**, not a mockup. The designer names the style
DNA, locks the dials and resolves every value to a token; the implementer generates the theme from
that file. A value that is not a token does not ship.
