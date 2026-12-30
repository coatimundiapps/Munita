<p align="center">
  <img src="assets/icons/icon_128.png" alt="Munita logo" width="96" height="96">
</p>

<h1 align="center">Munita</h1>

<p align="center">
  A privacy-focused content blocker for Chromium-based browsers.
</p>

Munita is a Manifest V3 extension that blocks ads, trackers, pop-ups, cookie banners, fingerprinting attempts and malicious domains. It gives you simple protection levels, detailed per-site controls and local statistics. Settings, statistics and custom rules stay on your device.

## Screenshots

| Pop-up | Setup assistant |
| --- | --- |
| ![Munita pop-up](assets/screenshots/popup.png) | ![Munita setup assistant](assets/screenshots/welcome.png) |

![Munita dashboard](assets/screenshots/dashboard.png)

## Features

- **Three protection levels plus Custom mode** — Minimal, Balanced and Maximum apply curated list sets and privacy settings. Custom mode lets you choose lists and settings yourself.
- **Munita block list** — A combined list enabled by default in all three protection levels. It covers ads, trackers, telemetry, consent banners, affiliate links and TV telemetry.
- **Filter list management** — Built-in and regional lists, custom lists, automatic refresh, conditional downloads and SHA-256 checks. Failed lists show a reason and can be retried without losing the previous version.
- **Per-site pop-up controls** — Pause protection for one hour, until browser restart or fully. Toggle ads and banners, trackers, pop-up and cookie protection, and fingerprinting protection for the current site.
- **Allowlist** — Sites on the allowlist bypass shield rules and URL/AMP rewrites.
- **Element picker and zapper** — Hide or remove unwanted elements with a rule preview, an editable selector and an **Undo last rule** button.
- **YouTube filters** — Optional toggles to block Shorts, auto-dubbed videos (including auto-dubbed audio tracks), thumbnails, interactive content (Playables) and members-only videos.
- **Right-click menu** — **Hide** and **Block** actions on HTTP/HTTPS pages.
- **Statistics over time** — Daily and weekly views, blocked totals by category, and a local reset button. No data is sent.
- **Backup and restore** — Export and import settings, with an automatic local backup before each restore.
- **Update check** — Detects a newer version on GitHub Releases and shows a link to the release page. Manual checks show the installed version, latest version and last check date.
- **Diagnostics** — A simple log of recent errors on the About page with a copy button.
- **Eight languages** — English, French, German, Spanish, Japanese, Portuguese, Thai and Chinese.

## Protection levels

| Level | Lists and behavior |
| --- | --- |
| **Minimal** | EasyList, EasyPrivacy, Badware risks, Malicious URL Blocklist, the regional list and the Munita block list. Basic protection with fewer compatibility issues. |
| **Balanced** (recommended) | Adds EasyList Cookie, uBlock filters – Ads, Cookie Notices and Notifications to Minimal. |
| **Maximum** | Adds all annoyances lists, including widgets, overlays, social and other annoyances. Stronger blocking that may disrupt some sites. |
| **Custom** | Pick lists and settings manually. EasyPrivacy and AdGuard URL Tracking Protection cannot be enabled together. |

## Privacy and permissions

- No account, no telemetry and no browsing data collection.
- Settings, statistics, allowlist entries and custom rules are stored locally in the browser.
- Filter lists are downloaded from public sources. The update check contacts GitHub Releases.
- Optional notifications (new version available and scheduled refresh failure) are off by default.
- Munita requests access to all sites so it can apply network and cosmetic filtering rules where you browse.

## Installation

### From a release package

1. Download the latest `munita-chromium.zip` from the [Releases page](https://github.com/coatimundiapps/Munita/releases).
2. Unzip the archive.
3. Open `chrome://extensions` in Chrome, Brave, Edge or another Chromium-based browser.
4. Enable **Developer mode**.
5. Click **Load unpacked** and select the unzipped folder.

The minimum supported Chromium version is 122.

### From source

To load the extension directly, open `chrome://extensions`, enable **Developer mode**, click **Load unpacked** and select the project folder that contains `manifest.json`.

To build the packages, place a CRX signing key at `dist/Sekura-block.pem` (the private key is not part of the source archive), then run:

```bash
python3 build.py
```

The build needs Python 3 and OpenSSL. It creates the extension folder, ZIP, CRX and update manifest in `dist/`:

- `dist/chromium/` — unpacked extension
- `dist/munita-chromium-<version>.zip` — package for manual installation
- `dist/muntia.crx` — signed CRX
- `dist/updates.xml` — update manifest

## Project structure

```text
manifest.json
popup.html
dashboard.html
welcome.html
js/                         Extension logic and UI scripts
css/                        Styles
img/                        Icons, logos and flags
_locales/                   Translations for 8 languages
rulesets/                   Static rulesets and list metadata
data/                       Bundled data
web_accessible_resources/   No-op resources and redirects
tests/                      Automated tests
build.py                    Chromium package builder
munita-list.txt             Munita block list source
CHANGELOG.md                Version history
```

## Tests

Run the automated tests with:

```bash
bun test tests/
```

## Version

Current version: **1.1.1**. See `CHANGELOG.md` in the source archive and repository for the full history.
