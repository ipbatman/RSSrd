# RSSrd

[English](../README.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [Nederlands](README.nl.md) · **Polski** · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md) · [فارسی](README.fa.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

**RSSrd 1.1.1** to czytnik wiadomości i wszechstronne centrum informacji. Zbierz subskrypcje w jednym kanale, pobieraj artykuły wraz z obrazami i czytaj je offline. RSSrd nie wymaga konta ani własnego serwera.

Aplikacja korzysta z natywnego interfejsu Androida i obsługuje tłumaczenie maszynowe offline, lokalne przechowywanie danych i automatyczne kopie zapasowe. RSSrd nie wymaga rejestracji ani własnego serwera.

## Szybki start

1. Otwórz menu boczne i wybierz **Źródła → + Dodaj źródło**.
2. Wybierz typ źródła:
    1. RSS, Atom i JSON Feed z automatycznym wykrywaniem
    2. JSON Feed
    3. Witryna bez RSS
    4. Monitorowanie zmian strony
    5. Google News
    6. Publiczne kanały Telegrama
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
- Natywna przeglądarka artykułów.
- Wyświetlanie obrazów na pełnym ekranie.

### Czytanie offline

Włącz pobieranie pełnych tekstów i obrazów przed odświeżeniem kanału. Po zakończeniu pobierania możesz czytać zapisaną treść offline. Ilość dostępnego tekstu zależy od tego, co wydawca udostępnia odwiedzającym witrynę.

Aby zapisać pojedynczy artykuł bez subskrybowania źródła, otwórz go w przeglądarce i wybierz **Udostępnij → RSSrd**. Zapisaną treść znajdziesz w sekcji **Pojedyncze artykuły**.

### Tłumaczenie

W sekcji **Ustawienia → Tłumaczenie** wybierz język docelowy i moment rozpoczęcia tłumaczenia. Dostępne są trzy tryby: na żądanie, przy otwieraniu i przy pobieraniu. Możesz wybrać osobny tryb tłumaczenia dla każdej subskrypcji.

RSSrd wykorzystuje Google ML Kit do wykrywania języka i tłumaczenia na urządzeniu. Domyślnie po raz pierwszy pobiera modele językowe przez Wi-Fi. Następnie tłumaczenie jest dostępne offline. Możesz wrócić do oryginału lub wyświetlić obie wersje. W sekcji **Pamięć** możesz osobno usuwać zapisane tłumaczenia i pobrane modele językowe. Gdy połączenie z Internetem jest dostępne, używane jest tłumaczenie online.

### Aktualizacje i powiadomienia

- Odświeżaj kanał ręcznie, według harmonogramu, w regularnych odstępach lub przy otwieraniu aplikacji, jeśli upłynął określony odstęp czasu.
- Wybierz Wi-Fi, dane mobilne lub oba typy połączeń do aktualizacji w tle.
- Włącz powiadomienia tylko dla potrzebnych subskrypcji.
- Równoległe aktualizacje.
- Jeśli źródło się nie aktualizuje, oznacza to ograniczenia narzucone przez dostawcę.

## Dane i kopie zapasowe

RSSrd przechowuje bibliotekę lokalnie w bazie danych SQLite. Zapisane artykuły, obrazy, tłumaczenia, zakładki i historia czytania są dostępne offline.

| Co zapisać w kopii zapasowej | Gdzie znaleźć |
| --- | --- |
| Subskrypcje i foldery w formacie OPML | Pamięć → OPML |
| Ustawienia aplikacji | Pamięć → Ustawienia |
| Artykuły, subskrypcje, zakładki i historia czytania | Pamięć → Treść |
| Codzienna kopia zapasowa | Pamięć → Codzienna kopia zapasowa |

Przed ponowną instalacją aplikacji wyeksportuj ustawienia i treść do folderu poza aplikacją. Import zastępuje odpowiednie istniejące dane. OPML nadaje się do przenoszenia subskrypcji, ale nie zawiera samych artykułów. Modele językowe trzeba pobrać ponownie.

W sekcji **Pamięć** możesz sprawdzić, ile miejsca zajmuje przeczytana i nieprzeczytana treść, ustawić okresy przechowywania i sprawdzić, które artykuły kwalifikują się do czyszczenia.

## Ograniczenia

- Kanały Telegrama muszą mieć dostępny publiczny podgląd. Kanały prywatne i uwierzytelnianie za pomocą konta Telegrama nie są obsługiwane.
- W przypadku witryn bez RSS i monitorowania zmian strony RSSrd przetwarza HTML zwrócony przez serwer. Treść pojawiająca się dopiero po wykonaniu JavaScript może być niedostępna.
- Kompletność pobranych artykułów zależy od dostępności oryginalnych treści i ograniczeń wydawcy.
- Przy pierwszym dodaniu źródła RSS lub Atom aplikacja pobiera do 60 artykułów. Kolejne aktualizacje obsługują stronicowanie, jeśli źródło udostępnia odpowiednie linki.
- Dostępność poszczególnych źródeł zależy od połączenia z Internetem, ograniczeń regionalnych i ustawień VPN.
- Tłumaczenie offline wymaga wcześniejszego pobrania modeli językowych.
- Android może opóźniać aktualizacje w tle i kopie zapasowe w celu oszczędzania baterii.
- Minimalna obsługiwana wersja systemu operacyjnego to Android 8.0.

## Nowości w wersji 1.1.1 w porównaniu z 1.0.31

- Nowe źródła mediów społecznościowych: X, Truth Social
- Szablony ekstrakcji treści definiowane przez użytkownika: JSON, selektory CSS
- Scentralizowane pobieranie szablonów z GitHub
- Usunięto lokalne translatory ze względu na niezadowalającą jakość, pozostawiając tylko Google Translate bez klucza API
- Obsługa wideo: Telegram i strony internetowe
- Liczne zmiany kosmetyczne

## Nowości w wersji 1.0.31 w porównaniu z 1.0.1

### Interfejs i czytanie

- Natywny interfejs Androida w Kotlinie.
- Całkowite usunięcie WebView i interfejsu JavaScript.
- Przeprojektowana przeglądarka artykułów.
- Płynne animacje przechodzenia między artykułami.
- Ulepszone wyświetlanie nagłówków, akapitów, list, cytatów, tabel i kodu źródłowego.
- Powiększanie obrazów gestami.
- Zapisywanie oryginalnych obrazów do przeglądania offline.
- Zsynchronizowana regulacja wielkości czcionki nagłówków i treści artykułów.
- Ulepszone mechanizmy oznaczania artykułów jako przeczytane.
- Przeprojektowane sekcje Źródła, Ustawienia i Pamięć.

### Wydajność

- Znacznie szybsze uruchamianie aplikacji na zimno.
- Stronicowane ładowanie kart kanału.
- Użycie RecyclerView do wyświetlania artykułów.
- Zoptymalizowane wykorzystanie pamięci RAM i pamięci graficznej.
- Odroczona inicjalizacja komponentów.
- Zoptymalizowane buforowanie i dekodowanie obrazów.
- Mniejsze obciążenie głównego wątku aplikacji.

### Sieć

- Równoległe aktualizowanie źródeł.
- Adaptacyjne limity czasu połączeń sieciowych.
- Ulepszone działanie podczas korzystania z VPN.
- Obsługa tymczasowych błędów TLS.
- Ograniczenie nieskutecznych ponowień połączeń.
- Obsługa stronicowania RSS i Atom.
- Ulepszona obsługa publicznych kanałów Telegrama.
- Zwiększony maksymalny rozmiar pobieranych tekstów.
- Ograniczenie ponownych pobrań i ruchu internetowego.

### Przechowywanie danych

- Przejście na lokalne przechowywanie biblioteki w SQLite.
- Wyszukiwanie pełnotekstowe w zapisanych artykułach.
- Zoptymalizowany odczyt i zapis danych.
- Deduplikacja obrazów.
- Pobieranie obrazów w tle do czytania offline.
- Strumieniowy import i eksport dużych bibliotek.
- Ulepszona ochrona danych podczas aktualizacji aplikacji.
- Ochrona przed masowym usuwaniem artykułów.
- Podgląd automatycznego czyszczenia.
- Wykres wykorzystania pamięci uwzględniający obrazy.
- Ulepszone codzienne kopie zapasowe.

### Tłumaczenie

- Zoptymalizowane wykrywanie języka artykułów.
- Ulepszone buforowanie tłumaczeń.
- Zoptymalizowane wykorzystanie Google ML Kit.
- Obsługa dodatkowego tłumacza online.
- Zachowanie możliwości tłumaczenia offline.

### Rozmiar aplikacji

- Optymalizacja kodu za pomocą R8.
- Usunięcie nieużywanych zasobów.
- Kompresja bibliotek natywnych.
- Obsługa osobnych plików instalacyjnych dla ARM64, ARM32, x86 i x86_64.
- Zachowanie uniwersalnego pliku instalacyjnego.

### Stabilność i diagnostyka

- Rozszerzona diagnostyka połączeń sieciowych.
- Pomiar szybkości uruchamiania aplikacji i otwierania artykułów.
- Monitorowanie wykorzystania pamięci RAM i pamięci graficznej.
- Pomiar płynności interfejsu i animacji.
- Oddzielne zliczanie ruchu dla kanałów, tekstów i obrazów.
- Testowanie obciążeniowe dużych bibliotek.
- Weryfikacja migracji danych i przywracania kopii zapasowych.
- Automatyczne testy zgodności z Androidem 8 i Androidem 15.

## Weryfikacja APK

1 stycznia 2027 r. żaden z 68 silników nie oznaczył pliku jako złośliwego (0/68).

- [VirusTotal – 0/68](https://www.virustotal.com/gui/file/11d1ff582bfcd20b4db4020a0b80072a7c68081fc9f62711aff8554446856f91?nocache=1)
- APK: `RSSrd v1.1.1.apk` · 3 712 003 bajtów
- SHA-256: `11d1ff582bfcd20b4db4020a0b80072a7c68081fc9f62711aff8554446856f91`


## Co nowego

[Wydania na GitHubie](https://github.com/ipbatman/RSSrd/releases) · [Zgłoś błąd](https://github.com/ipbatman/RSSrd/issues) · [❤️ Wesprzyj projekt](https://boosty.to/ipbatman/donate)
