<div align="center">

<img src="docs/images/banner.jpg" alt="Quran Pak 16 Lines: jump straight to any page and line" width="720">

# 📖 Quran Pak 16 Lines

**An ad-free, offline Android reader for the 16-line Quran (Taj Company mushaf).**

[![Download APK](https://img.shields.io/github/v/release/iumer/Quran-16-line?label=download%20APK)](https://github.com/iumer/Quran-16-line/releases/latest/download/Quran16Line.apk)
![Android 8+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?logo=kotlin&logoColor=white)
![Offline](https://img.shields.io/badge/offline-no%20ads-success)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

</div>

---

## About

Many people in Pakistan and India read from the **16-line Taj Company mushaf**, but most Quran apps use a different page layout. This app shows the exact Taj Company pages (559 pages), so the page and line you remember are where you expect them. No ads, no account and no internet needed.

## Features

- **Exact mushaf pages**, rendered from the Taj Company 16-line PDF with Android `PdfRenderer`
- **Right-to-left swipe** between pages, like a printed mushaf, with pinch-to-zoom
- **Tap a line to highlight it**; the app resumes from your last highlighted page and line
- **Search by page, surah or ayah**, backed by a full Taj 16-line page / surah / ayah directory
- **Bookmarks**
- **Works fully offline**

## Download

**[⬇ Download the latest APK](https://github.com/iumer/Quran-16-line/releases/latest/download/Quran16Line.apk)**

This link always points to the newest version. You can also pick a version on the [Releases](https://github.com/iumer/Quran-16-line/releases) page.

To install, open the APK on your phone and allow installs from your browser or file manager when Android asks.

## Build from source

Requirements: JDK 17+, Android SDK (compile SDK 34).

```bash
git clone https://github.com/iumer/Quran-16-line.git
cd Quran-16-line
echo "sdk.dir=$ANDROID_HOME" > local.properties

./gradlew test              # unit tests
./gradlew assembleDebug     # app/build/outputs/apk/debug/app-debug.apk
./gradlew assembleRelease   # release build (unsigned unless a keystore is configured)
```

## Project structure

```
Quran-16-line/
├── app/src/main/
│   ├── java/com/quran16line/app/
│   │   ├── data/           # PDF mushaf source, Quran page/surah/ayah repository, preferences
│   │   ├── ui/             # Compose screens: home, reader, search, bookmarks, theme
│   │   └── viewmodel/
│   └── assets/             # Bundled mushaf PDF and page index (quran_pages.json)
├── app/src/test/           # Unit tests: search navigation, line highlight, reading resume
├── docs/                   # V1 plan, surah → page index, images
├── prototypes/reader.html  # Early HTML prototype of the reader
├── scripts/                # Rebuilds the Taj page/surah/ayah directory
├── tools/                  # Source data for the Taj 16-line layout
└── source-pdf/             # The original Taj Company 16-line PDF
```

## Source

The mushaf pages come from the Taj Company 16-line Quran PDF (originally shared via momeen.blogspot.com / quranpdf.blogspot.in).

## License

The app's source code is under the [MIT License](LICENSE) © 2026 iUmer Farooq. The mushaf PDF belongs to its original publisher and is not covered by this license.

---

<div align="center">Built by <a href="https://github.com/iumer">iUmer Farooq</a></div>
