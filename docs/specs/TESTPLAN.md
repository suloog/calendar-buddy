<!-- Copy to docs/specs/TESTPLAN.md. Content in the project language; headings fixed. -->

# Test plan — test case register

> Every test in the project in one view. The test case file
> `docs/specs/modules/NN-<slug>/tests/TC-NN-MM-<slug>.md` is the source of truth for content; this file is
> its **mirror** and changes in the same pass.
>
> 🔴 **This register carries no results.** There is no "last result" column and no last-run date —
> results live in `run.json` and in that run's HTML report. The test plan says what must be
> checked; the report says what happened. Mixing the two gives a register that lies a week after
> the last run.

## Legend

| Status | Meaning |
| ------ | ------- |
| `draft` | written, not yet reviewed |
| `ready` | reviewed — ready to run |

| Layer | Executed by |
| ----- | ----------- |
| `admin` | Django panel, through Playwright |
| `web` | web application, through Playwright |
| `api` | HTTP, no browser |
| `mobile` | mobile app, through Maestro (+ the Metro bridge for app state) |
| `desktop` | this project's layer (`DEC-65`): `auto` in the project's own `cargo test` suite against a fake Google; `manual-only` checked by the product owner |

| Type | Meaning |
| ---- | ------- |
| `happy-path` | the main path, everything works in order |
| `edge` | a boundary case from the module's "Constraints and edge cases" |
| `negative` | the system must **refuse** — validation, no permission, conflict |
| `nfr` | a measurable non-functional requirement |

**Automation:** `auto` (run by the executor) · `manual-only` (out of the executor's reach — never
green in the report, goes onto the manual-check list).

**Identifiers:** `TC-NN-MM`, where `NN` is the parent module (`MOD-NN`) and `MM` a counter within
that module. Numbers are never reused or renumbered.

## Progress

| Module | Story criteria | Covered | TC (auto / manual) | Written |
| ------ | -------------- | ------- | ------------------ | ------- |
| `MOD-01` Google accounts and sign-in | 19 | 7 | 2 / 2 | written |
| `MOD-02` Calendars, synchronisation and offline cache | 31 | 15 | 8 / 1 | written |
| `MOD-03` Views and navigation | 51 | 33 | 14 / 2 | written |
| `MOD-04` Appearance and themes | 11 | 8 | 5 / 1 | written |
| `MOD-05` Creating and editing events | 44 | 26 | 12 / 3 | written |
| `MOD-06` Guests, invitations, RSVP and Google Meet | 42 | 33 | 15 / 2 | written |
| `MOD-07` Reminders and notifications | 34 | 27 | 8 / 4 | written |
| `MOD-09` Local calendars | 34 | 34 | 16 / 1 | written |
| `MOD-10` Events from a description | 39 | 39 | 33 / 2 | written |
| `MOD-11` macOS | 29 | 26 | 5 / 8 | written |
| **Total** | **334** | **248** | **118 / 27** | 10 / 10 modules written |

A module counts as **written** when part 2 of its `COVERAGE.md` has no row without either a test or a note. Depth so far: smoke (`DEC-65`) — criteria without a test carry the note "smoke depth — not tested yet".

## Environments

Desktop app, no `.claude/og-test-targets.json` and no `/og:run-tests` (`DEC-65`).

