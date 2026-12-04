<p align="center">
  <img src="resources/icon.png" width="112" alt="Sakina Quran" />
</p>

<h1 align="center">Sakina Quran — Desktop</h1>

<p align="center">
  The Quran on <b>Windows</b> and <b>macOS</b> — the Madani Mushaf page by page, 80+ reciters (Quran Foundation, mp3quran.net) with word-by-word and ayah-by-ayah highlighting,
  translations, tafsir and word-by-word meanings, <b>Sahih al-Bukhari</b>, a <b>Tajweed</b> guide with coloured text, and <b>Hifz</b> with <b>Tarteel AI</b> and <b>Tilawa AI</b>, which listen to your recitation, follow it in the Mushaf and point out mistakes.
  Works offline.
</p>

<p align="center">
  <a href="https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/SakinaDevGroup/SakinaQuranDesktop?label=version&color=5f6b3a" /></a>
  <img alt="Windows 10/11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white" />
  <img alt="macOS 12+" src="https://img.shields.io/badge/macOS-12%2B%20·%20Apple%20Silicon%20%26%20Intel-111111?logo=apple&logoColor=white" />
  <a href="https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/SakinaDevGroup/SakinaQuranDesktop/total?color=a5874a" /></a>
</p>

<p align="center">
  <a href="https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases/latest"><b>⬇ Download for Windows</b></a> — <code>Sakina-Quran-Setup-1.2.4.exe</code>
  <br />
  <a href="https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases/latest"><b>⬇ Download for macOS</b></a> — <code>Sakina-Quran-1.2.4-arm64.dmg</code> (Apple Silicon) · <code>Sakina-Quran-1.2.4-x64.dmg</code> (Intel)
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
  <img src="docs/screenshots/03-mushaf-light.jpg" width="49%" alt="Mushaf, two-page spread with the illuminated surah header" />
  <img src="docs/screenshots/04-mushaf-dark.jpg" width="49%" alt="Mushaf, dark theme" />
</p>

## What's new in 1.1.1

- **Permissions where they are needed:** when Tarteel AI cannot use the microphone, a card opens with **Allow** — on Windows it switches the microphone on for you, on macOS the system's own dialog appears again (no trip to Settings). The same card helps with speech recognition and with the internet before a download, and the action continues by itself once access is there.
- **Settings → Permissions:** microphone, speech recognition, internet and notifications in one place.
- **Dropdowns** drawn in the app's own theme (readable in the dark theme on Windows), and a smoother study card in the ayah-by-ayah view.

## What's new in 1.1.0

- **Tajweed** — a new page: every rule on its own page, with a word that carries it, what it asks, how often it occurs in the Quran, its letters and a short ayah from juz 30. A compact bar jumps to any rule.
- **Tajweed colours** in the ayah-by-ayah view: one button colours the Arabic text by its rules, read from the Uthmani spelling, fully offline.
- **Surah opening** with the surah's name, meaning, revelation, length and the basmala; a new **ambient sounds** card; smoother Bukhari tabs, a centred Mushaf toolbar.
- **More reliable:** a crashed page reopens by itself (no more white window), and a page that fails to open shows a *Reload* card.

Full list in the [changelog](CHANGELOG.md).

## Tajweed — the rules, in the Book's own words

A new **Tajweed** page (after *Sahih al-Bukhari*) teaches the sixteen rules one at a time, in the order a halaqa uses: the nasal rules, qalqala, the madds, heavy and silent letters. Each rule shows a word that carries it, set large in its colour, what it asks of the reciter, how many times it occurs in the Quran, its letters, and a short ayah from juz 30 with every rule coloured — with *Open in the Quran*. In the ayah-by-ayah view the **Tajweed** button colours the text itself; point at a coloured letter to see its rule. The rules are read from the Uthmani spelling, so they are exact and work offline (they show where the rules are; they do not judge your recitation).

<p align="center">
  <img src="docs/screenshots/51-tajweed-rule.jpg" width="49%" alt="A tajweed rule: ikhfa, with its letters and an example ayah" />
  <img src="docs/screenshots/52-tajweed-colours.jpg" width="49%" alt="Tajweed colours in the ayah-by-ayah view" />
</p>
<p align="center">
  <img src="docs/screenshots/53-tajweed-guide.jpg" width="49%" alt="The tajweed guide: all sixteen rules" />
</p>

## Mushaf — calm, sharp, yours

