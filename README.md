# Hi, I'm Serhii

Second-year Cyber Security student at Bath Spa University. I build things to learn — mobile apps, websites, backends and small tools. Some end up on the app stores, most stay as experiments.

## Projects

### Apps

<details>
<summary><b>Slovira</b> — language-learning app for 33 languages, on App Store, Google Play and Microsoft Store</summary>
<br>

A language-learning app for 33 languages. I built it in about four months and released it on three app stores from one Flutter codebase. The app is free and the source is private.

[App Store](https://apps.apple.com/app/id6779954616) · [Google Play](https://play.google.com/store/apps/details?id=com.slovira.app) · [Microsoft Store](https://apps.microsoft.com/detail/9P23HG4KC5BT) · [slovira.app](https://slovira.app)

![Four Slovira iPhone screens: the AI chat correcting a sentence, a flashcard with its translation and example, the book reader with a tapped word ready to add, and the built-in word library graded A1 to C2](images/slovira-app.png)

![Four more Slovira iPhone screens: the built-in books shelf graded A1 to C2, a flashcard front before the translation is revealed, Speak mode with the microphone button, and the My Words list filtered by learning status](images/slovira-app-2.png)

<sub>App Store screenshots. Translations are in Ukrainian, the language pair of the account used for the captures.</sub>

- Stack: Flutter/Dart, Firebase (Auth, Firestore, Cloud Functions), offline-first with Hive and cloud sync
- Platforms: iOS, Android, Windows, Chrome and Firefox extensions, all on one Firestore backend
- Features: spaced-repetition reviews (SM-2), an AI chat tutor (Cloud Functions with per-user quotas), a reader with 140+ graded books in 17 languages, XP and leaderboards, text-to-speech
- Releases: store reviews, staged rollouts, data migrations, 31 app languages, in-app account deletion

</details>

<details>
<summary><b>NutriCart</b> (work in progress) — nutrition tracker: Android app, website and cloud backend</summary>
<br>

A nutrition tracker in three parts: an Android app, a website and the cloud backend that connects them. The weekly meal plan turns into a grocery list, and a partner can follow your day from the website. The source is private, but you can try both: the [website](https://nutri-cart-eta.vercel.app) opens without signing up, and the [Android app](https://github.com/Serhikko/Serhikko/releases/latest) installs from its release page (Android 9 or newer).

![Four NutriCart Android screens with demo data: today's calorie ring, the weekly meal plan, the grocery list and the weekly statistics](images/nutricart-app.png)

<sub>Demo data. Dish names are in Ukrainian, as in the app's built-in recipes.</sub>

- Phone app: Kotlin, Jetpack Compose, Room, Hilt, WorkManager, Health Connect, a home-screen widget and its own design system. It works fully offline. With cloud sync on, changes go both ways once the phone is online.
- Website: React 19, TypeScript, Vite, TanStack Query, installable as a PWA. Use it as your own tracker, or follow someone's day with a 6-character pairing code and send nudges that show up on their phone as a notification within about 15 minutes.
- Backend: Supabase (Postgres with row-level security, Realtime). Database changes are rehearsed on a throwaway database, then applied by GitHub Actions.
- Food: barcode scanning, with product data from Open Food Facts and Ukrainian shop catalogues.
- Languages: English and Ukrainian; the website also Belarusian and Russian.
- Security: two attacker-style reviews of the website and database, then the fixes. Sign-in links work only in the browser that asked for them, security headers block injected scripts, each account has limits, and the data-access rules are tested as owner, partner and stranger.

![The NutriCart website with demo data: one person's day in a desktop browser, and a phone in dark mode following their partner's day live](images/nutricart-web.png)

<sub>Demo data. The people are invented.</sub>

</details>

### Tools

<details>
<summary><b>MetaForge</b> — local-first Windows app to inspect, explain and clean file metadata in Office documents, PDFs and media</summary>
<br>

A local-first Windows desktop app that shows what Office documents, PDFs, pictures and videos reveal about you, and edits or removes that metadata on your own computer. Nothing is uploaded. [Serhikko/metaforge](https://github.com/Serhikko/metaforge) · [Releases](https://github.com/Serhikko/metaforge/releases/latest)

![MetaForge showing what a photo reveals: its location, the people it names, the camera, its titles and the programs that edited it](images/metaforge-overview.png)

![The review before a PDF is saved: each value Strip metadata removes, with its old value, and the size of the checked file](images/metaforge-review.png)

<sub>Synthetic demo files and fictional names.</sub>

- Stack: Rust, Tauri 2, React, TypeScript, pinned SHA-256-verified ExifTool and qpdf
- Formats: native Office cleaning (`.docx`, `.xlsx`, `.pptx`), full-rewrite PDF stripping via qpdf, image and video container cleaning, plus timestamp inspection across file metadata, ZIP entries and NTFS
- Safety: every edit is staged, re-parsed and shown in a before/after review before saving as a copy or replacing with `ReplaceFileW`; strict CSP, incognito WebView2 with no direct UI file-system access
- Releases: Windows x64 NSIS and MSI installers built by GitHub Actions with `SHA256SUMS.txt` and build provenance attestations

</details>

<details>
<summary><b>Ultimate Playlist</b> — desktop tool that turns streaming links into tagged MP3s with cover art</summary>
<br>

A desktop tool that turns YouTube, Spotify, TikTok and SoundCloud links into tagged MP3s with cover art in one folder, with playlists you can export for a car USB stick, a phone or VLC. [Serhikko/ultimate-playlist](https://github.com/Serhikko/ultimate-playlist)

![The Ultimate Playlist web UI on Windows: the paste-a-link box and download button at the top, the download queue on the left, the library tab listing downloaded tracks with artist, length and date added, and the player bar at the bottom](images/ultimate-playlist.png)

<sub>The local web UI, running on this PC.</sub>

- Stack: Python, FastAPI, yt-dlp, mutagen, a plain HTML/JS web UI
- Spotify links: track lists come from Spotify and the audio is matched on YouTube Music; optional Spotify sign-in (OAuth with PKCE) for your own playlists
- Windows download that needs nothing installed (PyInstaller, bundled ffmpeg), offline test suite and CI on Windows and Ubuntu

</details>

<details>
<summary><b>SoundUnlocker</b> — native Windows system-wide 600% audio booster with anti-clip limiter, 3-band EQ and per-app mixer</summary>
<br>

A lightweight native 64-bit Windows C++20 app that boosts system-wide audio up to 600% (+15.6 dB) with a custom 64-bit VST2 lookahead brickwall limiter (`SoundUnlockerDSP.dll`) so loud transients stay clean instead of crackling. [Serhikko/sound-unlocker](https://github.com/Serhikko/sound-unlocker) · [Releases](https://github.com/Serhikko/sound-unlocker/releases/latest)

| Boost & Live Stereo Meter | 3-Band EQ & Per-App Mixer | Engine Setup & Safety |
| :---: | :---: | :---: |
| ![Boost Tab](images/sound-unlocker-boost.png) | ![EQ and Mixer Tab](images/sound-unlocker-eq.png) | ![Engine and Setup Tab](images/sound-unlocker-setup.png) |

- Stack: C++20, Direct2D/DirectWrite, WASAPI, custom VST 2.4 C ABI plugin (`SoundUnlockerDSP.dll`), zero third-party runtime DLLs
- Engines: Equalizer APO mode (~0 ms latency via `audiodg.exe`) and Virtual Cable real-time WASAPI router
- Features: 3.5 ms lookahead Safe Limiter, Soft Clip, 3-band musical EQ with 6 presets, per-app volume mixer, live stereo VU meter, system tray and global hotkeys
- Security & releases: offline-only, least-privilege single-user Equalizer APO setup, CI-built portable zip with `SHA256SUMS.txt` and build provenance attestations

</details>

## Currently

- BSc (Hons) Cyber Security at Bath Spa University, year 2. A grades in CodeLab, Web Dev I and Digital Forensics.
- Open to placement, part-time, and freelance roles: serhikko.dev@proton.me
