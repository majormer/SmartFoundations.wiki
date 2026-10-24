[English](Smart-Camera) · [Deutsch](de-Smart-Camera) · [Español](es-Smart-Camera) · [Français](fr-Smart-Camera) · [Italiano](it-Smart-Camera) · [日本語](ja-Smart-Camera) · [한국어](ko-Smart-Camera) · [Polski](pl-Smart-Camera) · [Português (Brasil)](pt-BR-Smart-Camera) · [Русский](ru-Smart-Camera) · [Türkçe](tr-Smart-Camera) · [简体中文](zh-Hans-Smart-Camera) · [繁體中文](zh-Hant-Smart-Camera) · [Български](bg-Smart-Camera) · [Magyar](hu-Smart-Camera) · [Norsk](no-Smart-Camera) · [Українська](uk-Smart-Camera) · [Tiếng Việt](vi-Smart-Camera) · [العربية](ar-Smart-Camera) · [فارسی](fa-Smart-Camera) · [ไทย](th-Smart-Camera)

> Wspólne zrzuty ekranu przedstawiają interfejs w języku angielskim.

# Przewodnik gracza Smart Camera 2.0

> **Szkic niewydany.** Przygotowany na skoordynowane wydanie Smart! 35.0.0. Ta wersja kandydująca nie jest kompatybilna z obecnym pakietem Smart! na SMR. Smart Camera może działać samodzielnie; skoordynowana wersja Smart! to 35.0.0.

Smart Camera zapewnia dodatkowe widoki podczas budowania. Śledzi normalny hologram bez Smart!, akceptuje kadrowanie siatki/granicy od Smart, gdy kompatybilny Smart! jest aktywny, i pozwala innym modyfikacjom dostarczać niezależne widoki kamery. Nie zmienia uprawnień do rozmieszczania, kosztów zasobów ani danych budowlanych Twojego świata.

## Zacznij używać

1. Załaduj grę i wybierz zwykły obiekt budowlany za pomocą materializatora. Wbudowany widok podąża za tym hologramem; podnośniki taśmowe używają widoku punktu końcowego.
2. Przy zainstalowanej i aktywnej kompatybilnej wersji Smart!, Smart dostarcza swój widok podglądu budowy build-preview. Równoważne domyślne/Smart widoki nie pojawiają się podwójnie.
3. Otwórz **Mody → Smart! Camera**, aby skonfigurować wbudowany widok i zarejestrowane kamery. Przyjazne nazwy/kamery innych modyfikacji pojawiają się automatycznie po ich zarejestrowaniu w załadowanym świecie; nie są wymagane wpisywane identyfikatory ani ręczny profil.
4. Wyłącz **Wbudowany widok materializatora**, jeśli chcesz tylko kamery dostarczane przez inne modyfikacje. Zarejestrowane widoki mają osobne przełączniki Włączone.

### Wbudowany widok przy wyłączonym wspomaganiu Smart!

![Wbudowany widok Smart Camera śledzi pojedynczy hologram Dużego wiatraka przy wyłączonym wspomaganiu budowy Smart!.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-built-in.png)

Wbudowany widok Smart Camera śledzi pojedynczy hologram Dużego wiatraka przy wyłączonym wspomaganiu budowy Smart!.

W tym przykładzie Smart! jest zainstalowany, ale wspomaganie dla tej sesji jest wyłączone. Widok w dodatkowym oknie pochodzi z samego Smart Camera, a nie z kamery siatki Smart!. Po wyłączeniu wspomagania ponownie wybierz budynek.

## Sterowanie

| Domyślny klawisz | Akcja |
|---|---|
| `[` | Przełącz kąt aktywnej kamery budynku, w tym Wyłączona |
| Przytrzymaj `]` + kółko myszy | Dostosuj odległość kamery budynku; przewijanie w górę przybliża, w dół oddala |
| `F8` | Wejdź w Tryb edycji układu na żywo |
| Przeciągnij pasek tytułu widoku | Przenieś ten zarejestrowany widok |
| Przeciągnij dowolny narożnik w kształcie L | Zmień rozmiar tego zarejestrowanego widoku |
| **Gotowe / Zablokuj** | Zapisz oczekujące zmiany układu i wróć do budowania |

Przypisz ponownie trzy akcje Kamery w natywnej sekcji **Opcje → Sterowanie → Sterowanie Smart! Camera**. Te sterowania nie wymagają klawiatury numerycznej. Poza Trybem edycji widok nie przechwytuje zwykłych kliknięć budowania. Mody dostarczające bezwzględne pozycje kamery mają własne sterowanie celowaniem; klawisze kąta budowania/powiększenia Kamery ich nie zastępują.