KFGQPC V4 Madani pages drawn from vector fonts, an **illuminated surah header**, a realistic **paper page turn** in the two-page view, and smooth switching between two pages, one page and continuous scroll. Choose the **page colour** — Classic, Cream, Sun, Lime, Mint, Sky or Rose. Right-click any ayah for a compact card; the **study card** with translation, tafsir and word-by-word meanings opens beside the page as clear glass that follows the app's theme.

<p align="center">
  <img src="docs/screenshots/05-study-light.jpg" width="49%" alt="Study card: translation, tafsir and word by word" />
  <img src="docs/screenshots/44-mushaf-paper.jpg" width="49%" alt="Mushaf with the Mint page colour" />
  <br /><sub>The study card beside the page (left); the Mint page colour (right).</sub>
</p>

## Tarteel AI — your recitation, followed in the Mushaf

Recite from anywhere: Tarteel AI finds the place by your voice, turns the pages with you and tints every word you have recited. The **eye** button hides what comes next — *faint* or *hidden* — for memorisation, while the ayah numbers stay visible. It stays in the surah you are reading, and only moves elsewhere once it is sure you really went there. The page does not move when Tarteel starts or stops; the audio bar simply glides away.

<p align="center">
  <img src="docs/screenshots/07-tartil-follow.jpg" width="49%" alt="Tarteel AI following a recitation of Al-Mulk" />
  <img src="docs/screenshots/09-tartil-hidden.jpg" width="49%" alt="Tarteel AI with the rest of the page hidden" />
  <br /><sub>Tarteel AI following Surah Al-Mulk (left); the same with what comes next hidden for Hifz (right).</sub>
</p>

- **On this computer, offline:** a 36 MB Quran speech model (Conformer-CTC, MIT) runs natively — about 30 ms for 6 seconds of audio. Without the model, the system recogniser is used.
- **A gentle slip hint:** when the words stop matching the text, the eye button turns faintly red.

## Hifz — memorise with a plan

Based on the **Sakina Hifz** app: choose a portion and your daily time, and every day is built for you — revision of what is due, new ayahs (listen → read → repeat → from memory), a recap that joins them, and the Hifz Challenge. Spaced repetition keeps every ayah strong; a daily reminder tells you when today's study is waiting.

**Test yourself — any day, with or without a lesson**

- **Recite with Tarteel AI:** choose a juz or surahs and 3, 5, 6 or 10 passages. The app gives you an ayah (press ▶ to hear it), you carry on from memory, and the covered text opens **only for the words you really recited**. Each passage is graded after you finish.
- **Questions:** continue the ayah, the missing word, word order, next/previous ayah, find the mistake, matching — built only from real Quran text.

<p align="center">
  <img src="docs/screenshots/11-practice-setup.jpg" width="49%" alt="Test yourself: choose the mode, the portion and the number of passages" />
  <img src="docs/screenshots/12-practice-questions.jpg" width="49%" alt="Hifz questions" />
</p>
<p align="center">
  <img src="docs/screenshots/13-hifz-light.jpg" width="49%" alt="Hifz dashboard" />
  <img src="docs/screenshots/10-exam-recite.jpg" width="49%" alt="Recitation check with Tarteel AI" />
</p>

## Sahih al-Bukhari — offline, searchable

- **Tajik** — *Mukhtasari Sahehi Bukhori*: 90 books, 1,592 chapters, 2,232 hadiths.
- **Russian** — the full *Sahih al-Bukhari* (translated by Abdulla Nirsha): 97 books, 3,469 chapters, 7,448 hadiths.
- **Search** every hadith by word, book, chapter or number. Tajik letters match however they are typed (ҳ/х, қ/к, ҷ/ч, ӯ/у, ӣ/и, ғ/г), and the words found are highlighted. A result opens the book right at that hadith with a soft highlight.
- **Hadith of the day**, saved hadiths, chapter contents beside the text, copy with source. On these pages the audio bar stays tucked at the bottom edge and slides up when you point at it.

<p align="center">
  <img src="docs/screenshots/36-hadith-home.jpg" width="49%" alt="Sahih al-Bukhari with the Hadith of the day" />
  <img src="docs/screenshots/37-hadith-search.jpg" width="49%" alt="Searching the hadiths" />
</p>
<p align="center">
  <img src="docs/screenshots/38-hadith-book.jpg" width="49%" alt="A book of hadiths opened at a search result" />
  <img src="docs/screenshots/50-hadith-en-ru.jpg" width="49%" alt="The full Russian Sahih al-Bukhari, English interface" />
