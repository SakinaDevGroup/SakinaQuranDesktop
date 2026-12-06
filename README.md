<p align="center">
  <img src="resources/icon.png" width="112" alt="Sakina Quran" />
</p>

<h1 align="center">Sakina Quran — Desktop</h1>

<p align="center">
  <b>The Quran on Windows and macOS.</b> The Madani Mushaf page by page, 80+ reciters with word-by-word highlighting, translations, tafsir and word-by-word meanings,
  <b>Sahih al-Bukhari</b>, a <b>Tajweed</b> guide, and <b>Hifz</b> with two recitation AIs — <b>Tilawa AI</b> and <b>Tarteel AI</b> — that listen to you, follow you in the Mushaf
  and show every mistake, down to the pronunciation of a single letter. Private, and it works offline.
</p>

<p align="center">
  <a href="https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/SakinaDevGroup/SakinaQuranDesktop?label=version&color=5f6b3a" /></a>
  <img alt="Windows 10/11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white" />
  <img alt="macOS 12+" src="https://img.shields.io/badge/macOS-12%2B%20·%20Apple%20Silicon%20%26%20Intel-111111?logo=apple&logoColor=white" />
  <a href="https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/SakinaDevGroup/SakinaQuranDesktop/total?color=a5874a" /></a>
</p>

<p align="center">
  <a href="https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases/latest"><b>⬇ Download for Windows</b></a> — <code>Sakina-Quran-Setup-1.3.0.exe</code>
  <br />
  <a href="https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases/latest"><b>⬇ Download for macOS</b></a> — <code>Sakina-Quran-1.3.0-arm64.dmg</code> (Apple Silicon) · <code>Sakina-Quran-1.3.0-x64.dmg</code> (Intel)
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
  <img src="docs/screenshots/03-mushaf-light.jpg" width="49%" alt="The Mushaf: Surah Al-Mulk, two-page spread" />
  <img src="docs/screenshots/04-mushaf-dark.jpg" width="49%" alt="The Mushaf with dark pages" />
</p>

## What's new in 1.3.0

- **Three ways to test yourself.** The *Test yourself* card on the Hifz page has three buttons — **Questions**, **Recite with Tarteel AI** and **Recite with Tilawa AI** — and the check page shows the same three modes side by side. A recitation button switches the app's AI to it, so the check listens with exactly the AI you chose; in Hifz the microphone no longer changes the AI halfway.
- **Hifz checks hear your pronunciation.** *Recite with Tilawa AI* now checks every word you say from memory *and how you say it*: a wrong letter or harakah gets a red wavy underline, and the words to look at are listed under the passage with your own voice. Each pronunciation mistake takes a little off the score.
- **Your progress, on the Hifz page.** Under *Test yourself*, a new card compares each check with the previous one of the same juz or surah — better or lower, by how much — today against your last day of checks, and every portion with its line of scores, its best and a *Check again* button.
- **Three separate tabs: Tilawa AI, Tarteel AI and Tests.** Each kind of check is followed on its own, and its tab appears after your first check of that kind. The Tilawa AI tab, the harder level, also follows your pronunciation mistakes: fewer or more than last time.
- **The Mushaf theme switch** (sun / moon) now sits in the Mushaf toolbar, so the pages can go light or dark in full-screen reading too.
- **A clearer review:** the mistakes bar is readable on every combination of light and dark pages and interface, and the comparison card is simpler — tap a word to hear it; the Arabic is centred.

Full history in the [changelog](CHANGELOG.md).

## Tilawa AI — every word, and how it is said

Recite from anywhere in the Mushaf: the app finds the place by your voice, turns the pages with you and tints every word you have recited. **Tilawa AI** goes further than finding missed or wrong words — it checks the pronunciation of each word, letter by letter: a dropped hamza (نْعَمْتَ for أَنْعَمْتَ), ض said as د, a wrong vowel at the end of a word. Correct readings — stopping on a word, joining ayahs, hamzat al-wasl — are not marked.

