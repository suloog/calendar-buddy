# Calendar Buddy

A lightweight, fast desktop calendar for Linux, connected straight to Google Calendar. It replaces
opening Google Calendar in the browser for everyday work: checking what is next, answering
invitations and setting up meetings with Google Meet. There is no server of its own; the data
stays in Google and in a local cache.

![A tour of Calendar Buddy: the week, 3-day, day, month and agenda views, an event's details, the
editor and the dark theme](docs/screenshots/tour.gif)

*The pictures show made-up data. They are drawn by the app itself, off screen.*

## What it does

- **Several Google accounts side by side.** Personal and Workspace accounts, their calendars under
  each in the side panel, each with a quick toggle and a colour of your own.
- **Day, 3 days, week, month and agenda.** Overlapping events side by side, multi-day events as
  one bar, a mini calendar with the days that have events, the current time as a line.
- **Events as in Google Calendar.** Create one by clicking or selecting a time; drag it to move it
  or stretch it; edit everything Google has: time zones, repeating events, guests, Google Meet,
  reminders, colour, visibility. Descriptions formatted in Google stay formatted.
- **Invitations.** Answer them from the event, see who comes and who does not, check the guests'
  availability when picking a time, join the call with one click.
- **Works offline.** Everything synchronized can be browsed without a network; changes wait for it.
- **Reminders on the desktop.** Notifications from Google's reminders, with snooze and join, a
  tray icon and starting at login.
- **Keyboard first.** Google Calendar's own shortcuts (`d` `x` `w` `m` `a`, `j` `k`, `t`, `g`, `c`,
  `?`), and the whole app is reachable without a mouse.
- **Light and dark.** Following the system, or chosen in the settings.

## Screenshots

