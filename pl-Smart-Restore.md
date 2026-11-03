[English](Smart-Restore) · [Deutsch](de-Smart-Restore) · [Español](es-Smart-Restore) · [Français](fr-Smart-Restore) · [Italiano](it-Smart-Restore) · [日本語](ja-Smart-Restore) · [한국어](ko-Smart-Restore) · [Polski](pl-Smart-Restore) · [Português (Brasil)](pt-BR-Smart-Restore) · [Русский](ru-Smart-Restore) · [Türkçe](tr-Smart-Restore) · [简体中文](zh-Hans-Smart-Restore) · [繁體中文](zh-Hant-Smart-Restore) · [Български](bg-Smart-Restore) · [Magyar](hu-Smart-Restore) · [Norsk](no-Smart-Restore) · [Українська](uk-Smart-Restore) · [Tiếng Việt](vi-Smart-Restore) · [العربية](ar-Smart-Restore) · [فارسی](fa-Smart-Restore) · [ไทย](th-Smart-Restore)

> Wspólne zrzuty ekranu przedstawiają interfejs w języku angielskim.

# Przywracanie Smart

Przywracanie Smart zapisuje Twoją pracę w Smart!, abyś mógł ją później ponownie wykorzystać, udostępnić lub wielokrotnie odtwarzać cały moduł fabryki w ten sam sposób. Otwórz **K → Przywróć** we wspólnym [Panelu Smart](pl-Smart-Panel-and-HUD). Jego dwie podzakładki to **Zestawy siatki** i **Moduły**.

To odpowiedź na pytanie: "Spędziłem wieki, dopracowując ten układ — jak go odzyskać?"

![Zadanie Przywracania z podzakładkami Zestawy siatki i Moduły](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/restore.png)

## Zestawy siatki

Zestaw siatki zapisuje wszystko, co skonfigurowałeś w Panelu Smart, jako nazwany zestaw, który możesz wczytać jednym kliknięciem:

- Rozmiar siatki (X, Y, Z).
- Odstęp, Stopnie, Przesunięcie i Obrót.
- Budynek i wybrany dla niego przepis produkcyjny.
- Ustawienia Auto-Connect.

Użyj zakładki Zestawy siatki, aby:

- **Zapisz z Panelu** — nazwij bieżącą konfigurację panelu i zapisz ją jako zestaw.
- **Wczytaj do Panelu** — wczytaj zapisany zestaw z powrotem do panelu, aby go dopracować przed budową, lub zastosuj go bez zmian.
- **Eksportuj kod / Importuj kod** — udostępnij zestaw jako kod lub wczytaj kod udostępniony przez kogoś innego.

Każdy zestaw wyświetla prostym językiem podsumowanie swojej zawartości (budynek, siatka, transformacje, przepis), dzięki czemu możesz je odróżnić na pierwszy rzut oka.

## Moduły

Moduł przechwytuje cały **manifold Rozszerzenia** — połączony przewodem zestaw budynków wraz z ich taśmociągami, rurami, podnośnikami, rozdzielaczami i instalacją energetyczną — który można wielokrotnie odtwarzać.

- Po podglądzie lub zbudowaniu Smart [Rozszerzenia](pl-Extend) trafia ono do **schowka Rozszerzenia** u góry karty. **Zapisz jako Moduł** zamienia ten przechwycony układ w nazwany, wielokrotnego użytku Moduł.
- **Wczytaj moduł** dla zapisanego Modułu, aby odbudować ten układ: materializator FICSIT może automatycznie otworzyć swój budynek źródłowy i wyświetlić podgląd na żywo, który możesz **stemplować** (strzelać, aby umieścić, wielokrotnie) i **skalować kółkiem myszy** w locie.
- Ponieważ przywrócony Moduł nie jest zablokowany do jednej strony tak jak świeże Skalowane Rozszerzenie, możesz **skalować przebieg w obu kierunkach** wzdłuż jego osi przed umieszczeniem — przewijaj w jedną stronę, aby zwiększyć w jedną, a w drugą stronę, aby zwiększyć w drugą.
- **Eksportuj kod / Importuj kod** udostępniają Moduły tak samo jak zestawy.

Każdy Moduł wyświetla podsumowanie swoich części (ile taśmociągów, rur, rozdzielaczy itp.), abyś wiedział, co odtwarza.

