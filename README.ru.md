<p align="center">
  <img src="resources/icon.png" width="112" alt="Sakina Quran" />
</p>

<h1 align="center">Sakina Quran — Desktop</h1>

<p align="center">
  Коран на <b>Windows</b> и <b>macOS</b>: Мединский Мусхаф постранично, чтецы Quran Foundation с подсветкой слов,
  таджикский перевод и тафсир, и <b>Хифз</b> с <b>Tartil AI</b>, который слушает ваше чтение и следует за ним по Мусхафу.
  Работает без интернета.
</p>

<p align="center">
  <a href="https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases/latest"><img alt="Версия" src="https://img.shields.io/github/v/release/SakinaDevGroup/SakinaQuranDesktop?label=версия&color=5f6b3a" /></a>
  <img alt="Windows 10/11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white" />
  <img alt="macOS 12+" src="https://img.shields.io/badge/macOS-12%2B-111111?logo=apple&logoColor=white" />
</p>

<p align="center">
  <a href="https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases/latest"><b>⬇ Скачать для Windows</b></a> — <code>Sakina-Quran-Setup-&lt;версия&gt;.exe</code>
  <br />
  <a href="https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases/latest"><b>⬇ Скачать для macOS</b></a> — <code>-arm64.dmg</code> (Apple Silicon) · <code>-x64.dmg</code> (Intel)
  <br /><br />
  <a href="README.md">English</a> &nbsp;·&nbsp; <a href="README.tg.md">Тоҷикӣ</a> &nbsp;·&nbsp; <a href="CHANGELOG.md">Что нового</a>
</p>

> [!IMPORTANT]
> **macOS: одна команда перед первым запуском.** Перетащите приложение в *Программы*, откройте **Терминал** и выполните:
>
> ```bash
> xattr -dr com.apple.quarantine "/Applications/Sakina Quran.app"
> ```
>
> Без неё macOS не откроет приложение («не удаётся открыть» или «повреждено»), потому что оно не подписано Apple Developer ID. Достаточно одного раза на установку.

<p align="center">
  <img src="docs/screenshots/03-mushaf-light.jpg" width="49%" alt="Мусхаф" />
  <img src="docs/screenshots/04-mushaf-dark.jpg" width="49%" alt="Мусхаф, тёмная тема" />
</p>

## Tartil AI

Читайте с любого места: Tartil AI находит место по голосу, листает страницы вместе с вами и окрашивает каждое прочитанное слово. Кнопка **глаза** скрывает дальнейший текст (бледно или полностью) для заучивания; номера аятов остаются видны. Он держится текущей суры и переходит в другое место, только убедившись, что вы действительно читаете там. При расхождении с текстом глаз мягко краснеет.

<p align="center">
  <img src="docs/screenshots/07-tartil-follow.jpg" width="49%" alt="Tartil AI следует за чтением" />
  <img src="docs/screenshots/09-tartil-hidden.jpg" width="49%" alt="Tartil AI, скрытый текст" />
</p>

Офлайн-модель Корана (36 МБ, Conformer-CTC, MIT) работает прямо на компьютере — около 30 мс на 6 секунд звука. Без модели используется системное распознавание.

## Хифз

На основе приложения **Sakina Hifz**: выберите часть и время в день — каждый день составляется сам: повторение, новые аяты (слушать → читать → повторять → по памяти), связка и Хифз-челлендж. Интервальное повторение, статистика, ежедневное напоминание.

**Проверь себя — в любой день:** чтение с Tartil AI (приложение даёт аят, вы продолжаете по памяти, текст открывается по мере чтения; 3, 5, 6 или 10 отрывков) и вопросы из настоящего текста Корана.

<p align="center">
  <img src="docs/screenshots/13-hifz-light.jpg" width="49%" alt="Хифз" />
  <img src="docs/screenshots/10-exam-recite.jpg" width="49%" alt="Проверка чтением" />
</p>

## Настройки чтения

Кнопка ползунков на панели Мусхафа и в плеере открывает карточку: диапазон аятов (можно через несколько сур — по умолчанию открытые страницы), повтор каждого аята и всего набора (1–5 раз или бесконечно), пауза после каждого аята (секунды или «= аят» — столько же, сколько длится аят, чтобы повторить его за чтецом) и скорость.

<p align="center">
  <img src="docs/screenshots/33-recitation-settings.jpg" width="49%" alt="Настройки чтения" />
</p>

## Центр загрузок

При первом открытии Мусхаф предлагает один раз скачать его векторные шрифты (с видимым прогрессом) — после этого страницы открываются сразу, без интернета и без пустых страниц. В Центре загрузок видно, что уже на компьютере, что скачивается и откуда; там же — записи каждого чтеца. Чтеца можно сменить прямо в плеере: чтение продолжится с того же аята.

<p align="center">
  <img src="docs/screenshots/30-downloads.jpg" width="49%" alt="Центр загрузок" />
  <img src="docs/screenshots/31-mushaf-download.jpg" width="49%" alt="Первое открытие Мусхафа" />
</p>

## Установка

### Windows

1. Скачайте `Sakina-Quran-Setup-<версия>.exe` со страницы [Releases](https://github.com/SakinaDevGroup/SakinaQuranDesktop/releases/latest).
2. Запустите. Если Sakina Quran уже установлена, установщик покажет *Обновление 1.0.2 → 1.0.3* с кнопкой **Обновить** — папка, настройки, закладки, прогресс Хифза и загрузки сохранятся.
3. Установщик **не подписан**: если SmartScreen покажет «Windows защитила ваш компьютер», нажмите **Подробнее → Выполнить в любом случае**.

### macOS

1. Скачайте DMG: `-arm64.dmg` для Apple Silicon (M1–M5) или `-x64.dmg` для Intel. Откройте и перетащите **Sakina Quran** в **Программы**.
2. **Перед первым запуском** откройте **Терминал** (`⌘ Пробел` → *Терминал*) и выполните:

   ```bash
   xattr -dr com.apple.quarantine "/Applications/Sakina Quran.app"
   ```

   Команда ничего не спрашивает и ничего не выводит — значит, всё получилось.
3. Откройте **Sakina Quran**. Для Tartil AI разрешите доступ к микрофону и распознаванию речи.

> [!NOTE]
> Без Терминала: попробуйте открыть приложение, затем **Системные настройки → Конфиденциальность и безопасность → Всё равно открыть**.

## Обновления

Приложение проверяет GitHub при запуске и каждые 4 часа. Новая версия появляется карточкой в боковой панели. **Windows:** *Обновить* скачивает обновление в приложении, *Перезапустить и обновить* устанавливает его с сохранением всех данных. **macOS:** *Скачать* открывает новый DMG для вашего процессора.

## Лицензия

© 2026 SAKINA DevGroup. Бесплатно — см. [LICENSE.txt](LICENSE.txt).
