<div align="center">

<h1>Association Doctor</h1>

<p><b>Find out which apps really open your files on macOS — and fix the wrong ones in one click.</b></p>

<p>A native macOS app that scans the default-app associations for file types and URL
schemes, flags the broken and suspicious ones, recommends a better installed app, and
can restore your preferred defaults after an update quietly changed them.</p>

<p>
<img src="https://img.shields.io/badge/platform-macOS%2015%2B-lightgrey" alt="Platform: macOS 15 or later">
<img src="https://img.shields.io/badge/Swift-6.1-orange" alt="Swift 6.1">
<img src="https://img.shields.io/badge/status-early%20preview-yellow" alt="Status: early preview">
</p>

<p><a href="#build-and-run">Build from source</a> · <a href="#how-it-works">How it works</a> · <a href="docs/ARCHITECTURE.md">Architecture notes</a></p>

<img src="docs/screenshots/dashboard.png" alt="Association Doctor dashboard: an 89 percent health score for 1375 scanned file types, counts of healthy, suspicious, broken, changed and no-default associations, and a Fix 15 Issues button" width="860">

</div>

## Why

macOS decides which app opens a `.rar`, a `.psd` or an `https://` link, but it rarely
tells you when that choice goes wrong:

- `.rar` opens in VLC instead of your archiver.
- `.psd` points at an app you uninstalled months ago, so double-click does nothing useful.
- Installing or updating an app silently takes over `.html`, `.pdf` or `mailto:`.

The Finder "Open With → Change All…" dialog fixes one type at a time and only if you
already know something is wrong. Association Doctor checks everything at once and
explains each problem before changing anything.

## What it does

| Screen | What you can do |
| --- | --- |
| **Dashboard** | See an overall health score and how many associations are suspicious, broken, changed or missing a default. Fix the fixable ones as a single reviewed batch. |
| **Problems** | Go through each problem with its current app, the recommended app and why. **Fix**, **Choose Another** or **Ignore** — or **Fix All** after a review. |
| **All Associations** | Search every scanned file type and URL scheme, grouped by category. Starts with the common, recognizable types; switch to **All** for the long tail. **Change…** any row. |
| **Applications** | Pick an app and see everything it can open, then **Make Default** for the types it doesn't own yet. |
| **Profiles** | **Save Current Defaults** as a baseline, **Compare** to see what drifted, **Restore** your choices, or **Update Baseline**. |
| **Settings** | Scan on launch, include URL schemes or system app types, show advanced UTI identifiers, show low-confidence recommendations. |

Every association gets one status:

| Status | Meaning |
| --- | --- |
| Healthy | The current default looks right (or matches your baseline). |
| Suspicious | A confidently better-matching installed app exists — for example an archive opening in a media player. This is a heuristic, not a fact. |
| Broken | macOS still points at an app that is no longer installed. |
| No default | No app is registered as the default. |
| Changed | The default differs from the baseline you saved. |
| Ignored | You dismissed it for this session. |

## Screenshots

<table>
  <tr>
    <td width="50%"><a href="docs/screenshots/problems.png"><img src="docs/screenshots/problems.png" alt="Problems screen filtered to Changed: each card shows the file type, its current app, a Changed badge and Choose Another and Ignore buttons"></a><br><sub><b>Problems</b> — filter by status, then fix, reassign or ignore each finding</sub></td>
    <td width="50%"><a href="docs/screenshots/repair-plan.png"><img src="docs/screenshots/repair-plan.png" alt="Review 14 Changes sheet listing each file type with its current app, an arrow and the app it will switch to, plus Cancel and Apply buttons"></a><br><sub><b>Fix All</b> — review every change, untick any, then apply</sub></td>
  </tr>
  <tr>
    <td><a href="docs/screenshots/all-associations.png"><img src="docs/screenshots/all-associations.png" alt="All Associations in Common scope, grouped into Archive and Audio: .rar opens in The Unarchiver, .zip in Archive Utility, each row with a status badge and a Change link"></a><br><sub><b>All Associations</b> — searchable, grouped by category</sub></td>
    <td><a href="docs/screenshots/applications.png"><img src="docs/screenshots/applications.png" alt="VLC detail in the Applications screen: the 130 types it can open, each marked Default or offering a Make Default button"></a><br><sub><b>Applications</b> — everything one app can open</sub></td>
  </tr>
  <tr>
    <td><a href="docs/screenshots/profiles-compare.png"><img src="docs/screenshots/profiles-compare.png" alt="Changed Since Baseline sheet listing file types whose default moved away from the saved baseline, showing the old and new app"></a><br><sub><b>Profiles → Compare</b> — what moved since your saved baseline</sub></td>
    <td><a href="docs/screenshots/settings.png"><img src="docs/screenshots/settings.png" alt="Settings: Scanning, Recommendations, Advanced and Risky sections, with protected system associations locked by default"></a><br><sub><b>Settings</b> — scan scope and the opt-in for protected associations</sub></td>
  </tr>
