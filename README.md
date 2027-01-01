# RSSrd

**English** · [Deutsch](docs/README.de.md) · [Español](docs/README.es.md) · [Français](docs/README.fr.md) · [Italiano](docs/README.it.md) · [Português](docs/README.pt.md) · [Nederlands](docs/README.nl.md) · [Polski](docs/README.pl.md) · [Русский](docs/README.ru.md) · [Українська](docs/README.uk.md) · [Türkçe](docs/README.tr.md) · [العربية](docs/README.ar.md) · [فارسی](docs/README.fa.md) · [עברית](docs/README.he.md) · [हिन्दी](docs/README.hi.md) · [Bahasa Indonesia](docs/README.id.md) · [日本語](docs/README.ja.md) · [한국어](docs/README.ko.md) · [ไทย](docs/README.th.md) · [Tiếng Việt](docs/README.vi.md) · [简体中文](docs/README.zh-CN.md) · [繁體中文](docs/README.zh-TW.md)

**RSSrd 1.1.1** is a news reader and an all-in-one information hub. Bring your subscriptions together in a single feed, download articles with images, and read them offline. RSSrd requires neither an account nor a self-hosted server.

The app uses a native Android interface and supports offline machine translation, local data storage, and automatic backups. RSSrd requires neither registration nor a self-hosted server.

## Quick start

1. Open the side menu and select **Sources → + Add source**.
2. Select the source type:
    1. RSS, Atom and JSON Feed, with automatic detection
    2. JSON Feed
    3. Website without RSS
    4. Page change monitoring
    5. Google News
    6. Public Telegram channels
3. Enter the website, feed, or channel address. Optionally, specify a name and folder.
4. Choose whether to download full article text, images, and translations. Save the subscription.
5. Return to the feed and tap the refresh button. The **All** tab displays articles from all enabled sources. Tap a source icon to open its individual feed.

To transfer subscriptions from another reader, import an OPML file in the **Sources** section.

## Sources

| Type | Example | Available content |
| --- | --- | --- |
| RSS and Atom | Feed or website URL | News, blog posts, and links to original articles |
| JSON Feed | `https://www.jsonfeed.org/feed.json` | Posts in JSON Feed formats 1 and 1.1 |
| Telegram | `@telegram` or `https://t.me/s/telegram` | Text and the first available image from the public channel preview |
| Website without RSS | `https://www.python.org/blogs/` | New articles discovered through links on the page |
| Page changes | Page URL and an optional CSS selector | Text snapshots with clickable links |
| Google News | `space exploration` or a Google News feed URL | Headlines, descriptions, and links by topic or region |

### Websites without RSS or page change monitoring

Choose **Website without RSS** if a page regularly contains links to new articles. For example, the `.news a` selector limits the search to links within an element with the `news` class.

Choose **Page changes** if you want to track changes at the same URL. On the first check, RSSrd saves the initial version. On subsequent checks, you receive a new card if the text or a link URL changes. The previous version remains available until cleanup. Tap a link within a snapshot to open it in your default browser.

To track a product price, you can specify `#price` or `.product .price` if the website uses that markup. To receive alerts, enable notifications in the source settings and grant notification permission in Android.

## Screenshots

| Standard view | Compact view |
| --- | --- |
| <img src="images/rssrd.webp" width="270" alt="Standard view RSSrd"> | <img src="images/rssrd_02.webp" width="270" alt="Compact view RSSrd"> |

| Expanded view | Theme and language settings |
| --- | --- |
| <img src="images/rssrd_03.webp" width="270" alt="Expanded view RSSrd"> | <img src="images/rssrd_04.webp" width="270" alt="Theme and language settings RSSrd"> |

| Light theme |  |
| --- | --- |
| <img src="images/rssrd_05.webp" width="270" alt="Light theme RSSrd"> |  |

## Features

### Feed and reading

- Switch between sources using icons with unread article counters.
- Organize subscriptions into folders, search articles, and sort them from newest to oldest or vice versa.
- Configure keyword filters and exclude duplicate articles.
- Swipe between articles. When reopening an article, resume reading from your saved position.
- Customize font size, text alignment, theme, and accent color. The interface supports 21 languages (English, German, Spanish, French, Italian, Portuguese, Dutch, Polish, Ukrainian, Turkish, Arabic, Russian, Persian, Hebrew, Hindi, Indonesian, Japanese, Korean, Thai, Vietnamese, and Chinese) and 22 localization variants, including Simplified and Traditional Chinese.
- Use bookmarks and reading history, and open original articles in your browser.
- Native article viewer.
- Full-screen image viewing.

### Offline reading

Enable full-text and image downloads before refreshing the feed. Once the downloads are complete, you can read saved content offline. The amount of available text depends on what the publisher makes accessible to website visitors.

To save an individual article without subscribing to a source, open it in your browser and select **Share → RSSrd**. Find the saved content in the **Individual articles** section.

### Translation

Under **Settings → Translation**, select your target language and when translation should begin. Three modes are available: on demand, on opening, and on download. You can choose a separate translation mode for each subscription.

RSSrd uses Google ML Kit for language detection and on-device translation. By default, it downloads language models for the first time over Wi-Fi. Translation is then available offline. You can switch back to the original or display both versions. In the **Storage** section, you can delete saved translations and downloaded language models separately. When an internet connection is available, online translation is used.

