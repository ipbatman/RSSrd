# RSSrd

[English](../README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · **Italiano** · [Português](README.pt.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [فارسی](README.fa.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

**RSSrd 1.1.1** è un lettore di notizie e un centro di informazioni tutto in uno. Riunisci gli abbonamenti in un unico feed, scarica articoli con immagini e leggili offline. RSSrd non richiede né un account né un server proprio.

L’app usa un’interfaccia Android nativa e supporta la traduzione automatica offline, l’archiviazione locale dei dati e i backup automatici. RSSrd non richiede registrazione né un server proprio.

## Avvio rapido

1. Apri il menu laterale e seleziona **Fonti → + Aggiungi fonte**.
2. Seleziona il tipo di fonte:
    1. RSS, Atom e JSON Feed, con rilevamento automatico
    2. JSON Feed
    3. Sito web senza RSS
    4. Monitoraggio delle modifiche della pagina
    5. Google News
    6. Canali Telegram pubblici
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
- Visualizzatore di articoli nativo.
- Visualizzazione delle immagini a schermo intero.

### Lettura offline

Attiva il download del testo completo e delle immagini prima di aggiornare il feed. Al termine dei download puoi leggere offline i contenuti salvati. La quantità di testo disponibile dipende da ciò che l'editore rende accessibile ai visitatori del sito web.

Per salvare un singolo articolo senza abbonarti a una fonte, aprilo nel browser e seleziona **Condividi → RSSrd**. Troverai il contenuto salvato nella sezione **Articoli singoli**.

### Traduzione

In **Impostazioni → Traduzione**, seleziona la lingua di destinazione e quando avviare la traduzione. Sono disponibili tre modalità: su richiesta, all'apertura e al download. Puoi scegliere una modalità distinta per ogni abbonamento.

RSSrd utilizza Google ML Kit per rilevare la lingua e tradurre sul dispositivo. Per impostazione predefinita scarica i modelli linguistici per la prima volta tramite Wi-Fi. In seguito la traduzione è disponibile offline. Puoi tornare all'originale o visualizzare entrambe le versioni. Nella sezione **Archiviazione** puoi eliminare separatamente le traduzioni salvate e i modelli linguistici scaricati. Quando è disponibile una connessione Internet, viene utilizzata la traduzione online.

### Aggiornamenti e notifiche

- Aggiorna il feed manualmente, secondo una pianificazione, a intervalli regolari o all'apertura dell'app se è trascorso l'intervallo specificato.
- Scegli Wi-Fi, dati mobili o entrambi i tipi di connessione per gli aggiornamenti in background.
- Attiva le notifiche solo per gli abbonamenti di cui hai bisogno.
- Aggiornamenti in parallelo.
- Se una fonte non si aggiorna, sono presenti restrizioni imposte dal provider.

## Dati e backup

RSSrd archivia la tua libreria localmente in un database SQLite. Articoli salvati, immagini, traduzioni, segnalibri e cronologia di lettura sono disponibili offline.

| Cosa salvare nel backup | Dove trovarlo |
| --- | --- |
| Abbonamenti e cartelle in formato OPML | Archiviazione → OPML |
| Impostazioni dell'app | Archiviazione → Impostazioni |
| Articoli, abbonamenti, segnalibri e cronologia di lettura | Archiviazione → Contenuti |
| Backup giornaliero | Archiviazione → Backup giornaliero |

Prima di reinstallare l'app, esporta le impostazioni e i contenuti in una cartella esterna all'app. L'importazione sostituisce i dati esistenti corrispondenti. OPML è adatto al trasferimento degli abbonamenti ma non contiene gli articoli stessi. Dovrai scaricare nuovamente i modelli linguistici.

In **Archiviazione** puoi verificare lo spazio occupato dai contenuti letti e non letti, configurare i periodi di conservazione e vedere quali articoli sono idonei alla pulizia.

## Limitazioni

- I canali Telegram devono avere un’anteprima pubblica accessibile. I canali privati e l’autenticazione tramite account Telegram non sono supportati.
- Per i siti web senza RSS e il monitoraggio delle modifiche della pagina, RSSrd elabora l'HTML restituito dal server. I contenuti che appaiono solo dopo l'esecuzione di JavaScript potrebbero non essere disponibili.
- La completezza degli articoli scaricati dipende dalla disponibilità dei contenuti originali e dalle restrizioni dell’editore.
- Quando si aggiunge per la prima volta una fonte RSS o Atom, l’app scarica fino a 60 articoli. Gli aggiornamenti successivi supportano la paginazione se la fonte fornisce i link corrispondenti.
- La disponibilità delle singole fonti dipende dalla connessione Internet, dalle restrizioni regionali e dalle impostazioni VPN.
- La traduzione offline richiede il download preventivo dei modelli linguistici.
- Android può rinviare gli aggiornamenti in background e i backup per risparmiare batteria.
- La versione minima del sistema operativo supportata è Android 8.0.

## Novità della versione 1.1.1 rispetto alla 1.0.31

- Nuove fonti social: X, Truth Social
- Modelli di estrazione personalizzati: JSON, selettori CSS
- Download centralizzato dei modelli da GitHub
- Rimossi i traduttori locali per la qualità insoddisfacente, mantenendo solo Google Translate senza chiave API
- Supporto video: Telegram e pagine web
- Numerose modifiche estetiche

## Novità della versione 1.0.31 rispetto alla 1.0.1

### Interfaccia e lettura

- Interfaccia Android nativa in Kotlin.
- Rimozione completa di WebView e dell’interfaccia JavaScript.
- Visualizzatore di articoli riprogettato.
- Animazioni fluide nel passaggio tra articoli.
- Migliore resa di titoli, paragrafi, elenchi, citazioni, tabelle e codice sorgente.
- Zoom delle immagini tramite gesti.
- Salvataggio delle immagini originali per la visualizzazione offline.
- Regolazione sincronizzata della dimensione dei caratteri dei titoli e del corpo degli articoli.
- Meccanismi migliorati per contrassegnare gli articoli come letti.
- Sezioni Fonti, Impostazioni e Archiviazione riprogettate.

### Prestazioni

- Avvio a freddo dell’app significativamente più rapido.
- Caricamento paginato delle schede del feed.
- Utilizzo di RecyclerView per visualizzare gli articoli.
- Uso ottimizzato della RAM e della memoria grafica.
- Inizializzazione differita dei componenti.
- Caching e decodifica delle immagini ottimizzati.
- Carico ridotto sul thread principale dell’app.

### Rete

- Aggiornamento parallelo delle fonti.
- Timeout di rete adattivi.
- Funzionamento migliorato con VPN.
- Gestione degli errori TLS temporanei.
- Limitazione dei tentativi di connessione inefficaci.
- Supporto della paginazione RSS e Atom.
- Gestione migliorata dei canali Telegram pubblici.
- Aumento della dimensione massima dei testi scaricati.
- Riduzione dei download ripetuti e del traffico Internet.

### Archiviazione dei dati

- Passaggio all’archiviazione locale della libreria in SQLite.
- Ricerca full-text negli articoli salvati.
- Lettura e scrittura dei dati ottimizzate.
- Deduplicazione delle immagini.
- Download delle immagini in background per la lettura offline.
- Importazione ed esportazione in streaming di grandi librerie.
- Maggiore protezione dei dati durante gli aggiornamenti dell’app.
- Protezione dall’eliminazione in massa degli articoli.
- Anteprima della pulizia automatica.
- Grafico dell’utilizzo dello spazio di archiviazione che include le immagini.
- Backup giornalieri migliorati.

### Traduzione

- Rilevamento ottimizzato della lingua degli articoli.
- Caching delle traduzioni migliorato.
- Uso ottimizzato di Google ML Kit.
- Supporto di un traduttore online aggiuntivo.
- Mantenimento della traduzione offline.

### Dimensioni dell’app

- Ottimizzazione del codice tramite R8.
- Rimozione delle risorse inutilizzate.
- Compressione delle librerie native.
- Supporto di file di installazione separati per ARM64, ARM32, x86 e x86_64.
- Mantenimento del file di installazione universale.

### Stabilità e diagnostica

- Diagnostica estesa delle connessioni di rete.
- Misurazione della velocità di avvio dell’app e di apertura degli articoli.
- Monitoraggio dell’uso della RAM e della memoria grafica.
- Misurazione della fluidità dell’interfaccia e delle animazioni.
- Conteggio separato del traffico per feed, testi e immagini.
- Test di carico con grandi librerie.
- Verifica della migrazione dei dati e del ripristino dei backup.
- Test automatici di compatibilità con Android 8 e Android 15.

## Verifica dell'APK

Il 1° gennaio 2027, nessuno dei 68 motori ha segnalato il file come dannoso (0/68).

- [VirusTotal – 0/68](https://www.virustotal.com/gui/file/11d1ff582bfcd20b4db4020a0b80072a7c68081fc9f62711aff8554446856f91?nocache=1)
- APK: `RSSrd v1.1.1.apk` · 3.712.003 byte
- SHA-256: `11d1ff582bfcd20b4db4020a0b80072a7c68081fc9f62711aff8554446856f91`


## Novità

[Versioni su GitHub](https://github.com/ipbatman/RSSrd/releases) · [Segnala un bug](https://github.com/ipbatman/RSSrd/issues) · [❤️ Sostieni il progetto](https://boosty.to/ipbatman/donate)
