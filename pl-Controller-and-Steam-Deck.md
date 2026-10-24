[English](Controller-and-Steam-Deck) · [Deutsch](de-Controller-and-Steam-Deck) · [Español](es-Controller-and-Steam-Deck) · [Français](fr-Controller-and-Steam-Deck) · [Italiano](it-Controller-and-Steam-Deck) · [日本語](ja-Controller-and-Steam-Deck) · [한국어](ko-Controller-and-Steam-Deck) · [Polski](pl-Controller-and-Steam-Deck) · [Português (Brasil)](pt-BR-Controller-and-Steam-Deck) · [Русский](ru-Controller-and-Steam-Deck) · [Türkçe](tr-Controller-and-Steam-Deck) · [简体中文](zh-Hans-Controller-and-Steam-Deck) · [繁體中文](zh-Hant-Controller-and-Steam-Deck) · [Български](bg-Controller-and-Steam-Deck) · [Magyar](hu-Controller-and-Steam-Deck) · [Norsk](no-Controller-and-Steam-Deck) · [Українська](uk-Controller-and-Steam-Deck) · [Tiếng Việt](vi-Controller-and-Steam-Deck) · [العربية](ar-Controller-and-Steam-Deck) · [فارسی](fa-Controller-and-Steam-Deck) · [ไทย](th-Controller-and-Steam-Deck)

# Kontroler i Steam Deck (Eksperymentalne)

> ⚠️ **Eksperymentalne / wkład społeczności.** Smart! został stworzony dla klawiatury i myszy i nie
> ma oficjalnych *przypisań* dla kontrolera — mapujesz jego klawisze za pomocą **Steam Input** (edytora
> układu kontrolera dla konkretnej gry w Steam). Począwszy od wersji **34.2.0** mod zawiera jedno
> ustawienie stworzone z myślą o kontrolerach: **Tap to Toggle Transform Modes** (Przełącz tryby transformacji
> dotknięciem) (patrz poniżej), które pozwala menu radialnemu Steam Input natywnie sterować trybami Smart!.
> Opinie i lepsze układy są bardzo mile widziane na kanale #help na [Discordzie](https://discord.gg/SgXY4CwXYw).

## Dlaczego to działa bez konfliktów

Tryb budowy w podstawowej wersji Satisfactory używa tylko **przycisków akcji, spustów, krzyżaka i gałek**.
Pozostawia najbardziej przydatne powierzchnie Steam Decka **całkowicie wolne**: oba **trackpady**, wszystkie cztery
**tylne łopatki** (L4/L5/R4/R5) oraz **żyroskop**. Umieść każde przypisanie Smart! na tych nieużywanych powierzchniach i
nie ruszaj natywnych przycisków, a Smart! doda **zero konfliktów** z normalnym budowaniem i poruszaniem się.

> Jeśli kiedykolwiek zobaczysz, że natywne akcje kontrolera „przestają działać” po tej konfiguracji, prawie zawsze dzieje się tak,
> ponieważ *natywny* przycisk został przemapowany w Steam Input — a nie przez moda. Zachowaj ABXY / spusty / krzyżak
> na domyślnych ustawieniach i dodawaj przypisania Smart! tylko do trackpadów, łopatek i żyroskopu.

## Najważniejsze przypisanie: Panel Smart

Najskuteczniejszą rzeczą, jaką możesz zrobić, jest przypisanie **jednego przycisku do Panelu Smart** (domyślny klawisz `K`).
Panel to pełny formularz na ekranie, który nawiguje się gałką + `A`, i udostępnia **każdą** funkcję Smart!
— wszystkie osie skalowania, odstępy, stopnie, przesunięcia, obrót, przepis, przywracanie i przełączniki — bez
**jakiegokolwiek przytrzymywania klawiszy**. Jeśli nic innego nie zrobisz, to samo w sobie sprawia, że Smart! jest używalne na kontrolerze.

## Nawigacja po zadaniach w Smart! 35

To samo przypisanie `K` otwiera teraz wspólne okno Skalowanie / Chodzenie / Ulepszanie / Przywracanie. Dostępne zadania zależą od wybranego budynku. Zachowaj mapowanie kursora dostępne dla kart zadań, kontrolek liczbowych i małych przycisków pomocy. Przypisz `F8`, jeśli chcesz edytora układu HUD/Kamera. Te dodatki nie zastępują istniejącego układu Steam Input; korzystanie z kontrolera pozostaje eksperymentalne.