### Updates and notifications

- Refresh the feed manually, on a schedule, at regular intervals, or when opening the app if the specified interval has elapsed.
- Choose Wi-Fi, mobile data, or both connection types for background updates.
- Enable notifications only for the subscriptions you need.
- Parallel updates.
- If a source fails to update, there are some restrictions imposed by the provider.

## Data and backups

RSSrd stores your library locally in an SQLite database. Saved articles, images, translations, bookmarks, and reading history are available offline.

| What to back up | Where to find it |
| --- | --- |
| Subscriptions and folders in OPML format | Storage → OPML |
| App settings | Storage → Settings |
| Articles, subscriptions, bookmarks, and reading history | Storage → Content |
| Daily backup | Storage → Daily backup |

Before reinstalling the app, export your settings and content to a folder outside the app. Importing replaces the corresponding existing data. OPML is suitable for transferring subscriptions but does not contain the articles themselves. You will need to download language models again.

In **Storage**, you can check how much space read and unread content occupies, configure retention periods, and see which articles are eligible for cleanup.

## Limitations

- Telegram channels must have an accessible public preview. Private channels and Telegram account authentication are not supported.
- For websites without RSS and page change monitoring, RSSrd processes the HTML returned by the server. Content that appears only after JavaScript execution may be unavailable.
- The completeness of downloaded articles depends on the availability of original content and publisher restrictions.
- When first adding an RSS or Atom source, the app downloads up to 60 articles. Subsequent updates support pagination if the source provides the corresponding links.
- The availability of individual sources depends on internet connectivity, regional restrictions, and VPN settings.
- Offline translation requires downloading language models in advance.
- Android may postpone background updates and backups to conserve battery power.
- The minimum supported operating system version is Android 8.0.

## What's new in version 1.1.1 compared to 1.0.31

- New social media sources: X, Truth Social
- User-defined parsing templates: JSON, CSS selectors
- Centralized template downloads from GitHub
- Removed local translators (their quality was unsatisfactory), keeping only Google Translate without an API key
- Video support: Telegram and web pages
- Numerous cosmetic changes

## What's new in version 1.0.31 compared to 1.0.1

### Interface and reading

- Native Android interface in Kotlin.
- Complete removal of WebView and the JavaScript interface.
- Redesigned article viewer.
- Smooth article navigation animations.
- Improved rendering of headings, paragraphs, lists, quotes, tables, and source code.
- Gesture-based image zooming.
- Saving original images for offline viewing.
- Synchronized font size adjustment for article headings and body text.
- Improved mechanisms for marking articles as read.
- Redesigned Sources, Settings, and Storage sections.

### Performance

- Significantly faster cold app startup.
- Paginated loading of feed cards.
- Use of RecyclerView to display articles.
- Optimized RAM and graphics memory usage.
- Deferred component initialization.
- Optimized image caching and decoding.
- Reduced workload on the app's main thread.

### Networking

- Parallel source updates.
- Adaptive network timeouts.
- Improved operation when using a VPN.
- Handling of temporary TLS errors.
- Limiting ineffective connection retries.
- RSS and Atom pagination support.
- Improved handling of public Telegram channels.
- Increased maximum size of downloaded texts.
- Reduced repeated downloads and internet traffic.

### Data storage

- Transition to local library storage in SQLite.
- Full-text search of saved articles.
- Optimized data reading and writing.
- Image deduplication.
- Background image downloads for offline reading.
- Streaming import and export of large libraries.
- Improved data protection during app updates.
- Protection against mass article deletion.
- Preview of automatic cleanup.
- Storage usage chart that includes images.
- Improved daily backups.

### Translation

- Optimized article language detection.
- Improved translation caching.
- Optimized use of Google ML Kit.
- Support for an additional online translator.
- Retained offline translation capability.

### App size

- Code optimization using R8.
- Removal of unused resources.
- Compression of native libraries.
- Support for separate installation files for ARM64, ARM32, x86, and x86_64.
- Retained universal installation file.

### Stability and diagnostics

- Extended network connection diagnostics.
- Measurement of app startup and article opening speeds.
- Monitoring of RAM and graphics memory usage.
- Measurement of interface and animation smoothness.
- Separate traffic accounting for feeds, texts, and images.
- Load testing of large libraries.
- Verification of data migration and backup restoration.
- Automated compatibility testing with Android 8 and Android 15.

## APK verification

On 1 January 2027, none of the 68 engines flagged the file as malicious (0/68).

- [VirusTotal – 0/68](https://www.virustotal.com/gui/file/11d1ff582bfcd20b4db4020a0b80072a7c68081fc9f62711aff8554446856f91?nocache=1)
- APK: `RSSrd v1.1.1.apk` · 3,712,003 bytes
- SHA-256: `11d1ff582bfcd20b4db4020a0b80072a7c68081fc9f62711aff8554446856f91`


## What's new

[GitHub releases](https://github.com/ipbatman/RSSrd/releases) · [Report a bug](https://github.com/ipbatman/RSSrd/issues) · [❤️ Support the project](https://boosty.to/ipbatman/donate)
