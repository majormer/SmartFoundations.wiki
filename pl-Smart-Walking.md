[English](Smart-Walking) · [Deutsch](de-Smart-Walking) · [Español](es-Smart-Walking) · [Français](fr-Smart-Walking) · [Italiano](it-Smart-Walking) · [日本語](ja-Smart-Walking) · [한국어](ko-Smart-Walking) · [Polski](pl-Smart-Walking) · [Português (Brasil)](pt-BR-Smart-Walking) · [Русский](ru-Smart-Walking) · [Türkçe](tr-Smart-Walking) · [简体中文](zh-Hans-Smart-Walking) · [繁體中文](zh-Hant-Smart-Walking) · [Български](bg-Smart-Walking) · [Magyar](hu-Smart-Walking) · [Norsk](no-Smart-Walking) · [Українська](uk-Smart-Walking) · [Tiếng Việt](vi-Smart-Walking) · [العربية](ar-Smart-Walking) · [فارسی](fa-Smart-Walking) · [ไทย](th-Smart-Walking)

> Wspólne zrzuty ekranu przedstawiają interfejs w języku angielskim.

# Smart Chodzenie

Funkcja Chodzenie tworzy połączoną trasę segment po segmencie. Używaj jej do tworzenia magistrali taśmociągów, rurociągów, hipertub, szyn kolejowych i ścieżek dla pojazdów. Podgląd trasy jest wyświetlany przed budową, a materiały są pobierane normalnie podczas budowy nowych obiektów.

![Trzy linie rurociągów z zakrętem i wzniesieniem na czystej platformie](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-bus.png)

## Rozpocznij nową trasę

1. Wyposaż się w **Nakładany wspornik taśmociągu**, **Nakładaną podporę rurociągu** lub **Nakładaną podporę hipertuby** dla danej rodziny. Dla szyn kolejowych lub ścieżek dla pojazdów wybierz odpowiedni obiekt z gry podstawowej.
2. Wyceluj w prawidłowe miejsce początkowe, a następnie otwórz **K → Chodzenie**. Obiekty służące wyłącznie do tras otwierają to zadanie bezpośrednio.
3. Dodawaj i steruj segmentami. Sprawdź cały podgląd, a następnie użyj Materializatora FICSIT, aby zbudować trasę.

## Wznów istniejącą magistralę

Samo trzymanie rurociągu lub taśmociągu nie jest punktem wejścia. **Wyposaż się w odpowiedni nakładany wspornik**, nawet jeśli chcesz kontynuować od istniejącego rurociągu lub taśmociągu.

1. Zamknij Panel i wyposaż się w ten wspornik.
2. Wyceluj w **otwarty punkt końcowy** istniejącej linii lub jej kompatybilny nakładany wspornik na końcu.
3. Otwórz **K → Chodzenie** bez umieszczania nowego wspornika początkowego.
4. Sprawdź podsumowanie **Wznów**: liczba pasów, poziomów i odstępy powinny odpowiadać magistrali, którą chcesz kontynuować.
5. Rozwiń nową trasę i sprawdź połączenia przed budową.

Smart rozpoznaje regularne przekroje, takie jak cztery linie obok siebie, magistrala 3×3 lub kompatybilna ręcznie rozmieszczona siatka. Początek musi być poziomy, a punkty końcowe muszą być otwarte i jednoznaczne. Mocowania do ścian/podłóg są wykluczone. Zajęty punkt końcowy lub nieregularne rozmieszczenie nie są prawidłowym celem wznowienia. Kontynuacja może wspinać się po poziomym początku.

Istniejące linie i wsporniki pozostają na miejscu; naliczane są tylko koszty nowej budowy.

## Dodawaj pasy i pracuj wstecz

Zwiększ liczbę pasów lub poziomów wznowionej magistrali, aby dodać więcej linii. Na przykład wznów cztery pasy i rozszerz do sześciu: oryginalne cztery pozostają nienaruszone, a Smart dostarcza brakujące wsporniki początkowe i nowe fragmenty trasy dla dodanych pasów. Rozszerzenie nie jest ograniczone do dwóch dodatkowych pasów.

Po zbudowaniu wznów od otwartego początku dodanego pasa i idź wstecz w kierunku jego źródła. Przepływ na taśmociągach jest zachowany dla każdego pasa, w tym dla magistral, których taśmociągi działają w przeciwnych kierunkach. Sprawdź strzałki przepływu; odwrócenie kierunku chodzenia nie powinno odwracać kierunku transportu istniejącego taśmociągu.

## Sterowanie i edycja

| Sterowanie | Operacja Chodzenia |
|---|---|
| Rozszerzenie / Skalowanie X | Dodaj segment; zmniejsz, aby usunąć ostatni segment |
| Skalowanie Y / Z | Dostosuj pasy / poziomy magistrali, jeśli obsługiwane |
| Odstęp | Dystans rozszerzenia segmentu |
| Obrót | Zakręt |
| Stopnie | Wzniesienie lub zniżenie |
| Przesunięcie | Przesunięcie na bok |

Zobacz [Sterowanie](pl-Controls), aby poznać ustawienia domyślne. Chodzenie jest **względne dla segmentu**; skalowanie względem gracza nie zmienia tych znaczeń trasy. Smart Camera może podążać za wiodącym segmentem, podczas gdy Ty pozostajesz na początku.

