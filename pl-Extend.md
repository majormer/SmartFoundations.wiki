[English](Extend) · [Deutsch](de-Extend) · [Español](es-Extend) · [Français](fr-Extend) · [Italiano](it-Extend) · [日本語](ja-Extend) · [한국어](ko-Extend) · [Polski](pl-Extend) · [Português (Brasil)](pt-BR-Extend) · [Русский](ru-Extend) · [Türkçe](tr-Extend) · [简体中文](zh-Hans-Extend) · [繁體中文](zh-Hant-Extend) · [Български](bg-Extend) · [Magyar](hu-Extend) · [Norsk](no-Extend) · [Українська](uk-Extend) · [Tiếng Việt](vi-Extend) · [العربية](ar-Extend) · [فارسی](fa-Extend) · [ไทย](th-Extend)

> Wspólne zrzuty ekranu przedstawiają interfejs w języku angielskim.

# Rozszerzenie

Rozszerzenie służy do kopiowania czegoś, co już działa.

Zamiast budować kolejną pustą linię, celujesz w istniejący moduł fabryki, a Smart! wyświetla podgląd następnej kopii tego modułu.

## Kiedy używać Rozszerzenia

Używaj Rozszerzenia, gdy już zbudowałeś:

- Jeden Konstruktor z taśmociągami i zasilaniem.
- Jeden segment linii Pieca hutniczego.
- Jeden moduł kolektora.
- Jeden blok produkcyjny połączony rurociągami.

Następnie pozwól Smart! kontynuować wzór.

## Podstawowe użycie

1. Zbuduj ręcznie jeden działający moduł i wyposaż się w ten sam typ budynku w Materializatorze FICSIT.
2. Otwórz **K → Rozszerzenie** i naciśnij **Wybierz źródło**.
3. Kliknij istniejący budynek źródłowy w świecie poza Panelem. Kompatybilne źródła są podświetlane podczas wybierania. **Escape** anuluje wybór; kliknięcia wewnątrz Panelu pozostają w interfejsie.
4. Sprawdź nazwę źródła, przechwycone obiekty powiązane i liczniki powtórzeń. Użyj **Zmień kierunek** i kontroli rozmieszczania, aby ukształtować podgląd.
5. Zamknij Panel, sprawdź proponowane kopie i koszty materiałów, a następnie strzel z Materializatora FICSIT, aby zbudować normalnie.

Wybranie źródła niczego nie buduje. Chybienie zachowuje poprzedni podgląd. Zastąpienie źródła lub większego niezbudowanego układu wymaga potwierdzenia przed odrzuceniem podglądu. Wybrane źródło pozostaje przypięte do inspekcji, dopóki rozmieszczenie nie zostanie anulowane, zbudowane lub przepis nie zostanie zmieniony.

**Skrót po najechaniu:** trzymając odpowiedni budynek, celuj bezpośrednio w istniejące źródło, aby automatycznie uruchomić Rozszerzenie. HUD identyfikuje źródło i wyświetla aktualny klawisz Panelu dla **Rozszerzenia**. Możesz nadal korzystać z tego skrótu bez otwierania zakładki.

Zakładka jest dostępna dla kompatybilnych budynków fabrycznych i Pomp wodnych. Jeśli jest niedostępna, najpierw wyposaż się w odpowiedni budynek źródłowy.

![Zakładka Rozszerzenia identyfikuje wybrane źródło i przechwycone obiekty powiązane obok wspólnych kontroli rozmieszczania.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-panel.png)

Zakładka **Rozszerzenie** wyświetla wybrany Piec hutniczy i jego przechwycone obiekty powiązane. **Wybierz źródło** wybiera inny pasujący budynek; **Zmień kierunek** zmienia stronę kontynuacji. Istniejące kontrole siatki i transformacji kształtują proponowane kopie. Istniejący obiekt źródłowy pozostaje na miejscu.

## Przykład zwykłego Rozszerzenia

![Jeden aktywny moduł Rozszerzenia obok istniejącego źródła Pieca hutniczego, ze skopiowanymi taśmociągami i podporami taśmociągów.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-regular.png)

Zbudowany Piec hutniczy to istniejące źródło. Cyjanowy Piec hutniczy, taśmociągi i podpory to proponowana kopia; HUD wyświetla **Rozszerzenie 1×1**. Jest to niezrealizowany podgląd.

## Zmiana kierunku

Gdy Rozszerzenie jest aktywne, kółko myszy przełącza kierunek rozszerzenia, o ile nie jest przytrzymany żaden inny klawisz trybu Smart.

## Kontrole Panelu, kółka i klawiatury

