## 🇬🇧 English

<details>
<summary><b>Do I need an internet connection?</b></summary>

Only for searching and adding new items. Once items are in your collection, everything works offline - covers, metadata, ratings, canvas boards.
</details>

<details>
<summary><b>Do I need to create an account?</b></summary>

No. The app stores everything locally on your device. No registration, no cloud sync, no data collection.
</details>

<details>
<summary><b>Are API keys free?</b></summary>

Yes. IGDB (via Twitch), TMDB, TheTVDB and SteamGridDB all offer free API keys. VNDB, Kitsu, AniList, MangaDex, MangaBaka, TVmaze, OpenLibrary and Fantlab don't require a key at all. See [[API Keys Setup]] for details.
</details>

<details>
<summary><b>What interface languages are there?</b></summary>

English, Русский, 中文 (Simplified), Español, Português (Brasil) and Français. Switch in **Settings → App Language**; the whole interface changes immediately. The language of movie and TV descriptions is a separate setting (**Content Language**, about 45 options).
</details>

<details>
<summary><b>Can I use the app without any API keys?</b></summary>

Yes! You can import pre-made collections (.xcollx files), organize items, rate them, use canvas boards, and export collections - all without API keys. Keys are only needed for searching new items.

Download pre-made collections: [tonkatsu-collections](https://github.com/hacan359/tonkatsu-collections)
</details>

<details>
<summary><b>Can I mix different media types in one collection?</b></summary>

Yes. A single collection can contain games, movies, TV shows, anime, visual novels, manga, books, albums and podcasts together.
</details>

<details>
<summary><b>How do I transfer my data to another device?</b></summary>

Export your collections as `.xcollx` files (Collections → Export) and import them on the new device. For app settings, use Settings → Database → Export/Import Configuration.
</details>

<details>
<summary><b>Is my data safe?</b></summary>

All data is stored locally on your device. The app does not send your data anywhere. Export regularly as a backup.
</details>

<details>
<summary><b>How do I back up my data?</b></summary>

All app data is stored in the Application Support directory:

| Platform | Path |
|----------|------|
| Windows | `%APPDATA%\tonkatsu_box\` |
| Linux | `~/.local/share/tonkatsu_box/` |
| Android | `/data/data/com.hacan359.tonkatsu_box/files/tonkatsu_box/` |

**Full copy:** copy the entire `tonkatsu_box` folder. This includes the data file (`tonkatsu_box.db`) and saved images.

**Data only:** copy just `tonkatsu_box.db`. It holds all your collections, items, ratings, canvas layouts, and settings.

To restore, replace the folder or the data file and restart the app.

> **Note:** API keys are stored separately in system settings, not in this folder. After a clean install you'll need to enter them again.
</details>

<details>
<summary><b>What platforms are supported?</b></summary>

Windows, Linux, Android, and macOS (experimental - the build is unsigned and not yet tested by the maintainers). iOS is not supported.
</details>

<details>
<summary><b>Can I share collections with friends?</b></summary>

Yes. Export a collection as a `.xcollx` file and send it. The recipient imports it into their Tonkatsu Box - all items, covers, and canvas layouts transfer.
</details>

<details>
<summary><b>The app crashes / something doesn't work</b></summary>

Please [open an issue on GitHub](https://github.com/hacan359/tonkatsu_box/issues) with:
* What you were doing when it happened
* Your platform (Windows/Linux/Android) and app version
* A screenshot if possible
</details>

<details>
<summary><b>Where to get help</b></summary>

Join our [Discord server](https://discord.gg/JZVNPF7cS2) for questions and discussions.
</details>

<details>
<summary><b>What is the ScreenScraper gallery on game detail screens?</b></summary>

[ScreenScraper](https://www.screenscraper.fr/) is a community database with extra game artwork that IGDB doesn't have - original box art (front/back, 3D), wheel/marquee art, title screens, in-game screenshots, fan art, mix renders. It covers 52 retro and modern platforms.

To enable it, register a free account on [screenscraper.fr](https://www.screenscraper.fr/) and enter your **ssid** and **sspassword** in **Settings → API Keys → ScreenScraper**. The developer credentials are already built into the app. Free members get 20,000 requests/day; results are cached for 30 days. See [[API Keys Setup#screenscraper--for-extended-game-media-optional|API Keys Setup]] for details.

If no gallery appears, the game's platform may not be supported or the title didn't match any ScreenScraper entry.
</details>

<details>
<summary><b>Can I run Tonkatsu Box in a browser?</b></summary>

Yes - self-host it. `docker compose up -d --build` on your own machine or home server, then open `http://<server-ip>:8080` from any device. The database, cover cache and API keys live on the server, so every device works with the same library. Desktop-only features (VGMaps, Discord Rich Presence, Kodi, gamepad, LAN sync, profiles) are hidden in the browser. See [[Self-Hosting (Web)|Self-Hosting]].

There are no accounts or passwords in the web build - keep it on your LAN.
</details>

<details>
<summary><b>Is the app dark-only?</b></summary>

No. **Settings → Appearance → Theme** offers **Dark** and **Sakura**, a soft light theme with its own palette, wallpaper and accents. Switching applies instantly.
</details>

<details>
<summary><b>Why does the same film appear twice?</b></summary>

Movies are multi-source since 0.42: the same title can come from TMDB and from TheTVDB, and the two are tracked as separate entries with their own ids and covers. Switch off the provider you do not want in the Sources row on the Search screen.
</details>

<details>
<summary><b>Why were my movie covers re-downloaded after updating to 0.42?</b></summary>

The cover cache is now namespaced per provider, so a TheTVDB poster cannot overwrite the TMDB one for a film with the same number. Existing covers are fetched once more after the upgrade and then cached as before.
</details>

---

## 🇷🇺 Русский

<details>
<summary><b>Нужен ли интернет?</b></summary>

Только для поиска и добавления новых элементов. Когда элементы в коллекции - всё работает оффлайн: обложки, метаданные, оценки, доски Canvas.
</details>

<details>
<summary><b>Нужно ли создавать аккаунт?</b></summary>

Нет. Приложение хранит всё локально на вашем устройстве. Без регистрации, без облака, без сбора данных.
</details>

<details>
<summary><b>API ключи бесплатные?</b></summary>

Да. IGDB (через Twitch), TMDB, TheTVDB и SteamGridDB предоставляют бесплатные ключи. VNDB, Kitsu, AniList, MangaDex, MangaBaka, TVmaze, OpenLibrary и Fantlab вообще не требуют ключа. Подробнее: [[Настройка API ключей|API-Keys-Setup-RU]].
</details>

<details>
<summary><b>Какие есть языки интерфейса?</b></summary>

English, Русский, 中文 (упрощённый), Español, Português (Brasil) и Français. Переключается в **Настройки → Язык приложения**, интерфейс меняется сразу. Язык описаний фильмов и сериалов - отдельная настройка (**Язык контента**, около 45 вариантов).
</details>

<details>
<summary><b>Можно ли пользоваться без API ключей?</b></summary>

Да! Можно импортировать готовые коллекции (.xcollx файлы), организовывать элементы, оценивать, использовать Canvas и экспортировать - всё без ключей. Ключи нужны только для поиска новых элементов.

Скачать готовые коллекции: [tonkatsu-collections](https://github.com/hacan359/tonkatsu-collections)
</details>

<details>
<summary><b>Можно ли смешивать разные типы медиа в одной коллекции?</b></summary>

Да. Одна коллекция может содержать игры, фильмы, сериалы, аниме, визуальные новеллы, мангу, книги, альбомы и подкасты вместе.
</details>

<details>
<summary><b>Как перенести данные на другое устройство?</b></summary>

Экспортируйте коллекции как `.xcollx` файлы (Коллекции → Экспорт) и импортируйте на новом устройстве. Для настроек: Настройки → База данных → Экспорт/Импорт конфигурации.
</details>

<details>
<summary><b>Мои данные в безопасности?</b></summary>

Все данные хранятся локально на вашем устройстве. Приложение не отправляет данные куда-либо. Регулярно делайте резервную копию через экспорт.
</details>

<details>
<summary><b>Как сделать резервную копию данных?</b></summary>

Все данные приложения хранятся в папке Application Support:

| Платформа | Путь |
|-----------|------|
| Windows | `%APPDATA%\tonkatsu_box\` |
| Linux | `~/.local/share/tonkatsu_box/` |
| Android | `/data/data/com.hacan359.tonkatsu_box/files/tonkatsu_box/` |

**Полная копия:** скопируйте всю папку `tonkatsu_box`. В ней лежит файл данных (`tonkatsu_box.db`) и сохранённые обложки.

**Только данные:** скопируйте файл `tonkatsu_box.db`. В нём все коллекции, тайтлы, оценки, раскладки Canvas и настройки.

Чтобы восстановить, замените папку или файл и перезапустите приложение.

> **Примечание:** API ключи хранятся отдельно в системных настройках, не в этой папке. После чистой установки их нужно ввести заново.
</details>

<details>
<summary><b>Какие платформы поддерживаются?</b></summary>

Windows, Linux, Android и macOS (экспериментально - сборка без подписи и пока не проверена мейнтейнерами). iOS не поддерживается.
</details>

<details>
<summary><b>Можно ли делиться коллекциями с друзьями?</b></summary>

Да. Экспортируйте коллекцию как `.xcollx` файл и отправьте. Получатель импортирует в свой Tonkatsu Box - все элементы, обложки и раскладка Canvas переносятся.
</details>

<details>
<summary><b>Приложение вылетает / что-то не работает</b></summary>

Пожалуйста, [создайте issue на GitHub](https://github.com/hacan359/tonkatsu_box/issues):
* Что вы делали когда это произошло
* Платформа (Windows/Linux/Android) и версия приложения
* Скриншот если возможно
</details>

<details>
<summary><b>Контакты</b></summary>

[Discord server](https://discord.gg/JZVNPF7cS2)
</details>

<details>
<summary><b>Что за галерея ScreenScraper на экране деталей игры?</b></summary>

[ScreenScraper](https://www.screenscraper.fr/) - это коммьюнити-база с дополнительным игровым артом, которого нет в IGDB: оригинальные обложки коробок (лицо/тыл, 3D), wheel/marquee, тайтл-экраны, скриншоты, фан-арт, mix-рендеры. Покрывает 52 ретро- и современные платформы.

Чтобы включить - зарегистрируйтесь бесплатно на [screenscraper.fr](https://www.screenscraper.fr/) и введите **ssid** и **sspassword** в **Настройки → API ключи → ScreenScraper**. Ключи разработчика уже зашиты в приложение. Бесплатным участникам доступно 20 000 запросов в сутки; результаты кешируются на 30 дней. Подробнее: [[Настройка API ключей|API-Keys-Setup-RU]].

Если галереи нет, либо платформа игры не поддерживается, либо название не сопоставилось ни с одной записью ScreenScraper.
</details>

<details>
<summary><b>Можно ли запустить Tonkatsu Box в браузере?</b></summary>

Да - через selfhost. `docker compose up -d --build` на своей машине или домашнем сервере, затем откройте `http://<ip-сервера>:8080` с любого устройства. База, кеш обложек и API-ключи живут на сервере, поэтому все устройства работают с одной библиотекой. Десктопные возможности (VGMaps, Discord Rich Presence, Kodi, геймпад, синхронизация по локальной сети, профили) в браузере скрыты. См. [[Selfhost (веб)|Self-Hosting-RU]].

В веб-сборке нет аккаунтов и паролей - держите её в локальной сети.
</details>

<details>
<summary><b>Приложение только тёмное?</b></summary>

Нет. **Настройки → Оформление → Тема** предлагает **Тёмную** и **Сакуру** - мягкую светлую тему с собственной палитрой, обоями и акцентами. Переключение применяется мгновенно.
</details>

<details>
<summary><b>Почему один и тот же фильм появляется дважды?</b></summary>

С версии 0.42 фильмы мультиисточниковые: один и тот же тайтл может прийти из TMDB и из TheTVDB, и они ведутся как отдельные записи со своими id и обложками. Выключите ненужный источник в ряду «Источники» на экране поиска.
</details>

<details>
<summary><b>Почему после обновления до 0.42 обложки фильмов перекачались?</b></summary>

Кеш обложек теперь разделён по источникам, чтобы постер из TheTVDB не перезаписал постер из TMDB для фильма с тем же номером. Существующие обложки один раз скачиваются заново, а дальше кешируются как обычно.
</details>
