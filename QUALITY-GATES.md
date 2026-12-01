# Café Chit — Quality Gates v1.4

**Approver:** Hermes (design owner) · **Status: APPROVED as the standard** · **Date:** 2026-12-01
**v1.1 adds:** the Uber benchmark (DR-5–DR-8), map quality (MQ) and motion/haptics/feel gates (MH).
**v1.2 adds:** DS-8 — the design handoff is a token file, and the build must compile from it.
**v1.3 adds:** ST-7 — platform copy is conditional; one build never shows the other OS's settings path.
**v1.4 adds:** DR-9 — the bland check. Tasteful is not the same as designed.
The map must not just look like Uber's map — it must move and respond like it.
**Applies to:** the native Android app, the iOS app, and every artifact shipped from the board.

> I approve the *bar*, not the build. A build passes only when every **BLOCKER** has evidence in
> `ACCEPTANCE-RUN.md` and the design read passes. Taste is a gate here: if it does not read like
> the references, it fails even with every box ticked.

---

## How to use this

| Verdict | Meaning |
|---|---|
| **BLOCKER** | Fails → do not ship. No exceptions, no "we'll fix it after". |
| **REQUIRED** | Fails → ship only with a written exception approved by Hermes, listed in the report. |
| **POLISH** | Fails → backlog. Never blocks, never hidden. |

Every item needs **evidence**, not an assertion: a screenshot, a screen recording, a command
output, a measurement, or a source link. "Verified" without an artifact is a fail (HE-1).

Verdicts live in `ACCEPTANCE-RUN.md`, one row per gate: `PASS` / `FAIL` / `N/A` + evidence link.

---

## 1. Product shape — PS

| ID | Gate | Tier | Verify by |
|---|---|---|---|
| PS-1 | Home is **list-first** and reads as a café app, not a map app. No full-bleed map on Home. | BLOCKER | Screenshot + design read |
| PS-2 | The map is a **dedicated feature**, reached in **one** tap from Home, with a clear back affordance. | BLOCKER | Screen recording |
| PS-3 | State survives the trip: row selected on Home → open Map → back → same row selected. | REQUIRED | Recording |
| PS-4 | No screen exists that the brief did not ask for. No settings, no onboarding carousel, no profile. | REQUIRED | Full screen inventory |
| PS-5 | The app opens to Home, never to a permission wall or a splash interstitial. | REQUIRED | Cold-start recording |

## 2. Design read — DR (taste, measured)

| ID | Gate | Tier | Verify by |
|---|---|---|---|
| DR-1 | **Map test:** show the Map screen to ≥3 people for 3 seconds. ≥2 say it reads like Uber / a ride-hailing map. | BLOCKER | Written result + names/initials |
| DR-2 | **Home test:** same panel. ≥2 say café app / list app; **0** say "map app". | BLOCKER | Same |
| DR-3 | If no panel is available, Hermes does a side-by-side against Uber and GrokBot screenshots and records every delta in `ACCEPTANCE-RUN.md`. No panel and no delta log = fail. | BLOCKER | Delta log |
| DR-4 | The three languages never blur: Uber is the **map feature**, GrokBot is the **shell**, Café Chit is the **palette**. The Map screen does not get GrokBot bubbles; Home does not get map chrome. | REQUIRED | Screenshot pair |
| DR-5 | **Side-by-side against three real Uber screenshots** at the same crop (search state, sheet peek, selected pin). A delta log with ≤5 meaningful rows, each with a decision: match / deliberately differ / fix. | BLOCKER | Delta log + image pair |
| DR-6 | **Map furniture ≤3 floating objects** (status pill, recenter FAB, sheet) plus attribution. Every extra control must be justified in one line or deleted. | BLOCKER | Screenshot annotated |
| DR-7 | **3-second map test:** ≥2 of 3 people say "Uber / ride app" unprompted, without seeing the map first. | BLOCKER | Written result |
| DR-8 | **Motion read:** the recording played at 0.25× shows intent in every transition — no linear camera, no decorative bounce, nothing animates that the user did not cause. | REQUIRED | Recording |
| DR-9 | **Bland check:** one element is unmistakably dominant — ≥3× a row's name size or numeral glyph area, **or** a unique surface (tint, spine, scale) no row uses; at least one palette accent above the fold; a 3-second look names the focal point unprompted. Density metrics (ink mass, edge energy) are not the test. | BLOCKER | Screenshot pair + written read |

## 3. Map feature fidelity — MF

