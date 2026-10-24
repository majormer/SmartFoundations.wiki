[English](Transforms) · [Deutsch](de-Transforms) · [Español](es-Transforms) · [Français](fr-Transforms) · [Italiano](it-Transforms) · [日本語](ja-Transforms) · [한국어](ko-Transforms) · [Polski](pl-Transforms) · [Português (Brasil)](pt-BR-Transforms) · [Русский](ru-Transforms) · [Türkçe](tr-Transforms) · [简体中文](zh-Hans-Transforms) · [繁體中文](zh-Hant-Transforms) · [Български](bg-Transforms) · [Magyar](hu-Transforms) · [Norsk](no-Transforms) · [Українська](uk-Transforms) · [Tiếng Việt](vi-Transforms) · [العربية](ar-Transforms) · [فارسی](fa-Transforms) · [ไทย](th-Transforms)

> Wspólne zrzuty ekranu przedstawiają interfejs w języku angielskim.

# Transformacje

Transformacje zmieniają kształt skalowanej siatki. To one zamieniają zwykły rząd lub prostokąt w coś z przerwami, zmianami wysokości, przesunięciami lub łukami.

![Wartości Odstępu, Stopni i Przesunięcia obok przekształconej siatki](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/transforms.png)

## Wybierz sposób dostosowania transformacji

Otwórz **K → Skalowanie → Rozmieszczanie**, aby bezpośrednio wprowadzać **Odstęp (m)**, **Stopnie (m)**, **Przesunięcie (m)** i **Przesunięcie Z (m)** w Panelu Smart. Użyj wiersza **Obrót** poniżej, aby ustawić kąt dla każdej kopii i jej selektor progresji X/Y. Panel zachowuje osie X/Y/Z siatki nawet przy włączonym sterowaniu względem gracza.

Alternatywnie, użyj klawiszy modyfikujących z kółkiem myszy lub klawiaturą numeryczną opisanymi poniżej. Aktywne HUD w czasie rzeczywistym wyświetla aktywną transformację, docelową oś i wartość podczas jej dostosowywania; nie jest to osobny panel wprowadzania wartości. Przy wyłączonym **Zastosuj rozmieszczanie natychmiast**, edycje geometrii w Panelu czekają na **Zastosuj**. Zastosowanie aktualizuje podgląd; strzał z Materializatora FICSIT buduje obiekt.

## Odstęp

Odstęp dodaje dodatkową odległość między każdą kopią.

Używaj go do:

- Rzędy maszyn wymagające miejsca na taśmociągi.
- Fundamenty z celowymi przerwami.
- Czytelniejsze układy produkcyjne.

Sterowanie:

- Przytrzymaj `;`.
- Użyj `Num 8`, `Num 5` lub kółka myszy.
- Naciśnij `Num 0`, aby przełączać między odstępem X, Y i Z.

## Stopnie

Stopnie podnoszą lub obniżają każdy rząd lub kolumnę.

Używaj ich do:

- Układy fundamentów w formie schodów.
- Fabryki tarasowe.
- Prace z rampami i strukturami dekoracyjnymi.

Sterowanie:

- Przytrzymaj `I`.
- Użyj `Num 8`, `Num 5` lub kółka myszy.
- Naciśnij `Num 0`, aby przełączać między stopniowaniem X i Y.

## Przesunięcie

Przesunięcie przesuwa wiersze lub warstwy.

Używaj go do:

- Wzory wyglądające na ukośne.
- Przesunięte rzędy maszyn.
- Pochylone lub kątowe układy wielowarstwowe.

Sterowanie:

- Przytrzymaj `Y`.
- Użyj `Num 8`, `Num 5` lub kółka myszy.
- Naciśnij `Num 0`, aby przełączyć między rodzinami przesunięć **Stos** i **Płasko**; ponownie naciśnij `Y`, aby zmienić kierunek w obrębie rodziny (`Num 9` / `Num 3` bezpośrednio przełączają na Stos lub Płasko).

## Obrót

Obrót umieszcza kopie wokół poziomego łuku — każda kolejna kopia jest obracana o nieco większy kąt niż poprzednia.

Używaj go do:

- Zakrzywione ściany.
- Okrągłe wzory fundamentów.
- Dekoracyjne łuki.

Sterowanie:

- Przytrzymaj `,`.
- Użyj `Num 8`, `Num 5` lub kółka myszy, aby ustawić kąt dla każdej kopii.
- Naciśnij `Num 0` (lub użyj **selektora X/Y w wierszu Obrót panelu Smart!**), aby wybrać oś siatki, wzdłuż której następuje rotacja:
  - **X** (domyślnie) — rotacja kumuluje się wzdłuż kolumn, więc **trasa** zakrzywia się podczas rozszerzania.
  - **Y** — rotacja kumuluje się wzdłuż wierszy, więc **wiersze** rozchodzą się wachlarzowo wokół osi pionowej.

Obrót siatki tworzy poziomy łuk odchylenia (yaw); nie dodaje narzędzia do łuku pionowego. **Obrót ściany** dla podpór ściennych rurociągów/hipertub to osobna natywna kontrola 45°, która obraca samą podporę, w tym biegi pionowe. Natywne pochylone filary również zachowują wybraną układ odniesienia obiektu nadrzędnego podczas powtarzania.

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
