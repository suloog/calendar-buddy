---
id: TC-11-12 # TC-NN-MM — NN is the parent module, MM a counter within it; never reused
module: MOD-11
covers: [US-11-07#1, US-11-07#2] # what this test proves — `#n` is the acceptance criterion's number in the story
layer: desktop # desktop — the project's own layer (`DEC-65`)
type: happy-path # happy-path | edge | negative | nfr
automation: manual-only # auto | manual-only — manual-only is never green in the report
roles: [User] # actors from PROJECT.md whose roles the test runs as
status: ready # draft | ready
depends_on: [TC-11-02] # test case IDs that must pass first
---

# [TC-11-12] On a Mac, the app started from Launchpad takes the region and the first day of the week from System Settings

|  |  |
| --- | --- |
| **Layer** | desktop |
| **Verifies** | `US-11-07#1`, `US-11-07#2` |
| **Role** | User |
| **Type** | happy-path |
| **Automation** | manual-only |
| **Depends on** | `TC-11-02` |

## Preconditions

- A Mac with the app installed; the app quit.
- System Settings → General → Language & Region: region Poland, first day of the week as the region has it (Monday).

## Steps

| # | Action | Expected result | Evidence |
| - | ------ | --------------- | -------- |
| 1 | Start the app from Launchpad and open the week view, then the month view. | The week starts on Monday; times are on the 24-hour clock; the month is "listopad 2026" and the days are named in Polish. | screenshot |
| 2 | Quit the app; start `~/.cargo/bin/calendar-buddy` from the terminal. | The same as in step 1. | screenshot |
| 3 | Quit the app; in System Settings set the first day of the week to Sunday; start the app from Launchpad. | The week starts on Sunday. | screenshot |

## Pass criterion

- From Launchpad and from the terminal, the views follow the region and the first day of the week set in System Settings.

## Cleanup

- Set the first day of the week back in System Settings.