</p>

## Word by word — Russian or Persian

The *Word by word* card on *Translation & Tafsir* lets you choose **Русский** or **فارسی**. The study card in the Mushaf shows the meanings in that language and downloads it on first use.

<p align="center">
  <img src="docs/screenshots/46-wbw-persian.jpg" width="49%" alt="Persian word-by-word meanings in the study card" />
  <img src="docs/screenshots/47-wbw-card.jpg" width="49%" alt="Choosing the word-by-word language" />
</p>

## Features

**Mushaf** — KFGQPC V4 Madani pages as sharp vector fonts (Uthmani, colour Tajweed, Madani 1405, IndoPak), downloaded once on first opening with visible progress, two-page spread, single page or continuous scroll, a *text only* mode, seven page colours, smooth page turns, its own light/dark theme independent of the interface, word-by-word highlighting during recitation, and focus mode.

**Listening** — *Recitation settings*: choose a range of ayahs (it may cross surahs), repeat each ayah and the whole set (1–5 times or without end), a pause after every ayah (seconds, or as long as the ayah — time to recite it yourself) and the speed. Reciters from Quran Foundation, ayah and word timings, repeat, a sleep timer, a compact player that opens on hover, curated **Collections** and your own playlists, real nature sounds with living video scenes in the full-screen player, Smart Cache, and one Download Center.

**Reading** — tajweed colours and a tajweed guide, Tajik translation (Ayati and others), Russian, English and Farsi translations, the tafsir «Осонбаён», Tajik transliteration, word-by-word meanings in Russian and Persian, five Arabic typefaces (KFGQPC Hafs, Amiri, Scheherazade, Noto Naskh, IndoPak) with a live size preview, and **Sahih al-Bukhari** in Tajik and Russian.

**Everything at hand** — search everything at once (surahs, ayahs, translations, settings, commands) with `Ctrl K` / `⌘K`, a right-click card on any ayah (play, from here, repeat, translation, tafsir, bookmark, copy, note), bookmarks, notes, reading history and **Insights** with a 30-day chart.

**Desktop quality** — English (default on a new install), Russian and Tajik interface, a short **welcome** that sets language, appearance, Mushaf and listening, light and dark themes with seven accent colours that change without a flash, Settings in tabs, keyboard shortcuts, a smooth collapsible sidebar, in-app updates, a **Contact** page and an **About** page with SAKINA's phone apps.

## Screenshots

<p align="center">
  <img src="docs/screenshots/01-home-light.jpg" width="49%" alt="Home" />
  <img src="docs/screenshots/02-home-dark.jpg" width="49%" alt="Home, dark" />
</p>
<p align="center">
  <img src="docs/screenshots/48-welcome-language.jpg" width="49%" alt="Welcome: choose your language" />
  <img src="docs/screenshots/49-welcome-appearance.jpg" width="49%" alt="Welcome: choose an appearance" />
</p>
<p align="center">
  <img src="docs/screenshots/21-quick-menu.jpg" width="49%" alt="Right-click card on an ayah" />
  <img src="docs/screenshots/06-study-dark.jpg" width="49%" alt="Study card, dark" />
</p>
<p align="center">
  <img src="docs/screenshots/16-translation-light.jpg" width="49%" alt="Translation mode" />
  <img src="docs/screenshots/19-mushaf-plain-light.jpg" width="49%" alt="Continuous Mushaf" />
</p>
<p align="center">
  <img src="docs/screenshots/20-search.jpg" width="49%" alt="Search everything" />
  <img src="docs/screenshots/33-recitation-settings.jpg" width="49%" alt="Recitation settings: range, repeats, pauses, speed" />
</p>
<p align="center">
  <img src="docs/screenshots/40-collections.jpg" width="49%" alt="Collections with the collection of the day" />
  <img src="docs/screenshots/45-collections-dark.jpg" width="49%" alt="Collections, dark" />
</p>
<p align="center">
  <img src="docs/screenshots/17-tafsir-light.jpg" width="49%" alt="Translation and tafsir" />
  <img src="docs/screenshots/18-tafsir-dark.jpg" width="49%" alt="Translation and tafsir, dark" />
</p>
<p align="center">
  <img src="docs/screenshots/25-surahs-light.jpg" width="49%" alt="Surahs" />
  <img src="docs/screenshots/35-surahs-grid.jpg" width="49%" alt="Surahs, grid" />
