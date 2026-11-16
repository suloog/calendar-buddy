---
id: US-06-10 # US-NN-MM — NN is the parent module, MM a counter inside it; never reused
module: MOD-06
covers: [MOD-06-F14, MOD-06-U07, MOD-06-U08] # every requirement this story delivers
ticket: # optional YouTrack ID — filled by /og:sync-youtrack
status: review # draft | ready | in-progress | review | done | blocked
priority: must # must | should | nice-to-have — inherited from the requirement
depends_on: [US-06-04, US-06-05, US-06-06] # story IDs that must be done first
---

# As a User, I see how I answered each invitation at a glance — maybe striped, declined hollow and struck through — alike in every view, as in Google Calendar, so that I know what I am going to without opening it

|  |  |
| --- | --- |
| **Module** | `[MOD-06]` Guests, invitations, RSVP and Google Meet — `docs/specs/modules/06-guests-rsvp-meet/REQUIREMENTS.md` |
| **Covers** | `MOD-06-F14`, `U07`, `U08` |
| **Priority** | must |
| **Status** | review |
| **Depends on** | blocked by `US-06-04`, `US-06-05`, `US-06-06` |
| **YouTrack** | — |
| **Open questions** | — |

## Description

An answer of Maybe looked like an accepted event, and a declined event was the accepted look faded. Now the views mark the user's answer as Google Calendar does: maybe with the diagonal stripes out of office already has, declined hollow inside a solid outline and struck through, an invitation awaiting an answer in its dashed outline as before — the same in the day, 3-day, week and month views and in the agenda (`DEC-225`).

## Acceptance criteria

- [ ] An event the user answered Maybe is drawn as an accepted one with diagonal stripes over it, as an out-of-office event is; its title and time read on its fill at 4.5:1 in both themes.
- [ ] An event the user declined is hollow — the view's background inside a solid outline of its colour, with no tint and no strip — and its title and time are struck through, at 4.5:1 in both themes.
- [ ] An invitation awaiting an answer keeps its dashed outline; an accepted event keeps its tint and strip, with no stripes and no outline.
- [ ] In the month view a timed event's row, and in the agenda an event's row, carry the same marks: the dashed outline, the solid outline or the stripes; all-day chips in the month view are drawn as the bars of the week view.
- [ ] An event that is over is faded over its mark, its text still at 4.5:1 (`MOD-04-U07`).

## Edge cases

- The answer changes in Google → the mark changes with the next synchronization (`US-06-02`).
- "Hide declined events" is on → declined events are not shown, whatever their look (`US-06-06`).

## Out of scope / what not to worry about

- Answering, and the answer's buttons — `US-06-05`.
- How out-of-office events, working locations and birthdays are drawn — `MOD-05-U01`, unchanged.
- Other people's events in "Meet with…" — the marks are the user's own answer only.

## Technical notes

- `About::maybe` next to `awaiting` and `declined` (`model.rs`); `maybe` in the week, month and agenda view models; drawn by `grid_view::hatch` and a hollow `declined` beside `awaiting`.
- Decisions: `DEC-61`, `DEC-62`, `DEC-219`, `DEC-225`.