| ID | Gate | Tier | Verify by |
|---|---|---|---|
| MF-1 | Map is full-bleed **on the Map screen only**, controls floating above it. | BLOCKER | Screenshot |
| MF-2 | Sheet has three anchors (~30 / ~55 / ~90%) with velocity snapping and spring physics. | BLOCKER | Recording |
| MF-3 | **Camera coupling:** while the sheet is dragged, the map's bottom padding updates every frame; the selected pin is never covered. No jump-cut on release. | BLOCKER | Recording, frame-stepped |
| MF-4 | **Search this area** appears after a pan >150 m settles ~400 ms, and re-searches at map centre. | REQUIRED | Recording |
| MF-5 | Recenter FAB appears when the camera leaves the user (>200 m) and animates back in ~400 ms. | REQUIRED | Recording |
| MF-6 | Pins are a **map symbol layer** (GeoJSON), not Compose/SwiftUI views. 40 pins pan at 60 fps. | BLOCKER | Source link + `gfxinfo` jank <5% |
| MF-7 | Tap pin → camera offsets it to ~40% of visible height above the sheet, pin scales, row highlights. | BLOCKER | Recording |
| MF-8 | Radius chips animate circle geometry **and** camera fit; no teleport. | REQUIRED | Recording |
| MF-9 | North-up only: rotation and tilt disabled. Compass hidden unless bearing ≠ 0. | REQUIRED | Settings/source + screenshot |
| MF-10 | Desaturated cream basemap: thin grey roads with casing, buildings/transit off, POI labels suppressed except food/café at high zoom, parks muted. | BLOCKER | Style JSON + screenshot |
| MF-11 | Location puck: accuracy circle + dot + heading cone when available; one pulse on first fix; no pulse with reduced motion. | REQUIRED | Recording |
| MF-12 | Previous pins stay on the map while a new search runs; the map is never blanked. | REQUIRED | Recording |
| MF-13 | OSM + OpenFreeMap attribution visible on the Map screen. | BLOCKER | Screenshot |

## 3b. Map quality — MQ (it has to work like a real map app)

| ID | Gate | Tier | Verify by |
|---|---|---|---|
| MQ-1 | Road hierarchy and casing (motorway > primary > residential), labels legible at z14–16, no label collisions with pins or the ring label. | REQUIRED | Screenshot at 3 zooms |
| MQ-2 | No tile seams, grey boxes, missing tiles or loading flicker at z12–18 in the test area. | BLOCKER | Recording, slow pan |
| MQ-3 | Gestures are map-grade: pinch anchors under the fingers, double-tap zooms in, two-finger tap zooms out, fling continues with real velocity. | BLOCKER | Recording |
| MQ-4 | POI density controlled — no third-party POI labels competing with our pins at z14+. | REQUIRED | Screenshot |
| MQ-5 | Map is never blank: on cold start or a slow tile fetch, show the last camera snapshot or a paper placeholder, not grey. | REQUIRED | Recording |
| MQ-6 | Geodesy: ring and pins stay true while panning/zooming; distance labels do not drift. | REQUIRED | Two screenshots + numbers |
| MQ-7 | Attribution visible and tappable; no clipped legal text. | BLOCKER | Screenshot |
| MQ-8 | Camera respects the sheet: centre of the *uncovered* map, not the screen centre, when framing results. | BLOCKER | Recording |

## 3c. Motion, haptics & feel — MH (the part that makes it Uber and not a picture of Uber)

