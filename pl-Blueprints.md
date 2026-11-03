[English](Blueprints) · [Deutsch](de-Blueprints) · [Español](es-Blueprints) · [Français](fr-Blueprints) · [Italiano](it-Blueprints) · [日本語](ja-Blueprints) · [한국어](ko-Blueprints) · [Polski](pl-Blueprints) · [Português (Brasil)](pt-BR-Blueprints) · [Русский](ru-Blueprints) · [Türkçe](tr-Blueprints) · [简体中文](zh-Hans-Blueprints) · [繁體中文](zh-Hant-Blueprints) · [Български](bg-Blueprints) · [Magyar](hu-Blueprints) · [Norsk](no-Blueprints) · [Українська](uk-Blueprints) · [Tiếng Việt](vi-Blueprints) · [العربية](ar-Blueprints) · [فارسی](fa-Blueprints) · [ไทย](th-Blueprints)

> Wspólne zrzuty ekranu przedstawiają interfejs w języku angielskim.

# Schematy Smart!

Powtórz zapisany Schemat w siatce Smart i połącz kompatybilne końcówki między sąsiednimi kopiami. Każda kopia pozostaje osobnym natywnym Schematem; Smart dodaje połączenia między nimi przy normalnym koszcie budowy.

## Zaprojektuj zamierzone połączenia

Zostaw **otwarte końcówki** na krawędziach, które chcesz połączyć: końce taśmociągów, rurociągów, Hipertub lub szyn kolejowych, albo ukierunkowane końce Ścieżek Pojazdów. Sam port maszyny lub rozdzielacza nie jest żądaniem połączenia każdego pasującego portu w pobliżu. Zachowaj wyraźne, kompatybilne końcówki i sprawdź podgląd.

1. Zapisz powtarzalny moduł w natywnym Kreatorze schematów.
2. Wybierz ten Schemat w Materializatorze FICSIT.
3. Zwiększ siatkę i dostosuj odstępy.
4. Sprawdź podglądy szwów i całkowity koszt materiałów, a następnie zbuduj.

## Obsługiwane szwy

| Rodzina | Co sprawdzić |
|---|---|
| Taśmociągi | Kompatybilne otwarte końcówki i przepływ przedmiotów; standardowe ograniczenia rozpiętości, zakrzywienia i nachylenia |
| Rurociągi | Otwarte pasujące końce; standardowe ograniczenia trasowania i długości |
| Hipertuby | Kompatybilne otwarte końce; ciągła trasa i zasilane wejście do podróży |
| Szyny kolejowe | Wolne pasujące końcówki; standardowo poprawne łuki z limitem 100 m dla pełnej ścieżki |
| Ścieżki Pojazdów | Kompatybilne ukierunkowane wolne końce; zachowanie kierunku podróży i standardowej ważności ścieżki |
| Energia | Pasujące kwalifikujące się gniazda z pojemnością; włącz również Auto-łączenie energii |

Połączenia mogą łączyć sąsiednie rzędy i kolumny. Pionowe końcówki rurociągów/Hipertub mogą łączyć kompatybilne ułożone kopie. Istniejące połączenia wewnętrzne są zachowane; końcówki zajęte, niejednoznaczne lub niepoprawne nie dają prawa do wymyślania trasy.

## Układaj Schematy warstwami używając końcówek podnośników

Bez kwalifikujących się otwartych końcówek podnośników taśmowych, ułożone kopie używają skonfigurowanego domyślnego **odstępu Z**.

Z końcówkami podnośników, Smart szuka kompatybilnych nierozwiązanych końcówek podnośników taśmowych skierowanych w przeciwne strony z kompatybilnym przepływem taśmociągu. Próbuje wyrównać ułożone kopie używając **jednego wspólnego odstępu Z dla całej siatki**. Łączący taśmociąg może mieć lekkie nachylenie, jeśli standardowe zasady na to pozwalają; końcówki nie muszą tworzyć idealnie poziomej prostej linii.

To nie jest osobny offset Z dla każdego toru i nie łączy każdego portu maszyny. Sprzeczne lub niejednoznaczne końcówki nie mogą definiować kilku różnych wysokości warstw. Sprawdź wybrany odstęp i podgląd szwu, zamiast zakładać, że każda końcówka może być połączona. Umieszczanie podnośników taśmowych, nachylenie taśmociągu, długość, odblokowania i materiały zachowują standardowe ograniczenia.

## Odstępy i ustawienia

W sekcji **Zachowanie budynku** ustaw osobne wartości **Domyślnego odstępu Schematu X/Y/Z (m)**. Domyślne to 1 m; 0 pozwala na szczelne kafelkowanie. Bieżące odstępy z Panelu nadpisują wartości domyślne dla sesji Schematu; zmiana Schematu lub schowanie narzędzia przywraca skonfigurowane wartości domyślne. Wyrównanie końcówek podnośników może wyznaczyć wspólny interwał Z dla kwalifikujących się układów warstwowych, jak opisano powyżej.

**Auto-łączenie szwów Schematu** jest niezależne od zwykłego Auto-łączenia pobliskich Taśmociągów/Rurociągów. Łączenie szwów energetycznych dodatkowo wymaga **Auto-łączenia energii**. Wewnętrzne przewody liczą się do pojemności gniazd, a każda strona gniazda ściennego ma własne sloty. Oddzielne obwody wewnętrzne pozostają oddzielne.

## Własność, limity i multiplayer

Każda kopia pozostaje niezależnie demontowalna. Wewnątrz natywnego Kreatora, dozwolona konstrukcja Smart należy do tego Kreatora; Smart nie daje pozwolenia na umieszczenie budynku, który Kreator odrzuca.

