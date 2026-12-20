# RSSrd

[English](../README.md) · **Deutsch** · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [فارسی](README.fa.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

**RSSrd 1.0.1** ist ein Nachrichtenleser und eine zentrale Informationsplattform. Führen Sie Ihre Abonnements in einem Feed zusammen, laden Sie Artikel mit Bildern herunter und lesen Sie sie offline. RSSrd benötigt weder ein Konto noch einen eigenen Server.

## Schnellstart

1. Öffnen Sie das Seitenmenü und wählen Sie **Quellen → + Quelle hinzufügen**.
2. Wählen Sie den Quellentyp:
    1. RSS, Atom und JSON Feed mit automatischer Erkennung
    2. JSON Feed
    3. Website ohne RSS
    4. Überwachung von Seitenänderungen
    5. Google News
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

### Offline lesen

Aktivieren Sie vor dem Aktualisieren des Feeds den Download vollständiger Texte und Bilder. Nach Abschluss der Downloads können Sie gespeicherte Inhalte offline lesen. Der Umfang des verfügbaren Textes hängt davon ab, was der Herausgeber den Websitebesuchern zugänglich macht.

Um einen einzelnen Artikel ohne Quellenabonnement zu speichern, öffnen Sie ihn im Browser und wählen Sie **Teilen → RSSrd**. Sie finden den gespeicherten Inhalt im Bereich **Einzelne Artikel**.

### Übersetzung

Wählen Sie unter **Einstellungen → Übersetzung** die Zielsprache und den Zeitpunkt der Übersetzung. Es gibt drei Modi: auf Anfrage, beim Öffnen und beim Download. Für jedes Abonnement können Sie einen eigenen Übersetzungsmodus wählen.

RSSrd verwendet Google ML Kit zur Spracherkennung und Übersetzung auf dem Gerät. Standardmäßig lädt es Sprachmodelle erstmals über WLAN herunter. Danach ist die Übersetzung offline verfügbar. Sie können zum Original zurückkehren oder beide Versionen anzeigen. Im Bereich **Speicher** können Sie gespeicherte Übersetzungen und heruntergeladene Sprachmodelle separat löschen.

### Aktualisierungen und Benachrichtigungen

- Aktualisieren Sie den Feed manuell, nach Zeitplan, in regelmäßigen Abständen oder beim Öffnen der App, wenn das festgelegte Intervall verstrichen ist.
- Wählen Sie WLAN, mobile Daten oder beide Verbindungsarten für Hintergrundaktualisierungen.
- Aktivieren Sie Benachrichtigungen nur für die gewünschten Abonnements.
- Wenn eine Quelle nicht aktualisiert wird, liegen möglicherweise Einschränkungen Ihres Internetanbieters vor.

## Daten und Sicherungskopien

RSSrd speichert Ihre Bibliothek lokal. Beim Aktualisieren stellt die App eine Verbindung zu den ausgewählten Websites und Bildservern her. Zum Herunterladen von Sprachmodellen ist der Zugriff auf Google-Dienste erforderlich.

| Was gesichert werden kann | Wo zu finden |
| --- | --- |
| Abonnements und Ordner im OPML-Format | Quellen |
| App-Einstellungen | Einstellungen → Einstellungssicherung |
| Artikel, Abonnements, Lesezeichen und Leseverlauf | Speicher → Inhalte exportieren |
| Tägliche Sicherung | Einstellungen → Tägliche Sicherung |

Exportieren Sie vor der Neuinstallation der App Ihre Einstellungen und Inhalte in einen Ordner außerhalb der App. Beim Import werden die entsprechenden vorhandenen Daten ersetzt. OPML eignet sich zur Übertragung von Abonnements, enthält aber nicht die Artikel selbst. Sie müssen die Sprachmodelle erneut herunterladen.

Unter **Speicher** können Sie den Speicherbedarf gelesener und ungelesener Inhalte prüfen, Aufbewahrungsfristen festlegen und sehen, welche Artikel zur Bereinigung vorgesehen sind.

## Einschränkungen

- Telegram-Kanäle müssen öffentlich sein. Private Kanäle und die Anmeldung mit einem Konto werden nicht unterstützt.
- Bei Websites ohne RSS und der Überwachung von Seitenänderungen verarbeitet RSSrd das vom Server zurückgegebene HTML. Inhalte, die erst nach der Ausführung von JavaScript erscheinen, sind möglicherweise nicht verfügbar.
- Die Überwachung von Seitenänderungen unterstützt einfache CSS-Selektoren. Zähler, Uhren und Werbeblöcke können unnötige Aktualisierungen auslösen. Begrenzen Sie den überwachten Bereich auf das relevante Element.
- RSSrd ruft pro Anfrage bis zu 60 Einträge aus einem einzelnen Feed ab.

## APK-Überprüfung

Am 20. Dezember 2026 stufte keine der 67 Prüf-Engines die Datei als schädlich ein (0/67).

- [VirusTotal – 0/67](https://www.virustotal.com/gui/file/d28fbe5f337a09344f691375c60fd35eb85ad56f6d7cfbfdce0d92d411b15c3a?nocache=1)
- APK: `RSSrd v1.0.1.apk` · 71.053.011 Bytes
- SHA-256: `d28fbe5f337a09344f691375c60fd35eb85ad56f6d7cfbfdce0d92d411b15c3a`


## Neuigkeiten

[GitHub-Releases](https://github.com/ipbatman/RSSrd/releases) · [Fehler melden](https://github.com/ipbatman/RSSrd/issues) · [❤️ Projekt unterstützen](https://boosty.to/ipbatman/donate)
