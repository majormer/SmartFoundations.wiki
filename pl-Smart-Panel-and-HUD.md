[English](Smart-Panel-and-HUD) · [Deutsch](de-Smart-Panel-and-HUD) · [Español](es-Smart-Panel-and-HUD) · [Français](fr-Smart-Panel-and-HUD) · [Italiano](it-Smart-Panel-and-HUD) · [日本語](ja-Smart-Panel-and-HUD) · [한국어](ko-Smart-Panel-and-HUD) · [Polski](pl-Smart-Panel-and-HUD) · [Português (Brasil)](pt-BR-Smart-Panel-and-HUD) · [Русский](ru-Smart-Panel-and-HUD) · [Türkçe](tr-Smart-Panel-and-HUD) · [简体中文](zh-Hans-Smart-Panel-and-HUD) · [繁體中文](zh-Hant-Smart-Panel-and-HUD) · [Български](bg-Smart-Panel-and-HUD) · [Magyar](hu-Smart-Panel-and-HUD) · [Norsk](no-Smart-Panel-and-HUD) · [Українська](uk-Smart-Panel-and-HUD) · [Tiếng Việt](vi-Smart-Panel-and-HUD) · [العربية](ar-Smart-Panel-and-HUD) · [فارسی](fa-Smart-Panel-and-HUD) · [ไทย](th-Smart-Panel-and-HUD)

> Wspólne zrzuty ekranu przedstawiają interfejs w języku angielskim.

# Panel Smart i HUD

Naciśnij **K** przy zaznaczonej obsługiwanej budowli. Narzędzia Smart dzielą jedno okno, z kontrolkami, które mają zastosowanie do Twojego bieżącego budynku.

![Wspólne karty zadań i wyrównane kontrolki rozmieszczenia](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## Wybierz zadanie

| Karta | Użyj jej do |
|---|---|
| **Skalowanie** | Powtarzaj wybraną budowlę i edytuj jej siatkę, odstęp, stopnie, przesunięcie i obrót |
| **Rozszerzenie** | Wybierz istniejący pasujący moduł fabryki, sprawdź przechwycone obiekty powiązane i powtórz go |
| **Chodzenie** | Steruj połączoną trasą lub wznów kompatybilną istniejącą magistralę |
| **Ulepsz** | Skanuj istniejącą infrastrukturę, wybierz poziom i sprawdź koszty zastąpienia |
| **Przywróć** | Zapisuj/ładuj Zestawy siatki lub przechwycone Moduły |

Dostępne zadania zależą od wybranej budowli. Tory kolejowe i Ścieżki pojazdów otwierają bezpośrednio Chodzenie i nie oferują zwykłego Skalowania. Przepis na samą rurę może otworzyć Ulepsz; aby rozpocząć lub wznowić chodzenie rurą, najpierw wyposaż się w pasujące **nakładane podpory**.

Przełączenie na Ulepsz wstrzymuje aktywne chodzenie. Przełączenie na zadanie, które odrzuciłoby niezbudowaną ścieżkę, wymaga potwierdzenia. Przeczytaj ostrzeżenie przed kontynuowaniem; odmowa zachowuje ścieżkę.

## Rozmieszczenie i ustawienia na żywo

Skalowanie utrzymuje X/Y/Z w wyrównanych kolumnach. Te pola pozostają względne do budynku nawet przy włączonym sterowaniu Względem gracza. Kolorowe strzałki pokazują faktyczne kierunki.

**Zastosuj rozmieszczenie natychmiast** kontroluje geometrię rozmieszczenia. Gdy wyłączone, edytuj siatkę i transformacje, a następnie naciśnij **Zastosuj**, aby zaktualizować podgląd świata. Zastosuj nie konstruuje niczego. Zamknięcie odrzuca niezastosowane edycje rozmieszczenia. **Resetuj** resetuje kontrolki rozmieszczenia.

Preferencje połączeń, przepisy produkcyjne i odpowiednie natywne kontrolki budynku to **ustawienia na żywo**. Na przykład zmiana trasowania rurociągu natychmiast przebudowuje jego podgląd; obrót podpory ściennej zmienia samą podporę. Są one oznaczone osobno i nie czekają na przycisk Zastosuj rozmieszczenia. Sprawdź podgląd i wycenę materiałów przed użyciem Materializatora FICSIT.

## Pomoc i pozycja okna

Najedź kursorem na mały przycisk **?** obok etykiety budynku lub sekcji, aby uzyskać pomoc. Kliknij, aby utrzymać szczegóły rozwinięte; kliknij ponownie, aby je zwinąć. Każde zadanie wyjaśnia swój własny przepływ pracy.

Przeciągnij pasek tytułu lewym przyciskiem myszy lub użyj istniejącego gestu przeciągania prawym przyciskiem. Ręcznie przesunięty panel zapamiętuje swoją pozycję między zapisami. Ustawienia moda oferują reset pozycji.

## HUD podczas budowania

HUD wyświetla aktywną wartość, kolorowe liczniki siatki oraz istotne podpowiedzi dotyczące sterowania. **Sterowanie: Względem budynku** lub **Sterowanie: Względem gracza** określa, jak zachowują się kółko myszy i klawisze kierunkowe. Etykieta opisuje sterowanie, a nie wybrany motyw wizualny.

Podczas Chodzenia HUD identyfikuje rodzinę tras i bieżący segment. Podpowiedzi zmieniają się na operacje trasowe, takie jak przesuwanie, skręcanie i wspinanie. Zmapowane ponownie sterowanie jest odzwierciedlone w podpowiedziach.

![Wspólne HUD i edytor kamery z pojedynczą akcją Gotowe / Zablokuj](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/layout-editor.png)

## Przesuwanie, zmiana rozmiaru i motywu HUD

Wejdź w **Tryb edycji** układu domyślnie za pomocą klawisza **F8** lub wybierz opcję **Edytuj układ HUD po wznowieniu** w ustawieniach moda. Przeciągnij pasek tytułu HUD, aby go przesunąć, i użyj uchwytu zmiany rozmiaru lub pola Skala, aby zmienić jego rozmiar. Wybierz jeden z sześciu motywów; istniejąca wielojęzyczna rodzina czcionek jest zachowana.

Po zainstalowaniu Smart Camera ta sama sesja edycji obejmuje okna kamery. **Gotowe / Zablokuj** zapisuje oczekujące zmiany układu HUD i kamery razem. **Anuluj** lub Escape odrzuca oczekujące zmiany. Zwykłe wprowadzanie budowy i standardowe HUD skalowania wracają po zamknięciu edytora.

Wygląd HUD i pozycje paneli obowiązują **we wszystkich zapisach na Twojej instalacji**. Selektor Wszystkie zapisy / Ten zapis w edytorze kamery dotyczy wyłącznie preferencji kamery. **Resetuj wygląd HUD** przywraca domyślne ustawienia HUD. Poza Trybem edycji HUD jest zablokowany i nie przechwytuje kliknięć budowy.

Zobacz [Sterowanie](pl-Controls), [Chodzenie Smart](pl-Smart-Walking), [Ulepsz Smart](pl-Smart-Upgrade), [Przywróć Smart](pl-Smart-Restore) oraz [Smart Camera](pl-Smart-Camera).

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
