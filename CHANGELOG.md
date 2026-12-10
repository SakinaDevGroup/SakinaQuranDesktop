# Changelog

## 1.3.6 — 2026-12-10

- **IndoPak Mushaf offline:** the 15-line IndoPak Mushaf (610 pages) ships with the app, set in DigitalKhatt IndoPak (text, page layout and font). It opens at once, with no download and no internet.
- **Persian in its own typeface (Parastoo):** the Persian translation everywhere it appears (surah page, ayah panel, Translation & tafsir, player, Tajweed page, saved ayah images), the Persian word-by-word meanings and Persian titles («فارسی», «ترجمه فارسی»), right to left. The Quran text and other Arabic keep their own fonts.
- **Translation & tafsir page:** a Persian translation and a left-to-right one are shown one under the other instead of side by side.

## 1.3.4 — 2026-12-09

- **KFGQPC Uthmanic Hafs shows every sign correctly:** with this Quran font some signs were drawn as a dotted circle ◌ — over the silent alif in «ءَامَنُوا۟» (almost 4,000 places) — and the sukun looked like that sign. While this font is selected, four Quranic signs are now shown with the code points the King Fahd Complex font expects (checked word by word against the official KFGQPC Hafs text). The Quran text itself is unchanged: search, Hifz and copying use the original text.
- **No circles in azkar and duas:** the Arabic comma «،», «؟» and «؛», which this font lacks, are taken from Amiri Quran.
- **Persian text in Amiri:** the «فارسی» label and the Persian word-by-word meanings no longer show circles.

## 1.3.3 — 2026-12-08

- **Downloaded data updates itself:** every time the app starts (and twice a day while it runs) it checks each downloaded translation, tafsir, word-by-word set and Mushaf against the newest release on GitHub — or on the Hugging Face mirror when GitHub cannot be reached — and installs a newer copy at once (checked against its published SHA-256). If nothing is new, nothing is downloaded.
- **Fixed: a download that kept starting over:** a set could be fetched by two downloads at once into the same file, so the progress bar reached the end and jumped back again and again. The app now keeps one download per file and repairs a queue left in that state.
- **Fixed: Download did nothing after Delete:** deleting a set while it was still downloading left a stuck download behind. Deleting now also stops and clears its download.
- **Translation & tafsir page:** update buttons next to every downloaded translation, the tafsir and the word-by-word set; the choices and the preview are two panels that scroll separately.

## 1.3.2 — 2026-12-08

- **Word by word in Tajik:** tap an ayah to see the Tajik meaning under every Arabic word — for all 77,429 words of the Qur'an. The set is new, made for SAKINA from the Persian word-by-word translation, written in Tajik Cyrillic with the izofa («ба номи Худованд», «роҳи касоне, ки») and checked against the Arabic original. The names of Allah are written with a capital letter («Бахшанда», «Меҳрубон», «Ҳаким»), as are the names of prophets, places and angels. It is published openly at [GitHub](https://github.com/SakinaDevGroup/quran-word-by-word-tajik) and [Hugging Face](https://huggingface.co/datasets/SakinaDevGroup/quran-word-by-word-tajik); the app downloads it when Tajik is chosen (from GitHub, or from Hugging Face if GitHub cannot be reached) and then reads it offline.
- **Word by word in English:** English meanings of every word come from Quran.com; they need the internet the first time and are kept for a week.
- **For English readers:** the Saheeh International translation and an English transliteration of the Qur'an (Russian readers get a Russian transliteration), downloaded automatically for the app's language.
- **Sahih al-Bukhari in English:** the full English translation by Dr. Muhammad Muhsin Khan (7,252 hadiths), downloaded on first use, instead of the automatic translation.
- **Update button for downloaded data:** in Downloads, every downloaded translation, tafsir, word-by-word set and Mushaf has an update button: it looks on GitHub for a newer version and installs it at once (checked against the SHA-256 that GitHub publishes).
- **Corrected data arrives by itself:** when a downloaded set is corrected on GitHub, the app fetches the new copy at start.
- **Word cards:** the Arabic word no longer touches its meaning.

## 1.3.1 — 2026-12-07

