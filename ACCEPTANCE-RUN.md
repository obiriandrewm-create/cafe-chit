# Acceptance run — template

Copy this into a dated file (`acceptance/YYYY-MM-DD-android.md`) and fill it. One row per gate.
`PASS` / `FAIL` / `N/A` + an evidence link (screenshot, recording, command output, source line).
A row with no evidence is `FAIL` (HE-1).

- **Build:** `<sha256>` · **versionCode/Name:** · **Device/image:** · **Date:** · **Network:**
- **Implementer:** · **QA:** · **Design sign-off:** Hermes

## PS — product shape
| ID | Verdict | Evidence | Notes |
|---|---|---|---|
| PS-1 | | | |
| PS-2 | | | |
| PS-3 | | | |
| PS-4 | | | |
| PS-5 | | | |

## DR — design read
| ID | Verdict | Evidence | Notes |
|---|---|---|---|
| DR-1 | | | panel: |
| DR-2 | | | panel: |
| DR-3 | | | delta log: |
| DR-4 | | | |

## MF — map feature
| ID | Verdict | Evidence | Notes |
|---|---|---|---|
| MF-1 | | | |
| MF-2 | | | |
| MF-3 | | | |
| MF-4 | | | |
| MF-5 | | | |
| MF-6 | | | jank: |
| MF-7 | | | |
| MF-8 | | | |
| MF-9 | | | |
| MF-10 | | | |
| MF-11 | | | |
| MF-12 | | | |
| MF-13 | | | |

## MQ — map quality
| ID | Verdict | Evidence | Notes |
|---|---|---|---|
| MQ-1 | | | |
| MQ-2 | | | |
| MQ-3 | | | |
| MQ-4 | | | |
| MQ-5 | | | |
| MQ-6 | | | |
| MQ-7 | | | |
| MQ-8 | | | |

## MH — motion, haptics & feel
| ID | Verdict | Evidence | Notes |
|---|---|---|---|
| MH-1 | | | table: |
| MH-2 | | | spring: |
| MH-3 | | | |
| MH-4 | | | |
| MH-5 | | | |
| MH-6 | | | |
| MH-7 | | | haptic map: |
| MH-8 | | | |
| MH-9 | | | |
| MH-10 | | | |
| MH-11 | | | jank %: |
| MH-12 | | | |
| MH-13 | | | |
| MH-14 | | | |

## HS — home shell
| ID | Verdict | Evidence | Notes |
|---|---|---|---|
| HS-1 | | | |
| HS-2 | | | |
| HS-3 | | | |
| HS-4 | | | |
| HS-5 | | | |
| HS-6 | | | |
| HS-7 | | | |

## DS — design system
| ID | Verdict | Evidence | Notes |
|---|---|---|---|
| DS-1 | | | |
| DS-2 | | | hex hits: |
| DS-3 | | | |
| DS-4 | | | |
| DS-5 | | | |
| DS-6 | | | |
| DS-7 | | | |

## NB — native behaviour
| ID | Verdict | Evidence | Notes |
|---|---|---|---|
| NB-1 | | | webkit refs: |
| NB-2 | | | |
| NB-3 | | | |
| NB-4 | | | |
| NB-5 | | | |
| NB-6 | | | |
| NB-7 | | | |
| NB-8 | | | |

## ST — states & copy
| ID | Verdict | Evidence | Notes |
|---|---|---|---|
| ST-1 | | | |
| ST-2 | | | |
| ST-3 | | | |
| ST-4 | | | |
| ST-5 | | | |
| ST-6 | | | |

## DC — data
| ID | Verdict | Evidence | Notes |
|---|---|---|---|
| DC-1 | | | max error: |
| DC-2 | | | |
| DC-3 | | | |
| DC-4 | | | |
| DC-5 | | | |
| DC-6 | | | |

## PB — performance
| ID | Verdict | Evidence | Notes |
|---|---|---|---|
| PB-1 | | | cold / warm: |
| PB-2 | | | |
| PB-3 | | | first / complete: |
| PB-4 | | | |
| PB-5 | | | jank %: |
| PB-6 | | | |
| PB-7 | | | rust vs kotlin: |
| PB-8 | | | apk: |

## OF — offline & failure
| ID | Verdict | Evidence | Notes |
|---|---|---|---|
| OF-1 | | | |
| OF-2 | | | |
| OF-3 | | | |
| OF-4 | | | |

## A11Y
| ID | Verdict | Evidence | Notes |
|---|---|---|---|
| A11Y-1 | | | |
| A11Y-2 | | | ratios: |
| A11Y-3 | | | |
| A11Y-4 | | | |
| A11Y-5 | | | |
| A11Y-6 | | | |

## PP — iOS parity (if iOS in scope)
| ID | Verdict | Evidence | Notes |
|---|---|---|---|
| PP-1 | | | |
| PP-2 | | | |
| PP-3 | | | CI run: |
| PP-4 | | | |

## SH — ship hygiene
| ID | Verdict | Evidence | Notes |
|---|---|---|---|
| SH-1 | | | |
| SH-2 | | | |
| SH-3 | | | |
| SH-4 | | | |
| SH-5 | | | |
| SH-6 | | | |
| SH-7 | | | |

## HE — honesty
| ID | Verdict | Evidence | Notes |
|---|---|---|---|
| HE-1 | | | |
| HE-2 | | | |
| HE-3 | | | |
| HE-4 | | | |
| HE-5 | | | |

## Summary

- BLOCKER fails: _none / list_
- REQUIRED fails with approved exception: _list_
- POLISH backlog: _list_
- Measurements: cold _ms_ · warm _ms_ · first result _s_ · complete _s_ · jank _%_ · APK _MB_
- Design read: Map _x/3_ · Home _x/3_
- **Hermes sign-off:** _pending / approved / rejected — reason_

## Delta log (DR-3)

| # | Reference | Ours | Delta | Decision |
|---|---|---|---|---|
| 1 | | | | |
