[English](Smart-Upgrade) · [Deutsch](de-Smart-Upgrade) · [Español](es-Smart-Upgrade) · [Français](fr-Smart-Upgrade) · [Italiano](it-Smart-Upgrade) · [日本語](ja-Smart-Upgrade) · [한국어](ko-Smart-Upgrade) · [Polski](pl-Smart-Upgrade) · [Português (Brasil)](pt-BR-Smart-Upgrade) · [Русский](ru-Smart-Upgrade) · [Türkçe](tr-Smart-Upgrade) · [简体中文](zh-Hans-Smart-Upgrade) · [繁體中文](zh-Hant-Smart-Upgrade) · [Български](bg-Smart-Upgrade) · [Magyar](hu-Smart-Upgrade) · [Norsk](no-Smart-Upgrade) · [Українська](uk-Smart-Upgrade) · [Tiếng Việt](vi-Smart-Upgrade) · [العربية](ar-Smart-Upgrade) · [فارسی](fa-Smart-Upgrade) · [ไทย](th-Smart-Upgrade)

> Wspólne zrzuty ekranu przedstawiają interfejs w języku angielskim.

# Ulepszanie w Smart

Ulepszanie w Smart pomaga zastąpić starszą infrastrukturę po odblokowaniu lepszych poziomów.

Użyj tego, gdy chcesz ulepszyć wiele taśmociągów, podnośników, rurociągów lub słupów energetycznych bez ręcznej wymiany każdego z nich.

## Co można ulepszyć

| Typ | Obsługiwane |
|------|-----------|
| Taśmociągi | Tak, kl. 1-6 |
| Podnośniki taśmowe | Tak, kl. 1-6 |
| Rurociągi | Tak, kl. 1-2 |
| Słupy energetyczne | Tak, kl. 1-3 |
| Gniazda ścienne | Tak, kl. 1-3 |
| Wiertnice | Tylko ulepszanie; zachowaj **standardowy** węzeł zasobów |
| Wieże energetyczne | Tylko kontekst skanowania/przechodzenia |

## Podstawowy przepływ

1. Otwórz **K → Ulepsz** z **wybranym** obsługiwanym budynkiem. Taśmociągi, rurociągi oraz przewody/linie zasilania mogą otworzyć to zadanie bezpośrednio.
2. Wybierz tryb skanowania.
3. Zeskanuj pobliskie przedmioty lub połączoną sieć.
4. Wybierz rodzinę i docelowy poziom — a w przypadku skanowania sieci opcjonalnie pojedynczy poziom źródłowy, aby ulepszyć tylko ten poziom.
5. Sprawdź koszt materiałów.
6. Uruchom ulepszanie.

Słupy energetyczne i gniazda ścienne nadal otwierają normalny Panel Smart po **wybraniu**, aby można je było skalować. Aby je ulepszyć, otwórz Ulepszanie w Smart z przewodu/linii zasilania lub użyj trybów skanowania.

## Tryby skanowania

Ulepszanie w Smart może skanować:

- Promień wokół Ciebie.
- Całą mapę, używając promienia `0`.
- Połączoną sieć zaczynającą się od wybranego obiektu budowlanego.

Przechodzenie po sieci jest przydatne, gdy chcesz ulepszyć jedną linię taśmociągu, linię rurociągu lub sieć energetyczną, nie dotykając niepowiązanych pobliskich przedmiotów. Dla opcji **Sieć** naciśnij **Wybierz cel**, a następnie kliknij zamierzony obiekt budowlany w świecie poza Panelem. Sam Panel nie przepuszcza kliknięć. Jedno kliknięcie celu kończy wybór; Escape anuluje go. Nieprawidłowe trafienie zachowuje poprzedni cel. Wybranie nowego celu czyści poprzednie skanowanie i wycenę, więc zeskanuj ponownie przed ulepszeniem. **Wybrany** poziom nie wybiera docelowej sieci. Przechodzenie podąża za rurociągami przez skrzyżowania i połączenia w kształcie T oraz odświeża się po ulepszeniu.