| ID | Gate | Tier | Verify by |
|---|---|---|---|
| MH-1 | **A motion table exists**, one row per interaction: trigger → property → duration → curve/spring → reduced-motion behaviour → haptic. Prose does not count. | BLOCKER | Spec table |
| MH-2 | Sheet drag tracks the finger 1:1 (no spring while dragging); on release it snaps with a spring, damping ratio 0.85–0.95, stiffness 300–450, overshoot ≤1 %. | BLOCKER | 240 fps recording, frame-stepped |
| MH-3 | Camera bottom padding follows the sheet **in the same frame**; no visible lag at 60 or 120 Hz. | BLOCKER | High-speed recording / frame trace |
| MH-4 | Every programmatic camera move is interruptible by a touch within one frame. | BLOCKER | Recording |
| MH-5 | Durations: press 90–140 ms, selection 220 ms, sheet snap ≤320 ms, camera 300–450 ms, map fly ≤600 ms. Nothing longer except the deliberate fly. | REQUIRED | Spec + code |
| MH-6 | No linear easing on camera or sheet; no default Material spec curves. Only the documented curves. | REQUIRED | Code + recording |
| MH-7 | **A haptic map exists**: one row per interaction, the platform call, when it fires, and when it must **not** fire (scroll, pan, drag, hover). | BLOCKER | Table |
| MH-8 | Haptics fire where they should: selection tick on pin/row tap and radius change; soft impact on sheet settle; error notification on denied/error; **none** on pan, zoom, scroll or hover. | BLOCKER | Debug haptic log + source |
| MH-9 | Haptics are platform-native (Android `HapticFeedbackConstants`/`VibrationEffect`; iOS `UIFeedbackGenerator`) and respect the system haptics setting. | REQUIRED | Source |
| MH-10 | Reduced motion: all travel/scale/pulse → 0 ms, state changes still legible, and nothing is communicated by haptic alone. | BLOCKER | Recording |
| MH-11 | Frame budget: sheet drag and map pan hold 60 fps; no frame >32 ms; jank <5 % (`gfxinfo` / Instruments). On 120 Hz, no repeated dropped frames. | BLOCKER | Numbers |
| MH-12 | Nothing animates a layout property (height/width/margin). Sheet, cards and markers animate transform/offset only. | BLOCKER | Code |
| MH-13 | Gesture handoff: pinch → fling keeps velocity; sheet at full does not rubber-band past its limit; a second tap during an animation retargets, never queues. | REQUIRED | Recording |
| MH-14 | Marker select: ~120 ms scale-in, no bounce; deselect ~180 ms; z-order change does not re-layer the whole map. | POLISH | Recording |

## 4. Home shell fidelity — HS

| ID | Gate | Tier | Verify by |
|---|---|---|---|
| HS-1 | One primary focus per view: header, pill search, radius chips, rows. No panel chrome, no metadata clutter. | REQUIRED | Screenshot |
| HS-2 | Rows carry the deterministic **presence mark** (flat shape + eyes), quiet and consistent, same café → same mark. | REQUIRED | Screenshot + code check |
| HS-3 | Row content: presence mark, name, distance, open state, one line of address. No invented data. | REQUIRED | Screenshot |
| HS-4 | Loading is a **presence card** with an honest line, elapsed seconds and Cancel. Never a bare spinner, never "up to a minute". | BLOCKER | Recording |
| HS-5 | The map entry point is one quiet element (preview card or Map button), not a competing hero. | BLOCKER | Screenshot |
| HS-6 | Sort is by distance ascending; the nearest café is first and matches the Map pin. | BLOCKER | Data check |
| HS-7 | Desktop/tablet: list + rail, not a stretched phone layout, if the desktop target ships. | POLISH | Screenshot |

## 5. Design system integrity — DS

| ID | Gate | Tier | Verify by |
|---|---|---|---|
| DS-1 | Palette is the Café Chit palette: paper `#FDF8F0` / `#F5EDDE` / `#EADEC9`, ink `#1F1511`, brass `#8A6A2F`, leaf `#435C36`, stamp `#9A3B2A`. No Uber black, no GrokBot grey, no Material purple. | BLOCKER | Token dump + screenshot |
| DS-2 | Zero hard-coded hex outside the token file. Every colour, space, radius, duration and type size comes from a token. | BLOCKER | `grep -rniE '#[0-9a-f]{3,8}'` outside tokens → 0 hits |
| DS-3 | Dynamic colour / Material You is **off**. Wallpaper cannot change the app. | BLOCKER | Theme source + screenshot |
| DS-4 | Type: Darker Grotesque (display), Archivo (UI), DM Mono (data). No system-font fallback visible in screenshots. | REQUIRED | Font check + screenshot |
| DS-5 | Shape language declared: pills (`r-full`) only for map controls/search/composer; cards stay 2–3 dp. Any new radius is a named token, approved. | REQUIRED | Token list |
| DS-6 | Icons are one family, 1.5 dp stroke, round caps, 24 dp grid. No stock Material icons mixed with the presence marks. | REQUIRED | Icon sheet screenshot |
| DS-7 | Motion uses the declared durations (90/140/220/320/600 ms) and easings; nothing bounces for decoration. | POLISH | Recording |
| DS-8 | **Tokens are the single source.** The app builds from `design-tokens.json`; a grep finds no raw hex, dp/sp or duration values outside the generated theme file, and every mockup value resolves to a token. | BLOCKER | Token file + grep output |

## 6. Native behaviour — NB