| Environment | Used for | Data |
| ----------- | -------- | ---- |
| `local` (cargo test) | `auto` test cases, before every PR | a fake Google API and a test secret store, set up by the tests |
| `local` (product owner's desktop) | `manual-only` test cases, acceptance | the product owner's real Google accounts, Ubuntu 26.10 + KDE Plasma (`DEC-12`) |
| `local` (product owner's Mac) | `manual-only` test cases of `MOD-11`, acceptance on macOS | the product owner's real Google accounts and login Keychain (`DEC-217`) |

## [MOD-01] Google accounts and sign-in

`docs/specs/modules/01-accounts/REQUIREMENTS.md` · `docs/specs/modules/01-accounts/tests/`

| TC | Title | Verifies | Layer | Type | Automation | Status |
| -- | ----- | -------- | ----- | ---- | ---------- | ------ |
| `TC-01-01` | A first Google account is connected from the welcome screen and its calendar appears | `US-01-01#1`, `US-01-01#3` | desktop | happy-path | manual-only | ready |
| `TC-01-02` | A second account is connected from the settings and both are listed with their state | `US-01-02#1`, `US-01-02#2` | desktop | happy-path | manual-only | ready |
| `TC-01-03` | Connected accounts stay connected after a restart without opening the browser | `US-01-03#1` | desktop | happy-path | auto | ready |
| `TC-01-04` | Removing an account deletes all its local data and withdraws the app's access | `US-01-04#2`, `US-01-04#3` | desktop | happy-path | auto | ready |

## [MOD-02] Calendars, synchronisation and offline cache

`docs/specs/modules/02-calendars-sync/REQUIREMENTS.md` · `docs/specs/modules/02-calendars-sync/tests/`

| TC | Title | Verifies | Layer | Type | Automation | Status |
| -- | ----- | -------- | ----- | ---- | ---------- | ------ |
| `TC-02-01` | Calendars of two accounts, including a subscribed one, are fetched and shown together in their Google colours | `US-02-01#1`, `US-02-01#2` | desktop | happy-path | auto | ready |
| `TC-02-02` | Events in another time zone, across a daylight-saving change, and moved or cancelled occurrences show at the right local times | `US-02-01#4` | desktop | happy-path | auto | ready |
| `TC-02-03` | Events of a read-only calendar are marked not editable, and a free/busy-only calendar shows busy blocks without details | `US-02-02#2`, `US-02-02#3` | desktop | happy-path | auto | ready |
| `TC-02-04` | A change made in Google appears after the next background synchronization, and Refresh brings it at once | `US-02-03#1`, `US-02-03#6` | desktop | happy-path | auto | ready |
| `TC-02-05` | A change made on the phone appears in the open app within about a minute | `US-02-03#1` | desktop | happy-path | manual-only | ready |
| `TC-02-06` | A calendar that is no longer shared disappears with its events and a one-time notice | `US-02-04#2` | desktop | happy-path | auto | ready |
| `TC-02-07` | Without network the cached calendar is shown with an offline indicator and editing is unavailable | `US-02-05#1`, `US-02-05#2` | desktop | happy-path | auto | ready |
| `TC-02-08` | A synchronization error on one calendar is shown on it while the others stay up to date, with the last-sync time | `US-02-06#1`, `US-02-06#3` | desktop | happy-path | auto | ready |
| `TC-02-09` | A calendar gets a local colour that Google does not receive, and Reset restores the Google colour | `US-02-07#1`, `US-02-07#2`, `US-02-07#3` | desktop | happy-path | auto | ready |

## [MOD-03] Views and navigation

`docs/specs/modules/03-views-navigation/REQUIREMENTS.md` · `docs/specs/modules/03-views-navigation/tests/`

| TC | Title | Verifies | Layer | Type | Automation | Status |
| -- | ----- | -------- | ----- | ---- | ---------- | ------ |
| `TC-03-01` | The week view shows seven days of events, all-day events in a strip above the hours and free/busy calendars as busy blocks | `US-03-01#1` | desktop | happy-path | auto | ready |
| `TC-03-02` | Overlapping events are placed side by side without covering each other | `US-03-01#3` | desktop | happy-path | auto | ready |
| `TC-03-03` | The week view adapts to window resizing and to 100%, 150% and 200% scale | `US-03-01#4` | desktop | happy-path | manual-only | ready |
| `TC-03-04` | The interface-technology feasibility check and the first performance observation are recorded | `US-03-01#5`, `US-03-01#6` | desktop | nfr | manual-only | ready |
| `TC-03-05` | The day and 3-day views show the selected day and three days | `US-03-02#1` | desktop | happy-path | auto | ready |
| `TC-03-06` | The month view shows each day's events and "+N more" for a full day, opening its list | `US-03-03#1`, `US-03-03#2` | desktop | happy-path | auto | ready |
| `TC-03-07` | The agenda lists upcoming events by day without empty days, and says when nothing is ahead | `US-03-04#1`, `US-03-04#3` | desktop | happy-path | auto | ready |
| `TC-03-08` | Switching views keeps the date, next/previous/today move correctly, and the app restarts in the last view on today | `US-03-05#1`, `US-03-05#2`, `US-03-05#4` | desktop | happy-path | auto | ready |
| `TC-03-09` | The side panel groups calendars by account and the quick toggle hides a calendar's events while keeping it listed | `US-03-06#1`, `US-03-06#2` | desktop | happy-path | auto | ready |
| `TC-03-10` | A disabled calendar is absent from the side panel, the calendar pickers and the views, and returns when enabled | `US-03-07#1`, `US-03-07#2` | desktop | happy-path | auto | ready |
| `TC-03-11` | Google Calendar's keys switch views, move between periods and show the shortcut list | `US-03-08#1`, `US-03-08#2`, `US-03-08#4` | desktop | happy-path | auto | ready |
| `TC-03-12` | A Sunday-first locale and a change of system time zone are followed by the views | `US-03-09#1`, `US-03-09#2` | desktop | happy-path | auto | ready |
| `TC-03-13` | Ctrl + wheel and Ctrl + plus / minus / 0 zoom the hours around the pointer or the middle, within 50–300 % | `US-03-10#1`, `US-03-10#2`, `US-03-10#3`, `US-03-10#5` | desktop | happy-path | auto | ready |
| `TC-03-14` | The hour height is a slider in the settings, shared by the three views and kept after a restart | `US-03-10#6`, `US-03-10#7` | desktop | happy-path | auto | ready |
| `TC-03-15` | Accounts and the local calendars are moved up and down in the settings, everywhere at once, and the order is kept | `US-03-11#1`, `US-03-11#2`, `US-03-11#3` | desktop | happy-path | auto | ready |
| `TC-03-16` | An account connected after the order was chosen comes last, a removed one leaves the order, and the default calendar does not move with it | `US-03-11#4`, `US-03-11#5` | desktop | edge | auto | ready |

## [MOD-04] Appearance and themes

`docs/specs/modules/04-appearance-themes/REQUIREMENTS.md` · `docs/specs/modules/04-appearance-themes/tests/`

| TC | Title | Verifies | Layer | Type | Automation | Status |
| -- | ----- | -------- | ----- | ---- | ---------- | ------ |
| `TC-04-01` | With "System", the app starts dark on a dark desktop and turns light at once when the desktop switches | `US-04-01#1` | desktop | happy-path | auto | ready |
| `TC-04-02` | Choosing Light or Dark overrides the desktop and is kept after a restart | `US-04-01#2`, `US-04-01#3` | desktop | happy-path | auto | ready |
| `TC-04-03` | At 100% scale in a 1080-pixel-high window the week view shows 8:00–18:00 without scrolling | `US-04-02#1` | desktop | happy-path | auto | ready |
| `TC-04-04` | Event text on very light and very dark calendar colours reaches 4.5:1 contrast in both themes | `US-04-02#3` | desktop | nfr | auto | ready |
| `TC-04-05` | Apart from calendar colours the interface uses neutral tones and one accent, and changing views has no transition animation | `US-04-03#1`, `US-04-03#2` | desktop | happy-path | manual-only | ready |
| `TC-04-06` | Events that are over are faded, their text still at 4.5:1 in both themes; an event under way is not | `US-04-02#5` | desktop | happy-path | auto | ready |

## [MOD-05] Creating and editing events

`docs/specs/modules/05-events/REQUIREMENTS.md` · `docs/specs/modules/05-events/tests/`

| TC | Title | Verifies | Layer | Type | Automation | Status |
| -- | ----- | -------- | ----- | ---- | ---------- | ------ |
| `TC-05-01` | Selecting 10:00–11:30 and typing a title creates the event in the default calendar | `US-05-01#1`, `US-05-01#2` | desktop | happy-path | auto | ready |
| `TC-05-02` | The full editor saves title, description, times, location, busy/free and visibility to Google | `US-05-02#2`, `US-05-02#4` | desktop | happy-path | auto | ready |
| `TC-05-03` | Dragging an event moves it in 15-minute steps, keeps its length and saves the new time | `US-05-03#1`, `US-05-03#4` | desktop | happy-path | auto | ready |
| `TC-05-04` | Deleting a single event without guests needs no question and Undo restores it | `US-05-04#2` | desktop | happy-path | auto | ready |
| `TC-05-05` | Ctrl+Z after a drag restores the previous time, also in Google | `US-05-04#3` | desktop | happy-path | auto | ready |
| `TC-05-06` | An event of a read-only calendar cannot be dragged or edited and the app says why | `US-05-05#1` | desktop | negative | auto | ready |
| `TC-05-07` | A weekly series on Monday and Wednesday ending after 10 occurrences is created with the right rule | `US-05-06#1`, `US-05-06#2` | desktop | happy-path | auto | ready |
| `TC-05-08` | "This and following" from the 5th of 10 occurrences leaves 1–4 unchanged and moves 5–10 | `US-05-07#1` | desktop | happy-path | auto | ready |
| `TC-05-09` | Out-of-office can be created on a Workspace primary calendar and is not offered on a personal account | `US-05-08#2`, `US-05-08#3` | desktop | happy-path | auto | ready |
| `TC-05-10` | Changing an event's colour in the editor sends the new colour to Google | `US-05-09#2` | desktop | happy-path | auto | ready |
| `TC-05-11` | An event's attachments are listed and open in the browser | `US-05-10#1`, `US-05-10#2` | desktop | happy-path | manual-only | ready |
| `TC-05-12` | A series created in the app shows the same occurrences in Google Calendar in the browser | `US-05-06#3` | desktop | happy-path | manual-only | ready |
| `TC-05-13` | The repeat menu is Google's and "Custom…" saves every-2-weeks and last-weekday rules | `US-05-11#1`, `US-05-11#2`, `US-05-11#3`, `US-05-11#4` | desktop | happy-path | auto | ready |
| `TC-05-14` | A rule from Google the dialog can express is edited in the app; one it cannot is kept | `US-05-11#5`, `US-05-11#6`, `US-05-11#7` | desktop | edge | auto | ready |
| `TC-05-15` | A series set in "Custom…" shows the same occurrences in Google Calendar in the browser | `US-05-11#8` | desktop | happy-path | manual-only | ready |

## [MOD-06] Guests, invitations, RSVP and Google Meet

`docs/specs/modules/06-guests-rsvp-meet/REQUIREMENTS.md` · `docs/specs/modules/06-guests-rsvp-meet/tests/`

| TC | Title | Verifies | Layer | Type | Automation | Status |
| -- | ----- | -------- | ----- | ---- | ---------- | ------ |
| `TC-06-01` | Typing part of a name suggests people from contacts and recent guests, and saving sends the invitations | `US-06-01#2`, `US-06-01#6` | desktop | happy-path | auto | ready |
| `TC-06-02` | On a Workspace account, a colleague from the directory is suggested | `US-06-01#3` | desktop | happy-path | auto | ready |
| `TC-06-03` | A guest's answer is shown as an icon and changes after the next synchronization | `US-06-02#1`, `US-06-02#2` | desktop | happy-path | auto | ready |
| `TC-06-04` | Dragging an event with guests asks once whether to notify them, and "No" sends no update | `US-06-03#1` | desktop | happy-path | auto | ready |
| `TC-06-05` | An invitation awaiting an answer is marked in the views and counted in the side panel, which opens the list and shows each on its day | `US-06-04#1`, `US-06-04#2`, `US-06-04#4` | desktop | happy-path | auto | ready |
| `TC-06-06` | Accepting an invitation from the list sends the answer to Google | `US-06-05#1`, `US-06-05#2` | desktop | happy-path | auto | ready |
| `TC-06-07` | Declining one occurrence of a recurring invitation leaves the other occurrences unanswered | `US-06-05#3` | desktop | happy-path | auto | ready |
| `TC-06-08` | As a guest without edit rights, the user cannot change the event's time | `US-06-05#4` | desktop | negative | auto | ready |
| `TC-06-09` | A declined event is struck through and the switch hides and shows it | `US-06-06#1`, `US-06-06#2` | desktop | happy-path | auto | ready |
| `TC-06-10` | Adding the first guest turns Google Meet on, and the saved event has a Meet link | `US-06-07#1`, `US-06-07#2` | desktop | happy-path | auto | ready |
| `TC-06-11` | Join in the event details and in the agenda opens the Meet meeting in the browser | `US-06-07#3` | desktop | happy-path | manual-only | ready |
| `TC-06-12` | The editor shows each guest's busy blocks for the day and marks a conflict with the chosen time | `US-06-08#1`, `US-06-08#2` | desktop | happy-path | auto | ready |
| `TC-06-13` | A guest invited from the app receives Google's invitation e-mail | `US-06-01#6` | desktop | happy-path | manual-only | ready |
| `TC-06-14` | "Meet with…" lays colleagues' calendars over the week view, with details, busy blocks and a calendar that cannot be seen | `US-06-09#1`, `US-06-09#2`, `US-06-09#3`, `US-06-09#6` | desktop | happy-path | auto | ready |
| `TC-06-15` | With people chosen, the day view shows columns side by side and Create event invites them | `US-06-09#4`, `US-06-09#5` | desktop | happy-path | auto | ready |
| `TC-06-16` | Chosen people go away when removed, without network and after a restart | `US-06-09#7`, `US-06-09#8` | desktop | edge | auto | ready |
| `TC-06-17` | Maybe is striped and a declined event hollow and struck through, alike in the week, month and agenda views | `US-06-10#1`, `US-06-10#2`, `US-06-10#3`, `US-06-10#4`, `US-06-10#5` | desktop | happy-path | auto | ready |

## [MOD-07] Reminders and notifications

`docs/specs/modules/07-notifications/REQUIREMENTS.md` · `docs/specs/modules/07-notifications/tests/`

| TC | Title | Verifies | Layer | Type | Automation | Status |
| -- | ----- | -------- | ----- | ---- | ---------- | ------ |
| `TC-07-01` | A 10-minute reminder produces exactly one notification with title, start time and location, even across synchronizations | `US-07-01#1`, `US-07-01#2` | desktop | happy-path | auto | ready |
| `TC-07-02` | Declined events and e-mail reminders produce no desktop notification | `US-07-01#4`, `US-07-01#5` | desktop | negative | auto | ready |
| `TC-07-03` | Snoozing for 5 minutes shows the notification again after 5 minutes without changing anything in Google | `US-07-02#1`, `US-07-02#2` | desktop | happy-path | auto | ready |
| `TC-07-04` | A muted calendar still shows its events but produces no notifications | `US-07-03#2` | desktop | happy-path | auto | ready |
| `TC-07-05` | A new event gets its calendar's default reminders, an added reminder reaches Google, and "Use calendar defaults" resets | `US-07-04#1`, `US-07-04#2`, `US-07-04#4` | desktop | happy-path | auto | ready |
| `TC-07-06` | Launching the app a second time brings the running window forward instead of starting another copy | `US-07-05#5` | desktop | happy-path | auto | ready |
| `TC-07-07` | On KDE, clicking a notification opens its event and Join opens the Meet meeting | `US-07-01#3`, `US-07-02#3` | desktop | happy-path | manual-only | ready |
| `TC-07-08` | With the window closed to the tray reminders keep arriving, quitting stops them, and "Start at login" starts the app in the tray | `US-07-05#1`, `US-07-05#3`, `US-07-05#4` | desktop | happy-path | manual-only | ready |
| `TC-07-09` | A `webcal:` link opened in another app opens Google Calendar's "add calendar from URL" page | `US-07-06#1` | desktop | happy-path | manual-only | ready |
| `TC-07-10` | On an invitation only its organizer may change, the user changes their own reminders, and nothing else; a read-only calendar offers none | `US-07-07#1`, `US-07-07#2`, `US-07-07#4` | desktop | happy-path | auto | ready |
| `TC-07-11` | A new invitation is told once with Accept, Maybe and Decline, answered from its button, and not told on a first synchronization or again after a restart | `US-07-08#1`, `US-07-08#2`, `US-07-08#4`, `US-07-08#5`, `US-07-08#6` | desktop | happy-path | auto | ready |
| `TC-07-12` | With a real Google account, an invitation's notification answers it and opens it, and its reminders change from its details | `US-07-07#3`, `US-07-08#2`, `US-07-08#3` | desktop | happy-path | manual-only | ready |

## [MOD-09] Local calendars

`docs/specs/modules/09-local-calendars/REQUIREMENTS.md` · `docs/specs/modules/09-local-calendars/tests/`

| TC | Title | Verifies | Layer | Type | Automation | Status |
| -- | ----- | -------- | ----- | ---- | ---------- | ------ |
| `TC-09-01` | A first run without an account starts with "My calendar", where an event is created and shown offline | `US-09-01#1`, `US-09-01#2`, `US-09-01#3`, `US-09-01#4` | desktop | happy-path | auto | ready |
| `TC-09-02` | Local calendars and events survive a restart and a deleted cache | `US-09-01#5` | desktop | nfr | auto | ready |
| `TC-09-03` | Without an account new events last 60 minutes and "Meet with…" waits for Google; an account connected later goes above "Local" | `US-09-01#6`, `US-09-01#7` | desktop | edge | auto | ready |
| `TC-09-04` | An unreadable local file is reported and left as it is, while Google calendars keep working | `US-09-01#8` | desktop | edge | auto | ready |
| `TC-09-05` | Local calendars are added, renamed, recoloured and made the default in the settings | `US-09-02#1`, `US-09-02#2`, `US-09-02#4` | desktop | happy-path | auto | ready |
| `TC-09-06` | A local calendar is hidden, disabled and muted as a Google calendar is | `US-09-02#3` | desktop | happy-path | auto | ready |
| `TC-09-07` | Deleting a local calendar asks with the count of its events, forgets the default and keeps the last one | `US-09-02#5`, `US-09-02#6`, `US-09-02#7` | desktop | edge | auto | ready |
| `TC-09-08` | A local event is edited, dragged, resized, deleted and undone offline | `US-09-03#1`, `US-09-03#2`, `US-09-03#3` | desktop | happy-path | auto | ready |
| `TC-09-09` | A local weekly series is changed for this and following events | `US-09-03#4` | desktop | happy-path | auto | ready |
| `TC-09-10` | A local event offers nothing that only Google has, stays in its kind of calendar and never reaches Google | `US-09-03#5`, `US-09-03#6`, `US-09-03#7` | desktop | negative | auto | ready |
| `TC-09-11` | A local calendar's default notification of 30 minutes reminds once, and changing the default changes the events that use it | `US-09-04#1`, `US-09-04#3` | desktop | happy-path | auto | ready |
| `TC-09-12` | A local event's own notifications are set in the editor, and muted, disabled or switched-off calendars stay silent | `US-09-04#4`, `US-09-04#5` | desktop | edge | auto | ready |
| `TC-09-13` | On KDE, a local event's notification snoozes, dismisses and opens its event | `US-09-04#2` | desktop | happy-path | manual-only | ready |
| `TC-09-14` | A change the local file does not take is told in a bar until one is | `US-09-01#9` | desktop | edge | auto | ready |
| `TC-09-15` | With an account and no local calendar, "My calendar" is added once | `US-09-02#8` | desktop | edge | auto | ready |
| `TC-09-16` | Hiding the local calendars takes "Local" out of sight and showing them brings it back | `US-09-05#1`, `US-09-05#2`, `US-09-05#3`, `US-09-05#4` | desktop | happy-path | auto | ready |
| `TC-09-17` | Without a Google account the local calendars cannot be hidden | `US-09-05#5` | desktop | edge | auto | ready |

## [MOD-10] Events from a description

`docs/specs/modules/10-events-from-a-description/REQUIREMENTS.md` · `docs/specs/modules/10-events-from-a-description/tests/`

| TC | Title | Verifies | Layer | Type | Automation | Status |
| -- | ----- | -------- | ----- | ---- | ---------- | ------ |
| `TC-10-01` | The settings' "Events from a description" section starts on, at `http://localhost:11434` with `gemma4:e4b`, and keeps changes after a restart | `US-10-01#1` | desktop | happy-path | auto | ready |
| `TC-10-02` | Turned off, the description box, its `q` key and its shortcut entry are gone, and turned on they are back | `US-10-01#2` | desktop | happy-path | auto | ready |
| `TC-10-03` | An Ollama address off this computer shows a warning that descriptions will leave it; `localhost`, `127.0.0.1` and `::1` show none | `US-10-01#3` | desktop | happy-path | auto | ready |
| `TC-10-04` | With the default address, a description reaches only this computer's Ollama, and Google receives nothing of it | `US-10-01#4`, `MOD-10-NFR-02` | desktop | nfr | auto | ready |
| `TC-10-05` | The README tutorial installs Ollama and pulls `gemma4:e4b`, links ollama.com and says the app works without them | `US-10-01#5` | desktop | happy-path | manual-only | ready |
| `TC-10-06` | The box is greyed out naming the reason — Ollama not answering, or the model not installed — with a link to the settings | `US-10-01#6`, `US-10-01#7` | desktop | negative | auto | ready |
| `TC-10-07` | Ollama stopping while the box is open makes it unavailable keeping the text, and Ollama starting again makes it available without a restart | `US-10-01#8` | desktop | edge | auto | ready |
| `TC-10-08` | The box sits above "Meet with…", `q` focuses it opening a collapsed side panel, Shift+Enter breaks the line, Enter sends, Esc leaves, and `q` is in the shortcut list | `US-10-02#1` | desktop | happy-path | auto | ready |
| `TC-10-09` | Focusing the box asks Ollama to load the model for 5 minutes, and nothing is loaded at start | `US-10-02#2` | desktop | happy-path | auto | ready |
| `TC-10-10` | While the model reads, the box shows "Reading…" and the views stay usable; Esc cancels and the late answer is dropped | `US-10-02#3`, `MOD-10-NFR-03` | desktop | edge | auto | ready |
| `TC-10-11` | "Trening wieczorem" opens the "New event" window today at 18:00 with the default length in "My calendar", as a new event, and nothing is saved before Save | `US-10-02#9`, `US-10-02#5` | desktop | happy-path | auto | ready |
| `TC-10-12` | A length in the description is used, and without one the event gets the default length of a new event | `US-10-02#4` | desktop | happy-path | auto | ready |
| `TC-10-13` | Days and times in Polish and English descriptions are worked out by the app — weekday, next week, in a week, the day after tomorrow, a date, a part of the day, yesterday | `US-10-02#10` | desktop | happy-path | auto | ready |
| `TC-10-14` | A description that is not an event, or an answer that cannot be used, opens no window, says no event was found and keeps the text | `US-10-02#11` | desktop | negative | auto | ready |
| `TC-10-15` | Descriptions and the model's answers appear in no log and no file of the app | `US-10-02#6`, `MOD-10-NFR-01` | desktop | nfr | auto | ready |
| `TC-10-16` | A description of 600 characters is taken whole by the box and only its first 500 reach the model | `US-10-02#6` | desktop | edge | auto | ready |
| `TC-10-17` | Offline only a local calendar can take a described event, as when adding by hand, and with no Google account the default local calendar takes it | `US-10-02#7` | desktop | edge | auto | ready |
| `TC-10-18` | The fixed test set of adding and changing sentences passes its thresholds against the fake model | `US-10-02#8`, `US-10-04#4` | desktop | nfr | auto | ready |
| `TC-10-19` | The fixed test set passes with the date right in at least 95 % and every field in at least 80 % against a real Ollama with `gemma4:e4b` | `US-10-02#8`, `US-10-04#4`, `MOD-10-NFR-04` | desktop | nfr | manual-only | ready |
| `TC-10-20` | "wrzuć mi spotkanie z Anią i Tomkiem jutro o 10 z Meetem" opens the full editor tomorrow at 10:00 with both guests and Meet on, and nobody is invited before Save | `US-10-03#6`, `US-10-03#2` | desktop | happy-path | auto | ready |
| `TC-10-21` | Guests named in a description are found in the contacts, the Workspace directory and recent addresses, as when typing a guest | `US-10-03#1` | desktop | happy-path | auto | ready |
| `TC-10-22` | "Kasia" fitting two contacts and "Zenek" fitting nobody stay in the guest field with suggestions, and neither is a guest until picked | `US-10-03#7` | desktop | negative | auto | ready |
| `TC-10-23` | Meet is on for "z Meetem", off for "bez Meeta", and turns on by itself with a guest when the description says nothing | `US-10-03#3` | desktop | happy-path | auto | ready |
| `TC-10-24` | For a local calendar the guests and Meet of a description are left out and the editor opens as for a local event | `US-10-03#4` | desktop | edge | auto | ready |
| `TC-10-25` | Offline, or with no Google account, guests are not looked up because no Google calendar can take the event | `US-10-03#5` | desktop | negative | auto | ready |
| `TC-10-26` | With "Sprint planning" (Monday 10:00–11:00) open, "przesuń na 15" opens its editing at 15:00–16:00, and nothing is saved before Save | `US-10-04#5` | desktop | happy-path | auto | ready |
| `TC-10-27` | "przesuń spotkanie z Anią na piątek" opens that event's editing on Friday at the same time, and Save changes it without adding an event | `US-10-04#6`, `US-10-04#1` | desktop | happy-path | auto | ready |
| `TC-10-28` | A past event is not matched by name — "no such event", the text kept — but is changed when its details are open | `US-10-04#2`, `US-10-04#8` | desktop | negative | auto | ready |
| `TC-10-29` | Three matching standups are listed with title, day, time and calendar; arrows and Enter open the chosen one, and Esc returns to the description | `US-10-04#7` | desktop | happy-path | auto | ready |
| `TC-10-30` | Saving a described change of a series occurrence with a guest asks for the scope and whether to notify the guest | `US-10-04#3` | desktop | edge | auto | ready |
| `TC-10-31` | A described change of an event where the user is a guest without rights, or of a read-only calendar, opens its editing locked as today | `US-10-04#3` | desktop | negative | auto | ready |
| `TC-10-32` | "Spotkanie z Michałem w sobotę" opens on Saturday 31 October with the time empty and the cursor in it, and Save waits for a time or all-day | `US-10-05#3`, `US-10-05#1` | desktop | edge | auto | ready |
| `TC-10-33` | "Lunch o 13" opens at 13:00 with the day empty and the cursor in it, and Save waits for a day | `US-10-05#4`, `US-10-05#1` | desktop | edge | auto | ready |
| `TC-10-34` | A calendar named in the description is chosen, matched by its name ignoring letter case | `US-10-05#5`, `US-10-05#2` | desktop | happy-path | auto | ready |
| `TC-10-35` | A named calendar that does not exist or cannot take the event gives the default calendar with a note saying it was not found | `US-10-05#5` | desktop | negative | auto | ready |

## [MOD-11] macOS

`docs/specs/modules/11-macos/REQUIREMENTS.md` · `docs/specs/modules/11-macos/tests/`

| TC | Title | Verifies | Layer | Type | Automation | Status |
| -- | ----- | -------- | ----- | ---- | ---------- | ------ |
| `TC-11-01` | The bundle is written with the program, its property list and its icon, and only what changed is written again | `US-11-01#2` | desktop | happy-path | auto | ready |
| `TC-11-02` | On a Mac, the installed app is in ~/Applications, opens from Spotlight and Launchpad and runs once | `US-11-01#1`, `US-11-01#8` | desktop | happy-path | manual-only | ready |
| `TC-11-03` | Start at login is off until turned on, writes a launch agent for the running program, and is removed when turned off | `US-11-01#5` | desktop | happy-path | auto | ready |
| `TC-11-04` | On a Mac, a connected Google account is kept in the Keychain across restarts, declining access says so, and removing the account deletes the item | `US-11-01#3`, `US-11-01#4` | desktop | happy-path | manual-only | ready |
| `TC-11-05` | On a Mac, the app starts at login, shows a reminder as a macOS notification and follows the system's dark mode | `US-11-01#5`, `US-11-01#6`, `US-11-01#7` | desktop | happy-path | manual-only | ready |
| `TC-11-06` | Each notification gets the buttons of its kind, and what the notification center answers maps back to the click or the button | `US-11-03#2`, `US-11-03#3`, `US-11-03#4` | desktop | happy-path | auto | ready |
| `TC-11-07` | On a Mac, closing the window leaves the app in the menu bar, out of the Dock, still reminding, and its menu opens or quits it | `US-11-02#1`, `US-11-02#2`, `US-11-02#3`, `US-11-02#4` | desktop | happy-path | manual-only | ready |
| `TC-11-08` | On a Mac, a notification comes in the app's name with Join, Snooze and Dismiss, and a click opens its event | `US-11-03#1`, `US-11-03#2`, `US-11-03#3`, `US-11-03#4` | desktop | happy-path | manual-only | ready |
| `TC-11-09` | On a Mac, a click on the menu bar icon opens or raises the window, and a right click shows the menu | `US-11-05#1`, `US-11-05#2`, `US-11-05#3` | desktop | happy-path | manual-only | ready |
| `TC-11-10` | On a Mac, the app runs as its bundle's copy and the Keychain asks once an update, for all sign-ins together | `US-11-06#1`, `US-11-06#2`, `US-11-06#3`, `US-11-06#4` | desktop | happy-path | manual-only | ready |
| `TC-11-11` | The locale and the first day of the week System Settings give make the regional settings | `US-11-07#1`, `US-11-07#2`, `US-11-07#3` | desktop | happy-path | auto | ready |
| `TC-11-12` | On a Mac, the app started from Launchpad takes the region and the first day of the week from System Settings | `US-11-07#1`, `US-11-07#2` | desktop | happy-path | manual-only | ready |
| `TC-11-13` | The tokens of all accounts are one Keychain item, read once a run; earlier items are moved into it, and removing the last account deletes it | `US-11-06#3`, `US-11-06#4` | desktop | happy-path | auto | ready |
