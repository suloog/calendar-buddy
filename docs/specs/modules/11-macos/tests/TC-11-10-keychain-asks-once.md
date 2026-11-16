---
id: TC-11-10 # TC-NN-MM — NN is the parent module, MM a counter within it; never reused
module: MOD-11
covers: [US-11-06#1, US-11-06#2, US-11-06#3, US-11-06#4] # what this test proves — `#n` is the acceptance criterion's number in the story
layer: desktop # desktop — the project's own layer (`DEC-65`)
type: happy-path # happy-path | edge | negative | nfr
automation: manual-only # auto | manual-only — manual-only is never green in the report
roles: [User] # actors from PROJECT.md whose roles the test runs as
status: ready # draft | ready
depends_on: [TC-11-04] # test case IDs that must pass first
---

# [TC-11-10] On a Mac, the app runs as its bundle's copy and the Keychain asks once an update, for all sign-ins together

|  |  |
| --- | --- |
| **Layer** | desktop |
| **Verifies** | `US-11-06#1`, `US-11-06#2`, `US-11-06#3`, `US-11-06#4` |
| **Role** | User |
| **Type** | happy-path |
| **Automation** | manual-only |
| **Depends on** | `TC-11-04` |

## Preconditions

- A Mac with the app installed and two connected Google accounts, kept by a version from before `DEC-227` (an item for each account); the app quit.
- In the login Keychain, a self-signed code signing certificate named "Calendar Buddy", made in Certificate Assistant (`open "/System/Library/CoreServices/Certificate Assistant.app"` — on macOS 27 Keychain Access opens the Passwords app; *Create a Certificate…*, "Self Signed Root", "Code Signing"). It need not be trusted: `security find-identity -p codesigning` lists it with `CSSMERR_TP_NOT_TRUSTED`.

## Steps

| # | Action | Expected result | Evidence |
| - | ------ | --------------- | -------- |
| 1 | Run `cargo install --path crates/app --locked`, then `~/.cargo/bin/calendar-buddy`. | macOS asks whether `codesign` may use the key "Calendar Buddy" unless allowed before (choose **Always Allow**); then once for each account's earlier item (choose **Always Allow**) — not more often. Both accounts are connected; `security find-generic-password -s calendar-buddy -a all-accounts` finds the one item, and the items named by the accounts are gone. | screenshot, terminal output |
| 2 | In another terminal, run `ps -o command= -p $(pgrep -f "Calendar Buddy.app")` and `codesign -dv ~/Applications/Calendar\ Buddy.app 2>&1 \| grep Authority`. | The process is the bundle's copy; the first authority is "Calendar Buddy". | terminal output |
| 3 | Wait for a reminder, or snooze one. | The notification has Join (with Meet), Snooze and Dismiss. | screenshot |
| 4 | Quit the app; change any line of the program, run the same `cargo install` and start `~/.cargo/bin/calendar-buddy` again. | The Keychain asks once, for the item `all-accounts` (choose **Always Allow**); both accounts are connected. Quit and start it again: nothing is asked. | screenshot |
| 5 | Quit the app and run `cargo run -p calendar-buddy`. | The development build runs as `~/Applications/Calendar Buddy (dev).app`, in the terminal it was started from. | terminal output |

## Pass criterion

- An update asks the Keychain once, for all accounts together; a start of the same version asks nothing; within a run the item is asked about at most once.

## Cleanup

- Undo the change to the program and install it again.