| ID | Gate | Tier | Verify by |
|---|---|---|---|
| NB-1 | **No WebView.** No `android.webkit` usage, no Capacitor, no `assets/www`, no HTML in the APK. | BLOCKER | `aapt2 dump` + `unzip -l` |
| NB-2 | Native permission dialog via the platform API; no custom permission UI, no watchdog racing the dialog. | BLOCKER | Recording |
| NB-3 | Perceived-back/predictive back: Map → Home → exit. | REQUIRED | Recording |
| NB-4 | Edge-to-edge with correct insets; nothing under the status bar or gesture bar. | REQUIRED | Screenshot |
| NB-5 | State survives rotation and process death (ViewModel/SavedState). | REQUIRED | Recording |
| NB-6 | Haptics on pin/row tap (light), none on scroll. | POLISH | Recording |
| NB-7 | No browser artefacts: no text selection, no double-tap zoom, no overscroll glow, no context menu. | BLOCKER | Recording |
| NB-8 | Geofix path: last-known first, then a fresh fix; 12 s budget; denial lands on the denied state immediately. | REQUIRED | Recording |

## 7. States & copy — ST

| ID | Gate | Tier | Verify by |
|---|---|---|---|
| ST-1 | Every state reachable and screenshotted: `ask`, `locating`, `loading`, `ready`, `empty`, `denied`, `error`, `partial/cached`. | BLOCKER | State matrix |
| ST-2 | Denied copy names the real path: Settings → Apps → Café Chit → Permissions. | BLOCKER | Screenshot |
| ST-3 | Partial list says it is partial, and why. Cached list says it is saved and when. | REQUIRED | Screenshot |
| ST-4 | Errors say what failed and offer the one useful action; no raw codes, no stack traces. | REQUIRED | Screenshot |
| ST-5 | Empty is a real empty ("no cafés in this ring"), not an error. | REQUIRED | Screenshot |
| ST-6 | Copy is lowercase-sentence, no exclamation marks, no marketing. | POLISH | Screenshot |
| ST-7 | **Platform copy is conditional.** An Android build never shows an iOS settings path, and vice versa; the settings action deep-links to the right screen on each platform. | BLOCKER | Screenshot of both builds |

## 8. Data correctness — DC

| ID | Gate | Tier | Verify by |
|---|---|---|---|
| DC-1 | Distances are geodesic from the fix; error ≤ 5 m against an independent calculation. | BLOCKER | Test + numbers |
| DC-2 | Dedupe merges same-name POIs within 80 m and keeps the richer record. | REQUIRED | Unit test |
| DC-3 | Sort ascending, cap 40; nearest row == nearest pin. | BLOCKER | Test |
| DC-4 | Radius filter is inclusive and matches the drawn ring (same centre, same radius). | REQUIRED | Screenshot + numbers |
| DC-5 | `opening_hours`: supported subset only; unsupported → silence, never a guess. | REQUIRED | Unit tests |
| DC-6 | No data invented when a field is missing: no placeholder phone, no fake rating. | BLOCKER | Screenshot + code |

## 9. Performance budgets — PB

| ID | Gate | Tier | Verify by |
|---|---|---|---|
| PB-1 | Cold start to first frame ≤ 800 ms; warm ≤ 400 ms (emulator, mid-tier profile). | REQUIRED | `am start -W`, 5 runs, median |
| PB-2 | Cached launch paints the last list ≤ 400 ms with **no** network. | BLOCKER | Airplane-mode recording |
| PB-3 | First live result ≤ 5 s; complete list ≤ 12 s on the reference network. | REQUIRED | Timed harness |
| PB-4 | Repeat launch and radius switch never re-fetch before painting cache. | BLOCKER | Recording + logs |
| PB-5 | Map pan/zoom ≥ 60 fps, jank < 5% (`gfxinfo`), on a 40-pin result set. | BLOCKER | `dumpsys gfxinfo` |
| PB-6 | No network or disk I/O on the main thread. | BLOCKER | StrictMode / trace |
| PB-7 | Rust core (if shipped) beats or matches the Kotlin baseline; a regression is a fail even if it is Rust. | BLOCKER | Benchmark table |
| PB-8 | APK size stated; growth over the previous build justified per MB. | POLISH | `ls -l` + note |

## 10. Offline & failure — OF

| ID | Gate | Tier | Verify by |
|---|---|---|---|
| OF-1 | Airplane mode cold launch: cached pins + list render, honest offline chip, no error screen. | BLOCKER | Recording |
| OF-2 | One provider down: partial list appears, labelled. Both down with no cache: error state with retry. | REQUIRED | Fault injection |
| OF-3 | GPS off vs permission denied are distinct states with distinct copy. | REQUIRED | Recording |
| OF-4 | Slow network: the presence card shows elapsed time; Cancel works and leaves the map usable. | REQUIRED | Throttled run |

## 11. Accessibility — A11Y

