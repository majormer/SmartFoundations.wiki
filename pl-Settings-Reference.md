[English](Settings-Reference) · [Deutsch](de-Settings-Reference) · [Español](es-Settings-Reference) · [Français](fr-Settings-Reference) · [Italiano](it-Settings-Reference) · [日本語](ja-Settings-Reference) · [한국어](ko-Settings-Reference) · [Polski](pl-Settings-Reference) · [Português (Brasil)](pt-BR-Settings-Reference) · [Русский](ru-Settings-Reference) · [Türkçe](tr-Settings-Reference) · [简体中文](zh-Hans-Settings-Reference) · [繁體中文](zh-Hant-Settings-Reference) · [Български](bg-Settings-Reference) · [Magyar](hu-Settings-Reference) · [Norsk](no-Settings-Reference) · [Українська](uk-Settings-Reference) · [Tiếng Việt](vi-Settings-Reference) · [العربية](ar-Settings-Reference) · [فارسی](fa-Settings-Reference) · [ไทย](th-Settings-Reference)

# Referencja ustawień

Ta strona wyjaśnia przeznaczenie ustawień Smart!. Nazwy mogą się nieznacznie różnić między wersjami.

Znajdziesz je w **Menu główne → Mody → Smart!**. Zmiany wprowadzone tutaj **utrzymują się między zapisami i sesjami**. (Przypisania klawiszy są osobne — zobacz [Sterowanie](pl-Controls)).

## Auto-Connect taśmociągów

Użyj tych ustawień, aby kontrolować podglądy taśmociągów.

- Włącz lub wyłącz Auto-Connect taśmociągów.
- Uwzględnij logistykę typu rozdzielacz, taką jak rozdzielacze i łączniki.
- Wybierz poziom głównej taśmy.
- Wybierz poziom taśmy dla połączeń maszyn.
- Wybierz styl trasowania: domyślny, łuk lub prosto.
- Wybierz obsługę wysokości połączeń maszyn: **Tylko taśmociągi**, **Podnośnik przy rozdzielaczu** lub **Podnośnik przy Budynku**. Tylko taśmociągi są domyślne.
- Włącz zachowanie nakładanych podpór taśmociągu.

## Auto-Connect rurociągów

Użyj tych ustawień, aby kontrolować podglądy rurociągów.

- Włącz lub wyłącz Auto-Connect rurociągów.
- Wybierz poziom głównego rurociągu.
- Wybierz poziom rurociągu dla połączeń maszyn.
- Wybierz styl trasowania: auto, auto 2D, prosto, łuk, makaron lub poziomo-do-pionu.
- Wybierz styl wskaźników rurociągów, jeśli dostępny.

Preferencje połączeń są aktywne na żywo: zmiany poziomu, stylu i trasowania odświeżają podgląd natychmiast. Opcja Zastosuj przy rozmieszczaniu kontroluje geometrię siatki osobno.

## Auto-Connect Hipertub

Osobny przełącznik dla podglądów hipertub, niezależny od Auto-Connect Rurociągów.

- **Auto-Connect Hipertub** — włącz lub wyłącz automatyczne łączenie hipertub. **Włączone domyślnie.** (Dodano w 33.1.0.)
- Wybierz tryb trasowania hipertub.

## Auto-łączenie energii

Użyj tych ustawień, aby kontrolować podglądy kabli energetycznych.

- Włącz lub wyłącz Auto-Connect energii.
- Wybierz tryb połączenia.
- Ustaw zasięg połączenia.
- Rezerwuj połączenia słupów, aby Smart! nie wypełniał każdego slotu.
- **Łańcuchowe łączenie energii podczas Skalowania** — gdy Ulepszone złącza zasilania są odblokowane, skalowanie fabryki lub generatora wzdłuż osi X Smart łączy każdą kopię bezpośrednio z następną zamiast prowadzić słup do każdej, co odpowiada typowemu układowi rozdzielaczowemu bez osobnego przebiegu Rozszerzenia. Panel Smart może nadpisać to dla bieżącej budowy, a HUD raportuje efektywny wybór. Respektuje dostępną pojemność każdego złącza. **Włączone domyślnie.** (Dodano w 34.2.0.)

## Auto-Connect Schematów

Osobny przełącznik dla styków między skalowanymi kopiami Twoich **własnych** schematów — niezależny od powyższych opcji automatycznego łączenia taśmociągów i rurociągów, dzięki czemu kopie schematów mogą zachować połączenia nawet przy wyłączonym standardowym automatycznym łączeniu.

- **Automatyczne łączenie styków schematów** — włącz lub wyłącz automatyczne łączenie taśmociągów, rurociągów, hipertub, szyn kolejowych, wyznaczonych ścieżek pojazdów oraz kwalifikujących się połączeń energetycznych między skalowanymi kopiami schematów. **Włączone domyślnie.** (Dodano w wersji 34.2.0.)

