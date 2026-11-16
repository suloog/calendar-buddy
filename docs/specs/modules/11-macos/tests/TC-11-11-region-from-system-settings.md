---
id: TC-11-11 # TC-NN-MM — NN is the parent module, MM a counter within it; never reused
module: MOD-11
covers: [US-11-07#1, US-11-07#2, US-11-07#3] # what this test proves — `#n` is the acceptance criterion's number in the story
layer: desktop # desktop — the project's own layer (`DEC-65`)
type: happy-path # happy-path | edge | negative | nfr
automation: auto # auto | manual-only — manual-only is never green in the report
roles: [User] # actors from PROJECT.md whose roles the test runs as
status: ready # draft | ready
depends_on: [] # test case IDs that must pass first
---

# [TC-11-11] The locale and the first day of the week System Settings give make the regional settings

|  |  |
| --- | --- |
| **Layer** | desktop |
| **Verifies** | `US-11-07#1`, `US-11-07#2`, `US-11-07#3` |
| **Role** | User |
| **Type** | happy-path |
| **Automation** | auto |
| **Depends on** | — |

## Preconditions

- None: the test gives the locale's name and the first day of the week as Foundation would.

## Test data

| What | Value / source |
| --- | --- |
| The region Poland | `pl_PL`, first day 2 (Monday) |
| Poland, the week from Sunday | `pl_PL`, first day 1 |
| English with the region Poland | `en_PL`, first day 2 |
| A region override | `en_US@rg=plzzzz`, first day 2 |

## Steps

| # | Action | Expected result | Evidence |
| - | ------ | --------------- | -------- |
| 1 | Make the regional settings of `pl_PL`, first day 2. | The week starts on Monday; 15:00 is "15:00"; November 2026 is "listopad 2026". | app state |
| 2 | Make those of `pl_PL`, first day 1. | The week starts on Sunday; the rest as in step 1. | app state |
| 3 | Make those of `en_PL`, first day 2. | The POSIX locale, the week from Monday. | app state |
| 4 | Make those of `en_US@rg=plzzzz`, first day 2. | The `en_US` locale, the week from Monday. | app state |

## Pass criterion

- The locale is the one named, the POSIX one when glibc has none, and the week starts on the day given.

## Cleanup

- Nothing to clean up.
