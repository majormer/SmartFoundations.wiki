[English](Auto-Connect) · [Deutsch](de-Auto-Connect) · [Español](es-Auto-Connect) · [Français](fr-Auto-Connect) · [Italiano](it-Auto-Connect) · [日本語](ja-Auto-Connect) · [한국어](ko-Auto-Connect) · [Polski](pl-Auto-Connect) · [Português (Brasil)](pt-BR-Auto-Connect) · [Русский](ru-Auto-Connect) · [Türkçe](tr-Auto-Connect) · [简体中文](zh-Hans-Auto-Connect) · [繁體中文](zh-Hant-Auto-Connect) · [Български](bg-Auto-Connect) · [Magyar](hu-Auto-Connect) · [Norsk](no-Auto-Connect) · [Українська](uk-Auto-Connect) · [Tiếng Việt](vi-Auto-Connect) · [العربية](ar-Auto-Connect) · [فارسی](fa-Auto-Connect) · [ไทย](th-Auto-Connect)

> Wspólne zrzuty ekranu przedstawiają interfejs w języku angielskim.

# Auto-Connect

Funkcja Auto-Connect próbuje utworzyć taśmociągi, rurociągi, hipertuby i linie zasilania w podglądzie Smart!, gdy połączenie jest oczywiste.

Działa ona celowo ostrożnie. Jeśli Smart! nie jest pewien, czy połączenie jest poprawne, pomija je, zamiast tworzyć bałagan lub uszkodzony układ.

## Gdzie zmienić połączenia

Otwórz **K → Skalowanie** i użyj odpowiedniej sekcji **Auto-Connect** dla wybranego budynku. W przypadku obsługiwanych budynków logistycznych `U` otwiera ustawienia połączeń. Domyślne ustawienia globalne znajdują się w **Opcje → Ustawienia modów → Smart!**; wybory dla bieżącego podglądu znajdują się w Panelu. Preferencje połączeń są aktualizowane na żywo, niezależnie od opcji **Zastosuj rozmieszczenie natychmiast**.

Użyj Panelu, kółka myszy lub klawiszy numerycznych, aby ukształtować siatkę; przed budową sprawdź wygenerowane połączenia i strzałki kierunku w świecie gry. HUD raportuje wartości rozmieszczenia, zamiast udostępniać kolejny formularz ustawień połączeń. Zobacz [Sterowanie](pl-Controls), aby poznać domyślne klawisze i zachowanie Sterowania względem gracza.

## Auto-Connect taśmociągów

Użyj Auto-Connect taśmociągów podczas skalowania:

- Rozdzielaczy taśmociągu.
- Łączników taśmociągów.
- Podpór taśmociągu.
- Rzędów maszyn z pobliskimi wejściami lub wyjściami.

Smart! może wyświetlać podgląd taśmociągów między kompatybilnymi rozdzielaczami oraz od rozdzielaczy do pobliskich maszyn.

Zobacz szczegółowy poradnik [Auto-Connect z podnośnikiem](pl-Lift-Assisted-Auto-Connect).

### Gałęzie rozdzielacza

Gałąź rozdzielacza lub łącznika musi być skierowana do połączenia maszyny, którą obsługuje. Smart! zezwala na jedną gałąź na fabrykę i nie wysyła dwóch gałęzi na tę samą stronę rzędu maszyn. Przeciwległe rzędy maszyn mogą używać przeciwległych gałęzi. Te zasady dotyczą również wariantów Smart, Programowalny i Priorytetowy. Obróć lub przemieść rozdzielacz, jeśli żądany port jest skierowany w inną stronę; niewykorzystany port skierowany w inną stronę jest normalny i sam w sobie nie generuje ostrzeżenia.

### Połączenia maszyn z podnośnikiem

Wybierz **Tylko taśmociągi** (domyślnie), **Podnośnik przy rozdzielaczu** lub **Podnośnik przy Budynku** w Panelu lub globalnych ustawieniach Auto-Connect taśmociągów. Opcje podnośnika radzą sobie z różnicą wysokości, zachowując poziom poziomego taśmociągu przy połączeniu z maszyną. Użyj przesunięcia i skalowania w osi Z, aby umieścić rozdzielacze lub łączniki na różnych wysokościach i odległościach wzdłuż linii Producenta.

Smart wykorzystuje dotychczasowe zasady wyboru portów, zachowuje kierunek przepływu i nalicza koszt nowych podnośników oraz taśmociągów. Pasujące bezpośrednie połączenia gry podstawowej nie wymagają dodatkowego taśmociągu i nie naliczają jego kosztu. Podnośnik nie pozwala omijać odblokowań, zasad mocowania gry podstawowej ani ograniczeń poprawnej trasy.

![Podnośnik przy budynku: turkusowe podglądy podnośników i taśm łączą podwyższone rozdzielacze z wejściami istniejących Konstruktorów.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-building-side.png)

Podnośnik przy budynku: turkusowe podglądy podnośników i taśm łączą podwyższone rozdzielacze z wejściami istniejących Konstruktorów.

## Auto-Connect rurociągów

Użyj Auto-Connect rurociągów podczas skalowania:

- Skrzyżowań rurociągów.
- Podpór rurociągu (naziemnych i ściennych).
- Maszyn do cieczy.
- Zbiorników.

Smart! może wyświetlać podgląd połączeń rurociągów, gdy końcówki rur są kompatybilne.