Połączenia energetyczne na stykach dodatkowo wymagają włączenia opcji **Automatyczne łączenie energii**. Każdy kabel wykorzystuje pasujące gniazdo słupa energetycznego z dostępną pojemnością; wewnętrzne przewody oraz dwie strony gniazda ściennego liczone są osobno.

## Limit bezpieczeństwa umieszczania schematów

**Limit bezpieczeństwa umieszczania schematów** w sekcji Zachowanie budowy jest domyślnie włączony. Dla zdalnego klienta wieloosobowego blokuje on siatkę schematu szacowaną na ponad 2000 budynków, licząc oryginał i wszystkie kopie. Możesz wyłączyć to ustawienie w trakcie gry, aby spróbować rozmieścić większą strukturę, z ryzykiem zawieszenia, rozłączenia i błędu. Zwykłe sprawdzenia materiałów, rozmieszczenia i ładunku konstrukcyjnego nadal obowiązują. Buduj w mniejszych sekcjach, jeśli rozmieszczenie zostanie odrzucone. Nie jest wymagane ponowne wczytanie świata.

## Domyślne odstępy schematów

W sekcji **Zachowanie budynków** opcje **Domyślny odstęp X/Y/Z schematu (m)** pozwalają wybrać początkowy odstęp dla każdej osi nowej sesji budowania ze schematu. Domyślnie każda wynosi **1 m** i akceptuje wartości **0-100 m**. Zero pozwala na idealne przyleganie; bardzo krótkie odstępy mogą nie zostawić miejsca na styki taśmociągów lub rurociągów.

Nadpisania odstępów panelu obowiązują tylko dla bieżącej sesji schematu, w tym dla powtarzanych rozmieszczeń. Wybranie innego schematu lub schowanie narzędzia rozpoczyna nową sesję z Twoimi ustawieniami domyślnymi. Kwalifikujące się, nierozwiązane końcówki podnośników mogą wyrównać ułożone kopie, używając jednego wspólnego odstępu Z i natywnie poprawnych nachyleń taśmociągów. Bez tych końcówek stosowany jest domyślny odstęp Z. Zobacz [Schematy](pl-Blueprints). Ustawienia są odczytywane na żywo; nie wymaga się przeładowania świata.

## Zachowanie automatycznego łączenia

- **Zasięg logistyki w pobliżu** — jak daleko rozdzielacze, łączniki, skrzyżowania rurociągów i otwory podłogowe rurociągów sięgają w kierunku portów fabrycznych podczas automatycznego łączenia. Zmniejsz tę wartość, aby zapobiec sięganiu automatycznego łączenia do sąsiednich grup fabrycznych. **Domyślnie 25 m** (poprzednie stałe zachowanie). (Dodano w wersji 34.2.0.)

## Rozszerzenie

- Włącz lub wyłącz funkcję Rozszerzenie.
- Włącz lub wyłącz kopiowanie połączeń energetycznych podczas Rozszerzenia, tam gdzie jest to obsługiwane.
- Łącz energię szeregowo między budynkami wzdłuż toru (po odblokowaniu badania „Ulepszone złącza zasilania”).
- Łącz energię szeregowo w źródłach bez słupów podczas rozpoczynania nowego rozgałęzienia.

## Skalowanie

- Automatyczne przytrzymanie po zmianie siatki blokuje hologram po zmodyfikowaniu siatki, aby duży podgląd nie przesuwał się przypadkowo. **Włączone domyślnie** (od wersji 32.1.2) — wyłącz tę opcję tutaj, jeśli wolisz, aby hologram pozostał swobodny do przemieszczania; natywny klawisz Przytrzymaj zwalnia pojedyncze blokady.
- **Sterowanie względem gracza** — sprawia, że budowanie podąża za kierunkiem, w którym patrzysz, zamiast za stałymi osiami kompasu: kółko myszy zwiększa budowę w kierunku, w którym jesteś zwrócony, a klawiatura numeryczna działa jak kompas (od/do, prawo/lewo, góra/dół). Dotyczy skalowania, odstępu, stopni, przesunięcia i obrotu. **Wyłączone domyślnie** — Twoje klasyczne sterowanie pozostaje niezmienione, dopóki tego nie włączysz, a Panel Smart zawsze pozostaje na stałych osiach X/Y/Z. Zobacz [Sterowanie](pl-Controls), aby poznać pełny opis. (Dodano w wersji 34.1.0.)
- **Przełącz tryby transformacji tapnięciem** — tapnij klawisz transformacji (Odstęp, Stopnie, Przesunięcie, Obrót lub Przepis w fabryce), aby włączyć ten tryb; tapnij ponownie, aby go wyłączyć; tapnij inny, aby zmienić tryb. Opcja stworzona dla kontrolerów, Steam Decka i ustawień dostępności — menu radialne/dotykowe Steam Input wysyłają szybkie tapnięcia i nie mogą przytrzymywać klawisza. Schowanie narzędzia, zmiana budynku lub otwarcie panelu zawsze zwalniają tryb. **Wyłączone domyślnie** — klasyczne zachowanie przytrzymaj-aby-użyć pozostaje nietknięte, dopóki tego nie włączysz, a ponowne wyłączenie przywraca je natychmiast. Zobacz [Kontroler i Steam Deck](pl-Controller-and-Steam-Deck), aby skonfigurować menu radialne. (Dodano w wersji 34.2.0.)

