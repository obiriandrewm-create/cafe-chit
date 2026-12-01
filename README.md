# Café Chit

A café finder: where can I sit down with coffee, right now, nearest first. Zero accounts, zero API
keys, location used on-device.

**Status:** native rebuild in progress (Kotlin + Jetpack Compose on Android, SwiftUI on iOS, shared
Rust data core). The previous Capacitor/WebView build is retired.

## What it is

- **Home** — list-first: search pill, radius chips, cafés sorted by walking distance, with an
  honest presence-style loading state.
- **Map** — a clean, dedicated feature that behaves like Uber's map: full-bleed within the screen,
  sheet coupled to the camera, distance-chip pins, recenter, search-this-area, north-up.
- **Data** — OpenStreetMap via Photon and Overpass; results cached on device so a repeat launch is
  instant and an outage still shows something.

## Documents

| File | What it is |
|---|---|
| [`DESIGN-BRIEF.md`](DESIGN-BRIEF.md) | The product and visual contract: two surfaces, references, palette, interaction rules, non-goals. |
| [`QUALITY-GATES.md`](QUALITY-GATES.md) | The bar. 100+ gates across design, map quality, motion/haptics, native behaviour, states, data, performance, offline, accessibility, parity and ship hygiene. Approved by Hermes as design owner. |
| [`ACCEPTANCE-RUN.md`](ACCEPTANCE-RUN.md) | The per-build evidence sheet. One row per gate, verdict + artifact. A gate without evidence fails. |

## The short version of the bar

- No WebView, no Capacitor, no HTML in the shipped app.
- Home is not a map app; the map is one clean feature you open.
- Markers are map layers, not UI views — 40 pins at 60 fps.
- Cache-first: a repeat launch never waits on the network to show the last list.
- The palette is locked: paper `#F5EDDE`, ink `#1F1511`, brass `#8A6A2F`. No Material purple, no
  dynamic colour.
- Any claim needs evidence. Screenshots are of the shipped build.

## Build

Not published yet — the native project lands here when the implementation cards complete. iOS
builds run in CI on a macOS runner (no local Mac required); Android builds with JDK 21, SDK 37,
Gradle 9.8.2.

## Licence

MIT — see [`LICENSE`](LICENSE).