- **Azkar and duas in your language:** morning and evening azkar, duas from the Qur'an and Sunnah, ruqyah, the names of Allah and the khatm dua are shown in Russian or English when the app is in that language, always with the Arabic text and its transliteration. The hand-made translations are published at [GitHub](https://github.com/SakinaDevGroup/dua-azkar-translation-transliteration) and [Hugging Face](https://huggingface.co/datasets/SakinaDevGroup/dua-azkar-translation-transliteration); the app downloads them on first start — from GitHub, or from Hugging Face if GitHub cannot be reached — checks them and then reads them offline. Without the internet the Tajik text is shown with a note.
- **Sahih al-Bukhari follows the app's language:** the language switch is gone — Tajik shows the Tajik *Mukhtasar*, Russian the Russian collection, English the Tajik text translated automatically.
- **Tajik texts translated automatically:** surah introductions and, for English readers, the hadith are translated into the app's language. *Settings → General → Translate Tajik texts automatically* (on by default) turns it off; the *Show original* button is gone.

## 1.3.0 — 2026-12-06

- **Three ways to test yourself:** the *Test yourself* card on the Hifz page now has three buttons — **Questions**, **Recite with Tarteel AI** and **Recite with Tilawa AI**. A recitation button switches the app's recitation AI to it, so the check listens with exactly the AI you chose; the button of the current AI is highlighted.
- **Three modes on the check page:** Questions, Tarteel AI and Tilawa AI side by side. The Tilawa AI card is marked *Advanced* and says what it adds: each word's pronunciation is checked, and its mistakes lower the score. Switching between the cards switches the AI smoothly.
- **The AI is chosen with the check:** in Hifz the microphone no longer opens the AI card on right-click (in the Mushaf it still does), so a check never changes its AI halfway.

## 1.2.9 — 2026-12-06

- **Hifz checks hear your pronunciation:** *Recite with Tilawa AI* in *Test yourself* now checks every word you recite from memory and how it is said. A word with a wrong letter or harakah gets a red wavy underline; under the passage, the words to look at are listed with your own voice, and tapping one opens the comparison card. Each pronunciation mistake takes a little off the passage's score.
- **Your progress on the Hifz page:** under *Test yourself*, a new card compares each check with the previous one of the same juz or surah — better or lower, by how much, with a short word of encouragement — and today with your last day of checks. Every portion has its line of scores, its best, the number of checks and *Check again*. The result screen of a check shows the same comparison (and *New best!*).
- **Tilawa AI, Tarteel AI and Tests on separate tabs:** each kind of check is followed on its own; a tab appears after your first check of that kind, and the tabs switch smoothly. The Tilawa AI tab also follows your pronunciation mistakes — fewer or more than last time.
- **Mushaf theme in the Mushaf toolbar:** the sun / moon switch for light or dark pages now sits in the Mushaf toolbar in place of the info button, so it is at hand in full-screen reading too.
- **Clearer review:** the mistakes bar is readable on every combination of light or dark pages and interface (also in full screen); the comparison card has no separate play buttons — tap the word to hear it — and its Arabic is centred.

## 1.2.8 — 2026-12-05

- **Pages turn on time with Tilawa AI:** when you finish the last word of a page in the Mushaf, the page turns right away, as soon as you pause or by the next ayah at the latest. It no longer waits until a few words of the next page have been read.
- **A new surah starts on its first word:** going on from the end of a surah into the next one (Al-Fatiha → Al-Baqarah, say), the recitation is followed from the first word. Before, it took three or four words to catch up and marked the opening words as not read. The Basmala between surahs is no longer taken for Al-Fatiha's first ayah, and a short opening such as الٓمٓ is not marked as missed.
- **Steadier following:** a pause, or an unclear sound between ayahs, no longer moves the place back to an ayah already read.

## 1.2.7 — 2026-12-05

