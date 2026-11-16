---
id: TC-06-17 # TC-NN-MM — NN is the parent module, MM a counter within it; never reused
module: MOD-06
covers: [US-06-10#1, US-06-10#2, US-06-10#3, US-06-10#4, US-06-10#5] # what this test proves — `#n` is the acceptance criterion's number in the story
layer: desktop # desktop — the project's own layer (`DEC-65`)
type: happy-path # happy-path | edge | negative | nfr
automation: auto # auto | manual-only — manual-only is never green in the report
roles: [User] # actors from PROJECT.md whose roles the test runs as
status: ready # draft | ready
depends_on: [] # test case IDs that must pass first
---

# [TC-06-17] Maybe is striped and a declined event hollow and struck through, alike in the week, month and agenda views

|  |  |
| --- | --- |
| **Layer** | desktop |
| **Verifies** | `US-06-10#1`, `US-06-10#2`, `US-06-10#3`, `US-06-10#4`, `US-06-10#5` |
| **Role** | User |
| **Type** | happy-path |
| **Automation** | auto |
| **Depends on** | — |

## Preconditions

- It is Wednesday 11 November 2026, 12:00 in Europe/Warsaw, in the week of 9–15 November.

## Test data

| What | Value / source |
| --- | --- |
| Timed events, 9:00–10:00, on the user's calendar | "Accepted" (the 12th), "Invited" awaiting an answer (the 12th), "Perhaps" answered Maybe (the 13th), "Declined" (the 13th) |
| All-day events | "Offsite" answered Maybe and "Party" declined, on the 14th |
| An event that is over | "Was maybe" answered Maybe, on the 10th |
| Contrast check | each of them in a very light #FFF59D and a very dark #1A237E calendar colour |

## Steps

| # | Action | Expected result | Evidence |
| - | ------ | --------------- | -------- |
| 1 | Open the week view. | "Perhaps" and "Offsite" have diagonal stripes over their tint and strip; "Declined" and "Party" are the view's background inside a solid outline of their colour, struck through; "Invited" keeps its dashed outline; "Accepted" has neither stripes nor an outline; "Was maybe" is striped and faded. | app state |
| 2 | Open the month view. | The timed rows of "Perhaps" and "Declined" carry the stripes and the solid outline; the all-day chips are drawn as in the week view. | app state |
| 3 | Open the agenda. | The rows of "Perhaps" and "Declined" carry the stripes and the solid outline. | app state |
| 4 | In the light and the dark theme, read the text and background colours of events answered Maybe, declined or awaiting an answer, over or not, in a very light and a very dark colour, in the three views. | Every contrast ratio is at least 4.5:1. | app state |

## Pass criterion

- Each answer has its one mark in every view, and every text reaches at least 4.5:1 in both themes.

## Cleanup

- The test settings are discarded with the test.