<p align="center">
  <img src="docs/screenshots/59-mushaf-tilawa-light.jpg" width="49%" alt="Tilawa AI following Surah Al-Ikhlas, with a pronunciation mistake underlined" />
  <img src="docs/screenshots/58-mushaf-tilawa-dark.jpg" width="49%" alt="The same on dark Mushaf pages" />
  <br /><sub>The word said differently turns red with a red underline; the bar at the bottom lists the words to look at.</sub>
</p>

- **The mistakes bar:** when you pause, a compact bar lists every word to look at — the count, each word with its ayah, and your own voice saying it. Reading on hides it.
- **The comparison card:** *You read* — the word as it was heard, the differing letters in red; *Correct* — the word from the Mushaf, the letters to say in green, and how it is pronounced. Tap either word to hear it. *My ayah* and *Ayah by the reciter* compare the whole ayah with a reciter of your choice; ← / → move between mistakes.
- **Hide what comes next** for memorisation — *faint* or *hidden* — with the **eye** button; the ayah numbers stay visible.
- **On this computer:** the models run locally. Your voice is kept in memory only while the app runs — never saved to disk, never sent anywhere — and is cleared when you recite again.

**Tarteel AI** is the lighter choice: it follows your recitation word by word and marks wrong or missed words (a 36 MB offline model; without it, the system recogniser is used). To switch between the two, right-click the microphone button (or choose in Settings).

<p align="center">
  <img src="docs/screenshots/57-review-card.jpg" width="70%" alt="The comparison card: what you read and the correct word" />
</p>

## Hifz — memorise with a plan, and see your progress

Choose a portion and your daily time, and every day is built for you — revision of what is due, new ayahs (listen → read → repeat → from memory), a recap that joins them, and the Hifz Challenge. Spaced repetition keeps every ayah strong; a daily reminder tells you when today's study is waiting.

**Test yourself — any day, with or without a lesson**

- **Recite with Tarteel AI or with Tilawa AI** — each has its own button: choose a juz or a surah and 3, 5, 6 or 10 passages. The app gives you an ayah (press ▶ to hear it), you carry on from memory, and the covered text opens **only for the words you really recited**. With Tilawa AI each word's pronunciation is checked too, and its mistakes lower the score.
- **Questions:** continue the ayah, the missing word, word order, next/previous ayah, find the mistake, matching — built only from real Quran text.

<p align="center">
  <img src="docs/screenshots/56-hifz-tilawa-check.jpg" width="49%" alt="A recitation check with Tilawa AI: three pronunciation mistakes, −14 points" />
  <img src="docs/screenshots/11-practice-setup.jpg" width="49%" alt="Test yourself: Questions, Tarteel AI or Tilawa AI, the portion and the number of passages" />
</p>

**Your progress** — under *Test yourself*, with a tab for each kind of check: **Tilawa AI**, **Tarteel AI** and **Tests**. Each tab shows the latest check against the one before it on the same portion (with a short word of encouragement), today against your last day of checks, and every juz or surah with its line of scores, its best, the number of checks and one-click *Check again*. The Tilawa AI tab also counts the pronunciation mistakes and shows whether they are going down. The result screen of every check says the same: *+16 · last time 70% · New best!*

<p align="center">
  <img src="docs/screenshots/54-hifz-progress-light.jpg" width="49%" alt="Your progress: the Tilawa AI tab" />
  <img src="docs/screenshots/55-hifz-progress-dark.jpg" width="49%" alt="Your progress: the Tests tab, dark theme" />
</p>

## Mushaf — calm, sharp, yours

KFGQPC V4 Madani pages drawn from vector fonts, an **illuminated surah header**, a realistic **paper page turn** in the two-page view, and smooth switching between two pages, one page and continuous scroll. Choose the **page colour** — Classic, Cream, Sun, Lime, Mint, Sky or Rose — and light or dark pages right from the toolbar. Right-click any ayah for a compact card; the **study card** with translation, tafsir and word-by-word meanings opens beside the page.

<p align="center">
  <img src="docs/screenshots/05-study-light.jpg" width="49%" alt="Study card: translation, tafsir and word by word" />
  <img src="docs/screenshots/44-mushaf-paper.jpg" width="49%" alt="Mushaf with the Mint page colour" />
</p>

## Listening — reciters, ranges and calm scenes

