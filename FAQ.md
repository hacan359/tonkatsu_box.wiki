🇬🇧 English
Do I need an internet connection?
Only for searching and adding new items. Once items are in your collection, everything works offline — covers, metadata, ratings, canvas boards.
Do I need to create an account?
No. The app stores everything locally on your device. No registration, no cloud sync, no data collection.
Are API keys free?
Yes. IGDB (via Twitch), TMDB, and SteamGridDB all offer free API keys. VNDB doesn't require a key at all. [[Setup guide|API Keys Setup]]
Can I use the app without any API keys?
Yes! You can import pre-made collections (.xcollx files), organize items, rate them, use canvas boards, and export collections — all without API keys. Keys are only needed for searching new items. [Pre-made collections](https://github.com/hacan359/tonkatsu-collections)
Can I mix different media types in one collection?
Yes. A single collection can contain games, movies, TV shows, anime, and visual novels together.
How do I transfer my data to another device?
Export your collections as .xcollx files (Collections → Export) and import them on the new device. For app settings, use Settings → Database → Export/Import Configuration.
Is my data safe?
All data is stored locally in a SQLite database on your device. The app does not send your data anywhere. Export regularly as backup.
What platforms are supported?
Windows, Linux, and Android. macOS and iOS are not currently supported (Flutter limitations with some dependencies).
Can I share collections with friends?
Yes. Export a collection as a .xcollx file and send it. The recipient imports it into their Tonkatsu Box — all items, covers, and canvas layouts transfer.
The app crashes / something doesn't work
Please [open an issue on GitHub](https://github.com/hacan359/tonkatsu_box/issues) with:

What you were doing when it happened
Your platform (Windows/Linux/Android) and app version
A screenshot if possible