![Karta Moduły pokazuje przechwycony układ Konstruktorów i odpowiadający mu zapisany wpis obok budynków źródłowych.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/saved-modules-constructor.png)

Karta Moduły pokazuje przechwycony układ Konstruktorów i odpowiadający mu zapisany wpis obok budynków źródłowych.

## Warstwy i Zapisane Moduły

Użyj **Z siatki**, aby powtórzyć zapisany moduł na dodatkowych piętrach, oraz **odstępu Z**, aby dostosować interwał pięter. Każda warstwa odtwarza przechwycone fabryki i infrastrukturę z normalnymi kosztami materiałów.

Zapisanie po skalowanym Rozszerzeniu przechwytuje **jeden kompletny moduł**, dzięki czemu może być powtarzany w Przywracaniu. Jeśli starszy moduł zawiera dodatkowe słupy/kable lub nie może zidentyfikować swoich punktów końcowych kabla, przechwyć go ponownie z działającego układu. Istniejące zapisane układy nie są nadpisywane automatycznie.

Otwory w podłodze dla rur zachowują swoje przechwycone górne i dolne dodatki na właściwym piętrze. Kable energetyczne zachowują każdą stronę gniazdka i dostępne w niej sloty. Kabel wykraczający poza normalny zasięg gry powoduje, że podgląd Przywracania jest nieprawidłowy; zmniejsz odstęp lub dostosuj układ przed budową. Zmieniony układ źródłowy lub wycena materiałów mogą również wymagać ponownego wybrania źródła.

Moduły Pompy wodnej pozostają poziome i walidują głębokość wody oraz teren dla każdego elementu podrzędnego. Powiązane wsporniki tras zachowują swoje przechwycone rozmieszczenie. Przywracanie nie umożliwia dowolnego klonowania budynków fabryki z innego moda.

**Wczytaj do panelu** ładuje edytowalne wartości rozmieszczenia; nie buduje zapisanej siatki. **Wczytaj moduł** aktywuje przechwycony układ do rozmieszczenia. Przed budową przeczytaj podsumowanie wybranego wpisu i **koszty materiałów**.

## Panel i sterowanie w świecie

Użyj **K → Przywróć**, aby zapisywać, wybierać, ładować, importować lub eksportować układy. Po załadowaniu użyj Panelu skalowania lub sterowania kółkiem myszy/padem numerycznym, aby dostosować rozmieszczenie; HUD raportuje wynikową siatkę i aktywne dostosowanie. Strzel z materializatora FICSIT, aby zbudować to przy wyświetlonym koszcie.

Aby przełączać się między ostatnio zastosowanymi przywróceniami bez ponownego otwierania Panelu, przytrzymaj `U` i naciśnij `Num 9`, aby przejść do następnego ostatniego ustawienia, lub `Num 3`, aby cofnąć się. Zobacz [Sterowanie](pl-Controls).

## Udostępnianie jest bezpieczne dla Postępu

Udostępnione ustawienia i Moduły są sprawdzane pod kątem Twoich obecnych odblokowań, zanim będzie można je zaimportować lub zastosować. Jeśli wymagają budynku, receptury, poziomu taśmociągu lub rurociągu, podnośnika, rozdzielacza, łącznika, komponentu energetycznego lub innego elementu, którego jeszcze nie odblokowałeś, Smart! odrzuci je, zamiast pozwalać Ci zbudować coś, czego nie mógłbyś postawić ręcznie.

To utrzymuje uczciwość udostępnianych konfiguracji: importowanie konfiguracji nigdy nie pomija Postępu.

## Zawartość taśmociągów i ukończenie

Zapisane Moduły opisują konstrukcję i ustawienia; nie duplikują aktywnego ładunku taśmociągów. Przeglądaj pełną wycenę materiałów przed rozmieszczeniem. Jeśli operacja zgłasza niedokończoną operację, sprawdź, co zostało umieszczone, przed ponowną próbą; anulowanie nie gwarantuje cofnięcia już wykonanej konstrukcji.

## Zobacz też

- [Rozszerzenie](pl-Extend) — funkcja, której rozgałęzienia przechwytuje zakładka Moduły.
- [Smart Panel i HUD](pl-Smart-Panel-and-HUD) — gdzie znajduje się zakładka Przywróć.
- [Skalowanie siatki](pl-Grid-Scaling) i [Transformacje](pl-Transforms) — to, co zapisuje Zestaw siatki.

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