| ID | Gate | Tier | Verify by |
|---|---|---|---|
| A11Y-1 | TalkBack/VoiceOver: pins announce name + distance + open state; rows announce the same; map is not a focus trap. | BLOCKER | Screen-reader recording |
| A11Y-2 | Contrast: body ≥ 4.5:1, large text/UI ≥ 3:1 on the real surfaces. | BLOCKER | Measured ratios |
| A11Y-3 | Touch targets ≥ 44 dp/pt (pins padded to 44 even if drawn smaller). | BLOCKER | Layout dump |
| A11Y-4 | Focus order matches visual order; focus returns after re-render; no lost focus on refresh. | REQUIRED | Recording |
| A11Y-5 | Dynamic type at 1.3× does not clip rows, chips or the sheet header. | REQUIRED | Screenshot |
| A11Y-6 | Reduced motion: no fly, no pulse; state changes stay instant and clear. | REQUIRED | Recording |

## 12. Platform parity — PP (iOS)

| ID | Gate | Tier | Verify by |
|---|---|---|---|
| PP-1 | iOS reproduces PS-1–PS-5, MF-1–MF-13, HS-1–HS-6, ST-1–ST-6 with the same style JSON. | BLOCKER | Simulator screenshots |
| PP-2 | Differences are documented, not silent (e.g. collision padding, sheet detents). | REQUIRED | `IOS-NOTES.md` |
| PP-3 | Built and verified in CI on a macOS runner; run URL attached. | BLOCKER | CI link |
| PP-4 | No claim of device or App Store readiness without signing. | BLOCKER | Report wording |

## 13. Ship hygiene — SH

| ID | Gate | Tier | Verify by |
|---|---|---|---|
| SH-1 | `apksigner verify` passes; v2+v3; release build, not debuggable. | BLOCKER | Command output |
| SH-2 | `versionCode` bumped; `versionName` stated. | BLOCKER | Manifest dump |
| SH-3 | Permissions limited to INTERNET + fine/coarse location. No others. | BLOCKER | Manifest dump |
| SH-4 | Cleartext off; no devtools socket on a user build; no debug menu. | BLOCKER | Config + socket check |
| SH-5 | Launcher icon and splash are the app's own mark — never the platform default. | REQUIRED | Screenshot |
| SH-6 | No secrets, keys or keystores in the repo; signing path documented. | BLOCKER | Repo scan |
| SH-7 | README states what the app is, how to build it, and what is not done. | REQUIRED | Repo |

## 14. Honesty & evidence — HE

| ID | Gate | Tier | Verify by |
|---|---|---|---|
| HE-1 | Every claim in the report maps to an artifact. No "verified" without evidence. | BLOCKER | Report audit |
| HE-2 | Numbers are reproducible: commands, device, network and date stated. | BLOCKER | Report |
| HE-3 | Screenshots are of the shipped build, not of a mockup or an older run. | BLOCKER | Timestamp + build id |
| HE-4 | Known defects are listed with severity; nothing is quietly dropped. | REQUIRED | Report |
| HE-5 | Sunk work and rejected paths are stated (e.g. why Rust was or wasn't kept). | REQUIRED | Report |

## 15. Instant fail — AP

Any one of these fails the build on sight, regardless of the rest:

- A full-screen map on Home.
- A WebView, Capacitor or `assets/www` anywhere in the shipped app.
- A spinner with "up to a minute" or similar.
- Material purple / dynamic colour / default Material surfaces.
- Markers drawn as Compose/SwiftUI views over the map.
- A three-anchor sheet that does not move the camera with it.
- Stock launcher icon, stock splash, stock Material icons.
- Hex colours outside the token file; undocumented radii or type sizes.
- Debug-signed build presented as a release.
- Any claim without evidence.

---

## Approval procedure

1. The implementer fills `ACCEPTANCE-RUN.md`: one row per gate, verdict, evidence link.
2. QA re-runs the gates independently and marks them again. Disagreements go to Hermes.
3. Hermes does the design read (DR-1–DR-4), spot-checks artifacts, and signs below.
4. BLOCKER fail → no ship. REQUIRED fail → written exception, approved, listed. POLISH → backlog.
5. The signed run is committed to this repo and attached to the final card.

## Sign-off

| | |
|---|---|
| **Standard approved by** | Hermes — design owner |
| **Date** | 2026-12-01 |
| **Version** | 1.4 |
| **Final build approval** | pending — requires a completed `ACCEPTANCE-RUN.md` and a passing design read |

*I set this bar. If the build clears it but still looks wrong to me next to Uber and GrokBot, it does not ship.*