## Przyrosty przewijania

Znajduje się w sekcji **Zachowanie budynków** w ustawieniach moda. Określa, o ile każda działka kółka myszy zmienia transformację siatki. Te cztery przyrosty są współdzielone przez Skalowanie siatki, Rozszerzenie, Przywracanie i Chodzenie w Smart, więc ich dostosowanie tutaj zmienia odczucia wszędzie tam, gdzie przewijasz, aby budować. (Dodano w wersji 33.5.3.)

- **Przyrost odstępu** (m) — metry odstępu dodawane na działkę przewijania (także odstęp Rozszerzenia i postęp segmentu Chodzenia).
- **Przyrost stopni** (m) — metry stopniowania na działkę (także wzniesienie segmentu Chodzenia).
- **Przyrost przesunięcia** (m) — metry przesunięcia na działkę (także przesunięcie segmentu Chodzenia).
- **Przyrost obrotu** (stopnie) — stopnie obrotu na działkę (także skręt segmentu Chodzenia).

Wartości domyślne to 0,5 m i 5°. Przyrosty odległości akceptują zakres 0,1–8 m; obrót akceptuje 0,5–90°.

## Panel Smart

- **Zastosuj rozmieszczenie natychmiast** kontroluje geometrię siatki/transformacji. Gdy wyłączone, Zastosuj aktualizuje podgląd; zamknięcie odrzuca niezastosowane edycje rozmieszczenia.
- **Zastosuj edycje segmentów natychmiast** to odpowiadająca kontrola geometrii Chodzenia.
- Preferencje połączeń, przepisy i odpowiednie natywne sterowanie budynkami pozostają aktywne i są oznaczone osobno.
- Ręcznie przesunięty Panel zapamiętuje swoją pozycję między zapisami; użyj resetu pozycji, aby ją przywrócić.

## Ulepszenie Smart

- **Zachowaj grupy demontażu** domyślnie Włączone. Obsługiwane zamienniki zachowują swoją oryginalną grupę; wyłączenie tej opcji pomija transfer Smart, nie usuwając natywnej przynależności.

## HUD

- Pokaż lub ukryj HUD.
- Zmień skalę HUD.
- Zmień pozycję HUD.
- Wybierz jeden z sześciu motywów HUD.
- Wejdź w **Edytuj układ HUD po wznowieniu**, a następnie przesuń/zmień rozmiar, podglądaj, zapisz lub anuluj.
- **Resetuj wygląd HUD** przywraca ustawienia domyślne. Wygląd HUD i pozycje paneli są stosowane lokalnie do wszystkich zapisów; zakres kamery ich nie zmienia.

## Zakresy Smart Camera 2.0

W **Mody → Smart! Camera** widoki pojawiają się automatycznie pod nazwami modyfikacji i kamer, które je dostarczają, w tym widoki nieaktywne. Wbudowany widok materializatora ma niezależny przełącznik włączania. Pozycja każdego widoku jest znormalizowana w zakresie 0–1, rozdzielczość wynosi 64–2048 pikseli na oś, skala 0,1–2, częstotliwość przechwytywania 5–60/s, a jasność od −3 do +3 EV. Odpowiednie odległości kamer budynkowych wynoszą 5–50 m. Ustawienia kamery są stosowane natychmiast; widoki ukryte przez menu są aktualizowane po wznowieniu gry. Opcja **Wszystkie zapisy** modyfikuje tylko edytowane pole w profilach globalnych i istniejących zapisach dla tej kamery, w tym w bieżącym świecie. Opcja **Ten zapis** zmienia tylko bieżący profil zapisu gry podstawowej. Niezwiązane pola i inne kamery pozostają nienaruszone.

**Użyj sugestii modyfikacji** w opcji Wszystkie zapisy resetuje tę kamerę we wszystkich zapisach. **Użyj ustawień globalnych** w opcji Ten zapis usuwa tylko bieżące nadpisanie. Reset kadrowania/odległości zmienia tylko te dwa pola. Edycje układu są podglądane do czasu wspólnego przycisku **Gotowe / Zablokuj**; Anuluj odrzuca oczekujące zmiany układu/HUD. Zobacz [Smart Camera](pl-Smart-Camera).

## Strzałki

- Pokaż lub ukryj strzałki kierunku.
- Włącz animację orbity.
- Pokaż lub ukryj etykiety X/Y/Z.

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
