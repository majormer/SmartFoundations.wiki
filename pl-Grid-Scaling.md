[English](Grid-Scaling) · [Deutsch](de-Grid-Scaling) · [Español](es-Grid-Scaling) · [Français](fr-Grid-Scaling) · [Italiano](it-Grid-Scaling) · [日本語](ja-Grid-Scaling) · [한국어](ko-Grid-Scaling) · [Polski](pl-Grid-Scaling) · [Português (Brasil)](pt-BR-Grid-Scaling) · [Русский](ru-Grid-Scaling) · [Türkçe](tr-Grid-Scaling) · [简体中文](zh-Hans-Grid-Scaling) · [繁體中文](zh-Hant-Grid-Scaling) · [Български](bg-Grid-Scaling) · [Magyar](hu-Grid-Scaling) · [Norsk](no-Grid-Scaling) · [Українська](uk-Grid-Scaling) · [Tiếng Việt](vi-Grid-Scaling) · [العربية](ar-Grid-Scaling) · [فارسی](fa-Grid-Scaling) · [ไทย](th-Grid-Scaling)

> Wspólne zrzuty ekranu przedstawiają interfejs w języku angielskim.

# Skalowanie siatki

Skalowanie siatki to główna funkcja Smart!. Pozwala ona zamienić jeden podgląd z materializatora FICSIT w wiele budowli.

Używaj jej do:

- Dużych platform z fundamentów.
- Rzędów maszyn.
- Ścian magazynowych.
- Powtarzalnych ścian, ramp, barier i innych prostych budowli.

![Liczby siatki i odpowiadające im podglądy fundamentów](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## Jak z tego korzystać

1. Wyposaż się w budowlę.
2. Wyceluj tam, gdzie ma znaleźć się pierwsza budowla.
3. Zwiększaj X, Y lub Z, aż podgląd będzie odpowiadać pożądanemu układowi.
4. Kliknij raz, aby zbudować całą siatkę.

Smart! wyświetla pełny podgląd przed zatwierdzeniem. Każda skopiowana budowla kosztuje materiały.

## Kontrole Panelu, kółka i klawiatury

- **Panel:** otwórz **K → Skalowanie**, wpisz liczebności **Siatki** X/Y/Z i użyj przycisków kierunku dla każdej osi. Naciśnij **Zastosuj**, jeśli natychmiastowe edycje rozmieszczenia są wyłączone.
- **Kółko myszy:** przytrzymaj `X` dla X, `Z` dla Y lub `X + Z` dla Z, a następnie przewijaj.
- **Klawiatura numeryczna:** użyj `8/5` dla X, `6/4` dla Y i `9/3` dla Z.

Uruchomiony HUD raportuje siatkę i aktywną korektę. Sterowanie względem gracza zmienia sposób, w jaki sterowanie światem wybiera kierunek; Panel zachowuje siatkę X/Y/Z. Zobacz [Sterowanie](pl-Controls) i [Transformacje](pl-Transforms).

## Zrozumienie osi X, Y i Z

| Oś | W prostych słowach |
|------|-------------------|
| X | Naprzód/wstecz od początkowej budowli |
| Y | W lewo/w prawo od początkowej budowli |
| Z | Warstwy w górę/w dół |

Dokładny kierunek zależy od rotacji budowli. Jeśli obrócisz hologram, siatka również się obróci.

## Wartości ujemne

Użyj przycisków kierunku +/− dla każdej osi w Panelu lub odpowiednich sterowań kierunkowych, aby rozszerzać siatkę w przeciwnym kierunku. Jest to przydatne, gdy punkt początkowy znajduje się po dalszej stronie układu, a chcesz, aby siatka rosła w Twoją stronę.

Aby poznać pełny przebieg pracy z rozmieszczaniem podnośników, zobacz [Siatki podnośników taśmowych](pl-Conveyor-Lift-Grids).

## Wybrane kształty i specjalne osie

Podnośniki taśmowe kl. 1–kl. 6 mogą być powtarzane po wybraniu pierwszego końca, wysokości i kierunku górnego. Kopie zachowują kształt i przepływ podnośnika; każda wymaga własnego odpowiedniego natywnego mocowania. Natywne filary używają akceptowanego pochylenia dla kopii i odstępów. Ścienne podpory rurociągów i hipertub podążają za rotacją wybranego obiektu nadrzędnego, w tym dla pionowych odcinków. Strzałki i sterowanie względem gracza używają tego samego układu odniesienia; Panel zachowuje pola X/Y/Z.

Belki zachowują wybraną długość i tryb, drabiny zachowują natywne odstępy segmentów, a odskocznie zachowują wybrany kąt wyrzutu. Siatki tablic oferują podpory **Auto / Brak**; użyj zwykłego pchnięcia, aby je ustawić. Nadal obowiązują natywne mocowania i uprawnienia do rozmieszczania.

## Duże siatki

Smart! jest zaprojektowany do skalowania na dużą skalę. Duże podglądy używają lżejszych reprezentacji, gdzie jest to wspierane, a powiększanie siatki dodaje nową część – wszystko, co już umieściłeś, zostaje na miejscu, bez przerysowywania całego podglądu od nowa. Przeskok bezpośrednio do bardzo dużej siatki wypełnia się stopniowo przez chwilę lub dwie, zamiast zawieszać grę, gdy wszystko pojawia się naraz. (Bardzo duże siatki są nadal ograniczone przez to, ile silnik gry może obsłużyć w jednym momencie; Smart! ostrzeże Cię, gdy zbliżysz się do tego limitu. Jeśli rozmieszczenie jest zbyt duże, aby gra mogła je zaakceptować jednym kliknięciem, Smart! teraz odrzuca je z komunikatem "Placement too large" zamiast cicho zawodzić – Twój podgląd pozostaje aktywny, więc po prostu zmniejsz skalę o jeden lub dwa kroki, umieść obiekt i kontynuuj siatkę stamtąd.)

## Obsługiwane elementy budowlane

Smart! najlepiej działa ze standardowymi elementami budowlanymi o znanych rozmiarach i normalnym zachowaniu przy rozmieszczaniu. Niektóre specjalne hologramy w Satisfactory są bardziej skomplikowane i mogą wymagać dedykowanego wsparcia ze strony Smart!.

Elementy budowlane typu słup również skalują się – Słupy taśmociągu, Podpory rurociągu i Ścienne wsporniki rurociągu – a Smart! przenosi ich wysokość (oraz kąt górnej części podpory rurociągu) na całą linię. Gdy skalujesz linię podpór, Smart! może również zbudować ciąg taśmociągu lub rurociągu między nimi; zobacz [Auto-Connect](pl-Auto-Connect).

Gniazda ścienne kl. 1-kl. 3 jednostronne i dwustronne obsługują skalowanie siatki z domyślnym interwałem 1 m. Ich podglądy energetyczne uwzględniają pojemność połączeń każdej strony gniazda.

Jeśli element budowlany nie skaluje się poprawnie, spróbuj najpierw mniejszego testu i zgłoś nazwę elementu budowlanego w zgłoszeniu.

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
