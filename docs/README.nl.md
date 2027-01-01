# RSSrd

[English](../README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Português](README.pt.md) · **Nederlands** · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [فارسی](README.fa.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

**RSSrd 1.1.1** is een nieuwslezer en een alles-in-één informatiecentrum. Breng uw abonnementen samen in één feed, download artikelen met afbeeldingen en lees ze offline. RSSrd vereist geen account of eigen server.

De app gebruikt een native Android-interface en ondersteunt offline machinevertaling, lokale gegevensopslag en automatische back-ups. RSSrd vereist geen registratie of eigen server.

## Snel aan de slag

1. Open het zijmenu en selecteer **Bronnen → + Bron toevoegen**.
2. Selecteer het brontype:
    1. RSS, Atom en JSON Feed, met automatische detectie
    2. JSON Feed
    3. Website zonder RSS
    4. Paginawijzigingen volgen
    5. Google News
    6. Openbare Telegram-kanalen
3. Voer het adres van de website, feed of het kanaal in. Geef desgewenst een naam en map op.
4. Kies of u de volledige artikeltekst, afbeeldingen en vertalingen wilt downloaden. Sla het abonnement op.
5. Ga terug naar de feed en tik op de vernieuwingsknop. Het tabblad **Alles** toont artikelen van alle ingeschakelde bronnen. Tik op een bronpictogram om de afzonderlijke feed te openen.

Importeer een OPML-bestand in het gedeelte **Bronnen** om abonnementen uit een andere lezer over te zetten.

## Bronnen

| Type | Voorbeeld | Beschikbare inhoud |
| --- | --- | --- |
| RSS en Atom | URL van feed of website | Nieuws, blogberichten en links naar oorspronkelijke artikelen |
| JSON Feed | `https://www.jsonfeed.org/feed.json` | Berichten in JSON Feed-formaten 1 en 1.1 |
| Telegram | `@telegram` of `https://t.me/s/telegram` | Tekst en de eerste beschikbare afbeelding uit het openbare kanaalvoorbeeld |
| Website zonder RSS | `https://www.python.org/blogs/` | Nieuwe artikelen die via links op de pagina zijn gevonden |
| Paginawijzigingen | Pagina-URL en optionele CSS-selector | Momentopnamen van tekst met klikbare links |
| Google News | `ruimteonderzoek` of een Google News-feed-URL | Koppen, beschrijvingen en links per onderwerp of regio |

### Websites zonder RSS of paginawijzigingen volgen

Kies **Website zonder RSS** als een pagina regelmatig links naar nieuwe artikelen bevat. De selector `.news a` beperkt de zoekopdracht bijvoorbeeld tot links in een element met de klasse `news`.

Kies **Paginawijzigingen** als u wijzigingen op dezelfde URL wilt volgen. Bij de eerste controle slaat RSSrd de beginversie op. Bij volgende controles ontvangt u een nieuwe kaart als de tekst of een link-URL verandert. De vorige versie blijft beschikbaar tot het opschonen. Tik op een link in een momentopname om deze in uw standaardbrowser te openen.

Om een productprijs te volgen, kunt u `#price` of `.product .price` opgeven als de website die opmaak gebruikt. Schakel meldingen in bij de broninstellingen en verleen in Android toestemming voor meldingen om waarschuwingen te ontvangen.

## Schermafbeeldingen

| Standaardweergave | Compacte weergave |
| --- | --- |
| <img src="../images/rssrd.webp" width="270" alt="Standaardweergave RSSrd"> | <img src="../images/rssrd_02.webp" width="270" alt="Compacte weergave RSSrd"> |

| Uitgebreide weergave | Thema- en taalinstellingen |
| --- | --- |
| <img src="../images/rssrd_03.webp" width="270" alt="Uitgebreide weergave RSSrd"> | <img src="../images/rssrd_04.webp" width="270" alt="Thema- en taalinstellingen RSSrd"> |

| Licht thema |  |
| --- | --- |
| <img src="../images/rssrd_05.webp" width="270" alt="Licht thema RSSrd"> |  |

## Functies

### Feed en lezen

- Wissel tussen bronnen via pictogrammen met tellers voor ongelezen artikelen.
- Orden abonnementen in mappen, zoek artikelen en sorteer ze van nieuw naar oud of omgekeerd.
- Configureer trefwoordfilters en sluit dubbele artikelen uit.
- Veeg om tussen artikelen te wisselen. Ga bij het opnieuw openen van een artikel verder vanaf de opgeslagen leespositie.
- Pas lettergrootte, tekstuitlijning, thema en accentkleur aan. De interface ondersteunt 21 talen (Engels, Duits, Spaans, Frans, Italiaans, Portugees, Nederlands, Pools, Oekraïens, Turks, Arabisch, Russisch, Perzisch, Hebreeuws, Hindi, Indonesisch, Japans, Koreaans, Thais, Vietnamees en Chinees) en 22 lokalisatievarianten, waaronder vereenvoudigd en traditioneel Chinees.
- Gebruik bladwijzers en leesgeschiedenis en open de oorspronkelijke artikelen in uw browser.
- Native artikelweergave.
- Afbeeldingen op volledig scherm bekijken.

### Offline lezen

Schakel het downloaden van volledige teksten en afbeeldingen in voordat u de feed vernieuwt. Zodra de downloads zijn voltooid, kunt u opgeslagen inhoud offline lezen. De hoeveelheid beschikbare tekst hangt af van wat de uitgever aan websitebezoekers beschikbaar stelt.

Om een afzonderlijk artikel op te slaan zonder abonnement op een bron, opent u het in uw browser en selecteert u **Delen → RSSrd**. U vindt de opgeslagen inhoud in het gedeelte **Afzonderlijke artikelen**.

### Vertaling

Selecteer onder **Instellingen → Vertaling** uw doeltaal en wanneer de vertaling moet beginnen. Er zijn drie modi: op verzoek, bij openen en bij downloaden. U kunt per abonnement een afzonderlijke vertaalmodus kiezen.

RSSrd gebruikt Google ML Kit voor taaldetectie en vertaling op het apparaat. Standaard downloadt de app taalmodellen de eerste keer via wifi. Daarna is vertaling offline beschikbaar. U kunt terugkeren naar het origineel of beide versies weergeven. In het gedeelte **Opslag** kunt u opgeslagen vertalingen en gedownloade taalmodellen afzonderlijk verwijderen. Wanneer een internetverbinding beschikbaar is, wordt online vertaling gebruikt.

### Updates en meldingen

- Vernieuw de feed handmatig, volgens een schema, met regelmatige tussenpozen of bij het openen van de app als het opgegeven interval is verstreken.
- Kies wifi, mobiele data of beide verbindingstypen voor updates op de achtergrond.
- Schakel meldingen alleen in voor de abonnementen waarvoor u ze nodig hebt.
- Parallelle updates.
- Als een bron niet wordt bijgewerkt, zijn er beperkingen van de provider.

## Gegevens en back-ups

RSSrd slaat uw bibliotheek lokaal op in een SQLite-database. Opgeslagen artikelen, afbeeldingen, vertalingen, bladwijzers en leesgeschiedenis zijn offline beschikbaar.

| Wat bewaren in een back-up | Waar te vinden |
| --- | --- |
| Abonnementen en mappen in OPML-formaat | Opslag → OPML |
| App-instellingen | Opslag → Instellingen |
| Artikelen, abonnementen, bladwijzers en leesgeschiedenis | Opslag → Inhoud |
| Dagelijkse back-up | Opslag → Dagelijkse back-up |

Exporteer uw instellingen en inhoud naar een map buiten de app voordat u de app opnieuw installeert. Bij het importeren worden de overeenkomstige bestaande gegevens vervangen. OPML is geschikt voor het overzetten van abonnementen, maar bevat niet de artikelen zelf. U moet de taalmodellen opnieuw downloaden.

Onder **Opslag** kunt u controleren hoeveel ruimte gelezen en ongelezen inhoud inneemt, bewaartermijnen instellen en zien welke artikelen in aanmerking komen voor opschoning.

## Beperkingen

- Telegram-kanalen moeten een toegankelijke openbare voorbeeldweergave hebben. Privékanalen en aanmelding met een Telegram-account worden niet ondersteund.
- Voor websites zonder RSS en het volgen van paginawijzigingen verwerkt RSSrd de HTML die de server terugstuurt. Inhoud die pas na het uitvoeren van JavaScript verschijnt, is mogelijk niet beschikbaar.
- De volledigheid van gedownloade artikelen hangt af van de beschikbaarheid van de oorspronkelijke inhoud en de beperkingen van de uitgever.
- Wanneer u voor het eerst een RSS- of Atom-bron toevoegt, downloadt de app maximaal 60 artikelen. Latere updates ondersteunen paginering als de bron de bijbehorende links aanbiedt.
- De beschikbaarheid van afzonderlijke bronnen hangt af van de internetverbinding, regionale beperkingen en VPN-instellingen.
- Voor offline vertaling moeten taalmodellen vooraf worden gedownload.
- Android kan updates op de achtergrond en back-ups uitstellen om de batterij te sparen.
- De minimaal ondersteunde versie van het besturingssysteem is Android 8.0.

## Nieuw in versie 1.1.1 ten opzichte van 1.0.31

- Nieuwe bronnen van sociale media: X, Truth Social
- Door gebruikers gedefinieerde extractiesjablonen: JSON, CSS-selectors
- Centraal downloaden van sjablonen via GitHub
- Lokale vertaalfuncties zijn vanwege onvoldoende kwaliteit verwijderd. Alleen Google Translate zonder API-sleutel blijft beschikbaar
- Video-ondersteuning: Telegram en webpagina’s
- Talrijke cosmetische wijzigingen

## Nieuw in versie 1.0.31 ten opzichte van 1.0.1

### Interface en lezen

- Native Android-interface in Kotlin.
- Volledige verwijdering van WebView en de JavaScript-interface.
- Vernieuwde artikelweergave.
- Vloeiende animaties bij het wisselen tussen artikelen.
- Verbeterde weergave van koppen, alinea’s, lijsten, citaten, tabellen en broncode.
- Inzoomen op afbeeldingen met gebaren.
- Originele afbeeldingen opslaan voor offline weergave.
- Gesynchroniseerde aanpassing van de lettergrootte van artikelkoppen en hoofdtekst.
- Verbeterde mechanismen om artikelen als gelezen te markeren.
- Vernieuwde onderdelen Bronnen, Instellingen en Opslag.

### Prestaties

- Aanzienlijk snellere koude start van de app.
- Laden van feedkaarten per pagina.
- Gebruik van RecyclerView voor het weergeven van artikelen.
- Geoptimaliseerd gebruik van RAM en grafisch geheugen.
- Uitgestelde initialisatie van onderdelen.
- Geoptimaliseerde caching en decodering van afbeeldingen.
- Minder belasting van de hoofdthread van de app.

### Netwerk

- Parallel bijwerken van bronnen.
- Adaptieve netwerktime-outs.
- Verbeterde werking bij gebruik van een VPN.
- Afhandeling van tijdelijke TLS-fouten.
- Beperking van ineffectieve verbindingspogingen.
- Ondersteuning voor paginering van RSS en Atom.
- Verbeterde verwerking van openbare Telegram-kanalen.
- Grotere maximale omvang van gedownloade teksten.
- Minder herhaalde downloads en internetverkeer.

### Gegevensopslag

- Overgang naar lokale bibliotheekopslag in SQLite.
- Volledige tekst doorzoeken in opgeslagen artikelen.
- Geoptimaliseerd lezen en schrijven van gegevens.
- Deduplicatie van afbeeldingen.
- Afbeeldingen downloaden op de achtergrond voor offline lezen.
- Streamingimport en -export van grote bibliotheken.
- Verbeterde gegevensbescherming tijdens app-updates.
- Bescherming tegen massale verwijdering van artikelen.
- Voorbeeldweergave van automatische opschoning.
- Diagram van het opslaggebruik inclusief afbeeldingen.
- Verbeterde dagelijkse back-ups.

### Vertaling

- Geoptimaliseerde taaldetectie van artikelen.
- Verbeterde caching van vertalingen.
- Geoptimaliseerd gebruik van Google ML Kit.
- Ondersteuning voor een extra online vertaler.
- Behoud van offline vertaling.

### App-grootte

- Codeoptimalisatie met R8.
- Verwijdering van ongebruikte bronnen.
- Compressie van native bibliotheken.
- Ondersteuning voor afzonderlijke installatiebestanden voor ARM64, ARM32, x86 en x86_64.
- Behoud van het universele installatiebestand.

### Stabiliteit en diagnostiek

- Uitgebreide diagnostiek van netwerkverbindingen.
- Meting van de opstartsnelheid en snelheid van het openen van artikelen.
- Monitoring van RAM- en grafisch geheugengebruik.
- Meting van de vloeiendheid van interface en animaties.
- Afzonderlijke registratie van dataverkeer voor feeds, teksten en afbeeldingen.
- Belastingtests van grote bibliotheken.
- Controle van gegevensmigratie en herstel van back-ups.
- Geautomatiseerde compatibiliteitstests met Android 8 en Android 15.

## APK-verificatie

Op 1 januari 2027 merkte geen van de 68 engines het bestand als schadelijk aan (0/68).

- [VirusTotal – 0/68](https://www.virustotal.com/gui/file/11d1ff582bfcd20b4db4020a0b80072a7c68081fc9f62711aff8554446856f91?nocache=1)
- APK: `RSSrd v1.1.1.apk` · 3.712.003 bytes
- SHA-256: `11d1ff582bfcd20b4db4020a0b80072a7c68081fc9f62711aff8554446856f91`


## Wat is er nieuw

[GitHub-releases](https://github.com/ipbatman/RSSrd/releases) · [Een fout melden](https://github.com/ipbatman/RSSrd/issues) · [❤️ Steun het project](https://boosty.to/ipbatman/donate)