## Zalecany układ Steam Deck

| Powierzchnia | Przypisanie Smart! |
|---|---|
| **R5** (tylny paddle) | **Panel Smart** — klawisz `K` (pełny dostęp do funkcji) |
| **L4** (przytrzymaj) | Modyfikator osi X — przytrzymaj klawisz `X` |
| **L5** (przytrzymaj) | Modyfikator osi Y — przytrzymaj klawisz `Z` |
| **L4 + L5** (przytrzymaj oba) | Oś Z — `X`+`Z` razem |
| **R4** (przytrzymaj) | Masowy demontaż — przytrzymaj `Left Ctrl` |
| **Prawy trackpad — przesunięcie** | Emulacja kółka myszy → dostosowuje wybraną oś / aktywny tryb (oraz obrót w grze, gdy żaden tryb nie jest aktywny) |
| **Lewy trackpad — radialny** | Klawiatura numeryczna: `Num 8`/`Num 5` (X ±), `Num 6`/`Num 4` (Y ±), `Num 9`/`Num 3` (Z ±), `Num 0` (zmiana osi), `Num 1` (przełączanie strzałek) |
| **Prawy trackpad — klik** | Radialne menu „Tryby Smart”: `;` `I` `Y` `,` `U` — włącz **Tap to Toggle Transform Modes**, a każdy wybór zablokuje dany tryb (patrz niżej) |
| **Żyroskop** *(opcjonalnie)* | Celowanie myszą do precyzyjnego celowania materializatorem FICSIT |

Mając tylko paddle'y i dwa trackpady, zyskujesz: wszystkie dyskretne skalowania (radialny lewy pad), ciągłe
skalowanie (paddle + kółko prawego pada), zmianę osi, przełączanie strzałek, masowy demontaż oraz — poprzez Panel
na R5 — dosłownie wszystko inne. Natywne sterowanie ruchem/budowaniem pozostaje na zwykłych przyciskach.

## Konfiguracja krok po kroku (Steam Input)

1. W Steam wybierz Satisfactory → **⚙ (Ustawienia kontrolera)** → **Edytuj układ**.
2. Zacznij od wbudowanego szablonu **Gamepad**, aby zachować natywne sterowanie budowaniem.
3. Włącz **Przyciski chwytu tylnego** dla zestawu akcji budowania.
4. Przypisz paddle'y: **R5** → `K`; **L4** → `X` (przytrzymaj); **L5** → `Z` (przytrzymaj); **R4** → `Left Ctrl`
   (przytrzymaj). (Jednoczesne naciśnięcie L4 + L5 naturalnie wysyła `X`+`Z` = oś Z.)
5. **Lewy trackpad** → dodaj **Menu radialne**, 8 pozycji, przypisanych do `Num 8`, `Num 5`, `Num 6`, `Num 4`,
   `Num 9`, `Num 3`, `Num 0`, `Num 1`. Oznacz je jako X+, X−, Y+, Y−, Z+, Z−, Zmień oś, Strzałki.
6. **Prawy trackpad** → ustaw zachowanie **dotyku** na **Kółko myszy** (steruje to skalowaniem na żywo i
   zmianami wartości). Opcjonalnie ustaw zachowanie **kliknięcia** na drugie menu radialne dla trybów (patrz niżej).
7. *(Opcjonalnie)* ustaw **Żyroskop** na „Jako mysz”, aktywowany przyciskiem lub dotknięciem trackpada, do precyzyjnego celowania.
8. **Zapisz**, a jeśli chcesz, **Wyeksportuj/Opublikuj** jako układ społecznościowy, aby inni mogli go pobrać.

## Tryby transformacji na kontrolerze: Tap to Toggle