- **Pronunciation review with Tilawa AI:** while you recite in the Mushaf, every word said with a wrong letter or harakah is caught — a dropped hamza (نْعَمْتَ for أَنْعَمْتَ), ض said as د, a wrong vowel at the end of a word — not only wrong or missed words. Readings that are correct (stopping on a word, joining ayahs, hamzat al-wasl) are not marked.
- **Marked in the Mushaf:** the word turns red and a red underline draws in under it, along the reading direction. When you pause (or stop), a compact bar at the bottom lists the words to look at — the count, each word with its ayah, and your own voice saying it; reading on hides it.
- **Comparison card** (tap a marked word or a chip): **You read** — your own recording and the word as it was heard, the differing letters in red; **Correct** — the word from the Mushaf text, the letters to say in green, and how it is pronounced. Tap either word to hear it: your voice, or the correct word said on its own. **My ayah** and **Ayah by the reciter** compare the whole ayah; the reciter can be chosen in the card. Arrows and ← / → move between the mistakes.
- **Private by design:** your voice is kept in memory only while the app runs — never saved to disk or sent anywhere — and is cleared when you start reciting again.
- Runs fully on this computer with the Tilawa AI model you already have (nothing new to download). Credits for the phonetic reference (quran-transcript by obadx, MIT) are in Settings → About.

## 1.2.6 — 2026-12-05

- **Three views in the full-screen player:** **Full**, **Ayah** (the former Compact view: the ayah large with the player card) and **Nature** — only the scene and its sound, with the top bar stepping aside while the mouse rests. **Nature** appears in the switch only while a background sound is on; turning every sound off brings the previous view back. Switching is smooth, and the choice is remembered.
- **Ayah carousel:** in the Ayah view the finished ayah slides up, loses its colour and fades while the next one rises from below and lights up. Going back (previous ayah) plays it in reverse. The short pause between two ayahs no longer flashes the surah's first ayah (also in the Full view's list).
- **Word sync only:** the player card always shows the word-by-word follow-along (the Queue tab is gone from it).
- **New background sounds with their own scenes:** **Campfire** (a soft, even wood-fire crackle; logs burning at night), **Forest** (crickets; a slow flight over a misty mountain pine forest) and **Thunder** (a distant storm, clouds lit from within). Real CC0 recordings and HD videos; a soft limiter keeps thunder claps and crackling clean.
- **Background sounds card:** frosted glass, opens and closes smoothly, closes with a click anywhere else or Esc; every sound tile keeps one size (the volume appears inside the tile).
- **Range repeat in one compact pill:** ayahs from–to, ×1 to ×10 or ×∞, and one Repeat / Stop button.
- **Smoother details:** the sounds button and the view switch resize smoothly when their labels change.
- **Fixes:** the volume slider's knob on the player card no longer stretches into a wide bar on hover; dialogs no longer open with the close button outlined.
- **Windows updates fixed:** versions 1.2.4 and 1.2.5 could fail to update with "Cannot find module … GenericProvider". From 1.2.6 the in-app update works again (only the changed parts are downloaded).

## 1.2.5 — 2026-12-04

- **Compact view for ayah-by-ayah reciters:** a new **Compact view** button in the full-screen player turns the page into one glass player card with the current ayah shown large above it, so the nature scene stays in view. **Full view** brings the usual layout back; the choice is remembered.
- **Smooth ayah changes:** in the compact view the finished ayah drifts up and fades away while the next one rises softly into place.
- **Readable on every scene:** the ayah and its translation are shaded to suit each background (rain, river, ocean, wind, birds), and the playing word stays highlighted.
- **Volume on the player card:** the compact card (also for whole-surah reciters) now has its own volume control.
- **Windows:** the full-screen player keeps its sound button clear of the window buttons, and the window buttons stay light over a scene.

## 1.2.4 — 2026-12-04

- **Smaller Windows updates:** the in-app **Update** downloads only the changed parts of the installer (a differential download). The block map of every published installer is kept in a permanent `update-files` release, so this keeps working after old version releases are removed. If it isn't possible, the full installer is downloaded as before.

## 1.2.3 — 2026-12-04

- **Nature scenes in the full-screen player:** with a background sound on, a matching high-quality video plays behind the player: rain on a window, the sea, a forest waterfall, wind in the grass, a misty forest. It loops without a cut, dissolves between scenes, and fades away when the sounds stop; with no sound on, the player is unchanged. The videos ship with the app (offline).
- **Real nature recordings** replace the synthesised background sounds, with evened-out loudness and seamless loops.
- **Sounds button in the player** opens the sound panel and shows the playing sound; with several on, the scene follows the newest.
- **Glass artwork over the scene:** the surah card turns to frosted glass and the player uses its dark look with soft shading, so text stays readable.
- **Full-screen player for every reciter:** the ↑ arrow also opens it for whole-surah reciters, as a calm screen with the scene (or artwork) and one compact glass player.

