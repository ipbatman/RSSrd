# RSSrd

[English](../README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · **Italiano** · [Português](README.pt.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [فارسی](README.fa.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

**RSSrd 1.0.1** è un lettore di notizie e un centro di informazioni tutto in uno. Riunisci gli abbonamenti in un unico feed, scarica articoli con immagini e leggili offline. RSSrd non richiede né un account né un server proprio.

## Avvio rapido

1. Apri il menu laterale e seleziona **Fonti → + Aggiungi fonte**.
2. Seleziona il tipo di fonte:
    1. RSS, Atom e JSON Feed, con rilevamento automatico
    2. JSON Feed
    3. Sito web senza RSS
    4. Monitoraggio delle modifiche della pagina
    5. Google News
3. Inserisci l'indirizzo del sito web, del feed o del canale. Puoi specificare un nome e una cartella.
4. Scegli se scaricare il testo completo degli articoli, le immagini e le traduzioni. Salva l'abbonamento.
5. Torna al feed e tocca il pulsante di aggiornamento. La scheda **Tutti** mostra gli articoli di tutte le fonti attivate. Tocca l'icona di una fonte per aprirne il feed individuale.

Per trasferire gli abbonamenti da un altro lettore, importa un file OPML nella sezione **Fonti**.

## Fonti

| Tipo | Esempio | Contenuto disponibile |
| --- | --- | --- |
| RSS e Atom | URL del feed o del sito web | Notizie, post di blog e link agli articoli originali |
| JSON Feed | `https://www.jsonfeed.org/feed.json` | Pubblicazioni nei formati JSON Feed 1 e 1.1 |
| Telegram | `@telegram` o `https://t.me/s/telegram` | Testo e prima immagine disponibile dall'anteprima pubblica del canale |
| Sito web senza RSS | `https://www.python.org/blogs/` | Nuovi articoli individuati tramite i link della pagina |
| Modifiche della pagina | URL della pagina e selettore CSS facoltativo | Istantanee del testo con link cliccabili |
| Google News | `esplorazione spaziale` o URL di un feed di Google News | Titoli, descrizioni e link per argomento o regione |

### Siti web senza RSS o monitoraggio delle modifiche della pagina

Scegli **Sito web senza RSS** se una pagina contiene regolarmente link a nuovi articoli. Ad esempio, il selettore `.news a` limita la ricerca ai link all'interno di un elemento con la classe `news`.

Scegli **Modifiche della pagina** se vuoi seguire le modifiche allo stesso URL. Al primo controllo RSSrd salva la versione iniziale. Durante i controlli successivi riceverai una nuova scheda se il testo o l'URL di un link cambia. La versione precedente rimane disponibile fino alla pulizia. Tocca un link nell'istantanea per aprirlo nel browser predefinito.

Per monitorare il prezzo di un prodotto puoi specificare `#price` o `.product .price` se il sito utilizza tale markup. Per ricevere avvisi, attiva le notifiche nelle impostazioni della fonte e concedi l'autorizzazione alle notifiche in Android.

## Screenshot

| Vista standard | Vista compatta |
| --- | --- |
| <img src="../images/rssrd.webp" width="270" alt="Vista standard RSSrd"> | <img src="../images/rssrd_02.webp" width="270" alt="Vista compatta RSSrd"> |

| Vista estesa | Impostazioni del tema e della lingua |
| --- | --- |
| <img src="../images/rssrd_03.webp" width="270" alt="Vista estesa RSSrd"> | <img src="../images/rssrd_04.webp" width="270" alt="Impostazioni del tema e della lingua RSSrd"> |

| Tema chiaro |  |
| --- | --- |
| <img src="../images/rssrd_05.webp" width="270" alt="Tema chiaro RSSrd"> |  |

## Funzionalità

### Feed e lettura

- Passa da una fonte all'altra tramite le icone con il contatore degli articoli non letti.
- Organizza gli abbonamenti in cartelle, cerca articoli e ordinali dal più recente al più vecchio o viceversa.
- Configura filtri per parole chiave ed escludi gli articoli duplicati.
- Scorri per passare da un articolo all'altro. Quando riapri un articolo, riprendi la lettura dalla posizione salvata.
- Personalizza la dimensione del carattere, l'allineamento del testo, il tema e il colore di accento. L'interfaccia supporta 21 lingue (inglese, tedesco, spagnolo, francese, italiano, portoghese, olandese, polacco, ucraino, turco, arabo, russo, persiano, ebraico, hindi, indonesiano, giapponese, coreano, thailandese, vietnamita e cinese) e 22 varianti di localizzazione, tra cui il cinese semplificato e tradizionale.
- Usa i segnalibri e la cronologia di lettura e apri gli articoli originali nel browser.

### Lettura offline

Attiva il download del testo completo e delle immagini prima di aggiornare il feed. Al termine dei download puoi leggere offline i contenuti salvati. La quantità di testo disponibile dipende da ciò che l'editore rende accessibile ai visitatori del sito web.

Per salvare un singolo articolo senza abbonarti a una fonte, aprilo nel browser e seleziona **Condividi → RSSrd**. Troverai il contenuto salvato nella sezione **Articoli singoli**.

### Traduzione

In **Impostazioni → Traduzione**, seleziona la lingua di destinazione e quando avviare la traduzione. Sono disponibili tre modalità: su richiesta, all'apertura e al download. Puoi scegliere una modalità distinta per ogni abbonamento.

RSSrd utilizza Google ML Kit per rilevare la lingua e tradurre sul dispositivo. Per impostazione predefinita scarica i modelli linguistici per la prima volta tramite Wi-Fi. In seguito la traduzione è disponibile offline. Puoi tornare all'originale o visualizzare entrambe le versioni. Nella sezione **Archiviazione** puoi eliminare separatamente le traduzioni salvate e i modelli linguistici scaricati.

### Aggiornamenti e notifiche

- Aggiorna il feed manualmente, secondo una pianificazione, a intervalli regolari o all'apertura dell'app se è trascorso l'intervallo specificato.
- Scegli Wi-Fi, dati mobili o entrambi i tipi di connessione per gli aggiornamenti in background.
- Attiva le notifiche solo per gli abbonamenti di cui hai bisogno.
- Se una fonte non si aggiorna, potrebbero esserci restrizioni imposte dal tuo provider Internet.

## Dati e backup

RSSrd archivia la tua libreria in locale. Durante l'aggiornamento, l'app si connette ai siti web e ai server delle immagini selezionati. Il download dei modelli linguistici richiede l'accesso ai servizi Google.

| Cosa salvare nel backup | Dove trovarlo |
| --- | --- |
| Abbonamenti e cartelle in formato OPML | Fonti |
| Impostazioni dell'app | Impostazioni → Backup delle impostazioni |
| Articoli, abbonamenti, segnalibri e cronologia di lettura | Archiviazione → Esporta contenuti |
| Backup giornaliero | Impostazioni → Backup giornaliero |

Prima di reinstallare l'app, esporta le impostazioni e i contenuti in una cartella esterna all'app. L'importazione sostituisce i dati esistenti corrispondenti. OPML è adatto al trasferimento degli abbonamenti ma non contiene gli articoli stessi. Dovrai scaricare nuovamente i modelli linguistici.

In **Archiviazione** puoi verificare lo spazio occupato dai contenuti letti e non letti, configurare i periodi di conservazione e vedere quali articoli sono idonei alla pulizia.

## Limitazioni

- I canali Telegram devono essere pubblici. I canali privati e l'accesso tramite account non sono supportati.
- Per i siti web senza RSS e il monitoraggio delle modifiche della pagina, RSSrd elabora l'HTML restituito dal server. I contenuti che appaiono solo dopo l'esecuzione di JavaScript potrebbero non essere disponibili.
- Il monitoraggio delle modifiche della pagina supporta selettori CSS semplici. Contatori, orologi e blocchi pubblicitari possono causare aggiornamenti inutili. Limita l'area monitorata all'elemento pertinente.
- RSSrd recupera fino a 60 voci da un singolo feed per richiesta.

## Verifica dell'APK

Il 20 dicembre 2026, nessuno dei 67 motori ha segnalato il file come dannoso (0/67).

- [VirusTotal – 0/67](https://www.virustotal.com/gui/file/d28fbe5f337a09344f691375c60fd35eb85ad56f6d7cfbfdce0d92d411b15c3a?nocache=1)
- APK: `RSSrd v1.0.1.apk` · 71.053.011 byte
- SHA-256: `d28fbe5f337a09344f691375c60fd35eb85ad56f6d7cfbfdce0d92d411b15c3a`


## Novità

[Versioni su GitHub](https://github.com/ipbatman/RSSrd/releases) · [Segnala un bug](https://github.com/ipbatman/RSSrd/issues) · [❤️ Sostieni il progetto](https://boosty.to/ipbatman/donate)
