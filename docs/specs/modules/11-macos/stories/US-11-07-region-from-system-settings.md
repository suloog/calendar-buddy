---
id: US-11-07 # US-NN-MM — NN is the parent module, MM a counter inside it; never reused
module: MOD-11
covers: [MOD-11-F13] # every requirement this story delivers
ticket: # optional YouTrack ID — filled by /og:sync-youtrack
status: review # draft | ready | in-progress | review | done | blocked
priority: must # must | should | nice-to-have — inherited from the requirement
depends_on: [US-11-01, US-03-09] # story IDs that must be done first
---

# As a User on a Mac, the calendar takes my region's formats and first day of the week from System Settings however I start it, so that the week starts on Monday from Launchpad too

|  |  |
| --- | --- |
| **Module** | `[MOD-11]` macOS — `docs/specs/modules/11-macos/REQUIREMENTS.md` |
| **Covers** | `MOD-11-F13` |
| **Priority** | must |
| **Status** | review |
| **Depends on** | blocked by `US-11-01`, `US-03-09` |
| **YouTrack** | — |
| **Open questions** | — |

## Description

The app read the locale from `LC_ALL`, `LC_TIME` and `LANG` (`DEC-75`), which on a Mac only a terminal sets: started from Launchpad, Spotlight or the Dock it fell back to POSIX, beginning the week on Sunday and naming months and days in English. On macOS it now reads the region and the first day of the week from System Settings, whatever started it (`DEC-226`).

## Acceptance criteria

- [ ] With the region Poland in System Settings, the app started from Launchpad, Spotlight or the Dock starts the week on Monday, writes times on the 24-hour clock and names months and days in Polish (`listopad 2026`), as when started from the terminal.
- [ ] With another first day of the week chosen in System Settings, the views start the week on that day once the app is started again.
- [ ] A region whose language glibc has no locale for, as English with the region Poland (`en_PL`), shows dates and times in the POSIX locale, the week from the first day set in System Settings.

## Edge cases

- The region is changed while the app runs → it shows after a restart (`DEC-75`).
- A terminal sets another `LANG` → not read on a Mac; System Settings decide.

## Out of scope / what not to worry about

- The interface's own texts — in English (`DEC-31`).
- The date format and the 24-hour clock chosen apart from the region in System Settings — the region's locale decides (`DEC-226`).
- Linux — unchanged (`DEC-75`).

## Technical notes

- `platform::regional`: on macOS `NSLocale.currentLocale.localeIdentifier` and `NSCalendar.currentCalendar.firstWeekday` into `Regional::from_system`; on Linux `Regional::from_env`.
- Decisions: `DEC-29`, `DEC-31`, `DEC-75`, `DEC-226`.