**Limit bezpieczeństwa umieszczania schematów** w sekcji Zachowanie budowy jest domyślnie włączony. Dla zdalnego klienta wieloosobowego blokuje on siatkę schematu szacowaną na ponad 2000 budynków, licząc oryginał i wszystkie kopie. Możesz wyłączyć to ustawienie w trakcie gry, aby spróbować rozmieścić większą strukturę, z ryzykiem zawieszenia, rozłączenia i błędu. Zwykłe sprawdzenia materiałów, rozmieszczenia i ładunku konstrukcyjnego nadal obowiązują. Buduj w mniejszych sekcjach, jeśli rozmieszczenie zostanie odrzucone.

Multiplayer używa autorytatywnej walidacji i normalnych kosztów. Zmieniona końcówka lub niewystarczające zasoby mogą unieważnić wcześniej poprawny podgląd. Zobacz [Auto-łączenie](pl-Auto-Connect) i [Kompatybilność i Multiplayer](pl-Compatibility-and-Multiplayer).

## Przykład warstw z końcówkami podnośników


![Dwa piętra fabryki zbudowane ze schematów, każde z Konstruktorem i zewnętrznymi podnośnikami. Smart! łączy podnośnik wyjściowy dolnego piętra z podnośnikiem wejściowym górnego.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-factory-floors.png)

Dwa piętra fabryki zbudowane ze schematów, każde z Konstruktorem i zewnętrznymi podnośnikami. Smart! łączy podnośnik wyjściowy dolnego piętra z podnośnikiem wejściowym górnego.

Umieść podnośniki poza obrysem piętra fabryki, aby ich kolumny i obudowy nie kolidowały z powielanymi budynkami. Na granicach pięter pozostaw wolne zgodne końcówki wejściowe i wyjściowe. Smart! może na ich podstawie ustalić wspólny odstęp między piętrami i połączyć kopie. Obraz pokazuje układ połączeń; receptury produkcyjne i zasilanie nadal wymagają konfiguracji.

## Połączenia schematów szyn kolejowych i tras pojazdów

![Na pierwszym planie Smart! łączy dwa moduły schematu Szyny kolejowej środkowym odcinkiem toru. Widać oba zewnętrzne końce i oba połączenia.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-rail-seam.png)

Na pierwszym planie Smart! łączy dwa moduły schematu Szyny kolejowej środkowym odcinkiem toru. Widać oba zewnętrzne końce i oba połączenia.

Na każdej planowanej granicy pozostaw wolny koniec Szyny kolejowej. Tor łączący musi spełniać ograniczenia krzywizny i długości obowiązujące w grze. Samo wyrównanie wizualne nie wystarczy: sprawdź, czy podgląd rzeczywiście łączy oba końce.

![Ukierunkowane odcinki Trasy pojazdu łączą sąsiednie kopie schematów. Strzałki pokazują przeciwne kierunki jazdy na dwóch równoległych pasach.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-vehicle-seam.png)

Ukierunkowane odcinki Trasy pojazdu łączą sąsiednie kopie schematów. Strzałki pokazują przeciwne kierunki jazdy na dwóch równoległych pasach.

Wybierz Trasę pojazdu do budowy, aby zobaczyć jej strzałki kierunkowe. Połącz koniec wyjazdowy ze zgodnym końcem wjazdowym; sama bliskość nie tworzy ukierunkowanej trasy. Kolory pokazują tu odcinki trasy w narzędziu budowy, a nie nową trasę trybu Chodzenie. To zbliżenie skupia się na połączeniach między kopiami.

---

_Ostatnia aktualizacja: 2026-11-02 · Smart! v35.1.0 / Smart Camera v2.0.0_

---

<!-- localized-navigation -->

**Smart!**

[Strona główna](pl-Home) · [Szybki start](pl-Quick-Start) · [Filmy i poradniki](pl-Videos-and-Tutorials) · [Sterowanie](pl-Controls) · [Kontroler i Steam Deck](pl-Controller-and-Steam-Deck) · [Panel Smart i HUD](pl-Smart-Panel-and-HUD) · [FAQ](pl-FAQ) · [Galeria funkcji](pl-Feature-Gallery) · [Galeria budynków](pl-Buildable-Gallery)

**Funkcje**

[Pomoc Smart](pl-Smart-Assistance) · [Skalowanie siatki](pl-Grid-Scaling) · [Transformacje](pl-Transforms) · [Auto-Connect](pl-Auto-Connect) · [Auto-Connect z podnośnikiem](pl-Lift-Assisted-Auto-Connect) · [Siatki podnośników taśmowych](pl-Conveyor-Lift-Grids) · [Pompy wodne](pl-Water-Extractors) · [Schematy](pl-Blueprints) · [Rozszerzenie](pl-Extend) · [Chodzenie Smart](pl-Smart-Walking) · [Przywracanie Smart](pl-Smart-Restore) · [Ulepszanie Smart](pl-Smart-Upgrade) · [Demontaż Smart](pl-Smart-Dismantle) · [Smart Camera](pl-Smart-Camera) · [Integracja kamery dla twórców modów](pl-Smart-Camera-Integration)

**Referencje**

[Słownik](pl-Glossary) · [Obsługiwane budynki](pl-Supported-Buildings) · [Referencja ustawień](pl-Settings-Reference) · [Kompatybilność i tryb wieloosobowy](pl-Compatibility-and-Multiplayer) · [FAQ](pl-FAQ) · [Historia i podziękowania](pl-History-and-Credits) · [Wspomóż rozwój](pl-Support-Development) · [Rozwiązywanie problemów](pl-Troubleshooting) · [Lista kontrolna zrzutów ekranu](pl-Screenshot-Checklist)