</p>
<p align="center">
  <img src="docs/screenshots/14-hifz-dark.jpg" width="49%" alt="Hifz, dark" />
  <img src="docs/screenshots/39-hadith-dark.jpg" width="49%" alt="Sahih al-Bukhari, dark" />
</p>
<p align="center">
  <img src="docs/screenshots/29-insights-light.jpg" width="49%" alt="Insights" />
  <img src="docs/screenshots/30-downloads.jpg" width="49%" alt="Download Center" />
</p>
<p align="center">
  <img src="docs/screenshots/27-settings-light.jpg" width="49%" alt="Settings in tabs: Mushaf and page colours" />
  <img src="docs/screenshots/28-settings-dark.jpg" width="49%" alt="Settings, dark" />
</p>
<p align="center">
  <img src="docs/screenshots/41-contact.jpg" width="49%" alt="Contact" />
  <img src="docs/screenshots/42-about.jpg" width="49%" alt="About, with SAKINA's phone apps and QR codes" />
</p>

## Installation

### Windows

1. Download `Sakina-Quran-Setup-1.2.4.exe` from [Releases](https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases/latest).
2. Run it and choose the folder. If Sakina Quran is already installed, the installer says *Update → 1.2.4* and its button is **Update**: the folder, settings, bookmarks, Hifz progress and downloaded recitations are kept.
3. The installer is **not code-signed**: Windows SmartScreen may show *“Windows protected your PC”* — click **More info → Run anyway**.

**Requirements:** Windows 10/11 x64, 4 GB RAM, about 500 MB of disk space.

### macOS

1. Download the DMG from [Releases](https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases/latest): `Sakina-Quran-1.2.4-arm64.dmg` for Apple Silicon (M1–M5), `Sakina-Quran-1.2.4-x64.dmg` for Intel. Open it and drag **Sakina Quran** into **Applications**.
2. **Before the first start**, open **Terminal** (`⌘ Space` → *Terminal* → `Return`) and run:

   ```bash
   xattr -dr com.apple.quarantine "/Applications/Sakina Quran.app"
   ```

   The command asks for nothing and prints nothing — that means it worked. It removes the *downloaded from the internet* (quarantine) mark that macOS puts on apps without an Apple Developer ID.
3. Open **Sakina Quran** from *Applications* or *Launchpad*. For Tarteel AI, allow the microphone (and speech recognition) when macOS asks.

> [!NOTE]
> - Needed **once per installation** from a DMG (and again after installing a new DMG by hand).
> - Without Terminal: try to open the app once, then **System Settings → Privacy & Security → Open Anyway**.
> - The offline Tarteel AI model runs natively on Apple Silicon; on Intel Macs Tarteel AI uses the system recogniser.

**Requirements:** macOS 12 or later.

## Updates

The app checks GitHub Releases at start and every 4 hours (automatic checks can be turned off; *Check for updates* is at the end of every Settings tab and on the *About* page). A new version appears as a card in the sidebar with *What's new*.

- **Windows:** *Update* downloads the installer inside the app (SHA-512 checked); *Restart and update* installs it in place and opens the new version — no questions, all data kept.
- **macOS:** *Download* opens the new DMG for your processor (Apple Silicon or Intel).

## Privacy

- No account and no telemetry. Your bookmarks, notes, Hifz progress and settings stay on your computer.
- Tarteel AI with the offline model listens on this computer only; the audio is not stored.
- Sahih al-Bukhari is part of the app and works fully offline.
- The app talks to Quran Foundation (recitations, word timings, translations), to GitHub (SAKINA open datasets and updates), and — only when you ask — to Hugging Face for the offline speech model.
- The **Contact** page sends only when you press *Send*: your email, your message, the app version and basic system details (operating system, computer model, processor, memory) — so we can reply and reproduce a problem. Nothing else.

## Sources and credits

Quran text: Tanzil Project (Uthmani, verbatim). Recitations, timings and Mushaf fonts: Quran Foundation. Mushaf layouts and fonts: King Fahd Glorious Qur’an Printing Complex (KFGQPC). Translations, tafsir, transliteration and word-by-word meanings: [SAKINA DevGroup open datasets](https://github.com/SakinaDevGroup). Sahih al-Bukhari: *Mukhtasari Sahehi Bukhori* (Tajik) and the Russian translation by Abdulla Nirsha. Offline speech model: [Abdou/quran-asr-small](https://huggingface.co/Abdou/quran-asr-small) (MIT).

## License

© 2026 SAKINA DevGroup. Free to use — see [LICENSE.txt](LICENSE.txt).
