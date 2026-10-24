[English](Water-Extractors) · [Deutsch](de-Water-Extractors) · [Español](es-Water-Extractors) · [Français](fr-Water-Extractors) · [Italiano](it-Water-Extractors) · [日本語](ja-Water-Extractors) · [한국어](ko-Water-Extractors) · [Polski](pl-Water-Extractors) · [Português (Brasil)](pt-BR-Water-Extractors) · [Русский](ru-Water-Extractors) · [Türkçe](tr-Water-Extractors) · [简体中文](zh-Hans-Water-Extractors) · [繁體中文](zh-Hant-Water-Extractors) · [Български](bg-Water-Extractors) · [Magyar](hu-Water-Extractors) · [Norsk](no-Water-Extractors) · [Українська](uk-Water-Extractors) · [Tiếng Việt](vi-Water-Extractors) · [العربية](ar-Water-Extractors) · [فارسی](fa-Water-Extractors) · [ไทย](th-Water-Extractors)

> Wspólne zrzuty ekranu przedstawiają interfejs w języku angielskim.

# Pompy wodne

Pompy wodne obsługują poziome siatki Smart, Rozszerzenie i Przywracanie. Ich miejsca docelowe muszą pozostać prawidłowymi miejscami umieszczenia na wodzie.

## Skalowanie lub rozszerzanie rzędu

Zaznacz Pompę wodną i użyj liczników siatki X/Y oraz odstępu dla układu poziomego. Aby użyć Rozszerzenia, przytrzymaj pasującą pompę i celuj w istniejącą, a następnie sprawdź skopiowaną pompę i obsługiwane połączenia rurociągów przed budową. Zobacz [Rozszerzenie](pl-Extend), aby poznać kierunek i sterowanie przechwyconymi modułami.

Każdy element podrzędny korzysta z kontroli głębokości wody i terenu, które są już stosowane przez skalowanie Smart. Poprawna pierwsza pompa nie sprawia, że pozostałe miejsca docelowe są prawidłowe. Przesunięcie rzędu na płytką wodę lub teren może je unieważnić.

![Poziomy podgląd dwóch pomp wodnych Smart obok ich kontrolek Skalowania, z wyłączonym powtarzaniem pionowym.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-horizontal-grid.png)

Ten podgląd **2×1×1** powtarza dwie Pompy wodne poziomo w rzeczywistej wodzie. Oba miejsca docelowe przeszły walidację rozmieszczania; **Siatka Z** i **Odstęp Z** są wyłączone. Niebieskie podglądy nie są zbudowane i nie pokazano rozdzielacza rur. W tym przykładzie włączone jest szeregowe łączenie zasilania.

## Połącz wyjścia

Po umieszczeniu poziomej siatki pomp wyrównaj odpowiedni rząd Skrzyżowań rurociągów z ich wyjściami. Przy włączonym Auto-Connect rur sprawdź krótkie odgałęzienia i wspólny rurociąg przed budową. Cała trasa powinna omijać brzeg i skały. Obowiązują zwykłe zasady umieszczania i koszty materiałów.

![Dwie Pompy wodne powielone poziomo, z krótkimi odgałęzieniami Auto-Connect do jednego wspólnego rurociągu.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-connected-manifold.png)

Dwie Pompy wodne powielone poziomo, z krótkimi odgałęzieniami Auto-Connect do jednego wspólnego rurociągu.

Ten przykład pokazuje połączony układ. Doprowadź zasilanie, aby uruchomić pompy.

## Wybór sterowania

Dla siatki poziomej otwórz **K → Skalowanie** i wprowadź **Siatka X/Y** oraz **Odstęp X/Y**, lub użyj [sterowania skalowaniem kółkiem i klawiaturą numeryczną](pl-Controls). HUD w czasie rzeczywistym raportuje siatkę i aktywny odstęp, podczas gdy podgląd w świecie pokazuje, gdzie trafi każda pompa. Sterowanie siatką pionową nie aktywuje kolejnej warstwy wody.

Aby użyć opcji Rozszerzenie, wyceluj w istniejący kompatybilny ekstraktor z wyposażoną pasującą recepturą, a następnie dostosuj przechwycony rząd za pomocą Panelu lub sterowania w świecie gry. W przypadku zapisanego Modułu skorzystaj z poniższego przepływu pracy Przywracania. W każdym przypadku sprawdź każde miejsce docelowe i trasę rurociągu przed użyciem Materializatora FICSIT.

## Przywracanie zapisanego układu

Przechwyć obsługiwany układ Rozszerzenia jako Moduł, a następnie użyj **K → Przywróć → Moduły → Wczytaj moduł**, aby ponownie wyświetlić podgląd. Ponownie sprawdź każde miejsce docelowe i pełny koszt materiałów; funkcja Przywróć nadal weryfikuje rozmieszczenie wody.

Pompy wodne pozostają poziome: pionowe siatki oraz pionowe warstwy Rozszerzenia/Przywracania są wykluczone. Inne ekstraktory zasobów nie zyskują skalowania swobodnego rozmieszczania dzięki temu wsparciu. Wiertnice mogą zamiast tego użyć [Smart Upgrade](pl-Smart-Upgrade) na swoich oryginalnych węzłach zasobów.

---

_Ostatnia aktualizacja: 2026-10-22 · Smart! v35.0.0 / Smart Camera v2.0.0 (wersja robocza)_

---

<!-- localized-navigation -->

**Smart!**

[Strona główna](pl-Home) · [Szybki start](pl-Quick-Start) · [Filmy i poradniki](pl-Videos-and-Tutorials) · [Sterowanie](pl-Controls) · [Kontroler i Steam Deck](pl-Controller-and-Steam-Deck) · [Panel Smart i HUD](pl-Smart-Panel-and-HUD) · [FAQ](pl-FAQ) · [Galeria funkcji](pl-Feature-Gallery) · [Galeria budynków](pl-Buildable-Gallery)

**Funkcje**

[Pomoc Smart](pl-Smart-Assistance) · [Skalowanie siatki](pl-Grid-Scaling) · [Transformacje](pl-Transforms) · [Auto-Connect](pl-Auto-Connect) · [Auto-Connect z podnośnikiem](pl-Lift-Assisted-Auto-Connect) · [Siatki podnośników taśmowych](pl-Conveyor-Lift-Grids) · [Pompy wodne](pl-Water-Extractors) · [Schematy](pl-Blueprints) · [Rozszerzenie](pl-Extend) · [Chodzenie Smart](pl-Smart-Walking) · [Przywracanie Smart](pl-Smart-Restore) · [Ulepszanie Smart](pl-Smart-Upgrade) · [Demontaż Smart](pl-Smart-Dismantle) · [Smart Camera](pl-Smart-Camera) · [Integracja kamery dla twórców modów](pl-Smart-Camera-Integration)

**Referencje**

[Słownik](pl-Glossary) · [Obsługiwane budynki](pl-Supported-Buildings) · [Referencja ustawień](pl-Settings-Reference) · [Kompatybilność i tryb wieloosobowy](pl-Compatibility-and-Multiplayer) · [FAQ](pl-FAQ) · [Historia i podziękowania](pl-History-and-Credits) · [Wspomóż rozwój](pl-Support-Development) · [Rozwiązywanie problemów](pl-Troubleshooting) · [Lista kontrolna zrzutów ekranu](pl-Screenshot-Checklist)
