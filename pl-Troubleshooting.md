[English](Troubleshooting) · [Deutsch](de-Troubleshooting) · [Español](es-Troubleshooting) · [Français](fr-Troubleshooting) · [Italiano](it-Troubleshooting) · [日本語](ja-Troubleshooting) · [한국어](ko-Troubleshooting) · [Polski](pl-Troubleshooting) · [Português (Brasil)](pt-BR-Troubleshooting) · [Русский](ru-Troubleshooting) · [Türkçe](tr-Troubleshooting) · [简体中文](zh-Hans-Troubleshooting) · [繁體中文](zh-Hant-Troubleshooting) · [Български](bg-Troubleshooting) · [Magyar](hu-Troubleshooting) · [Norsk](no-Troubleshooting) · [Українська](uk-Troubleshooting) · [Tiếng Việt](vi-Troubleshooting) · [العربية](ar-Troubleshooting) · [فارسی](fa-Troubleshooting) · [ไทย](th-Troubleshooting)

# Rozwiązywanie problemów

Aby uzyskać odpowiedzi na częstsze pytania z Discorda i historię wydań, zobacz [FAQ](pl-FAQ).

## Sterowanie Smart! nie reaguje

Sprawdź:

- Trzymasz Materializator FICSIT.
- Masz aktywny hologram obiektu do zbudowania.
- Sterowanie Smart! jest nadal przypisane w Opcje > Skróty klawiszowe > "Sterowanie moda Smart!".
- Nie wpisujesz tekstu w polu wyszukiwania ani innym elemencie interfejsu.
- Mod Smart! jest włączony.

Domyślny klawisz panelu: `K`.

## Kółko myszy obraca zamiast skalować

To oczekiwane zachowanie, gdy żaden tryb Smart nie jest aktywny. Smart! pozostawia kółko myszy do natywnej rotacji, chyba że przytrzymujesz modyfikator Smart lub klawisz trybu.

Aby skalować za pomocą kółka myszy:

- Przytrzymaj `X` dla osi X.
- Przytrzymaj `Z` dla osi Y.
- Przytrzymaj `X + Z` dla osi Z.

Aby dostosować transformacje za pomocą kółka myszy:

- Przytrzymaj `;` dla Odstępu.
- Przytrzymaj `I` dla Stopni.
- Przytrzymaj `Y` dla Przesunięcia.
- Przytrzymaj `,` dla Obrotu.

## Auto-Łączenie pominęło coś

Auto-Łączenie pomija połączenia, gdy nie może ich bezpiecznie wykonać.

Gdy tak się dzieje, Smart! HUD wyświetla krótkie podsumowanie podczas celowania — na przykład *"Pominięto 2 połączenia taśmociągu: zbyt strome"* — dzięki czemu widzisz, że coś nie zostało połączone i dlaczego. Niektóre ścieżki Auto-Łączenia pomijają nieprawidłowe połączenie; przepływy pracy wymagające kompletnej, zwalidowanej trasy mogą zablokować całe rozmieszczenie. Przeczytaj aktualną wiadomość podglądu i **koszty materiałów**.

Taśmociągi i rurociągi łączą się wszędzie tam, gdzie gra sama pozwoliłaby umieścić je ręcznie, więc komunikaty "zbyt strome" lub "nieprawidłowy kształt" pojawiają się teraz tylko wtedy, gdy taśmociąg lub rurociąg naprawdę nie może zostać poprowadzony — a nie tylko dlatego, że złącza są pod niewygodnym kątem. Jeśli połączenie zostanie pominięte, zazwyczaj oznacza to, że ręczne umieszczenie tej samej taśmy lub rury również by nie zadziałało.

Częste przyczyny:

- Auto-Łączenie jest wyłączone.
- Ustawienie klasy (tier) jest nieprawidłowe.
- Złącze jest **zbyt daleko**.
- Taśmociąg jest **zbyt stromy** do zbudowania (gra sama odrzuciłaby taśmociąg).
- Kształt taśmociągu jest **nieprawidłowy** (zakrzywiona trasa nie może zostać zbudowana).
- Kierunek złącza jest niekompatybilny.
- **Tor** między rozdzielaczami nie mógł zostać ukończony.
- Słup energetyczny nie ma wolnych gniazd połączeń.

Jeśli połączenie zostanie pominięte jako zbyt strome lub zbyt dalekie, przesunięcie siatki nieco dalej od budynku lub zmniejszenie różnicy wysokości między poziomami zwykle przywraca zasięg. Spróbuj umieścić mniejszy testowy układ, aby sprawdzić, która część dezorientuje podgląd.

## Rozszerzenie nie startuje

Sprawdź:

- Rozszerzenie jest włączone.
- Celujesz w istniejący budynek źródłowy.
- Trzymasz pasujący obiekt do zbudowania.
- Jest miejsce w kierunku, w którym Smart! próbuje rozszerzyć.
- Nie nacisnąłeś dwukrotnie `Num 0`, aby wyłączyć Auto-Łączenie i Rozszerzenie Smart na czas sesji.

## Ulepszanie Smart wydaje się zacięte lub ryzykowne

W przypadku dużych ulepszeń taśmociągów i podnośników odczekaj chwilę po zakończeniu ulepszania. Sieci taśmociągów mogą potrzebować czasu na ustabilizowanie.

Jeśli diagnostyka nadal wygląda źle po bardzo dużym ulepszeniu, zapisz i załaduj grę ponownie przed próbą kolejnych akcji naprawczych.

## Chodzenie jest niedostępne podczas trzymania rurociągu lub taśmociągu

Zamknij Panel, wyposaż się w pasujący **nakładany wspornik**, celuj w otwarty istniejący punkt końcowy, a następnie ponownie otwórz **K → Chodzenie**. Sprawdź podsumowanie Wznów. Nie umieszczaj najpierw nowego wspornika początkowego. Dodatki do ścian/podłóg oraz niejednoznaczne lub zajęte punkty końcowe nie mogą rozpocząć wznowionego biegu. Zobacz [Smart Chodzenie](pl-Smart-Walking).

## Kamera włączona lub układ wydaje się niezmieniony

Natywne menu ukrywają obrazy kamery. Wznów po zmianie opcji Włączone. W wersji Camera 2.0 jawna edycja **Wszystkie zapisy** obejmuje nadpisania zapisane dla bieżącego świata; wybierz **Ten zapis**, aby zastosować wyjątek lokalny. Ustawienia menu zapisują się natychmiast, podczas gdy zmiany układu/HUD wymagają kliknięcia **Gotowe / Zablokuj**. Wspólna akcja Anuluj odrzuca oczekujące zmiany układu. Te ustawienia nie wymagają ponownego ładowania świata.

## Zgłaszanie problemów

Podczas zgłaszania problemu dołącz:

- Co próbowałeś zbudować.
- Nazwę obiektu budowlanego.
- Rozmiar siatki.
- Która funkcja Smart była aktywna.
- Czy brały udział funkcje Auto-Connect lub Rozszerzenie.
- Czy grałeś w trybie jednoosobowym czy wieloosobowym.
- Czy byłeś hostem czy klientem (w trybie wieloosobowym).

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
