<p align="center">
  <img src="resources/icon.png" width="112" alt="Sakina Quran" />
</p>

<h1 align="center">Sakina Quran — Desktop</h1>

<p align="center">
  The Quran on <b>Windows</b> and <b>macOS</b> — the Madani Mushaf page by page, reciters from Quran Foundation with word-by-word highlighting,
  Tajik translation and tafsir, and <b>Hifz</b> with <b>Tartil AI</b>, which listens to your recitation and follows it in the Mushaf.
  Works offline.
</p>

<p align="center">
  <a href="https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/SakinaDevGroup/SakinaQuranDesktop?label=version&color=5f6b3a" /></a>
  <img alt="Windows 10/11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white" />
  <img alt="macOS 12+" src="https://img.shields.io/badge/macOS-12%2B%20·%20Apple%20Silicon%20%26%20Intel-111111?logo=apple&logoColor=white" />
  <a href="https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/SakinaDevGroup/SakinaQuranDesktop/total?color=a5874a" /></a>
</p>

<p align="center">
  <a href="https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases/latest"><b>⬇ Download for Windows</b></a> — <code>Sakina-Quran-Setup-&lt;version&gt;.exe</code>
  <br />
  <a href="https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases/latest"><b>⬇ Download for macOS</b></a> — <code>Sakina-Quran-&lt;version&gt;-arm64.dmg</code> (Apple Silicon) · <code>-x64.dmg</code> (Intel)
  <br /><br />
  <a href="README.tg.md">Тоҷикӣ</a> &nbsp;·&nbsp; <a href="README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="CHANGELOG.md">What's new</a>
</p>

