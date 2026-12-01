# Changelog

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
