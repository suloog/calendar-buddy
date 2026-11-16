---
id: TC-11-13 # TC-NN-MM — NN is the parent module, MM a counter within it; never reused
module: MOD-11
covers: [US-11-06#3, US-11-06#4] # what this test proves — `#n` is the acceptance criterion's number in the story
layer: desktop # desktop — the project's own layer (`DEC-65`)
type: happy-path # happy-path | edge | negative | nfr
automation: auto # auto | manual-only — manual-only is never green in the report
roles: [User] # actors from PROJECT.md whose roles the test runs as
status: ready # draft | ready
depends_on: [] # test case IDs that must pass first
---

# [TC-11-13] The tokens of all accounts are one Keychain item, read once a run; earlier items are moved into it, and removing the last account deletes it

|  |  |
| --- | --- |
| **Layer** | desktop |
| **Verifies** | `US-11-06#3`, `US-11-06#4` |
| **Role** | User |
| **Type** | happy-path |
| **Automation** | auto |
| **Depends on** | — |

## Preconditions

- A fake Keychain of the app's service that counts its reads, set up by the test; the real Keychain is never used.

## Test data

| What | Value / source |
| --- | --- |
| Earlier items | "1" holding the token "one", "2" holding "two", as kept before `DEC-227` |
| A new account | "3", signed in with the token "three" |

## Steps

| # | Action | Expected result | Evidence |
| - | ------ | --------------- | -------- |
| 1 | Read the tokens of "1" and "2". | "one" and "two"; the item `all-accounts` holds both, and the items "1" and "2" are gone. | app state |
| 2 | Save the token of "3", and read the three tokens again, from two threads side by side. | "one", "two", "three"; `all-accounts` holds the three; in the whole run it was read once. | app state |
| 3 | Decline the Keychain in a new run, then allow it. | Reading says that unlocking was declined; read again, the tokens are there. | app state |
| 4 | Remove "1", "2" and "3". | Each removal gives its token back; after the last one the item `all-accounts` is gone. | app state |

## Pass criterion

- One item holds every account's token, read once a run; earlier items end up in it, and nothing is left when the last account goes.

## Cleanup

- The fake Keychain is discarded with the test.
