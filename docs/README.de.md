# RSSrd

[English](../README.md) · **Deutsch** · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [فارسی](README.fa.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

**RSSrd 1.1.1** ist ein Nachrichtenleser und eine zentrale Informationsplattform. Führen Sie Ihre Abonnements in einem Feed zusammen, laden Sie Artikel mit Bildern herunter und lesen Sie sie offline. RSSrd benötigt weder ein Konto noch einen eigenen Server.

Die App verwendet eine native Android-Oberfläche und unterstützt maschinelle Offline-Übersetzung, lokale Datenspeicherung und automatische Sicherungen. RSSrd benötigt weder eine Registrierung noch einen eigenen Server.

## Schnellstart

1. Öffnen Sie das Seitenmenü und wählen Sie **Quellen → + Quelle hinzufügen**.
2. Wählen Sie den Quellentyp:
    1. RSS, Atom und JSON Feed mit automatischer Erkennung
    2. JSON Feed
    3. Website ohne RSS
    4. Überwachung von Seitenänderungen
    5. Google News
    6. Öffentliche Telegram-Kanäle
3. Geben Sie die Adresse der Website, des Feeds oder des Kanals ein. Optional können Sie einen Namen und einen Ordner angeben.
4. Wählen Sie aus, ob vollständige Artikeltexte, Bilder und Übersetzungen heruntergeladen werden sollen. Speichern Sie das Abonnement.
5. Kehren Sie zum Feed zurück und tippen Sie auf die Schaltfläche zum Aktualisieren. Die Registerkarte **Alle** zeigt Artikel aus allen aktivierten Quellen. Tippen Sie auf ein Quellensymbol, um den einzelnen Feed zu öffnen.

Um Abonnements aus einem anderen Reader zu übertragen, importieren Sie eine OPML-Datei im Bereich **Quellen**.

## Quellen

| Typ | Beispiel | Verfügbare Inhalte |
| --- | --- | --- |
| RSS und Atom | Feed- oder Website-URL | Nachrichten, Blogbeiträge und Links zu Originalartikeln |
| JSON Feed | `https://www.jsonfeed.org/feed.json` | Beiträge in den JSON-Feed-Formaten 1 und 1.1 |
| Telegram | `@telegram` oder `https://t.me/s/telegram` | Text und erstes verfügbares Bild aus der öffentlichen Kanalvorschau |
| Website ohne RSS | `https://www.python.org/blogs/` | Neue Artikel, die über Links auf der Seite gefunden werden |
| Seitenänderungen | Seiten-URL und optionaler CSS-Selektor | Text-Snapshots mit anklickbaren Links |
| Google News | `Weltraumforschung` oder Google-News-Feed-URL | Schlagzeilen, Beschreibungen und Links nach Thema oder Region |

### Websites ohne RSS oder Überwachung von Seitenänderungen

Wählen Sie **Website ohne RSS**, wenn eine Seite regelmäßig Links zu neuen Artikeln enthält. Beispielsweise beschränkt der Selektor `.news a` die Suche auf Links innerhalb eines Elements mit der Klasse `news`.

Wählen Sie **Seitenänderungen**, wenn Sie Änderungen unter derselben URL verfolgen möchten. Bei der ersten Prüfung speichert RSSrd die Ausgangsversion. Bei späteren Prüfungen erhalten Sie eine neue Karte, wenn sich der Text oder eine Link-URL ändert. Die vorherige Version bleibt bis zur Bereinigung verfügbar. Tippen Sie auf einen Link im Snapshot, um ihn in Ihrem Standardbrowser zu öffnen.

Um einen Produktpreis zu verfolgen, können Sie `#price` oder `.product .price` angeben, wenn die Website dieses Markup verwendet. Aktivieren Sie für Benachrichtigungen diese in den Quelleneinstellungen und erteilen Sie die Benachrichtigungsberechtigung in Android.

## Screenshots

| Standardansicht | Kompaktansicht |
| --- | --- |
| <img src="../images/rssrd.webp" width="270" alt="Standardansicht RSSrd"> | <img src="../images/rssrd_02.webp" width="270" alt="Kompaktansicht RSSrd"> |

| Erweiterte Ansicht | Design- und Spracheinstellungen |
| --- | --- |
| <img src="../images/rssrd_03.webp" width="270" alt="Erweiterte Ansicht RSSrd"> | <img src="../images/rssrd_04.webp" width="270" alt="Design- und Spracheinstellungen RSSrd"> |

| Helles Design |  |
| --- | --- |
| <img src="../images/rssrd_05.webp" width="270" alt="Helles Design RSSrd"> |  |

## Funktionen

### Feed und Lesen

- Wechseln Sie zwischen Quellen über Symbole mit Zählern für ungelesene Artikel.
- Organisieren Sie Abonnements in Ordnern, suchen Sie Artikel und sortieren Sie sie von neu nach alt oder umgekehrt.
- Konfigurieren Sie Stichwortfilter und schließen Sie doppelte Artikel aus.
- Wischen Sie, um zwischen Artikeln zu wechseln. Setzen Sie beim erneuten Öffnen eines Artikels das Lesen an der gespeicherten Position fort.
- Passen Sie Schriftgröße, Textausrichtung, Design und Akzentfarbe an. Die Oberfläche unterstützt 21 Sprachen (Englisch, Deutsch, Spanisch, Französisch, Italienisch, Portugiesisch, Niederländisch, Polnisch, Ukrainisch, Türkisch, Arabisch, Russisch, Persisch, Hebräisch, Hindi, Indonesisch, Japanisch, Koreanisch, Thai, Vietnamesisch und Chinesisch) sowie 22 Lokalisierungsvarianten, darunter vereinfachtes und traditionelles Chinesisch.
- Nutzen Sie Lesezeichen und den Leseverlauf und öffnen Sie Originalartikel im Browser.
- Native Artikelansicht.
- Bildanzeige im Vollbildmodus.

### Offline lesen

Aktivieren Sie vor dem Aktualisieren des Feeds den Download vollständiger Texte und Bilder. Nach Abschluss der Downloads können Sie gespeicherte Inhalte offline lesen. Der Umfang des verfügbaren Textes hängt davon ab, was der Herausgeber den Websitebesuchern zugänglich macht.

Um einen einzelnen Artikel ohne Quellenabonnement zu speichern, öffnen Sie ihn im Browser und wählen Sie **Teilen → RSSrd**. Sie finden den gespeicherten Inhalt im Bereich **Einzelne Artikel**.

### Übersetzung

Wählen Sie unter **Einstellungen → Übersetzung** die Zielsprache und den Zeitpunkt der Übersetzung. Es gibt drei Modi: auf Anfrage, beim Öffnen und beim Download. Für jedes Abonnement können Sie einen eigenen Übersetzungsmodus wählen.

RSSrd verwendet Google ML Kit zur Spracherkennung und Übersetzung auf dem Gerät. Standardmäßig lädt es Sprachmodelle erstmals über WLAN herunter. Danach ist die Übersetzung offline verfügbar. Sie können zum Original zurückkehren oder beide Versionen anzeigen. Im Bereich **Speicher** können Sie gespeicherte Übersetzungen und heruntergeladene Sprachmodelle separat löschen. Bei bestehender Internetverbindung wird die Online-Übersetzung verwendet.

### Aktualisierungen und Benachrichtigungen

- Aktualisieren Sie den Feed manuell, nach Zeitplan, in regelmäßigen Abständen oder beim Öffnen der App, wenn das festgelegte Intervall verstrichen ist.
- Wählen Sie WLAN, mobile Daten oder beide Verbindungsarten für Hintergrundaktualisierungen.
- Aktivieren Sie Benachrichtigungen nur für die gewünschten Abonnements.
- Parallele Aktualisierungen.
- Wenn eine Quelle nicht aktualisiert wird, liegen Einschränkungen seitens des Anbieters vor.

## Daten und Sicherungskopien

RSSrd speichert Ihre Bibliothek lokal in einer SQLite-Datenbank. Gespeicherte Artikel, Bilder, Übersetzungen, Lesezeichen und der Leseverlauf sind offline verfügbar.

| Was gesichert werden kann | Wo zu finden |
| --- | --- |
| Abonnements und Ordner im OPML-Format | Speicher → OPML |
| App-Einstellungen | Speicher → Einstellungen |
| Artikel, Abonnements, Lesezeichen und Leseverlauf | Speicher → Inhalte |
| Tägliche Sicherung | Speicher → Tägliche Sicherung |

Exportieren Sie vor der Neuinstallation der App Ihre Einstellungen und Inhalte in einen Ordner außerhalb der App. Beim Import werden die entsprechenden vorhandenen Daten ersetzt. OPML eignet sich zur Übertragung von Abonnements, enthält aber nicht die Artikel selbst. Sie müssen die Sprachmodelle erneut herunterladen.

Unter **Speicher** können Sie den Speicherbedarf gelesener und ungelesener Inhalte prüfen, Aufbewahrungsfristen festlegen und sehen, welche Artikel zur Bereinigung vorgesehen sind.

## Einschränkungen

- Telegram-Kanäle müssen über eine zugängliche öffentliche Vorschau verfügen. Private Kanäle und die Anmeldung über ein Telegram-Konto werden nicht unterstützt.
- Bei Websites ohne RSS und der Überwachung von Seitenänderungen verarbeitet RSSrd das vom Server zurückgegebene HTML. Inhalte, die erst nach der Ausführung von JavaScript erscheinen, sind möglicherweise nicht verfügbar.
- Die Vollständigkeit heruntergeladener Artikel hängt von der Verfügbarkeit der Originalinhalte und den Einschränkungen des Herausgebers ab.
- Beim erstmaligen Hinzufügen einer RSS- oder Atom-Quelle lädt die App bis zu 60 Artikel herunter. Bei späteren Aktualisierungen wird die Seitennavigation unterstützt, wenn die Quelle entsprechende Links bereitstellt.
- Die Verfügbarkeit einzelner Quellen hängt von der Internetverbindung, regionalen Einschränkungen und VPN-Einstellungen ab.
- Für die Offline-Übersetzung müssen Sprachmodelle vorab heruntergeladen werden.
- Android kann Hintergrundaktualisierungen und Sicherungen verschieben, um den Akku zu schonen.
- Die niedrigste unterstützte Betriebssystemversion ist Android 8.0.

## Neuerungen in Version 1.1.1 gegenüber 1.0.31

- Neue Social-Media-Quellen: X, Truth Social
- Benutzerdefinierte Parsing-Vorlagen: JSON, CSS-Selektoren
- Zentraler Download von Vorlagen über GitHub
- Lokale Übersetzer wurden aufgrund unzureichender Qualität entfernt. Es bleibt nur Google Translate ohne API-Schlüssel
- Videounterstützung: Telegram und Webseiten
- Zahlreiche kosmetische Änderungen

## Neuerungen in Version 1.0.31 gegenüber 1.0.1

### Oberfläche und Lesen

- Native Android-Oberfläche in Kotlin.
- Vollständige Entfernung von WebView und der JavaScript-Oberfläche.
- Überarbeitete Artikelansicht.
- Flüssige Animationen beim Wechsel zwischen Artikeln.
- Verbesserte Darstellung von Überschriften, Absätzen, Listen, Zitaten, Tabellen und Quellcode.
- Bildzoom per Gesten.
- Speichern originaler Bilder zur Offline-Anzeige.
- Synchronisierte Anpassung der Schriftgröße von Artikelüberschriften und Fließtext.
- Verbesserte Verfahren zum Markieren von Artikeln als gelesen.
- Überarbeitete Bereiche Quellen, Einstellungen und Speicher.

### Leistung

- Deutlich schnellerer Kaltstart der App.
- Seitenweises Laden von Feed-Karten.
- Verwendung von RecyclerView zur Anzeige von Artikeln.
- Optimierte Nutzung von Arbeits- und Grafikspeicher.
- Verzögerte Initialisierung von Komponenten.
- Optimierte Zwischenspeicherung und Dekodierung von Bildern.
- Geringere Belastung des Hauptthreads der App.

### Netzwerk

- Parallele Aktualisierung von Quellen.
- Adaptive Netzwerk-Zeitlimits.
- Verbesserter Betrieb bei Verwendung eines VPN.
- Behandlung vorübergehender TLS-Fehler.
- Begrenzung ineffektiver Verbindungswiederholungen.
- Unterstützung der RSS- und Atom-Paginierung.
- Verbesserte Verarbeitung öffentlicher Telegram-Kanäle.
- Erhöhte maximale Größe heruntergeladener Texte.
- Weniger wiederholte Downloads und Internetverkehr.

### Datenspeicherung

- Umstellung auf lokale Bibliotheksspeicherung in SQLite.
- Volltextsuche in gespeicherten Artikeln.
- Optimiertes Lesen und Schreiben von Daten.
- Deduplizierung von Bildern.
- Bilddownloads im Hintergrund zum Offline-Lesen.
- Streaming-Import und -Export großer Bibliotheken.
- Verbesserter Datenschutz bei App-Aktualisierungen.
- Schutz vor dem massenhaften Löschen von Artikeln.
- Vorschau der automatischen Bereinigung.
- Diagramm der Speichernutzung einschließlich Bildern.
- Verbesserte tägliche Sicherungen.

### Übersetzung

- Optimierte Spracherkennung von Artikeln.
- Verbesserte Zwischenspeicherung von Übersetzungen.
- Optimierte Nutzung von Google ML Kit.
- Unterstützung eines zusätzlichen Online-Übersetzers.
- Offline-Übersetzung weiterhin verfügbar.

### App-Größe

- Codeoptimierung mit R8.
- Entfernung ungenutzter Ressourcen.
- Komprimierung nativer Bibliotheken.
- Unterstützung separater Installationsdateien für ARM64, ARM32, x86 und x86_64.
- Universelle Installationsdatei weiterhin verfügbar.

### Stabilität und Diagnose

- Erweiterte Diagnose von Netzwerkverbindungen.
- Messung der Start- und Artikelöffnungszeiten.
- Überwachung der Nutzung von Arbeits- und Grafikspeicher.
- Messung der Flüssigkeit von Oberfläche und Animationen.
- Getrennte Erfassung des Datenverkehrs für Feeds, Texte und Bilder.
- Lasttests großer Bibliotheken.
- Überprüfung der Datenmigration und Wiederherstellung von Sicherungen.
- Automatisierte Kompatibilitätstests mit Android 8 und Android 15.

## APK-Überprüfung

Am 1. Januar 2027 stufte keine der 68 Prüf-Engines die Datei als schädlich ein (0/68).

- [VirusTotal – 0/68](https://www.virustotal.com/gui/file/11d1ff582bfcd20b4db4020a0b80072a7c68081fc9f62711aff8554446856f91?nocache=1)
- APK: `RSSrd v1.1.1.apk` · 3.712.003 Bytes
- SHA-256: `11d1ff582bfcd20b4db4020a0b80072a7c68081fc9f62711aff8554446856f91`


## Neuigkeiten

[GitHub-Releases](https://github.com/ipbatman/RSSrd/releases) · [Fehler melden](https://github.com/ipbatman/RSSrd/issues) · [❤️ Projekt unterstützen](https://boosty.to/ipbatman/donate)
