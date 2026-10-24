[English](Compatibility-and-Multiplayer) · [Deutsch](de-Compatibility-and-Multiplayer) · [Español](es-Compatibility-and-Multiplayer) · [Français](fr-Compatibility-and-Multiplayer) · [Italiano](it-Compatibility-and-Multiplayer) · [日本語](ja-Compatibility-and-Multiplayer) · [한국어](ko-Compatibility-and-Multiplayer) · [Polski](pl-Compatibility-and-Multiplayer) · [Português (Brasil)](pt-BR-Compatibility-and-Multiplayer) · [Русский](ru-Compatibility-and-Multiplayer) · [Türkçe](tr-Compatibility-and-Multiplayer) · [简体中文](zh-Hans-Compatibility-and-Multiplayer) · [繁體中文](zh-Hant-Compatibility-and-Multiplayer) · [Български](bg-Compatibility-and-Multiplayer) · [Magyar](hu-Compatibility-and-Multiplayer) · [Norsk](no-Compatibility-and-Multiplayer) · [Українська](uk-Compatibility-and-Multiplayer) · [Tiếng Việt](vi-Compatibility-and-Multiplayer) · [العربية](ar-Compatibility-and-Multiplayer) · [فارسی](fa-Compatibility-and-Multiplayer) · [ไทย](th-Compatibility-and-Multiplayer)

# Zgodność i tryb wieloosobowy

Smart! jest zaprojektowany tak, aby być przyjaznym dla zapisów gry. Umieszcza normalne budynki Satisfactory i nalicza normalne koszty materiałów.

## Obsługiwana wersja gry

Smart! 35.0.0 jest przeznaczony dla **Satisfactory 1.2.4 / CL 502094 lub nowszego** oraz **SML 3.12.x**. Zaktualizuj grę i mod loader przed instalacją. Starsze wersje gry nie są obsługiwane.

Smart Camera 2.0 i Smart! 35.0 muszą być aktualizowane jako kompatybilna para, gdy oba są zainstalowane. Kamera działa również samodzielnie; narzędzia budowlane Smart nie wymagają Kamery. Preferencje Kamery i wygląd HUD należą do każdego lokalnego gracza, a nie do wszystkich na serwerze.

## Bezpieczeństwo zapisu

Jeśli usuniesz Smart!, budynki, które umieścił, powinny pozostać normalnymi budynkami Satisfactory. Utracisz wygodne narzędzia Smart!, ale fabryka powinna nadal być wczytywalna.

## Inne mody

Smart! najlepiej współpracuje z:

- Standardowymi budowlami.
- Modyfikowanymi budowlami, które zachowują się jak normalne budowle Satisfactory.
- Standardowym zachowaniem rozmieszczania i hologramów.

Niektóre modyfikowane lub nietypowe budowle mogą nie skalować się poprawnie, dopóki Smart! nie uzyska dla nich jawnego wsparcia.

## Tryb wieloosobowy

Smart! działa w trybie wieloosobowym na dedykowanych serwerach. Każda funkcja Smart! — Skalowanie siatki, Auto-Łączenie (taśmociągi, rurociągi i energia), Schematy Smart, Rozszerzenie, Ulepszanie Smart, Przywracanie Smart i Demontaż Smart — działa, gdy grasz jako klient, z normalnymi kosztami budowy. Wszystko, co umieszcza Smart!, jest standardowym, w pełni replikowanym budynkiem w grze: inni gracze go widzą, mogą z niego korzystać i mogą go zdemontować, tak jakbyś zbudował go ręcznie.

- **Serwery dedykowane:** obsługiwane są zarówno Windows, jak i Linux.
- **Limit rozmiaru Schematów Smart:** pojedyncze rozmieszczenie siatki schematu na serwerze jest ograniczone (około dwóch tysięcy budynków lub kilkuset łączących taśmociągów/rurociągów, w zależności od tego, co nastąpi szybciej). Przekroczenie tego limitu sprawia, że Smart! odrzuca rozmieszczenie — HUD informuje o konieczności budowy w mniejszych sekcjach, a siatka pozostaje aktywna, więc możesz to zrobić. Bezpieczny limit ładunku konstrukcyjnego dotyczy również trybu jednoosobowego i sesji z hostem. Wyłącz [Asystę Smart](pl-Smart-Assistance) i wybierz przepis ponownie, aby normalnie rozmieścić duży schemat z podstawowej wersji gry.
- **Duże siatki są budowane progresywnie:** zatwierdzenie bardzo dużego skalowanego obiektu buduje go w tle przez chwilę, dzięki czemu serwer pozostaje responsywny, a nikt nie zostaje rozłączony podczas budowy.
- **Dla administratorów serwera:** zainstaluj tę samą wersję Smart! na serwerze i na każdym kliencie. Menedżer Modów utrzymuje zgodność wersji podczas aktualizacji.
- **Smart Camera** (mod towarzyszący) również działa w trybie wieloosobowym.

Tryb wieloosobowy jest nowszy niż jednoosobowy, więc jeśli coś zachowuje się inaczej w sesji wieloosobowej niż w jednoosobowej, jest to błąd — zgłoś go na GitHubie lub Discordzie, podając, co budowałeś i czy byłeś hostem, czy klientem.

Przełącznik asysty w sesji każdego gracza wpływa tylko na jego własne narzędzia budowy. Zdalne Rozszerzenie/Przywracanie utrzymuje podgląd i ustawienia hosta lokalnej sesji oddzielone od operacji klienta.

## Znane zgłoszenia wciąż badane

- Okresowe awarie związane z deszczem/demontażem ([#514](https://github.com/majormer/SmartFoundations/issues/514)); ochrona została ulepszona, ale przyczyna źródłowa pozostaje nierozwiązana.
Profile odstępów budynków od modów zewnętrznych nie są ogólnie utrzymywane. Zgodne ręczne ustawienie odstępów to obejście, a nie obietnica wsparcia dla pełnego zestawu budynków innego moda.

Zgłaszając te błędy, podaj wersje gry/Smart!/SML, czy jesteś hostem, czy klientem, układ i ustawienia, inne zainstalowane mody oraz zapis gry lub schemat odtwarzające zachowanie, jeśli są dostępne.

## Kreator schematów

Obsługiwane natywne rozmieszczenia zachowują własność Kreatora, dzięki czemu są przechwytywane podczas zapisywania Schematu. Smart nie usuwa natywnych ograniczeń Kreatora: budynek niedozwolony tam w podstawowej wersji gry nie staje się dozwolony dzięki Smart. Sprawdź [Obsługiwane Budynki](pl-Supported-Buildings), aby poznać odpowiednie procedury.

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