## Kąty i podnośniki

Tryby budynku to **Lewy45, Przód45, Prawy45, Tył45, Z góry, Poziomo do przodu** oraz tylko dla podnośników **Peryskop**; **Wył.** ukrywa widok budynku. Peryskop patrzy na zewnątrz od wybranego końca podnośnika taśmowego, pomagając sprawdzić jego kierunek i wyrównanie podczas ustawiania wysokości. Jest pomijany podczas przełączania zwykłego podglądu niebędącego podnośnikiem. Regulowana odległość kamery budynku wynosi 5–50 m.

Jawne nadpisanie kąta może zastąpić automatyczne kadrowanie podnośnika. Aby przywrócić automatyczne zachowanie bez utraty układu, wybierz **Użyj kadrowania i odległości moda** w menu kąta dla wszystkich zapisów, lub **Użyj globalnego kadrowania i odległości** dla tego zapisu. Sama zmiana układu zachowuje dziedziczone kadrowanie i odległość.

## Przesuwanie i zmiana rozmiaru widoków

Naciśnij **F8**, gdy widok jest widoczny. Każdy aktywny widok otrzymuje tytuł modu/kamery oraz cztery uchwyty narożników. Przeciągnij, aby umieścić go tam, gdzie pomaga w budowie; puść, aby zakończyć gest podglądu. Pozycja kamery w świecie i natywne rozmieszczenie hologramu są niezależne od prostokąta nakładki na ekranie.