## 1.2.2 — 2026-12-04

- **Switch the recitation AI in one click:** right-click the AI microphone in the Mushaf or in Hifz practice to choose Tarteel AI or Tilawa AI (with each model's status and download).
- **Hifz practice with Tilawa AI:** when Tilawa AI is chosen, the recitation check listens with it and marks missed or wrong words.
- **Reciter photos are kept on this computer:** downloaded once, shown at once on every visit (offline too); a quiet weekly check replaces only photos that changed, and photos no longer used are deleted. Quran Foundation photos keep their 7-day limit.
- **Reciter page opens without a blink:** the page fades in whole, the glass card keeps one look from the first frame (it no longer flickers as the page fade ends), the portrait fades in without a placeholder first, and the background tint appears softly. All pages now open with this fade.
- **Smooth study card:** the translation / tafsir card opens and closes smoothly in all three Mushaf views. In the all-pages view it slides in from the left as the pages make room, keeping the line being read in place; in the two-page view the left page fades out before the card appears — no blurred box or clipped text.
- **Mushaf page field:** typing a number no longer jumps on every digit; Enter or the new ↵ button opens the page, Esc puts the current page back.

## 1.2.1 — 2026-12-04

- **Tilawa AI** — a second recitation AI next to Tarteel AI (Settings → Mushaf). It runs fully on this computer, follows your recitation word by word and marks mistakes in orange and red. It keeps to the place you are reading: a slip of a few words that also occur in another surah no longer moves it there, and after a misread it finds you again within a word or two.
- **Smooth continuous Mushaf:** when Tarteel AI or Tilawa AI finds you on another page, the all-pages view moves straight to your line and glides onto it with the pages already drawn — no dark flash.
- **80+ reciters** — the imams of Makkah and Madinah first, then the classic masters and the world's best-known reciters, with photos; Badr al-Turki, Maher al-Muaiqly, Nasser al-Qatami, Siratullo Raupov and many more (audio from mp3quran.net and Assabile).
- **Reciters page redesigned** — sections by rank, equal cards, search in Arabic, English and Russian.
- **The player plays ayah by ayah:** its reciter list offers only reciters timed ayah by ayah for the whole Quran, so a chosen ayah or range plays exactly that and the Mushaf highlights the ayah being recited. Reciters who recorded whole surahs are played from the Reciters page, and the full player opens only for timed reciters.
- Playing an ayah, a range or the Mushaf while a whole-surah reciter is chosen switches to the last timed reciter you chose, with a short note.
- The Tilawa AI badge fits on one line.

## 1.1.6 — 2026-12-03

- **Tarteel AI** waits on similar ayahs (the same, or one word apart) until one is clearly being read, and confirms the first place before moving the page — no more switching between surahs; the open page and moving on to a similar surah are checked the same way.
- The Arabic and translation sizes from Settings apply everywhere (azkar, duas, names of Allah, Tajweed, Hifz, search, player).
- Ayah-by-ayah view: the highlight and the scroll move as one on next / previous.
- Pages follow the reader like a real book: a 3D riffle of up to six leaves to a far spread (two-page view), a soft slide (single page), an unhurried eased scroll without dark flicker (continuous view).
- App-styled hint cards instead of system tooltips; a stepper for the Mushaf page; compact font picker and shortcuts card; readable dialogs over light pages; thin scrollbars on Windows.

## 1.1.5 — 2026-12-03

- The app, the desktop widget, the floating widget and the menu-bar card play as one: explicit play / pause on every control, so none can undo another.
- A pause pressed while a recitation loads is kept (it no longer starts by itself).
- The menu-bar card unfolds from its icon and folds back like the system's Now Playing card; its extra button is gone.

## 1.1.4 — 2026-12-03

- **Widgets in one click:** Settings → Widgets — choose Small, Medium or Large and press *Add to desktop*; the widget appears on the desktop at once on macOS and Windows (reciter, surah, controls and the ayah being recited).
- The Arabic font chosen in Settings is used everywhere: azkar, duas, names of Allah, tasbih, surah names.
- Khatm plan opens the plan's first page in the Mushaf, even during a recitation.
- The menu-bar player card shows what is playing at once; smoother names-of-Allah card.

## 1.1.3 — 2026-12-03

**Worship (new section)**
- Prayer times calculated offline for any city (Hanafi by default; Shafi‘i, Maliki, Hanbali and 12 methods in Settings), any day or month with a monthly timetable, the Hijri calendar and the blessed days ahead, and notifications.
- Azkar & duas: morning/evening azkar and 130 more collections with counters, duas from the Quran and Sunnah, ruqya, tasbih, the names of Allah and the khatm dua; reading and meaning unfold under the Arabic.
- Khatm plan: the whole Quran in the days you choose, with today's pages and catching up.

**Desktop widget** — macOS: a WidgetKit widget (small/medium/large) with the reciter, the surah, controls and the ayah being recited, following the app's theme and Quran font. Windows: a desktop player with the same design.

**Also** — a menu-bar / tray player card, background playback when the window is closed, Touch Bar controls, a keyboard-shortcuts sheet (?), smoother search fields and a scrollable Settings tab bar.

## 1.1.2 — 2026-12-02

- **Yasser Ad Dussary is the default reciter** for new installs and anyone who never picked one; he leads the reciters on the Home page and now has his portrait.
- Opening Settings or Downloads from the fullscreen Mushaf shows the page normally; going back returns to fullscreen.
- Removing a Mushaf in the Download Center shows *Removing… → Removed* instead of "Installing".
- Pages are prepared in the background after start, so switching pages no longer shows an empty frame.

## 1.1.1 — 2026-12-02

**Permissions, right where they are needed**
- When Tarteel AI cannot use the microphone, a card opens with *Allow*: on Windows it switches the microphone on (the user's own privacy switches, no administrator needed); on macOS a refused microphone is asked for again with the system's own dialog. The card notices the moment access is on and starts Tarteel AI by itself.
- The same card for speech recognition (macOS) and the internet: before a download the app checks that the server can really be reached (a firewall block too), and the download continues by itself once the connection is back.
- *Settings → Permissions*: the microphone, speech recognition, internet and notifications in one place, with their state and one-click actions.

**Also**
- Every dropdown is drawn by the app in its own theme (readable in the dark theme on Windows), opens on the current choice, with keyboard and type-ahead.
- The study card in the ayah-by-ayah view opens and closes in one motion; the Tajweed page follows the address.

## 1.1.0 — 2026-12-02

**Tajweed**
- A new *Tajweed* page after *Sahih al-Bukhari*: every rule on its own page — a word that carries it, what it asks, how often it occurs in the Quran, its letters and a short ayah from juz 30 with every rule coloured (and *Open in the Quran*). A compact bar jumps straight to any rule; ← → move between them.
- Tajweed colours in the ayah-by-ayah view: a *Tajweed* button colours the Arabic text by its rules (ghunna, idgham, ikhfa, iqlab, qalqala, the madds, heavy and silent letters). Point at a coloured letter to see its rule. Read from the Uthmani spelling, fully offline. The colour key sits folded under the surah header.

**Reading and listening**
- Each surah in the ayah-by-ayah view opens with a compact header: number, name and meaning, Meccan or Medinan, ayah count, Arabic name, and the basmala with its translation.
- A new ambient sounds card: one tile per sound, with its own level.
- Smooth switching between *Books* and *Saved* in Sahih al-Bukhari; a compact, centred Mushaf toolbar; a calmer *Contact* header; dates in the app's language.

**Reliability**
- A crashed page reopens by itself on the same page, at a lighter zoom; very large zoomed Mushaf pages stay within what weaker graphics cards can draw.
- A page that fails to open shows a *Reload* card instead of a blank window.

## 1.0.9 — 2026-12-01

**Test yourself**
- A new, calmer setup: choose *Recite with Tarteel AI* or *Questions*, then the portion (juz or surahs) and how many passages, with smooth switching between every option.
- The Tarteel AI check now reveals **only the words you actually recited**. Words you skipped stay hidden until Tarteel is sure you said them, and a passage is graded only after you finish and pause.

**Word by word in Persian**
- A new *Word by word* card on *Translation & Tafsir*: Russian or **Persian (فارسی)**. The study card in the Mushaf shows the language you chose and downloads it automatically the first time.

**Also new**
- **Collections** redesigned: a *collection of the day*, cards with artwork and play-on-hover, and your playlists below.
- **Sahih al-Bukhari**: the collection card and the *Hadith of the day* now sit side by side, more compact.
- **Recitation settings**: a compact card with evenly aligned options.
- **About** is now also in the sidebar, after *Contact*.

**Fixes**
- *Check for updates* always responds; the download counter in the sidebar is a perfect circle.

## 1.0.8 — 2026-12-01

- **A new welcome** — first start walks through four calm steps: language, appearance (with live previews), Mushaf and page colour, and offline listening. Every choice applies at once.
- **English by default** on a new install; Tajik and Russian are one click away. If you already use Sakina, your language stays as it is.
- **Hadith of the day** — redesigned like a page of an illuminated book, with today's date, copy, save and open-in-the-book.
- **Contact** — a cleaner page in Sakina's own colours.
- **Settings** — *Check for updates* is now at the end of every tab.

## 1.0.7 — 2026-12-01

**Sahih al-Bukhari** — a new section under *Read*, working fully offline:
- **Tajik** — *Mukhtasari Sahehi Bukhori*: 90 books, 1,592 chapters, 2,232 hadiths.
- **Russian** — the full *Sahih al-Bukhari* (translated by Abdulla Nirsha): 97 books, 3,469 chapters, 7,448 hadiths.
- **Search** across every hadith by word, book, chapter or number. Tajik letters match however they are typed (ҳ/х, қ/к, ҷ/ч, ӯ/у, ӣ/и, ғ/г), and the words found are highlighted.
- A search result opens the book right at that hadith, with a soft highlight so you see which one it is.
- **Hadith of the day**, **saved hadiths**, chapter contents beside the text, copy with source, and previous / next book.

**Reading comfort** — on the hadith pages the audio bar stays tucked away at the bottom edge and slides up when you point at it.

**Fixes** — the window no longer shifts when a page scrolls to a chapter or a hadith.

## 1.0.6 — 2026-12-01

- **Home, Reciters and Insights** — redesigned with liquid-glass cards: a new home with today's goal and quick ways in, reciter cards with portrait rings, and an Insights page with a 30-day chart, a month calendar and top surahs and reciters.
- **Mushaf** — choose a page colour (Classic, Cream, Sun, Lime, Mint, Sky, Rose); an illuminated surah header; a realistic paper page turn in the two-page view; smooth switching between two pages, one page and continuous view; the translation card opens and closes in one smooth motion and follows the app's theme.
- **Tarteel AI** — the page no longer moves when Tarteel starts or stops; the audio bar glides away and back.
- **Smoother everywhere** — theme and accent changes cross-fade without a flash, focus mode opens in one calm movement, and the ayah menu (right click) is more compact.
- **Settings** — now in tabs. *About* shows SAKINA's Android apps with QR codes for Google Play.
- **Contact** — a new page (after *Insights*) to send us a question, an idea or a bug report; we reply by email.

## 1.0.5 — 2026-12-01

**Surahs**
- A new page design: overview tiles that are also filters (all, Meccan, Medinan, favourites), the surah number in an eight-pointed star, and the surah that is playing marked in the list.
- Meccan surahs carry an emblem of the Kaaba, Medinan surahs the Green Dome of the Prophet's Mosque — in the list, the grid and the filters, on light and dark themes.

**Recitation settings**
- A more compact card; the reciter is now a clear button with the reciter's photo, and the reciter list always fits the window.

**Animations**
- Windows: the animations are back exactly as in 1.0.3 (the pages follow the audio bar and the sidebar as they slide), now lighter — a page's lines are measured once, so following a resize is simple arithmetic.

## 1.0.4 — 2026-12-01

**Windows: smoother animations** (macOS is unchanged)
- When the audio bar hides (e.g. Tartil AI starts) or the sidebar opens, the Mushaf pages are re-fitted once and then glide to their new size, instead of being re-measured on every frame.
- Glass panels are drawn solid (no background blur), the Tartil button ring turns instead of being repainted, and a theme change fades only the large surfaces.
- The window no longer uses the Mica material, which was hidden under the app anyway but still composited under every animation.

## 1.0.3 — 2026-12-01

**Recitation settings** (as in the Sakina Quran phone app)
- A new card, opened from the sliders button on the Mushaf toolbar and in the player: choose a range of ayahs — it may cross surahs and starts on the pages you have open — then how many times to read each ayah and the whole set (1, 2, 3, 5 or without end), a pause after every ayah (1–5 seconds, or as long as the ayah itself, to recite it after the reciter) and the speed, then *Apply*.
- While it plays, the card shows the pass and the reading of the current ayah, with *Stop*; the collapsed player shows the pass too. Pausing during a rest keeps the place, and moving to another ayah by hand continues the plan from there.
- The reciter can be changed right in the card.

## 1.0.2 — 2026-12-01

**Mushaf**
- The Mushaf is always drawn from sharp vector fonts; the page-image mode is gone.
- First opening: a card offers to download the chosen Mushaf once (with live progress, pause and retry). Pages appear only when everything is installed — no more blank “font loading” pages. Pages also wait for their font before turning, so a page is never shown half drawn.
- The style menu lists only the Mushafs on this computer, with a link to download more.
- Madani 1405: the surah frame now spans the line as in print.
- Tartil AI in the continuous *text only* mode colours the words, not whole bands.

**Download Center**
- The Offline Library and the Download Center are now one clear page: an overview, *Downloading now* with progress, speed and source, and tabs for the Mushaf, translations and tafsir, recitations (what each reciter has on this computer) and storage.

**Player**
- The audio bar is a small pill that opens smoothly on hover.
- Choose a reciter right in the player: the recitation switches at once and continues from the same ayah; the choice becomes the default.

**Windows**
- Tartil AI hears the microphone through an audio worklet, so no audio is lost while the page is busy; the Windows “communications” effects and noise suppression that cut long recited vowels are turned off.
- Lighter drawing of the recited-word highlight on Windows; the app's own address is recognised correctly on Windows.

**Fixes** — the collapsed sidebar no longer shows scroll bars or shifts its icons; a neat dot instead of a number on the downloads icon; the duplicate page caption above the player is gone.

## 1.0.1 — 2026-11-30

**Updates**
- In-app updates from GitHub Releases: an update card in the sidebar with *What's new*, download progress and *Restart and update* (Windows); *Download* opens the new DMG (macOS).
- The Windows installer recognises an installed version: *Update 1.0.0 → 1.0.1* with an **Update** button, keeping the folder and all data.
- *Settings → About*: the installed version, *Check for updates*, automatic checks on/off.

**Tartil AI**
- A new offline Quran speech model (Conformer-CTC, MIT, 36 MB) running natively: about 30 ms per 6 s of audio, far more accurate than before.
- Follows the reader near the current place: no more jumps to a similar ayah or to another surah with the same ending; re-reading a word or two is followed naturally.
- A gentle slip hint (the eye turns faintly red); the isti'adha and basmala are ignored.

**Hifz** (based on Sakina Hifz)
- Goals, today's plan, study sessions (revision passes, new ayahs: listen → read → repeat → from memory, recap), the Hifz Challenge, activity calendar, juz map, revision forecast.
- *Test yourself* any day: recite with Tartil AI (3–10 passages, words appear as you recite, instant result) or answer questions.
- A daily Hifz reminder.

**Mushaf and reading**
- The Mushaf pages have their own light/dark theme; theme changes fade smoothly.
- Continuous Mushaf: a *text only* mode without the page background.
- A live preview of the Arabic and translation sizes in Settings.
- A smooth, animated sidebar; a redesigned right-click card on ayahs.

**Fixes**
- The ayah card stays readable when the interface and Mushaf themes differ.
- IndoPak text no longer shows a second ayah marker.
- Practice questions no longer regenerate by themselves; a same-day second Hifz session no longer erases the day's record.

## 1.0.0

First release: Mushaf, recitations, translation and tafsir, bookmarks, notes, offline library.
