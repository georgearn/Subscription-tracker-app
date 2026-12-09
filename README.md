# Subscription Tracker

Android app to track recurring subscriptions. Built with Python and Kivy, packaged with Buildozer.

## Features

- Add, edit, delete subscriptions: name, amount, optional secondary currency, billing frequency (monthly, quarterly, yearly, custom), category, payment card.
- Three tabs: Subscriptions, Overview (payment schedule by month), Analytics (spend by category).
- Group subscriptions by payment card, with card aliases.
- Brand logos for common services, hand-drawn icon fallback.
- Background service posts notifications: monthly summary on the 1st, daily reminder on each payment day.
- Share a subscription's schedule as an `.ics` file to a calendar app.
- Export and import data as JSON through the Downloads folder and the system file picker.
- Data stored locally in SQLite. No account, no network.

## Layout

| File | Role |
|---|---|
| `main.py` | App entry point, tabs, popups |
| `logic.py` | SQLite storage, cost and date math, JSON export/import |
| `cards.py` | Subscription rows, bank cards, schedule cells, category bars |
| `widgets.py` | Generic UI components |
| `icons.py` | Icon drawing and brand logo loading |
| `theme.py` | Colours and size constants |
| `servicenotify.py` | Android foreground notification service |
| `android_calendar.py` | `.ics` share via Android share sheet |
| `android_downloads.py` | MediaStore export, file picker import |
| `make_icons.py` | Generates adaptive icon assets into `data/` |
| `res/` | Service logos, nav icons, FileProvider paths |

## Requirements

- Android 10+ (`minapi` 29), arm64-v8a.
- To build: Docker with the `kivy/buildozer` image.

## Build

Run from the project root in Git Bash with Docker running.

Debug APK:

```bash
./build.sh
```

Release APK. Needs the signing keystore at `~/.android-keystores/android-release.jks` and the password in an env var:

```bash
export KEYSTORE_PASSWORD="..."
./build-release.sh
```

Output goes to `bin/`. Docker volumes cache the SDK, NDK, Gradle and debug key, so later builds are fast and debug installs update in place.

## Run on desktop

```bash
pip install kivy
python main.py
```

Android-only features (notifications, calendar share, Downloads export) need the device build.