Reciters from Quran Foundation and mp3quran.net with ayah and word timings. *Recitation settings*: a range of ayahs (it may cross surahs), repeat each ayah and the whole set, a pause after every ayah — time to recite it yourself — and the speed. The **full-screen player** has three views: **Full**, **Ayah** (the current ayah large, sliding up as the next one rises) and **Nature** — only the scene and its sound: rain, river, ocean, wind, birds, campfire, forest and a distant storm, real recordings with HD video. Curated **Collections**, your own playlists, a sleep timer and one Download Center.

<p align="center">
  <img src="docs/screenshots/60-player-ayah.jpg" width="49%" alt="Full-screen player, Ayah view: the current ayah over a forest scene" />
  <img src="docs/screenshots/61-player-full.jpg" width="49%" alt="Full-screen player, Full view: cover, controls and the ayah list in sync" />
</p>
<p align="center">
  <img src="docs/screenshots/33-recitation-settings.jpg" width="49%" alt="Recitation settings: range, repeats, pauses, speed" />
  <img src="docs/screenshots/40-collections.jpg" width="49%" alt="Collections with the collection of the day" />
</p>

## Tajweed — the rules, in the Book's own words

The **Tajweed** page teaches the sixteen rules one at a time: each with a word that carries it, set large in its colour, what it asks of the reciter, how often it occurs in the Quran, its letters, and a short ayah from juz 30 with every rule coloured. In the ayah-by-ayah view the **Tajweed** button colours the text itself — read from the Uthmani spelling, exact and offline.

<p align="center">
  <img src="docs/screenshots/51-tajweed-rule.jpg" width="49%" alt="A tajweed rule: ikhfa" />
  <img src="docs/screenshots/52-tajweed-colours.jpg" width="49%" alt="Tajweed colours in the ayah-by-ayah view" />
</p>

## Sahih al-Bukhari — offline, searchable

- **Tajik** — *Mukhtasari Sahehi Bukhori*: 90 books, 1,592 chapters, 2,232 hadiths.
- **Russian** — the full *Sahih al-Bukhari* (translated by Abdulla Nirsha): 97 books, 3,469 chapters, 7,448 hadiths.
- **Search** every hadith by word, book, chapter or number; Tajik letters match however they are typed (ҳ/х, қ/к, ҷ/ч, ӯ/у, ӣ/и, ғ/г). **Hadith of the day**, saved hadiths, chapter contents beside the text.

<p align="center">
  <img src="docs/screenshots/36-hadith-home.jpg" width="49%" alt="Sahih al-Bukhari with the Hadith of the day" />
  <img src="docs/screenshots/37-hadith-search.jpg" width="49%" alt="Searching the hadiths" />
</p>

## Everything else

**Reading** — Tajik translation (Ayati and others), Russian, English and Farsi translations, the tafsir «Осонбаён», Tajik transliteration, word-by-word meanings in Russian and Persian, five Arabic typefaces with a live size preview.

**Everything at hand** — search everything at once (surahs, ayahs, translations, settings, commands) with `Ctrl K` / `⌘K`, a right-click card on any ayah, bookmarks, notes, reading history, prayer times, adhkar, a khatm plan and **Insights** with a 30-day chart.

**Desktop quality** — English, Russian and Tajik interface, a short **welcome** that sets language, appearance, Mushaf and listening, light and dark themes with seven accent colours, keyboard shortcuts, in-app updates, a **Contact** page and an **About** page with SAKINA's phone apps.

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
  <img src="docs/screenshots/17-tafsir-light.jpg" width="49%" alt="Translation and tafsir" />
  <img src="docs/screenshots/46-wbw-persian.jpg" width="49%" alt="Persian word-by-word meanings" />
</p>
<p align="center">
  <img src="docs/screenshots/20-search.jpg" width="49%" alt="Search everything" />
  <img src="docs/screenshots/25-surahs-light.jpg" width="49%" alt="Surahs" />
</p>
<p align="center">
  <img src="docs/screenshots/38-hadith-book.jpg" width="49%" alt="A book of hadiths" />
  <img src="docs/screenshots/53-tajweed-guide.jpg" width="49%" alt="The tajweed guide" />