**Skalowane podpory rurociągu tworzą ciąg rur.** Gdy skalujesz linię Podpór rurociągu lub Ściennych wsporników rurociągu, Smart! łączy je ciągłym rurociągiem między kopiami — tak samo jak skalowana linia Słupów taśmociągu tworzy ciąg taśmociągu. Ciecz przepływa przez cały ciąg, a własny punkt zaczepienia każdej podpory pozostaje wolny, więc nadal możesz ręcznie podłączyć do niej rurę. Wysokość podpory naziemnej i kąt jej górnej części przenoszą się na całą linię, dzięki czemu nachylony ciąg pozostaje spójny.

Generowane rurociągi dziedziczą malowanie z połączonej rury źródłowej. Łącznik dziedziczy malowanie tylko wtedy, gdy połączone z nim rurociągi mają ten sam kolor; przeniesienie podglądu do połączenia bez źródła malowania przywraca jego oryginalny kolor.

Ustawienia połączeń są aktywne na żywo: zmiana klasy rurociągu, stylu lub trasowania odświeża podgląd natychmiast. Opcja **Zastosuj rozmieszczenie natychmiast** kontroluje geometrię siatki, a nie te preferencje.

![Obrócona siatka Ściennych wsporników rurociągu z podglądem łączącej je rury.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/pipe-wall-rotation.png)

Obrócona siatka Ściennych wsporników rurociągu z podglądem łączącej je rury.

### Gałęzie skrzyżowań rurociągów

Gałęzie skrzyżowań rurociągów podlegają tym samym zasadom dotyczącym kierunku i strony maszyny. Porty skrzyżowań typu T i krzyżowych zachowują swoje faktyczne kierunki po obrocie. Smart! pomija nieodpowiednią gałąź, zachowując prawidłowe połączenia. Sprawdzanie długości trasy i nachylenia taśmociągu wykorzystuje odpowiednie limity budowy z gry podstawowej, a nie uniwersalny limit 25 m dla rurociągu lub 30 stopni dla taśmociągu.

## Auto-Connect hipertub

Użyj Auto-Connect hipertub podczas skalowania:

- Nakładanych podpór hipertuby.
- Ściennych podpór hipertuby.

**Skalowane podpory hipertuby tworzą ciąg hipertuby.** Gdy skalujesz linię Nakładanych podpór hipertuby, Smart! łączy je ciągłą hipertubą między kopiami — tak samo jak skalowana linia Słupów taśmociągu tworzy ciąg taśmociągu lub Podpór rurociągu tworzy ciąg rur. Ciąg podąża za odstępem i wysokością linii i może stromo wspinać się, a własny punkt zaczepienia każdej podpory pozostaje wolny, więc nadal możesz ręcznie podłączyć do niej hipertubę.

Auto-Connect hipertub ma **własny przełącznik włączania i tryb trasowania**, niezależny od rurociągów — ustaw je w Panelu Smart, w ustawieniach Auto-Connect podczas budowy (przytrzymaj `U`) lub w konfiguracji moda. Zobacz [Referencja ustawień](pl-Settings-Reference).

## Obrócone ciągi podpór ściennych

Podglądy ściennych wsporników rurociągów i hipertub powtarzają pełny obrót obiektu bazowego. Opcja **Obrót ściany** w Panelu oferuje obsługiwane przez grę **skoki co 45°**, także dla pionowego ciągu. Jest to niezależne od obrotu siatki, który wygina sekwencję kopii.

W sterowaniu względem budynku oś Y podąża za obróconym ciągiem ściany. W sterowaniu względem gracza pionowe wejście podąża za najbardziej pionowym wspieranym kierunkiem: dla pionowego ciągu ściany **X+Z + kółko myszy** rozszerza ciąg w pionie, podczas gdy **Z + kółko myszy** rozszerza go na boki. Panel zachowuje swoje kolumny X/Y/Z; użyj strzałek, aby zobaczyć te osie. Łączniki ścienne taśmociągów zachowują swoje standardowe ograniczenia orientacji i używają podnośników taśmowych do transportu pionowego.

![Kopie Ściennej podpory hipertuby zachowują wybrany kąt; podgląd pokazuje łączącą je trasę.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/hypertube-wall-rotation.png)

Kopie Ściennej podpory hipertuby zachowują wybrany kąt; podgląd pokazuje łączącą je trasę.

## Auto-łączenie energii

Użyj Auto-łączenia energii podczas skalowania:

- Słupów energetycznych.
- Gniazd ściennych jedno- i dwustronnych, kl. 1–kl. 3.
- Rzędów maszyn zasilanych energią.

Smart! może łączyć słupy z pobliskimi słupami oraz, w zależności od ustawień i pojemności, łączyć maszyny ze słupami. Tryb Auto łączy ciągły łańcuch przez poziome i pionowe siatki gniazd. Gniazda dwustronne liczą dostępne sloty każdej strony osobno i mogą zasilać pobliskie niepodłączone budynki z dowolnej strony. Standardowy zasięg kabla i pojemność gniazd zależna od odblokowań nadal obowiązują.

## Jeśli brakuje połączenia

Sprawdź:

- Czy Auto-łączenie jest włączone w Panelu Smart.
- Czy dostępny jest odpowiedni poziom taśmociągu, rurociągu lub energii.
- Czy odległość jest rozsądna.
- Czy łączniki są skierowane w kompatybilne strony.
- Czy słupy energetyczne mają wolne sloty połączeń.

Niektóre układy nadal wymagają ręcznego połączenia po fakcie. To normalne.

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