Karta Chodzenie wyświetla dla każdego segmentu wartości **Naprzód, Skręt, Wznoszenie, Przesunięcie** oraz **Kierunek wyjścia**. Edytuj wcześniejszy segment, aby zmienić kształt reszty podglądu. Przy wyłączonej opcji **Zastosuj edycje segmentów natychmiast** widoczne wartości pozostają w stanie oczekiwania do momentu kliknięcia Zastosuj. Opcje połączeń, takie jak poziom, trasowanie i preferencje przepływu/stylu, są aktywne i oznaczone osobno.

![Tabela segmentów chodzenia, kierunek podglądu i aktywne opcje połączeń](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-segments.png)

## Zasady dla rodzin obiektów

- Taśmociągi zachowują natywne ograniczenia przepływu, rozpiętości i nachylenia. Używaj podnośników osobno tam, gdzie taśmociąg nie może pokonać wzniesienia.
- Rurociągi i hipertuby podlegają własnym natywnym ograniczeniom trasowania. Nie mają one kierunku przepływu przedmiotów charakterystycznego dla taśmociągów.
- Zakręty kolejowe używają natywnego stylu trasowania, a **maksimum 100 m dotyczy całego zakrzywionego toru**, a nie tylko prostej odległości między punktami końcowymi. Skróć zakręt lub podziel go na więcej segmentów w razie potrzeby. Oddzielne linie zachowują oddzielne kozły oporowe.
- Ścieżki dla pojazdów to trasy kierunkowe. Połącz odpowiedni wolny punkt końcowy i użyj prawidłowego kierunku jazdy. Aby przetestować gotową trasę pojazdem, zapewnij natywne połączenia stacji, paliwo, energię i harmonogram, których potrzebuje; sama widoczna ścieżka to nie działająca usługa transportowa.

## Buduj lub anuluj

Użyj przycisku budowania, aby zatwierdzić nową trasę. Brakujące materiały, nieaktualne punkty końcowe lub segment nieprawidłowy w grze podstawowej uniemożliwiają budowę; popraw podgląd przed ponowną próbą. Anuluj lub schowaj narzędzie, aby odrzucić niezrealizowaną trasę. Przełączanie zadań ostrzega, gdy spowoduje utratę tej trasy.

Podgląd chodzenia działa lokalnie, a budowa jest sprawdzana przez autorytatywny serwer gry w trybie wieloosobowym. Istniejące obiekty trasy pozostają zwykłymi budynkami Satisfactory. Zobacz [Kompatybilność i tryb wieloosobowy](pl-Compatibility-and-Multiplayer).

## Przykłady podglądu transportu

![Łuk Chodzenia Szyny kolejowej i jego dojazd na czystej platformie.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/rail-walking.png)

Łuk Chodzenia Szyny kolejowej i jego dojazd na czystej platformie.

![Podwyższony widok z boku oddziela prosty segment Ścieżki pojazdu od jego zakrzywionego przedłużenia.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vehicle-walking.png)

Podwyższony widok z boku oddziela prosty segment Ścieżki pojazdu od jego zakrzywionego przedłużenia.

---

_Ostatnia aktualizacja: 2026-10-20 · Smart! v35.0.0 / Smart Camera v2.0.0 (wersja robocza)_

---

<!-- localized-navigation -->

**Smart!**

[Strona główna](pl-Home) · [Szybki start](pl-Quick-Start) · [Filmy i poradniki](pl-Videos-and-Tutorials) · [Sterowanie](pl-Controls) · [Kontroler i Steam Deck](pl-Controller-and-Steam-Deck) · [Panel Smart i HUD](pl-Smart-Panel-and-HUD) · [FAQ](pl-FAQ) · [Galeria funkcji](pl-Feature-Gallery) · [Galeria budynków](pl-Buildable-Gallery)

**Funkcje**

[Pomoc Smart](pl-Smart-Assistance) · [Skalowanie siatki](pl-Grid-Scaling) · [Transformacje](pl-Transforms) · [Auto-Connect](pl-Auto-Connect) · [Auto-Connect z podnośnikiem](pl-Lift-Assisted-Auto-Connect) · [Siatki podnośników taśmowych](pl-Conveyor-Lift-Grids) · [Pompy wodne](pl-Water-Extractors) · [Schematy](pl-Blueprints) · [Rozszerzenie](pl-Extend) · [Chodzenie Smart](pl-Smart-Walking) · [Przywracanie Smart](pl-Smart-Restore) · [Ulepszanie Smart](pl-Smart-Upgrade) · [Demontaż Smart](pl-Smart-Dismantle) · [Smart Camera](pl-Smart-Camera) · [Integracja kamery dla twórców modów](pl-Smart-Camera-Integration)

**Referencje**

[Słownik](pl-Glossary) · [Obsługiwane budynki](pl-Supported-Buildings) · [Referencja ustawień](pl-Settings-Reference) · [Kompatybilność i tryb wieloosobowy](pl-Compatibility-and-Multiplayer) · [FAQ](pl-FAQ) · [Historia i podziękowania](pl-History-and-Credits) · [Wspomóż rozwój](pl-Support-Development) · [Rozwiązywanie problemów](pl-Troubleshooting) · [Lista kontrolna zrzutów ekranu](pl-Screenshot-Checklist)