## Celowanie między poziomami

Skanowanie sieci wymienia poziomy znalezione w połączonej trasie i pozwala wybrać, które ulepszyć:

- Kliknij konkretny poziom — na przykład **kl. 2** — aby ulepszyć **tylko** ten poziom do docelowego. Zmień swoje taśmociągi kl. 2 na kl. 3 i zostaw kl. 4 nietknięte.
- Wybierz **Wszystkie poziomy**, aby zmienić każdy różniący się poziom taśmociągu, podnośnika lub rurociągu na wybrany docelowy. Może to ulepszyć niektóre poziomy i obniżyć inne w tej samej **trasie**.

To odpowiada kontroli poziomów, którą skanowanie promienia już posiadało.

## Obniżanie poziomu logistyki

Wybierz niższy odblokowany docelowy poziom, aby obniżyć poziom taśmociągów, podnośników taśmowych lub rurociągów. Wiersz konkretnego poziomu źródłowego zmienia tylko ten poziom; **Wszystkie poziomy** zmienia każdy różniący się poziom logistyczny w wybranej sieci.

Słupy energetyczne i gniazda ścienne pozostają tylko do ulepszania, również przy wyborze **Wszystkie poziomy**. Obniżanie poziomu używa tej samej księgowości kosztów wymiany i zwrotów opisanej poniżej.

## Koszty i zwroty

Ulepszanie w Smart oblicza koszt nowego przedmiotu i odejmuje zwrot ze starego przedmiotu. Używa Twojego ekwipunku i centralnego magazynu zgodnie z Twoimi zwykłymi preferencjami.

Jeśli wystąpi nadmiar ze zwrotów, Smart! może stworzyć skrzynię demontażu w pobliżu Ciebie.

## Zachowaj grupy demontażu

**Zachowaj grupy demontażu** jest domyślnie włączone. Obsługiwane zamiany zachowują swoją oryginalną grupę Smart, w tym grupy z tylko jednym budynkiem. Natywna własność Kreatora jest zachowana wewnątrz Kreatora schematów. Wyłączenie tej opcji pomija transfer członkostwa w Smart; nie usuwa członkostwa już zachowanego przez natywną wymianę.

Wiertnice oraz rodziny dotyczące mocy/pojemności można tylko ulepszać. Opcja obniżania poziomu pozostaje dostępna dla taśmociągów, podnośników i rurociągów. Odrzucona wymiana lub niewystarczające zasoby pozostawiają oryginalny obiekt na miejscu.

## Ostrzeżenie dotyczące taśmociągów

Smart! koordynuje wymianę taśmociągów i podnośników z natywną własnością taśmociągów i transferem przedmiotów. Istniejący ładunek należy do operacji wymiany; nie może być duplikowany ani odrzucony. Nieudany wstępny test pozostawia oryginał nietknięty. Gdy budowa się rozpoczęła, niekompletna lub anulowana operacja nie gwarantuje pełnego wycofania. Jeśli Smart! zgłasza niedokończoną operację, sprawdź wynik i zachowaj log gry przed ponowną próbą. Zapis/wczytanie nie jest gwarantowaną naprawą.

## Przykłady w grze

![Wybrany wynik Promienia pokazuje docelowy poziom i rozliczenie materiałów przed Ulepszeniem.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/upgrade-materials.png)

Wybrany wynik Promienia pokazuje docelowy poziom i rozliczenie materiałów przed Ulepszeniem.

![Ulepszanie Sieci ma wybrany istniejący taśmociąg i wypełnione wyniki skanowania. Skanowanie nie zużywa materiałów.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/upgrade-network.png)

Ulepszanie Sieci ma wybrany istniejący taśmociąg i wypełnione wyniki skanowania. Skanowanie nie zużywa materiałów.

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