![Pasek tytułu układu na żywo i uchwyty zmiany rozmiaru](https://raw.githubusercontent.com/majormer/SmartCamera/master/docs/images/2.0/edit-mode.png)

Edytor używa ostatnio wybranego zakresu **Wszystkie zapisy / Ten zapis**, domyślnie Wszystkie zapisy. Wybierz **Wszystkie zapisy / Ten zapis** w edytorze lub wybierz zakres w ustawieniach Kamery przed **Edytuj układ widoków po Wznów**. Zmiana zakresu edytora zachowuje bieżące podglądy. Jawna edycja dla wszystkich zapisów obejmuje ten zapis i wszelkie inne istniejące zapisane profile dla tej kamery. Przesuwanie lub zmiana rozmiaru przy zaznaczonych wszystkich zapisach aktualizuje ich pozycję i rozmiar w tych profilach. Inne ustawienia, takie jak jasność czy Włączona, zachowują swoje własne wartości. Wybierz Ten zapis, aby zmienić układ tylko dla tego świata. Naciśnij **Gotowe / Zablokuj**, aby zapisać wszystkie oczekujące edycje, lub **Anuluj** / Escape, aby je odrzucić. Gdy zainstalowany jest Smart!, te same akcje Gotowe/Zablokuj i Anuluj kończą również jego podgląd wyglądu HUD; preferencje HUD nadal obowiązują między zapisami. Ponowne naciśnięcie F8 zapisuje i wychodzi. Nieaktywne widoki pozostają w ustawieniach, ale wymagają aktywnego obiektu, aby pojawić się w edytorze układu na żywo.

## Ustawienia i trwałość

Zarejestrowane kamery pokazują **Włączona**, **Aktywna/Nieaktywna**, pozycję X/Y na ekranie, szerokość/wysokość, skalę, częstotliwość odświeżania i jasność. Odpowiednie widoki budynku pokazują również kąt i odległość. Wartości są stosowane na żywo i zapisywane natychmiast; nie jest wymagane ponowne ładowanie świata.

| Ustawienie | Znaczenie i zakres |
|---|---|
| Pozycja X / Y | Znormalizowana pozycja na ekranie 0–1 od lewego górnego rogu |
| Szerokość / wysokość | Wymiary celu renderowania 64–2048 pikseli na oś |
| Skala | Skala wyświetlania 0,1–2; efektywny rozmiar ekranu to wymiary × skala |
| Częstotliwość odświeżania | 5–60 przechwyceń/sek; 20 to domyślna sugestia |
| Jasność | Od -3 do +3 EV; wartości dodatnie rozjaśniają obraz. Zmniejsz ją, jeśli obraz wygląda na wyblakły. |
| Odległość widoku budynku | 500–5000 cm (5–50 m), gdy konsument używa kątów budynku |

Zacznij od sugestii konsumenta, a następnie dostosuj tylko to, czego potrzebujesz. Wyższe rozdzielczości, częstotliwości odświeżania i więcej aktywnych widoków mogą zwiększyć koszt renderowania.

**Wszystkie zapisy** stosuje edytowane pole globalnie i do istniejących zapisanych nadpisań tej kamery. Na przykład wyłączenie kamery w zakresie Wszystkie zapisy wyłącza ją również w bieżącym świecie, nawet jeśli wcześniej zapisałeś tam układ. Zmiana jasności nie nadpisuje zapisanych pozycji okna, a zmiana pozycji nie włącza ponownie wyłączonej kamery. **Ten zapis** edytuje tylko profil wczytanego natywnego zapisu; inne zapisy i wartości globalne pozostają nietknięte. Późniejsze edycje używają zakresu, który jawnie wybierzesz. Preferencje są lokalne dla Twojej instalacji/gracza; nie są to ustawienia replikowane dla wszystkich na serwerze. Nazwa zapisu nie jest kluczem tożsamości, więc nie zmieniaj nazw plików, aby zarządzać profilami Kamery.

**Użyj sugestii moda** w zakresie Wszystkie zapisy resetuje kompletny profil tej kamery we wszystkich zapisach, w tym jej zapisane nadpisania. **Użyj ustawień globalnych** w zakresie Ten zapis usuwa tylko nadpisanie tego zapisu. Inne kamery pozostają bez zmian. Opcja dziedziczenia kadrowania/odległości resetuje tylko te dwa sterowania i zachowuje układ. Starsze numeryczne profile zachowują swoje jawne ustawienia do czasu ich dostosowania lub zresetowania.

## Wiele modów

Każdy mod może rejestrować wiele kamer ze stabilnymi, identyfikatorami tekstowymi z przestrzenią nazw. Przyjazne nazwy modów i kamer są widoczne nawet, gdy widok jest nieaktywny. Brakujący obiekt, wyłączony widok lub otwarte natywne menu mogą sprawić, że widok stanie się nieaktywny, nie usuwając przy tym jego ustawień.

Zawarta w zestawie **Kamera windy kosmicznej** używa `SpaceElevatorCamera:player-look`. Jej punkt początkowy znajduje się nad natywną Windą kosmiczną; obracanie gracza obraca widok o 360°, a patrzenie w górę/dół zmienia pochylenie. Ruch gracza nie przesuwa kamery. Brak windy oznacza brak renderowanego widoku referencyjnego. To osobny przykład konsumenta, a nie wbudowane zachowanie kamery ani zależność od Smart!.

![Edytor układu pokazuje dwa niezależne widoki: podgląd budowy Smart! i Space Elevator Camera. Paski tytułów i uchwyty w narożnikach wskazują edytowane widoki.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-multiple-views.png)

Edytor układu pokazuje dwa niezależne widoki: podgląd budowy Smart! i Space Elevator Camera. Paski tytułów i uchwyty w narożnikach wskazują edytowane widoki.

Mały widok budowy utrzymuje dwa podglądy wiatraków w kadrze, a niezależny widok Windy kosmicznej pokazuje inną część świata. Przesuwaj i zmieniaj rozmiar każdego okna osobno w trybie edycji; **Gotowe / Zablokuj** zapisuje wybrany układ.

## Menu, tryb wieloosobowy i rozwiązywanie problemów

Natywne menu pauzy/interakcji ukrywają obrazy i wstrzymują przechwytywanie. Wznowienie przywraca kwalifikujące się widoki. Tryb edycji jest celowym wyjątkiem, aby umożliwić dostosowywanie prostokątów na żywo.

Renderowanie odbywa się na każdym lokalnym kliencie, w tym w trybie samodzielnej gry i w trybie wieloosobowym; dedykowany serwer nie renderuje tych widoków. Używaj zgodnych, wydanych pakietów zgodnie z wymaganiami menedżera modów. Zwykłe zapisy pozostają użyteczne bez kamery lub Smart!.

Jeśli żaden widok się nie pojawia, sprawdź listę rejestracji załadowanego świata, stan Włączone, wbudowany przełącznik, aktywny obiekt i kąt (Wyłączone ukrywa widok budynku). Jeśli kadrowanie podnośnika taśmowego różni się od oczekiwań, przywróć dziedziczenie kadrowania/odległości. Jeśli kamera konsumenta znika, ten mod może nie mieć już ważnego obiektu. Specyficzne dla sprzętu problemy z czarnym ekranem przy starcie i starsze raporty dotyczące ostatniego budynku są śledzone osobno; ten przewodnik nie obiecuje, że każdy zgłoszony problem graficzny/sieciowy został rozwiązany.

Programiści: zobacz [przewodnik po API konsumenta](pl-Smart-Camera-Integration) i [kompletną wtyczkę referencyjną](https://github.com/majormer/SmartCamera/tree/master/docs/examples/SpaceElevatorCamera).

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
