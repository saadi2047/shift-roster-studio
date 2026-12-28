<p align="center"><img src="shift-roster-icon.png" width="128" alt="Shift Roster Studio icon"></p>

# Shift Roster Studio

**A desktop app for planning team shift rosters.** It creates Morning, Second and Night shift rosters for several teams and keeps track of leaves, comp-offs, bank holidays and week-offs. Rules you can switch on or off decide how each roster is made.

Runs on **Windows**, **Ubuntu** and **Android**. It works fully offline and keeps all data on your own computer.

> Developed by **DevSecOps Team**

---

## Contents

- [Features](#features)
- [Shift codes](#shift-codes)
- [Roster rules](#roster-rules)
- [Download & install](#download--install)
  - [Windows](#windows)
  - [Ubuntu / Debian](#ubuntu--debian)
  - [Android](#android)
- [Quick start](#quick-start)
- [Where your data is stored](#where-your-data-is-stored)
- [Backup & restore](#backup--restore)
- [Sharing with your team over the network](#sharing-with-your-team-over-the-network)
- [Build from source](#build-from-source)
- [Project structure](#project-structure)
- [Tech stack](#tech-stack)
- [FAQ / troubleshooting](#faq--troubleshooting)

---

## Features

**Teams & members**
- Several teams (e.g. DevSecOps, NOC, Dynatrace, OS, Database), each with its own members, rules and rosters
- Members are either **Rotational** (Morning / Second / Night) or **General**
- Members can be added, renamed, reordered and marked active or inactive

**Rosters**
- Roster lengths: **5, 7, 10 or 14 days, a full month, or a custom length** (up to 62 days)
- Automatic generation that tries to keep every hard rule and meet as many preferences as it can
- **Pin** cells you set by hand so the next generation keeps them
- A **Rule check** panel lists each rule that is broken, with the person and the date
- **Targets & counts** shows M / S / G / N / WO per person. Defaults split the work equally, and you can **Edit targets → Save**

**Leaves, comp-offs & holidays**
- Add Leave (L) or Comp-off (C) for any date range
- Edit leave straight from a roster cell: cancel one day and give a shift instead, switch Leave ↔ Comp-off, or cancel the whole leave
- **Bank holidays** apply to **General members only**

**Rules**
- Built-in rules, each with an **Apply** toggle and **Strict / Prefer** strength
- Custom rules: *never on shift*, *only these shifts*, *fixed shift on dates*, *week-off on a weekday*, *keep two people apart*

**Export**
- **Excel (.xlsx)** with colours
- **HD PNG image** of the roster

**UI**
- Modern UI with **Comfort / Compact** density
- Collapsible left menu (☰ or the **M** key) to see the whole roster
- Responsive layout; the side panel moves below the roster on narrow screens
- **Android app** with a phone layout: bottom navigation, team chips, a **Today** card (who is on Morning / Second / Night / General and who is off), a bottom-sheet cell editor, and **Share** to WhatsApp, Gmail or Teams

---

## Shift codes

| Code | Meaning |
|------|---------|
| **M** | Morning shift |
| **S** | Second shift |
| **N** | Night shift |
| **G** | General shift |
| **W** | Week-off |
| **L** | Leave |
| **C** | Comp-off |
| **B** | Bank holiday (General members only) |

---

## Roster rules

Each built-in rule can be switched on or off for each team. **Strict** rules are broken only when nobody else is available. **Prefer** rules are followed whenever possible.

| Rule | Default |
|------|---------|
| Exactly **one person per shift** (1 M, 1 S, 1 N) every day; other working people go to **General** | Strict |
| **8 week-offs** for every rotational engineer per month | Strict |
| **2 week-offs after a Night block** | Strict |
| No **Morning / General** the day after a **Second** or **Night** shift | Strict |
| Week-offs come **in pairs** | Prefer |
| No **two rotational engineers off on the same day** (never more than two) | Prefer |
| On **Sundays, 2nd & 4th Saturdays and bank holidays**, one rotational engineer covers **General** | Strict |
| Shift blocks stay within the min / max block length | Prefer |

> **Note:** with 5 rotational engineers and 8 week-offs each, a month needs 40 week-off days but has only 30–31 days. At least 9 days must therefore have two people off. That is why "No two off on the same day" is a **Prefer** rule: the app keeps those days as few as possible and never puts three people off on one day.

---

## Download & install

Get the latest files from the **[Releases](../../releases)** page.

| Platform | File | Notes |
|----------|------|-------|
| Windows 10/11 (64-bit) | `ShiftRosterStudio-Setup-1.0.6.exe` | Installer (recommended) |
| Windows 10/11 (64-bit) | `ShiftRosterStudio-Portable-1.0.6.zip` | No install, just extract and run |
| Ubuntu / Debian | `shift-roster-studio_1.0.6_all.deb` | Needs Python 3.8+ |
| Android 7.0+ | `ShiftRosterStudio-1.0.6.apk` | Phone and tablet |

### Windows

**Installer**
1. Run `ShiftRosterStudio-Setup-1.0.6.exe`.
2. If Windows shows **"Windows protected your PC"**, click **More info → Run anyway**. The installer is not code-signed.
3. Follow the steps. No administrator rights are needed.
4. Open **Shift Roster Studio** from the Desktop or the Start Menu.

The app opens in **its own window**, not in a browser.

To uninstall, go to **Settings → Apps → Installed apps → Shift Roster Studio → Uninstall**. Your roster data is kept.

**Portable**
1. Extract `ShiftRosterStudio-Portable-1.0.6.zip`.
2. Run `Shift Roster Studio\Shift Roster Studio.exe`.

### Ubuntu / Debian

```bash
cd ~/Downloads
sudo apt install ./shift-roster-studio_1.0.6_all.deb
```

Open **Shift Roster Studio** from the app menu, or run:

```bash
shift-roster-studio            # open the app
shift-roster-studio --status   # is it running?
shift-roster-studio --stop     # stop the background service
```

The app opens in an app window of Chrome / Chromium / Edge / Brave if one is installed, and otherwise in your default browser.

To uninstall:

```bash
sudo apt remove shift-roster-studio
```

Your data is kept.

> If `apt` says *"Unsupported file … given on commandline"*, you are not in the folder that holds the `.deb`. Run `cd` into that folder first, and keep the `./` in front of the file name.

### Android

1. Copy `ShiftRosterStudio-1.0.6.apk` to the phone, or download it there.
2. Open it. If Android asks, allow **Install unknown apps** for the app you opened it from (Files, Chrome, WhatsApp…).
3. If **Play Protect** warns about an unknown app, tap **More details → Install anyway**. The app is not from the Play Store.
4. Open **Shift Roster** from the app drawer.

On the phone:
- The bottom bar has **Roster · Members · Leaves · Rules · More**.
- Tap a roster cell to change it.
- **HD image** and **Excel** let you **Share** the file (WhatsApp, Gmail…) or **Save to phone**. Saved files go to `Downloads/Shift Roster Studio`.
- **More** has **Back up data**, **Restore from backup** and **About**.
- Light and dark mode follow the phone's setting.

To uninstall, long-press the icon and choose **Uninstall**. On Android, uninstalling **deletes the data**, so make a backup first (**More → Back up data**).

---

## Quick start

1. **Teams**: create or rename your team.
2. **Members**: add people and set each one to **Rotational** or **General**.
3. **Holidays**: add the bank holidays.
4. **Leaves**: add planned leaves and comp-offs.
5. **Rules**: switch built-in rules on or off, set Strict / Prefer, and add custom rules.
6. **Rosters → New roster**: choose the team, start date and length, then click **Generate**.
7. Change any cell by hand. **Pin** the cells you want to keep, then generate again if needed.
8. Check the **Rule check** and **Targets** panels.
9. **Export** to Excel or a PNG image.

---

## Where your data is stored

All data stays on your computer. Nothing is sent to the internet.

| Platform | Data file | Daily backups |
|----------|-----------|---------------|
| Windows | `%APPDATA%\Shift Roster Studio\data.json` | `%APPDATA%\Shift Roster Studio\backups\` |
| Ubuntu | `~/.local/share/shift-roster-studio/data.json` | `~/.local/share/shift-roster-studio/backups/` |
| Android | Private app storage (`data.json`) | Private app storage (`backups/`) |

A copy is saved automatically each day, and the last **30 days** are kept.

---

## Backup & restore

- **Windows:** use **File → Back up data…**, **File → Restore from backup…** or **File → Open data folder**.
- **Both platforms:** use **Back up data** / **Restore** in the app sidebar.

- **Android:** use **More → Back up data / Restore from backup**.

A backup is one `.json` file. It works across all three platforms, so you can move data from Windows to a phone and back. Restoring it on another PC moves all your teams, members, leaves and rosters there. Before each restore, the current data is saved as `before-restore-*.json`.

---

## Sharing with your team over the network

One PC can host the roster so that others on the same network can open it in their browser.

**Windows host**

Create `%APPDATA%\Shift Roster Studio\config.txt` containing:

```
share=on
```

**Ubuntu host**

Create `~/.config/shift-roster-studio/config` containing:

```
SRS_HOST=0.0.0.0
```

Restart the app. Other people can then open `http://<host-PC-IP>:47615`, and changes show up live for everyone.

You may need to allow port **47615** in the firewall. Only turn sharing on for a trusted office network, because the app has no login.

---

## Build from source

### Windows app (Electron)

Requirements: Node.js 18+.

```bash
cd windows
npm install
npx electron-builder --win --x64 --dir                  # → dist/win-unpacked/
node seticon.mjs "dist/win-unpacked/Shift Roster Studio.exe" build/icon.ico
makensis installer.nsi                                  # → dist/ShiftRosterStudio-Setup-<version>.exe
```

On Windows you can also run `npx electron-builder --win` to make the NSIS installer directly. To run during development:

```bash
npm install
npx electron .
```

### Android app (no Gradle needed)

Requirements on Ubuntu:

```bash
sudo apt install aapt dalvik-exchange zipalign apksigner android-sdk-platform-23 openjdk-21-jdk-headless
```

Then:

```bash
cd android
./build_apk.sh 1.0.6      # → build/ShiftRosterStudio-1.0.6.apk
```

The first build creates a signing key in `android/keystore/release.jks`. **Keep this key safe and never commit it.** Updates must be signed with the same key, otherwise Android refuses to install them over the old version. Set `KS_PASS` to use your own key password.

### Ubuntu package

Requirements: `dpkg-deb`.

```bash
cd ubuntu
./build_deb.sh 1.0.6      # → build/shift-roster-studio_1.0.6_all.deb
```

To run without installing:

```bash
python3 src/server.py     # then open http://127.0.0.1:47615
```

> The build scripts were written for the original build machine. Check the paths at the top of `build_deb.sh` and `make_local.py` before running them.

---

## Project structure

```
.
├── app/                    # The web UI (shared by both platforms)
│   ├── index.html          # UI + roster engine (solver runs in Web Workers)
│   ├── local.js            # Local data layer (talks to /api/*)
│   ├── fonts/              # Inter, Space Grotesk (offline)
│   ├── lib/                # xlsx-js-style (Excel export)
│   └── icon.png
├── windows/                # Electron desktop app
│   ├── main.js             # Window, menu, local data service, backups
│   ├── package.json
│   ├── installer.nsi       # NSIS installer script
│   ├── seticon.mjs         # Sets the exe icon & version info
│   └── build/icon.ico
├── android/                # Android app (WebView shell)
│   ├── AndroidManifest.xml
│   ├── src/in/devsecops/shiftroster/   # MainActivity, ShareProvider
│   ├── res/                # Adaptive app icon, theme
│   ├── www/                # App UI + mobile.css, mobile.js, Android local.js
│   ├── icon/make_icon.py   # Draws the app icon
│   └── build_apk.sh
├── ubuntu/                 # Debian package
│   ├── src/server.py       # Local data service (Python stdlib)
│   ├── src/shift-roster-studio          # Launcher
│   ├── src/shift-roster-studio.desktop
│   ├── debian/             # control, postinst, prerm
│   └── build_deb.sh
├── seed.json               # Starting data loaded on first run
├── README.md
└── shift-roster-icon.png
```

### Local API

The UI talks to a small local service on `127.0.0.1:47615`:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/state?since=<rev>` | GET | Returns all data; long-polls until something changes |
| `/api/write` | POST | `{ops:[{op:"set"|"update"|"delete", path, data}]}` |
| `/api/backup` | GET | Downloads a full backup |
| `/api/restore` | POST | Restores from a backup |

---

## Tech stack

- **UI:** plain HTML / CSS / JavaScript, with no framework
- **Roster engine:** per-person dynamic programming, coordinate descent, simulated annealing and cell-level refinement, run in parallel Web Workers
- **Windows:** Electron 33, NSIS installer
- **Ubuntu:** Python 3 standard library server, `.deb` package
- **Android:** native Java WebView shell (no frameworks), adaptive icon, Android 7.0+
- **Excel export:** xlsx-js-style
- **Fonts:** Inter, Space Grotesk (SIL Open Font License)

---

## FAQ / troubleshooting

**Windows says "Windows protected your PC".**
The installer is not code-signed. Click **More info → Run anyway**.

**The roster still shows a few rule warnings.**
Some combinations can't all be met at once, for example 8 week-offs each with only 5 engineers. The generator finds the best roster it can and lists what is left in **Rule check**. Fix those cells by hand or pin them, or change the rule strength or targets.

**Generation takes a few seconds.**
This is normal. The solver tries many combinations, for up to about 24 seconds on a full month.

**I want the same data on a new PC or phone.**
Make a **backup** on the old device, then **Restore** it on the new one.

**Android says "App not installed" when updating.**
The new APK was signed with a different key. Back up your data, uninstall the old app, install the new one, then restore.

---

## License

Internal tool. Developed by **DevSecOps Team**.

Third-party components keep their own licenses: Electron (MIT), xlsx-js-style (Apache-2.0), and the Inter and Space Grotesk fonts (OFL-1.1).
