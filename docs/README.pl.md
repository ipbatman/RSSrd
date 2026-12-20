# RSSrd

[English](../README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [Nederlands](README.nl.md) · **Polski** · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [فارسی](README.fa.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

**RSSrd 1.0.1** to czytnik wiadomości i wszechstronne centrum informacji. Zbierz subskrypcje w jednym kanale, pobieraj artykuły wraz z obrazami i czytaj je offline. RSSrd nie wymaga konta ani własnego serwera.

## Szybki start

1. Otwórz menu boczne i wybierz **Źródła → + Dodaj źródło**.
2. Wybierz typ źródła:
    1. RSS, Atom i JSON Feed z automatycznym wykrywaniem
    2. JSON Feed
    3. Witryna bez RSS
    4. Monitorowanie zmian strony
    5. Google News
3. Wprowadź adres witryny, kanału informacyjnego lub kanału. Opcjonalnie podaj nazwę i folder.
4. Wybierz, czy pobierać pełną treść artykułów, obrazy i tłumaczenia. Zapisz subskrypcję.
5. Wróć do kanału informacyjnego i naciśnij przycisk odświeżania. Karta **Wszystkie** wyświetla artykuły ze wszystkich włączonych źródeł. Naciśnij ikonę źródła, aby otworzyć jego osobny kanał.

Aby przenieść subskrypcje z innego czytnika, zaimportuj plik OPML w sekcji **Źródła**.

## Źródła

| Typ | Przykład | Dostępna treść |
| --- | --- | --- |
| RSS i Atom | Adres URL kanału lub witryny | Wiadomości, wpisy na blogach i odnośniki do oryginalnych artykułów |
| JSON Feed | `https://www.jsonfeed.org/feed.json` | Wpisy w formatach JSON Feed 1 i 1.1 |
| Telegram | `@telegram` lub `https://t.me/s/telegram` | Tekst i pierwszy dostępny obraz z publicznego podglądu kanału |
| Witryna bez RSS | `https://www.python.org/blogs/` | Nowe artykuły wykryte za pomocą odnośników na stronie |
| Zmiany strony | Adres URL strony i opcjonalny selektor CSS | Migawki tekstu z klikalnymi odnośnikami |
| Google News | `badania kosmosu` lub adres URL kanału Google News | Nagłówki, opisy i odnośniki według tematu lub regionu |

### Witryny bez RSS lub monitorowanie zmian strony

Wybierz **Witryna bez RSS**, jeśli strona regularnie zawiera odnośniki do nowych artykułów. Na przykład selektor `.news a` ogranicza wyszukiwanie do odnośników wewnątrz elementu z klasą `news`.

Wybierz **Zmiany strony**, jeśli chcesz śledzić zmiany pod tym samym adresem URL. Podczas pierwszego sprawdzenia RSSrd zapisuje wersję początkową. Przy kolejnych sprawdzeniach otrzymasz nową kartę, jeśli zmieni się tekst lub adres URL odnośnika. Poprzednia wersja pozostaje dostępna do czasu czyszczenia. Naciśnij odnośnik w migawce, aby otworzyć go w domyślnej przeglądarce.

Aby śledzić cenę produktu, możesz podać `#price` lub `.product .price`, jeśli witryna używa takiego kodu znaczników. Aby otrzymywać alerty, włącz powiadomienia w ustawieniach źródła i przyznaj uprawnienie do powiadomień w Androidzie.

## Zrzuty ekranu

| Widok standardowy | Widok kompaktowy |
| --- | --- |
| <img src="../images/rssrd.webp" width="270" alt="Widok standardowy RSSrd"> | <img src="../images/rssrd_02.webp" width="270" alt="Widok kompaktowy RSSrd"> |

| Widok rozszerzony | Ustawienia motywu i języka |
| --- | --- |
| <img src="../images/rssrd_03.webp" width="270" alt="Widok rozszerzony RSSrd"> | <img src="../images/rssrd_04.webp" width="270" alt="Ustawienia motywu i języka RSSrd"> |

| Jasny motyw |  |
| --- | --- |
| <img src="../images/rssrd_05.webp" width="270" alt="Jasny motyw RSSrd"> |  |

## Funkcje

### Kanał i czytanie

- Przełączaj źródła za pomocą ikon z licznikami nieprzeczytanych artykułów.
- Porządkuj subskrypcje w folderach, wyszukuj artykuły i sortuj je od najnowszych do najstarszych lub odwrotnie.
- Konfiguruj filtry słów kluczowych i wykluczaj zduplikowane artykuły.
- Przesuwaj palcem, aby przechodzić między artykułami. Po ponownym otwarciu artykułu wznów czytanie od zapisanej pozycji.
- Dostosuj rozmiar czcionki, wyrównanie tekstu, motyw i kolor akcentu. Interfejs obsługuje 21 języków (angielski, niemiecki, hiszpański, francuski, włoski, portugalski, niderlandzki, polski, ukraiński, turecki, arabski, rosyjski, perski, hebrajski, hindi, indonezyjski, japoński, koreański, tajski, wietnamski i chiński) oraz 22 warianty lokalizacji, w tym chiński uproszczony i tradycyjny.
- Korzystaj z zakładek i historii czytania oraz otwieraj oryginalne artykuły w przeglądarce.

### Czytanie offline

Włącz pobieranie pełnych tekstów i obrazów przed odświeżeniem kanału. Po zakończeniu pobierania możesz czytać zapisaną treść offline. Ilość dostępnego tekstu zależy od tego, co wydawca udostępnia odwiedzającym witrynę.

Aby zapisać pojedynczy artykuł bez subskrybowania źródła, otwórz go w przeglądarce i wybierz **Udostępnij → RSSrd**. Zapisaną treść znajdziesz w sekcji **Pojedyncze artykuły**.

### Tłumaczenie

W sekcji **Ustawienia → Tłumaczenie** wybierz język docelowy i moment rozpoczęcia tłumaczenia. Dostępne są trzy tryby: na żądanie, przy otwieraniu i przy pobieraniu. Możesz wybrać osobny tryb tłumaczenia dla każdej subskrypcji.

RSSrd wykorzystuje Google ML Kit do wykrywania języka i tłumaczenia na urządzeniu. Domyślnie po raz pierwszy pobiera modele językowe przez Wi-Fi. Następnie tłumaczenie jest dostępne offline. Możesz wrócić do oryginału lub wyświetlić obie wersje. W sekcji **Pamięć** możesz osobno usuwać zapisane tłumaczenia i pobrane modele językowe.

### Aktualizacje i powiadomienia

- Odświeżaj kanał ręcznie, według harmonogramu, w regularnych odstępach lub przy otwieraniu aplikacji, jeśli upłynął określony odstęp czasu.
- Wybierz Wi-Fi, dane mobilne lub oba typy połączeń do aktualizacji w tle.
- Włącz powiadomienia tylko dla potrzebnych subskrypcji.
- Jeśli źródło się nie aktualizuje, przyczyną mogą być ograniczenia nałożone przez dostawcę Internetu.

## Dane i kopie zapasowe

RSSrd przechowuje bibliotekę lokalnie. Podczas odświeżania aplikacja łączy się z wybranymi witrynami i serwerami obrazów. Pobranie modeli językowych wymaga dostępu do usług Google.

| Co zapisać w kopii zapasowej | Gdzie znaleźć |
| --- | --- |
| Subskrypcje i foldery w formacie OPML | Źródła |
| Ustawienia aplikacji | Ustawienia → Kopia zapasowa ustawień |
| Artykuły, subskrypcje, zakładki i historia czytania | Pamięć → Eksportuj treść |
| Codzienna kopia zapasowa | Ustawienia → Codzienna kopia zapasowa |

Przed ponowną instalacją aplikacji wyeksportuj ustawienia i treść do folderu poza aplikacją. Import zastępuje odpowiednie istniejące dane. OPML nadaje się do przenoszenia subskrypcji, ale nie zawiera samych artykułów. Modele językowe trzeba pobrać ponownie.

W sekcji **Pamięć** możesz sprawdzić, ile miejsca zajmuje przeczytana i nieprzeczytana treść, ustawić okresy przechowywania i sprawdzić, które artykuły kwalifikują się do czyszczenia.

## Ograniczenia

- Kanały Telegrama muszą być publiczne. Kanały prywatne i logowanie za pomocą konta nie są obsługiwane.
- W przypadku witryn bez RSS i monitorowania zmian strony RSSrd przetwarza HTML zwrócony przez serwer. Treść pojawiająca się dopiero po wykonaniu JavaScript może być niedostępna.
- Monitorowanie zmian strony obsługuje proste selektory CSS. Liczniki, zegary i bloki reklamowe mogą powodować niepotrzebne aktualizacje. Ogranicz monitorowany obszar do odpowiedniego elementu.
- RSSrd pobiera do 60 wpisów z jednego kanału na żądanie.

## Weryfikacja APK

20 grudnia 2026 r. żaden z 67 silników nie oznaczył pliku jako złośliwego (0/67).

- [VirusTotal – 0/67](https://www.virustotal.com/gui/file/d28fbe5f337a09344f691375c60fd35eb85ad56f6d7cfbfdce0d92d411b15c3a?nocache=1)
- APK: `RSSrd v1.0.1.apk` · 71 053 011 bajtów
- SHA-256: `d28fbe5f337a09344f691375c60fd35eb85ad56f6d7cfbfdce0d92d411b15c3a`


## Co nowego

[Wydania na GitHubie](https://github.com/ipbatman/RSSrd/releases) · [Zgłoś błąd](https://github.com/ipbatman/RSSrd/issues) · [❤️ Wesprzyj projekt](https://boosty.to/ipbatman/donate)
