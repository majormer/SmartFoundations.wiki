[English](Controls) · [Deutsch](de-Controls) · [Español](es-Controls) · [Français](fr-Controls) · [Italiano](it-Controls) · [日本語](ja-Controls) · [한국어](ko-Controls) · [Polski](pl-Controls) · [Português (Brasil)](pt-BR-Controls) · [Русский](ru-Controls) · [Türkçe](tr-Controls) · [简体中文](zh-Hans-Controls) · [繁體中文](zh-Hant-Controls) · [Български](bg-Controls) · [Magyar](hu-Controls) · [Norsk](no-Controls) · [Українська](uk-Controls) · [Tiếng Việt](vi-Controls) · [العربية](ar-Controls) · [فارسی](fa-Controls) · [ไทย](th-Controls)

> Wspólne zrzuty ekranu przedstawiają interfejs w języku angielskim.

# Sterowanie

Sterowanie Smart! jest dostępne w **Opcje > Przypisania klawiszy > „Sterowanie modyfikacją Smart!”**, więc możesz je zmienić. (Klawisze Smart! Camera znajdują się w sąsiedniej sekcji **„Sterowanie Smart! Camera”**.)

## Wybierz metodę sterowania

| Funkcja | Panel Smart | Sterowanie i informacja zwrotna w świecie |
|---|---|---|
| Siatka i transformacje | **K → Skalowanie**: bezpośrednie liczby, odstęp, stopnie, przesunięcie i obrót | Modyfikator + kółko lub klawisze numeryczne; HUD pokazuje bieżący cel i wartość |
| Auto-Connect | Sekcja połączeń; `U` otwiera ustawienia połączeń dla obsługiwanych obiektów budowlanych | Wygenerowane trasy i strzałki przepływu pojawiają się w podglądzie; normalne strzelanie z materializatora je buduje |
| Rozszerzenie | **K → Rozszerzenie → Wybierz źródło**; podsumowanie źródła, kierunek i kontrola rozmieszczenia | Najechanie na pasujące źródło pozostaje skrótem; kółko bez modyfikatora zmienia kierunek; kontrolki skalowania powtarzają moduł |
| Chodzenie | **K → Chodzenie**: kontrola segmentów, tras i połączeń | Steruj za pomocą udokumentowanych kontrolek Chodzenia; HUD raportuje aktywny segment i trasę |
| Ulepsz | **K → Ulepsz**: Promień/Sieć, cel, skanuj, poziomy i przegląd materiałów | **Wybierz cel** w trybie Sieci tymczasowo akceptuje jedno kliknięcie w świecie; HUD nie jest formularzem ulepszenia |
| Przywróć | **K → Przywróć**: Zestawy siatki i Moduły | Po wczytaniu dostosuj podgląd za pomocą kontrolek skalowania; `U` + `Num 9/3` przełącza ostatnie przywrócenia |
| Układ HUD/Kamera | `F8` otwiera edycję układu | Przeciągaj/zmieniaj rozmiar, gdy odblokowane; **Gotowe / Zablokuj** zatwierdza; tryb/zoom kamery mają też własne klawisze |

Oferowane są tylko sterowania mające zastosowanie do wybranego obiektu budowlanego. HUD to informacja zwrotna na żywo, a nie kolejny panel bezpośredniego wprowadzania. Poniższe ustawienia domyślne można zmienić; sprawdź stronę każdej funkcji, aby poznać jej przepływ pracy i ograniczenia.