Uruchom jawnie przez **K → Rozszerzenie → Wybierz źródło** lub użyj skrótu po najechaniu. Zakładka Rozszerzenia wykorzystuje kontrole rozmieszczania dla liczników siatki, odstępów i obsługiwanych transformacji. Możesz również używać tych samych kontroli kółka/klawiszy numerycznych co w [Skalowanie siatki](pl-Grid-Scaling). Bez przytrzymanego modyfikatora kółko wybiera kierunek Rozszerzenia. HUD w czasie gry identyfikuje trasę/wiersze i aktywną regulację, abyś mógł sprawdzić, co się zmieni, przed budowaniem.

## Rozszerzenie skalowane

Rozszerzenie skalowane łączy Rozszerzenie z kontrolami siatki. Używaj go, gdy chcesz kilka kopii lub kilka wierszy tego samego modułu.

Użyj X dla trasy, Y dla dodatkowych wierszy i **Z dla warstw pionowych**. Odstęp Z reguluje odległość między piętrami. Każde piętro powtarza przechwycony poziomy układ fabryki i logistyki; Smart! nie łączy automatycznie taśmociągów ani rurociągów między piętrami.

Odstępy, stopnie i obrót poziomy mogą kształtować wynik. Sprawdź każdą warstwę przed budowaniem.

### Przykład Rozszerzenia skalowanego

![Trzy aktywne moduły Rozszerzenia skalowanego obok tego samego istniejącego źródła Pieca hutniczego.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-scaled.png)

To samo źródło teraz generuje trzy cyjanowe kopie modułów, w tym ich trasy taśmociągów i podpory. HUD wyświetla **Rozszerzenie 3×1**, a koszty materiałów rosną wraz z kopiami. Istniejący obiekt źródłowy pozostaje na miejscu.

## Pompy wodne

[Pompy wodne](pl-Water-Extractors) obsługują poziome Rozszerzenie i Przywracanie. Każdy obiekt podrzędny musi przejść te same kontrole głębokości wody i terenu, które są używane podczas skalowania. Nie włącza to pionowych siatek Pomp wodnych ani swobodnego rozmieszczania innych ekstraktorów zasobów.

## Co kopiuje Rozszerzenie

W zależności od modułu źródłowego i aktualnego wsparcia, Rozszerzenie może kopiować:

- Budynki.
- Taśmociągi i podnośniki.
- Rozdzielacze i łączniki.
- Rurociągi i skrzyżowania.
- Powiązane podpory podłogowe, nakładane, ścienne i sufitowe taśmociągów oraz podpory podłogowe, nakładane i ścienne rurociągów.
- Przepisy.
- Połączenia energetyczne.

Zawsze sprawdzaj podgląd przed budowaniem. Kopiowane są tylko obsługiwane połączone części; pobliskie obiekty nie są automatycznie częścią modułu. Kopie zachowują przechwycone pozycje podpór i wybrane ustawienia.

Skopiowane przepisy, Odłamki mocy i Somerslopy korzystają z ekwipunku gracza, który je umieszcza. Zainstalowane przedmioty są zachowywane; brak odłamków lub sloopów może sprawić, że skopiowana maszyna będzie miała mniej zainstalowanych przedmiotów.

Na serwerze nasłuchującym funkcje Rozszerzenia lub Przywracania klienta utrzymują jego ustawienia i stan budowy oddzielnie od podglądu trzymanego przez hosta. Obaj gracze powinni korzystać z tej samej wersji Smart!.

## Krzywe i niekompletne operacje

Zakrzywione Rozszerzenie nie może umieścić modułu z powrotem na źródle lub wcześniejszej kopii. Jeśli HUD zgłasza nakładanie się z wcześniejszą kopią, zmniejsz liczbę lub zmień obrót, odstęp lub stopnie. Ta kontrola zapobiega powtarzalnemu rozmieszczaniu modułów; nie jest to ogólny detektor kolizji.

Kopie nie duplikują ładunku z istniejących taśmociągów. Sprawdź podany koszt materiałów i wynikające połączenia. Jeśli operacja zgłasza niedokończoną operację, sprawdź świat przed powtórzeniem; już ukończona część może pozostać.

## Sprawdź przechwycony układ

Rozszerzenie zachowuje przechwycone kształty tras. Przed powtórzeniem sprawdź cały połączony moduł oraz korpus maszyny: długie rury lub taśmociągi źródłowe mogą przecinać sąsiednie kopie, gdy interwał powtarzania jest zbyt mały dla tego układu.

Zobacz [Galerię funkcji](pl-Feature-Gallery), aby zobaczyć przykłady układów fabryk.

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