</p>
<p align="center">
  <img src="docs/screenshots/29-insights-light.jpg" width="49%" alt="Insights" />
  <img src="docs/screenshots/30-downloads.jpg" width="49%" alt="Download Center" />
</p>
<p align="center">
  <img src="docs/screenshots/27-settings-light.jpg" width="49%" alt="Settings" />
  <img src="docs/screenshots/42-about.jpg" width="49%" alt="About, with SAKINA's phone apps" />
</p>

## Installation

### Windows

1. Download `Sakina-Quran-Setup-1.3.0.exe` from [Releases](https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases/latest).
2. Run it and choose the folder. If Sakina Quran is already installed, the installer says *Update → 1.3.0* and its button is **Update**: the folder, settings, bookmarks, Hifz progress and downloaded recitations are kept.
3. The installer is **not code-signed**: Windows SmartScreen may show *“Windows protected your PC”* — click **More info → Run anyway**.

**Requirements:** Windows 10/11 x64, 4 GB RAM, about 500 MB of disk space (plus the AI models, if you download them).

### macOS

1. Download the DMG from [Releases](https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases/latest): `Sakina-Quran-1.3.0-arm64.dmg` for Apple Silicon (M1–M5), `Sakina-Quran-1.3.0-x64.dmg` for Intel. Open it and drag **Sakina Quran** into **Applications**.
2. **Before the first start**, open **Terminal** (`⌘ Space` → *Terminal* → `Return`) and run:

   ```bash
   xattr -dr com.apple.quarantine "/Applications/Sakina Quran.app"
   ```

   The command asks for nothing and prints nothing — that means it worked. It removes the *downloaded from the internet* mark that macOS puts on apps without an Apple Developer ID.
3. Open **Sakina Quran** from *Applications* or *Launchpad*. For Tilawa AI and Tarteel AI, allow the microphone when macOS asks.

> [!NOTE]
> - Needed **once per installation** from a DMG (and again after installing a new DMG by hand).
> - Without Terminal: try to open the app once, then **System Settings → Privacy & Security → Open Anyway**.

**Requirements:** macOS 12 or later.

## Updates

The app checks GitHub Releases at start and every 4 hours (automatic checks can be turned off; *Check for updates* is in Settings and on the *About* page). A new version appears as a card in the sidebar with *What's new*.

- **Windows:** *Update* downloads only the changed parts of the installer (SHA-512 checked); *Restart and update* installs it in place — all data kept.
- **macOS:** *Download* opens the new DMG for your processor.

## Privacy

- No account and no telemetry. Bookmarks, notes, Hifz progress, your check history and settings stay on your computer.
- Tilawa AI and Tarteel AI listen on this computer. Your voice is kept in memory only while the app runs, for the comparison card — never saved to disk, never exported, never sent anywhere.
- The app talks to Quran Foundation (recitations, word timings, translations), to GitHub (SAKINA open datasets and updates), and — only when you ask — to the hosts of the speech models.
- The **Contact** page sends only when you press *Send*: your email, your message, the app version and basic system details.

## Sources and credits

Quran text: Tanzil Project (Uthmani, verbatim). Recitations, timings and Mushaf fonts: Quran Foundation. Mushaf layouts and fonts: King Fahd Glorious Qur’an Printing Complex (KFGQPC). Translations, tafsir, transliteration and word-by-word meanings: [SAKINA DevGroup open datasets](https://github.com/SakinaDevGroup). Sahih al-Bukhari: *Mukhtasari Sahehi Bukhori* (Tajik) and the Russian translation by Abdulla Nirsha. Tilawa AI: [Tilawa](https://tilawa.dev) by yazinsai — model tilawa-v2-full (CC BY 4.0), SDK @tilawa/core (MIT). Pronunciation reference: [quran-transcript](https://github.com/obadx/quran-transcript) by obadx (MIT). Tarteel AI offline model: [Abdou/quran-asr-small](https://huggingface.co/Abdou/quran-asr-small) (MIT).

## License

© 2026 SAKINA DevGroup. Free to use — see [LICENSE.txt](LICENSE.txt).