</table>

## Build and run

There is no prebuilt download yet — build it from source.

**Requirements:** macOS 15 Sequoia or later, Xcode 16.3 or later (Swift 6.1).

```bash
git clone https://github.com/Elguajo/OpenWith-plus.git
```

```bash
cd OpenWith-plus && open AssociationDoctor.xcodeproj
```

In Xcode, select the **AssociationDoctor** scheme and press **Run** (⌘R). The first build
downloads the [OpenWithCore](https://github.com/jmarette/openwith) Swift package.

Prefer the command line:

```bash
xcodebuild -project AssociationDoctor.xcodeproj -scheme AssociationDoctor -destination 'platform=macOS' build
```

## First run

1. Launch the app and click **Scan My Mac** on the Dashboard (with **Scan on launch**
   enabled, the scan starts by itself). The scan only reads what your apps declare;
   nothing is changed.
2. Open **Problems** and pick a row. Check the recommended app and the reasons behind it.
3. Click **Fix** to apply the recommendation, or **Choose Another** to pick an app
   yourself. The app reads the default back from macOS and tells you whether the change
   actually stuck.
4. Happy with your setup? Go to **Profiles → Save Current Defaults**. After the next macOS
   or app update, **Compare** shows what moved and **Restore** puts it back.

## How it works

- **Reads before it writes.** A scan reads the types and URL schemes your installed
  apps declare and the current default for each, through LaunchServices. Nothing changes
  until you click Fix, Make Default, Fix All or Restore.
- **Confirms every change.** After setting a default, the app reads it back from macOS
  and reports whether the change was applied, already set, not confirmed or failed.
- **Explains recommendations.** Candidates are scored by signals such as whether the app
  mainly handles this category of file and whether it matches your saved baseline. Low
  confidence recommendations are hidden unless you turn them on in Settings.
- **Protects what macOS depends on.** Associations for apps and executables, installers
  and disk images, OS components and Apple's internal URL schemes are read-only and never
  included in a batch. Advanced users can unlock them in
  **Settings → Risky → Allow changing protected system associations** (off by default).
  Everyday types stay changeable — moving `.png` away from Preview, or `http`, `https`
  and `mailto` away from Safari and Mail, is what the app is for.

## Current limitations

- Early preview (version 0.1.0); no signed release has been published.
- **Ignore** lasts only for the current session; ignored items come back after relaunch.
- One baseline ("My Mac"); multiple named profiles and export are not implemented yet.

## For developers

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — project structure, the OpenWithCore
  dependency and its two local adapters, and the main design decisions.
- [Association_Doctor_TZ_and_AI_Agent_Prompt.md](Association_Doctor_TZ_and_AI_Agent_Prompt.md)
  — the full product spec and roadmap (in Russian).

The Xcode project is generated with [XcodeGen](https://github.com/yonaskolb/XcodeGen) from
[`project.yml`](project.yml) and committed, so you only need XcodeGen if you change
`project.yml` (`xcodegen generate`). Run the tests with:

```bash
xcodebuild -project AssociationDoctor.xcodeproj -scheme AssociationDoctor -destination 'platform=macOS' test
```

All unit tests run against fake LaunchServices providers and never touch your Mac's real
defaults.

## Acknowledgements

Built on `OpenWithCore` from [jmarette/openwith](https://github.com/jmarette/openwith)
(MIT / Apache-2.0), used as a Swift Package dependency without modification.