**Tryby** transformacji Smart! — Odstęp (`;`), Stopnie (`I`), Przesunięcie (`Y`), Obrót (`,`),
Przepis (`U` na fabryce) — są normalnie aktywne przez **przytrzymanie**: trzymasz klawisz podczas przewijania.
Wybór w menu radialnym Steam Input to chwilowe *stuknięcie*, więc menu nie może trzymać klawisza za Ciebie. Do tego
służy ustawienie **Tap to Toggle Transform Modes** *(Mody → Smart! →
Zachowanie budowania, domyślnie wyłączone; dodane w 34.2.0 —
[issue #482](https://github.com/majormer/SmartFoundations/issues/482))*.

Przy włączonym ustawieniu:

- **Stuknij klawisz trybu raz** → tryb włącza się **na stałe**. Przewijaj prawy trackpad
  (kółko myszy), aby dostosować; radialne menu klawiatury numerycznej z `Num 0` nadal zmienia oś/cel trybu.
- **Stuknij ten sam klawisz ponownie** → tryb wyłącza się i hologram zostaje zwolniony.
- **Stuknij inny klawisz trybu** → następuje **przełączenie** trybów bezpośrednio — dokładnie to, czego potrzebuje
  menu radialne „Tryby Smart”. Jedno menu z `;` `I` `Y` `,` `U` daje pełny dostęp do trybów, stuknięcie po stuknięciu.
- HUD pokazuje aktywny tryb tak samo jak przy przytrzymanym klawiszu, więc zawsze widzisz, co
  zmieni przewijanie.

Rzeczy, które zawsze zwalniają zablokowany tryb (abyś nie utknął w jednym): schowanie materializatora FICSIT,
wyjście z trybu budowania, przełączenie na **inny budynek** lub otwarcie dowolnego panelu Smart!.
Postawienie budynku i kontynuowanie z *tym samym* budynkiem utrzymuje tryb włączony — tak jakbyś trzymał
klawisz podczas stawiania.

Kilka granic, o których warto wiedzieć:

- `U` blokuje się tylko na **fabrykach** (tryb Przepis). Na rozdzielaczach/łącznikach, skrzyżowaniach, podporach i
  słupach energetycznych `U` otwiera widok ustawień Auto-Connect i pozostaje aktywny tylko przy przytrzymaniu — przypisz go do
  paddle'a, który możesz trzymać, jeśli często używasz tej funkcji (lub użyj Panelu Smart, który obejmuje wszystko).
- Przy wyłączonym ustawieniu wszystko działa dokładnie tak jak zawsze — przytrzymania plus
  szybkie ponowne stuknięcie przytrzymanego klawisza, które zmienia cel. (W trybie tap-to-toggle ponowne stuknięcie
  wychodzi z trybu; użyj `Num 0` w radialnym menu lewego pada, aby zmieniać cele.)
- **Jeśli coś wydaje się nieprawidłowe, po prostu wyłącz to ustawienie** — jest całkowicie samodzielne, a
  klasyczne zachowanie przytrzymania wraca natychmiast. Prosimy wtedy o informację na kanale #help, co się stało.

**Panel Smart** (R5 → `K`) pozostaje alternatywą bez konfiguracji: wszystkie tryby i wartości w jednym
formularzu, bez przytrzymywania, bez blokowania, działa niezależnie od tego ustawienia.

## Wariant dla Steam Controller (oryginalny)

Oryginalny kontroler Steam ma tylko **dwie** łopatki na uchwytach, jeden drążek
i dwa touchpady (lewy klikalny), dlatego bardziej polega na Panelu:

- **Lewy uchwyt** → `X` (modyfikator osi) • **Prawy uchwyt** → `K` (Panel Smart)
- **Lewy touchpad (klik radialny)** → radialna lista klawiszy numerycznych (jak powyżej)
- **Prawy touchpad** → kółko myszy (regulacja na żywo) — to już jest pad „myszy”
- Użyj **Zmiany trybu** (przytrzymaj lewy uchwyt), aby odsłonić
  drugi radial dla klawiszy trybu + `Left Ctrl` (demontaż)

## Znane niedogodności

- **Podpowiedzi sterowania mogą migotać** między ikonami kontrolera a klawiatury/myszy: przypisania Smart! to klawisze klawiatury
  wysyłane przez Steam Input, więc Satisfactory widzi „mieszany” sygnał wejściowy. To tylko kwestia wizualna.
- **Przewijanie touchpadem może być skokowe** (odwracanie góra/dół) w zależności od ustawień Kółka
  myszy — spróbuj obniżyć czułość kółka lub przełączyć pad na *region*
  przewijania zamiast gestu przesunięcia. Alternatywa w postaci przesunięcia kierunkowego jest rozważana.
- Znalazłeś coś innego? Daj nam znać na kanale #help — ta strona ewoluuje dzięki Twoim zgłoszeniom.

## Podziękowania

Społeczność była pionierem w tym temacie — wielkie podziękowania dla **BartekS**, którego układ Steam `Smart! combos`
i eksperymenty ukształtowały powyższe przypisania, oraz dla **The teacher** za naciskanie na grę na
Decku przy dużych fabrykach. Jeśli stworzysz lepszy układ, podziel się nim na kanale #help.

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