![Panel skalowania umożliwia bezpośrednie ustawianie wartości położenia obok podglądu w świecie gry.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

Panel umożliwia bezpośrednie wpisywanie wartości; rolka i klawiatura dostosowują to samo rozmieszczenie, a HUD pokazuje informacje zwrotne.

## Domyślne klawisze

| Klawisz | Co robi |
|-----|--------------|
| `K` | Otwórz lub zamknij wspólne okno Skalowanie / Rozszerzenie / Chodzenie / Ulepsz / Przywróć |
| `F8` | Edytuje układ HUD; przy zainstalowanym Smart Camera edytuje układy HUD i kamery razem |
| `Num Decimal` | Przełącza asystę budowania Smart na tę sesję |
| `Num 8` | Zwiększa aktywną wartość |
| `Num 5` | Zmniejsza aktywną wartość |
| `Num 6` | Zwiększa liczbę siatki Y |
| `Num 4` | Zmniejsza liczbę siatki Y |
| `Num 9` | Zwiększa liczbę siatki Z |
| `Num 3` | Zmniejsza liczbę siatki Z |
| `X` | Przytrzymaj, aby dostosować X za pomocą wspólnych kontrolek lub kółka myszy |
| `Z` | Przytrzymaj, aby dostosować Y za pomocą wspólnych kontrolek lub kółka myszy |
| `X + Z` | Przytrzymaj oba, aby dostosować Z za pomocą wspólnych kontrolek lub kółka myszy |
| `;` | Przytrzymaj tryb Odstęp |
| `I` | Przytrzymaj tryb Stopnie |
| `Y` | Przytrzymaj tryb Przesunięcie |
| `,` | Przytrzymaj tryb Obrót |
| `Num 0` | Przełącza oś aktywnego trybu |
| `U` | Wybór receptury w budynkach produkcyjnych; ustawienia połączeń lub podpór znaków dla obsługiwanych obiektów budowlanych |
| `Num 1` | Przełącza strzałki kierunku |
| `Mouse Wheel` | Dostosowuje aktywny tryb Smart, lub obraca w standardowy sposób, gdy żaden tryb Smart nie jest aktywny |

## Tymczasowo wyłącz Smart

Naciśnij **Num Decimal**, aby przełączyć asystę budowania Smart na bieżącą sesję. Wyłączenie anuluje aktywny podgląd Smart. Wybierz recepturę ponownie, aby umieścić normalnie, w tym standardowe schematy zbyt duże dla rozmieszczenia Smart. Naciśnij ten sam klawisz, aby ponownie włączyć asystę.

Zapisane ustawienia moda pozostają nienaruszone. Wybór przetrwa zmiany receptur i schowanie narzędzia, a każdy gracz w trybie wieloosobowym kontroluje własną asystę. Zmień przypisanie **Przełącz Smart (Sesja)** w Opcjach, jeśli Twoja klawiatura nie ma klawiatury numerycznej. Jest to osobna funkcja od poniższego skrótu podwójnego naciśnięcia Num 0.

Zobacz [Asysta Smart](pl-Smart-Assistance), aby poznać pełny przebieg pracy.

## Podstawowe skalowanie

Gdy skalujesz tylko siatkę:

- `Num 8` / `Num 5` zmienia X.
- `Num 6` / `Num 4` zmienia Y.
- `Num 9` / `Num 3` zmienia Z.

Aby skalować kółkiem myszy, przytrzymaj `X`, `Z` lub oba.

## Klawisze trybu

Niektóre klawisze są przytrzymywane, aby tymczasowo zmienić działanie kontrolek zwiększania/zmniejszania.

| Przytrzymaj | Tryb | Użyj do |
|------|------|------------|
| `;` | Odstęp | Dodawanie lub usuwanie przerw |
| `I` | Stopnie | Podnoszenie lub obniżanie rzędów lub kolumn |
| `Y` | Przesunięcie | Przesuwanie rzędów lub warstw |
| `,` | Obrót | Tworzenie poziomego łuku |
| `U` | Receptura | Wybieranie lub czyszczenie receptury |

Podczas przytrzymywania jednego z tych trybów użyj `Num 8`, `Num 5` lub kółka myszy, aby dostosować wartość. Naciśnij `Num 0` — lub szybko **ponownie naciśnij przytrzymywany klawisz trybu** — aby przełączyć oś, którą tryb edytuje, bez sięgania po klawiaturę numeryczną.

## Przesunięcie: Stos i Płasko

Przesunięcie ma cztery wzorce, podzielone na dwie rodziny:

- **Stos** — pionowy stos, który przechyla się w miarę wznoszenia.
- **Płasko** — rząd, który dryfuje na boki w miarę biegu.

`Num 0` przełącza między Stosem a Płaskim, ponowne naciśnięcie klawisza Przesunięcia (`Y`) zmienia kierunek wewnątrz rodziny, a `Num 9` / `Num 3` przechodzą bezpośrednio do Stosu lub Płaskiego.

## Sterowanie względem gracza (opcjonalne)

Włącz **Sterowanie względem gracza** w ustawieniach moda (Zachowanie budynku), a budowanie będzie podążać za kierunkiem, w który patrzysz, zamiast za stałymi osiami kompasu:

- **Kółko myszy** rozszerza budowę w kierunku, w którym jesteś zwrócony.
- Klawiatura numeryczna staje się **kompasem**: `Num 8` / `Num 5` od Ciebie i do Ciebie, `Num 6` / `Num 4` w prawo i w lewo, `Num 9` / `Num 3` w górę i w dół.
- Gdy przytrzymujesz tryb transformacji, HUD wskazuje, co steruje kółkiem — **Naprzód**, **Bocznie** lub **Pionowo** — a szybkie ponowne naciśnięcie klawisza trybu przełącza między nimi.

Domyślnie jest wyłączone, więc Twoje klasyczne sterowanie pozostaje niezmienione, dopóki go nie włączysz. Panel Smart zawsze pozostaje na stałych osiach X/Y/Z.

## Obrócone podpory i sterowanie trasą

Dla pionowych przebiegów Rurociągu/Hipertuby po ścianie z włączonym Sterowaniem względem gracza, **X+Z + kółko** skaluje pionowo, a **Z + kółko** skaluje bocznie. Panel nadal udostępnia osie X/Y/Z budynku; strzałki pokazują obrócone kierunki. Standardowe sterowanie filarami również podąża za zaakceptowaną pochyloną układem odniesienia.

Chodzenie wykorzystuje sterowanie względem segmentu dla posuwu, pasów, poziomów, skrętu, wznoszenia i przesunięcia. Sterowanie względem gracza nie remapuje tych znaczeń trasy. Rozpocznij lub wznów magistralę przewodów, wybierając jej **pasującą nakładaną podporę**, a nie samą recepturę rury/taśmy. Zobacz [Chodzenie Smart](pl-Smart-Walking).

Domyślne ustawienia kamery: `[` przełącza kąty widoku budynku, `]` + kółko dostosowuje dystans, a **F8** wchodzi/wychodzi z edycji układu. Każdą akcję można przypisać ponownie. Poza Trybem edycji nakładki nie przechwytują kliknięć rozmieszczania. Kamery dostarczane z absolutnymi pozycjami świata używają sterowania celowniczego moda dostarczającego, a nie klawiszy kąta budynku.

## Powtórz ostatnie przywrócenie

Przytrzymaj `U` i naciśnij `Num 9`, aby przechodzić przez ustawienia przywracania Smart zastosowane w tej sesji (od najnowszych), lub `Num 3`, aby cofnąć się. Każde z nich aktywuje się do rozmieszczenia tak samo, jak naciśnięcie **Zastosuj** w Panelu Smart — więc wielokrotne rozmieszczanie tego samego przywrócenia to tylko celowanie, kliknięcie, `U` + `Num 9`, celowanie, kliknięcie.

## Podwójne naciśnięcie Num 0

Podwójne naciśnięcie `Num 0` bez przytrzymywanego klawisza trybu przełącza Auto-Łączenie i Rozszerzenie Smart dla bieżącej sesji. Jest to przydatne, gdy Smart! próbuje pomóc, ale chcesz wykonać jedno normalne rozmieszczenie.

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