| Week | Week, dark |
| --- | --- |
| ![The week view](docs/screenshots/week-light.png) | ![The week view in the dark theme](docs/screenshots/week-dark.png) |
| **Month** | **Agenda** |
| ![The month view](docs/screenshots/month-light.png) | ![The agenda view](docs/screenshots/agenda-light.png) |
| **An event's details** | **The editor** |
| ![An event's details with an invitation, guests and a formatted description](docs/screenshots/details-rich-light.png) | ![The event editor](docs/screenshots/editor-light.png) |
| **A new event** | **Settings** |
| ![The box of a new event](docs/screenshots/new-event-light.png) | ![The settings](docs/screenshots/settings-light.png) |

## Getting started

Calendar Buddy is built for Ubuntu with KDE Plasma, on Wayland and on X11, and also runs on
macOS. It keeps your sign-in in the system's secret store: on Linux KWallet, GNOME Keyring or
KeePassXC, through the Secret Service API; on macOS the Keychain.

1. Install a recent stable [Rust](https://rustup.rs) toolchain.
2. Set up your own Google OAuth client and save its file to
   `~/.config/calendar-buddy/google-oauth-client.json`, as described in
   [Setting up the Google OAuth client](#setting-up-the-google-oauth-client) below.
3. Build and install the app, then start it once from where it was installed:

   ```sh
   cargo install --path crates/app --locked     # into ~/.cargo/bin/calendar-buddy
   ~/.cargo/bin/calendar-buddy
   ```

   On its first start the app puts itself, with its icon, in your desktop's menu (an entry in
   `~/.local/share/applications`); from then on start it from there, or pin it to the task bar.
   The entry starts the program the app was last started from, so keep starting it from the
   installed one. To update, pull and run the same `cargo install` again.

   On macOS the first start puts **Calendar Buddy** in `~/Applications`, with its own copy of
   the program, so it shows in Launchpad and Spotlight and can be kept in the Dock; started from
   the terminal, the program updates that copy and runs as it. To update, quit the app (from
   its menu bar icon), pull, run the same `cargo install` and start `~/.cargo/bin/calendar-buddy`
   once more.

   macOS asks whether the app may read each account's sign-in from the Keychain; choose
   **Always Allow**. To be asked only once, not after every update, make the app a certificate
   of its own, once: open Certificate Assistant with
   `open "/System/Library/CoreServices/Certificate Assistant.app"` (on recent macOS, Keychain
   Access opens the Passwords app instead), choose *Create a Certificate…*, name it
   `Calendar Buddy`, with *Identity Type* "Self Signed Root" and *Certificate Type* "Code
   Signing". macOS need not trust it — `security find-identity -p codesigning` lists it as
   `CSSMERR_TP_NOT_TRUSTED`, and it signs all the same. The next update signs the app with it
   (macOS asks once whether `codesign` may use the key; choose **Always Allow**), and the
   Keychain then knows it as the same app across updates. Not to wait for an update, quit the
   app and run `codesign --force --sign "Calendar Buddy" ~/Applications/Calendar\ Buddy.app`;
   at its next start the Keychain asks about each account one last time.

   Closing the window leaves the app in the menu bar (a calendar icon), where it keeps reminding
   you; a click on the icon opens the window, and a right click shows its menu, which opens the
   window or quits the app. On its first start macOS asks whether Calendar Buddy may send
   notifications; allow it, and they come with Join, Snooze and Dismiss.

4. Click **Connect Google account**. Sign-in happens in your browser; the app never sees your
   password. Google warns that the app is not verified: choose **Advanced**, then
   **Go to … (unsafe)**. The app asks to manage your calendars and to read your contacts, to
   suggest guests; on a Workspace account it may also ask to read your organization's directory.

Your calendars are cached in `~/.cache/calendar-buddy/`, your settings in
`~/.config/calendar-buddy/`. "Start at login" in the settings also starts the program it was
turned on from: turn it on in the installed app.

### Setting up the Google OAuth client

Calendar Buddy has no Google client built in: each install talks to Google through an OAuth
client from your own Google Cloud project. You set it up once, in the
[Google Cloud Console](https://console.cloud.google.com/):

1. **Create a project** (or pick one you have) in the project picker at the top.
2. **Enable the APIs.** In *APIs & Services → Library*, enable the **Google Calendar API** and the
   **People API** (the People API suggests guests from your contacts and directory).
3. **Configure the consent screen.** In *Google Auth Platform* (*APIs & Services → OAuth consent
   screen*):
   - *Branding*: an app name (e.g. Calendar Buddy) and your e-mail as the support and developer
     contact.
   - *Audience*: **External**, so any Google account can connect (or **Internal** if you only use
     accounts of one Workspace organization). While the app is in **Testing**, add every account
     you will connect under *Test users*. Google ends a Testing app's sign-ins after 7 days; to
     stay signed in, choose **Publish app** — no verification is needed for your own use, Google
     only shows the unverified-app warning when you connect.
   - *Data access* (optional): add the scopes the app asks for — `…/auth/calendar`,
     `…/auth/contacts.readonly`, `…/auth/contacts.other.readonly` and
     `…/auth/directory.readonly`.
4. **Create the client.** In *Clients* (*APIs & Services → Credentials → Create credentials →
   OAuth client ID*), choose the application type **Desktop app**, give it a name and create it.
   No redirect URI is needed: the app signs in through a loopback address on your machine.
5. **Download the JSON** (*Download JSON* in the dialog, or the download icon next to the client)
   and put it, unchanged, where the app looks for it:

   ```sh
   mkdir -p ~/.config/calendar-buddy
   mv ~/Downloads/client_secret_*.json ~/.config/calendar-buddy/google-oauth-client.json
   ```

   The file starts with `{"installed": {"client_id": …`. If `XDG_CONFIG_HOME` is set, the app
   reads `$XDG_CONFIG_HOME/calendar-buddy/google-oauth-client.json` instead. The file holds your
   client's secret: keep it out of the repository. Without it, **Connect Google account** tells
   you which file to put where.

## Development

### Running a development build

A debug build, the one `cargo run` makes, is a separate app, **Calendar Buddy (dev)**, so it runs
next to your installed app and never touches it:

```sh
cargo run -p calendar-buddy
```

On macOS it runs as `~/Applications/Calendar Buddy (dev).app`, which it updates first, in the
same terminal.

| | Installed app (release build) | Development build (debug build) |
| --- | --- | --- |
| Name in the window, tray and menu | Calendar Buddy | Calendar Buddy (dev) |
| Settings and connected accounts | `~/.config/calendar-buddy/` | `~/.config/calendar-buddy-dev/` |
| Synchronized calendars | `~/.cache/calendar-buddy/` | `~/.cache/calendar-buddy-dev/` |
| Sign-ins in the secret store | `application=calendar-buddy` | `application=calendar-buddy-dev` |
| Menu entry, icon, start at login | `calendar-buddy.desktop` | `calendar-buddy-dev.desktop` |
| The one copy that runs (session bus) | `pl.ordergroup.CalendarBuddy` | `pl.ordergroup.CalendarBuddyDev` |

Both run at the same time, each with its own window and tray icon. The development build starts
with no accounts: connect the ones you want to test with. Both sign in through the same Google
OAuth client, read from `~/.config/calendar-buddy/google-oauth-client.json`, so disconnecting an
account in either one withdraws the client's access at Google and the other has to sign in to it
again. Only `cargo run --release` (or
`cargo install`) makes the installed app, so use those only to install.

### Crates and checks

The workspace has three crates:

| Crate | What it holds |
| --- | --- |
| `crates/core` (`calendar-core`) | The domain: events, recurrence, synchronization, the SQLite cache and every view's model. No UI toolkit, no Google. |
| `crates/google` (`calendar-google`) | The Google adapter: sign-in (OAuth with PKCE), calendars, events, people. Its tests run against a fake Google. |
| `crates/app` (`calendar-buddy`) | The desktop app, in [egui](https://github.com/emilk/egui): it draws the view models and handles input. |

```sh
cargo test --workspace                                   # all tests
cargo fmt --all --check                                  # the gates run before every commit
cargo clippy --workspace --all-targets -- -D warnings
cargo test -p calendar-buddy preview -- --ignored        # pictures of every screen, in target/preview/
python3 scripts/readme_media.py                          # this README's pictures, from those
```

The pictures come from the app running on made-up data, with no real account, network or
desktop, so they can be drawn anywhere, also to check a change to the look.

The specification lives in [`docs/specs/`](docs/specs/README.md): the requirements by module, the
user stories, the test cases and every decision taken along the way.

## How it is built

Calendar Buddy is built at [Order Group](https://ordergroup.pl) by one person working with AI
coding agents (Claude Code). The specification comes first, and the
code is written against it one user story at a time. All of it is in this repository:

| Step | Where |
| --- | --- |
| What was asked for: the product brief and the analyst's notes from each working session | [`docs/specs/sources/`](docs/specs/sources/) |
| What was understood: discovery findings, topic by topic | [`docs/specs/discovery/`](docs/specs/discovery/) |
| The scope: the project, non-functional requirements, the engineering rules | [`PROJECT.md`](docs/specs/PROJECT.md), [`NFR.md`](docs/specs/NFR.md), [`constitution.md`](docs/specs/constitution.md) |
| Requirements by module, each traced back to what was asked for | `docs/specs/modules/NN-*/REQUIREMENTS.md` |
| User stories with acceptance criteria, and their test cases | `docs/specs/modules/NN-*/stories/`, `…/tests/` |
| Every decision: who took it, when, why and what it affects | [`DECISIONS.md`](docs/specs/DECISIONS.md) |
| The order of work and where each story stands | [`BACKLOG.md`](docs/specs/BACKLOG.md) |

The git history is a record of the same process: most commits name the story or decision they belong
to (`US-05-03`, `DEC-191`). Formatting, lints and every test pass before each commit is made.

The commands named in these files (`/og:start-story`, `/og:deliver`, …) belong to Order Group's
internal tooling for Claude Code, which is not public. The files themselves are plain Markdown and
can be read without it.