> [!IMPORTANT]
> **macOS: run one command before the first start.** After dragging the app into *Applications*, open **Terminal** and run:
>
> ```bash
> xattr -dr com.apple.quarantine "/Applications/Sakina Quran.app"
> ```
>
> Without it macOS refuses to open the app (*“cannot be opened”* or *“is damaged”*), because it is not signed with an Apple Developer ID. Once per installation is enough — [details](#macos).

<p align="center">
  <img src="docs/screenshots/03-mushaf-light.jpg" width="49%" alt="Mushaf, two-page spread, light" />
  <img src="docs/screenshots/04-mushaf-dark.jpg" width="49%" alt="Mushaf, dark theme" />
</p>

## Tartil AI — your recitation, followed in the Mushaf

Recite from anywhere: Tartil AI finds the place by your voice, turns the pages with you and tints every word you have recited. The **eye** button hides what comes next — *faint* or *hidden* — for memorisation, while the ayah numbers stay visible. It stays in the surah you are reading, and only moves elsewhere once it is sure you really went there.

<p align="center">
  <img src="docs/screenshots/07-tartil-follow.jpg" width="49%" alt="Tartil AI following a recitation of Al-Mulk" />
  <img src="docs/screenshots/09-tartil-hidden.jpg" width="49%" alt="Tartil AI with the rest of the page hidden" />
  <br /><sub>Tartil AI following Surah Al-Mulk (left); the same with what comes next hidden for Hifz (right).</sub>
</p>

- **On this computer, offline:** a 36 MB Quran speech model (Conformer-CTC, MIT) runs natively — about 30 ms for 6 seconds of audio. Without the model, the system recogniser is used.
- **A gentle slip hint:** when the words stop matching the text, the eye button turns faintly red.

## Hifz — memorise with a plan

Based on the **Sakina Hifz** app: choose a portion and your daily time, and every day is built for you — revision of what is due, new ayahs (listen → read → repeat → from memory), a recap that joins them, and the Hifz Challenge. Spaced repetition keeps every ayah strong; a daily reminder tells you when today's study is waiting.

<p align="center">
  <img src="docs/screenshots/13-hifz-light.jpg" width="49%" alt="Hifz dashboard" />
  <img src="docs/screenshots/15-hifz-session.jpg" width="49%" alt="A study session: repeat the ayah" />
</p>

**Test yourself — any day, with or without a lesson**

- **Recite with Tartil AI:** the app gives you an ayah (press ▶ to hear it), you carry on from memory, and the covered text appears word by word as you recite. 3, 5, 6 or 10 passages, each graded.
- **Questions:** continue the ayah, the missing word, word order, next/previous ayah, find the mistake, matching — built only from real Quran text.

<p align="center">
  <img src="docs/screenshots/10-exam-recite.jpg" width="49%" alt="Recitation check with Tartil AI" />
  <img src="docs/screenshots/12-practice-questions.jpg" width="49%" alt="Hifz questions" />
</p>

## Features

**Mushaf** — KFGQPC V4 Madani pages as sharp vector fonts (Uthmani, colour Tajweed, Madani 1405, IndoPak), downloaded once on first opening with visible progress, two-page spread, single page or continuous scroll, a *text only* mode without the page background, smooth page turns, its own light/dark theme independent of the interface, word-by-word highlighting during recitation, and a study card with translation, tafsir and word-by-word meanings.

**Listening** — *Recitation settings*: choose a range of ayahs (it may cross surahs), repeat each ayah and the whole set (1–5 times or without end), a pause after every ayah (seconds, or as long as the ayah — time to recite it yourself) and the speed. Reciters from Quran Foundation, ayah and word timings, repeat (off / all / one ayah), ranges, a sleep timer, a compact player that opens on hover, a quick reciter switch right in the player (the recitation continues from the same ayah), an expanded player that follows the recitation, ambient sounds, Smart Cache, and one Download Center that shows what is on the computer, what is downloading and where it comes from.

**Reading** — Tajik translation (Ayati and others), Russian, English and Farsi translations, the tafsir «Осонбаён», Tajik transliteration, five Arabic typefaces (KFGQPC Hafs, Amiri, Scheherazade, Noto Naskh, IndoPak) with a live size preview.

**Everything at hand** — search everything at once (surahs, ayahs, translations, settings, commands) with `Ctrl K` / `⌘K`, a right-click card on any ayah (play, from here, repeat, translation, tafsir, bookmark, copy, note), bookmarks, notes, reading history and statistics.

**Desktop quality** — Tajik (default), Russian and English interface, light and dark themes with seven accent colours, keyboard shortcuts, a smooth collapsible sidebar, in-app updates.

## Screenshots

<p align="center">
  <img src="docs/screenshots/01-home-light.jpg" width="49%" alt="Home" />
  <img src="docs/screenshots/02-home-dark.jpg" width="49%" alt="Home, dark" />
</p>
<p align="center">
  <img src="docs/screenshots/05-study-light.jpg" width="49%" alt="Study card: translation, tafsir, word by word" />
  <img src="docs/screenshots/06-study-dark.jpg" width="49%" alt="Study card, dark" />
</p>
<p align="center">
  <img src="docs/screenshots/16-translation-light.jpg" width="49%" alt="Translation mode" />
  <img src="docs/screenshots/17-tafsir-light.jpg" width="49%" alt="Translation and tafsir" />
</p>
<p align="center">
  <img src="docs/screenshots/19-mushaf-plain-light.jpg" width="49%" alt="Continuous Mushaf, text only" />
  <img src="docs/screenshots/08-tartil-faint.jpg" width="49%" alt="Tartil AI, what comes next faint" />
</p>
<p align="center">
  <img src="docs/screenshots/20-search.jpg" width="49%" alt="Search everything" />
  <img src="docs/screenshots/21-quick-menu.jpg" width="49%" alt="Right-click card on an ayah" />
</p>
<p align="center">
  <img src="docs/screenshots/22-player.jpg" width="49%" alt="Expanded player" />
  <img src="docs/screenshots/11-practice-setup.jpg" width="49%" alt="Test yourself" />
</p>
<p align="center">
  <img src="docs/screenshots/14-hifz-dark.jpg" width="49%" alt="Hifz, dark" />
  <img src="docs/screenshots/18-tafsir-dark.jpg" width="49%" alt="Tafsir, dark" />
</p>
<p align="center">
  <img src="docs/screenshots/25-surahs-light.jpg" width="49%" alt="Surahs" />
  <img src="docs/screenshots/27-settings-light.jpg" width="49%" alt="Settings with the font preview" />
</p>
<p align="center">
  <img src="docs/screenshots/29-insights-light.jpg" width="49%" alt="Statistics" />
  <img src="docs/screenshots/28-settings-dark.jpg" width="49%" alt="Settings, dark" />
</p>
<p align="center">
  <img src="docs/screenshots/30-downloads.jpg" width="49%" alt="Download Center" />
  <img src="docs/screenshots/31-mushaf-download.jpg" width="49%" alt="First opening: download the Mushaf once" />
</p>
<p align="center">
  <img src="docs/screenshots/32-madani-1405.jpg" width="49%" alt="Madani 1405 Mushaf" />
  <img src="docs/screenshots/33-recitation-settings.jpg" width="49%" alt="Recitation settings: range, repeats, pauses" />
</p>
<p align="center">
  <img src="docs/screenshots/34-surahs-revelation.jpg" width="49%" alt="Surahs with the Kaaba and the Green Dome for Meccan and Medinan surahs" />
  <img src="docs/screenshots/35-surahs-grid.jpg" width="49%" alt="Surahs, grid" />
</p>

## Installation

### Windows

1. Download `Sakina-Quran-Setup-<version>.exe` from [Releases](https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases/latest).
2. Run it and choose the folder. If Sakina Quran is already installed, the installer says *Update 1.0.4 → 1.0.5* and its button is **Update**: the folder, settings, bookmarks, Hifz progress and downloaded recitations are kept.
3. The installer is **not code-signed**: Windows SmartScreen may show *“Windows protected your PC”* — click **More info → Run anyway**.

**Requirements:** Windows 10/11 x64, 4 GB RAM, about 500 MB of disk space.

### macOS

1. Download the DMG from [Releases](https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases/latest): `Sakina-Quran-<version>-arm64.dmg` for Apple Silicon (M1–M5), `Sakina-Quran-<version>-x64.dmg` for Intel. Open it and drag **Sakina Quran** into **Applications**.
2. **Before the first start**, open **Terminal** (`⌘ Space` → *Terminal* → `Return`) and run:

   ```bash
   xattr -dr com.apple.quarantine "/Applications/Sakina Quran.app"
   ```

   The command asks for nothing and prints nothing — that means it worked. It removes the *downloaded from the internet* (quarantine) mark that macOS puts on apps without an Apple Developer ID.
3. Open **Sakina Quran** from *Applications* or *Launchpad*. For Tartil AI, allow the microphone (and speech recognition) when macOS asks.

> [!NOTE]
> - Needed **once per installation** from a DMG (and again after installing a new DMG by hand).
> - Without Terminal: try to open the app once, then **System Settings → Privacy & Security → Open Anyway**.
> - The offline Tartil AI model runs natively on Apple Silicon; on Intel Macs Tartil AI uses the system recogniser.

**Requirements:** macOS 12 or later.

## Updates

The app checks GitHub Releases at start and every 4 hours (can be turned off in *Settings → About*). A new version appears as a card in the sidebar with *What's new*.

- **Windows:** *Update* downloads the installer inside the app (SHA-512 checked); *Restart and update* installs it in place and opens the new version — no questions, all data kept.
- **macOS:** *Download* opens the new DMG for your processor (Apple Silicon or Intel).

## Privacy

- No account and no telemetry. Your bookmarks, notes, Hifz progress and settings stay on your computer.
- Tartil AI with the offline model listens on this computer only; the audio is not stored.
- The app talks to Quran Foundation (recitations, word timings, translations), to GitHub (SAKINA open datasets and updates), and — only when you ask — to Hugging Face for the offline speech model.

## Sources and credits

Quran text: Tanzil Project (Uthmani, verbatim). Recitations, timings and Mushaf fonts: Quran Foundation. Mushaf layouts and fonts: King Fahd Glorious Qur’an Printing Complex (KFGQPC). Translations, tafsir and transliteration: [SAKINA DevGroup open datasets](https://github.com/SakinaDevGroup). Offline speech model: [Abdou/quran-asr-small](https://huggingface.co/Abdou/quran-asr-small) (MIT).

## License

© 2026 SAKINA DevGroup. Free to use — see [LICENSE.txt](LICENSE.txt).
