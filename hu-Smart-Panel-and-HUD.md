[English](Smart-Panel-and-HUD) · [Deutsch](de-Smart-Panel-and-HUD) · [Español](es-Smart-Panel-and-HUD) · [Français](fr-Smart-Panel-and-HUD) · [Italiano](it-Smart-Panel-and-HUD) · [日本語](ja-Smart-Panel-and-HUD) · [한국어](ko-Smart-Panel-and-HUD) · [Polski](pl-Smart-Panel-and-HUD) · [Português (Brasil)](pt-BR-Smart-Panel-and-HUD) · [Русский](ru-Smart-Panel-and-HUD) · [Türkçe](tr-Smart-Panel-and-HUD) · [简体中文](zh-Hans-Smart-Panel-and-HUD) · [繁體中文](zh-Hant-Smart-Panel-and-HUD) · [Български](bg-Smart-Panel-and-HUD) · [Magyar](hu-Smart-Panel-and-HUD) · [Norsk](no-Smart-Panel-and-HUD) · [Українська](uk-Smart-Panel-and-HUD) · [Tiếng Việt](vi-Smart-Panel-and-HUD) · [العربية](ar-Smart-Panel-and-HUD) · [فارسی](fa-Smart-Panel-and-HUD) · [ไทย](th-Smart-Panel-and-HUD)

> A közös képernyőképek az angol felületet mutatják.

# Smart panel és HUD

Támogatott építmény kiválasztásakor nyomd meg a **K** billentyűt. A Smart eszközei egy ablakon osztoznak, az aktuális épülethez tartozó vezérlőkkel.

![Közös feladatfülek és igazított elhelyezési vezérlők](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## Feladat kiválasztása

| Fül | Mire való? |
|---|---|
| **Ismétlés** | A kiválasztott épület ismétlése, rácsának, térközének, lépcsőzésének, eltolásának és elforgatásának szerkesztése |
| **Kiterjesztés** | Meglévő megfelelő gyármodul kiválasztása, rögzített kísérőelemeinek vizsgálata és ismétlése |
| **Séta** | Összekötött útvonal irányítása vagy kompatibilis meglévő párhuzamos vonalak folytatása |
| **Fejlesztés** | Meglévő infrastruktúra keresése, szint választása és csereköltségek ellenőrzése |
| **Visszaállítás** | Rácsbeállítások vagy rögzített Modulok mentése/betöltése |

Az elérhető feladatok a kiválasztott épületet követik. A vasúti sínek és járműútvonalak közvetlenül a Sétát nyitják meg, és nem kínálnak hagyományos Ismétlést. Maga a csővezeték receptje Fejlesztést nyithat; csőséta indításához vagy folytatásához először a megfelelő **egymásra rakható tartót** válaszd.

A Fejlesztésre váltás felfüggeszti az aktív sétát. Olyan feladatra váltás, amely eldobná a meg nem épített útvonalat, megerősítést kér. Folytatás előtt olvasd el a figyelmeztetést; az elutasítás megtartja az útvonalat.

## Elhelyezés és élő beállítások

Az Ismétlés igazított oszlopokban tartja az X/Y/Z értékeket. Ezek a mezők játékoshoz viszonyított irányítás esetén is épülethez viszonyítottak maradnak. A színes nyilak a valódi irányokat mutatják.

Az **Elhelyezés azonnali alkalmazása** az elhelyezés geometriáját szabályozza. Kikapcsolva szerkeszd a rácsot és a transzformációkat, majd az **Alkalmaz** gombbal frissítsd a világbeli előnézetet. Az Alkalmaz semmit nem épít meg. Bezáráskor az alkalmazatlan elhelyezési módosítások elvesznek. A **Visszaállítás** alaphelyzetbe állítja az elhelyezési vezérlőket.

A kapcsolati beállítások, termelési receptek és alkalmazható alapjátékbeli épületvezérlők **élő beállítások**. Például a csővezetés módosítása azonnal újraépíti az előnézetet; a fali tartó elforgatása magát a tartót változtatja meg. Külön jelölést kapnak, és nem várnak az elhelyezési Alkalmaz gombra. Az építőfegyver elsütése előtt ellenőrizd az előnézetet és az anyagköltséget.

## Súgó és ablakpozíció

Segítségért vidd a mutatót az épület vagy szakasz neve melletti kis **?** gomb fölé. Kattints a részletek nyitva tartásához; ismételt kattintással csukd össze őket. Minden feladat elmagyarázza saját munkafolyamatát.

Húzd a címsort a bal egérgombbal, vagy használd a meglévő jobb gombos húzást. A kézzel áthelyezett panel mentések között is megjegyzi a helyét. A modbeállításokban visszaállítható a pozíció.

## HUD építés közben

A HUD az aktív értéket, színezett rácsdarabszámokat és kapcsolódó vezérlési tippeket mutatja. Az **Irányítás: épülethez viszonyított** vagy **Irányítás: játékoshoz viszonyított** jelzi, hogyan működik a görgő és az iránybillentyűk. A felirat az irányítást írja le, nem a kiválasztott vizuális témát.

Séta közben a HUD azonosítja az útvonaltípust és az aktuális szakaszt. A tippek előrehaladásra, fordulásra és emelkedésre változnak. Az átrendezett billentyűk a tippekben is megjelennek.

![Közös HUD- és kameraszerkesztő egyetlen Kész / Rögzítés művelettel](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/layout-editor.png)

## A HUD mozgatása, átméretezése és témája

Lépj az elrendezés **Szerkesztési módjába** az alapértelmezett **F8** billentyűvel, vagy válaszd a **HUD elrendezésének szerkesztése folytatás után** modbeállítást. Mozgatáshoz húzd a HUD címsorát, méretezéshez használd a méretezőfogantyút vagy a Méret mezőt. Válassz a hat téma közül; a meglévő többnyelvű betűcsalád megmarad.

Telepített Smart Camera esetén ugyanaz a szerkesztési munkamenet a kameraablakokat is tartalmazza. A **Kész / Rögzítés** együtt menti a HUD és a kamerák függő elrendezésmódosításait. A **Mégse** vagy Escape eldobja őket. A szerkesztő bezárása után visszatér a szokásos építési irányítás és ismétlési HUD.

A HUD megjelenése és a panelpozíciók **a telepítésed összes mentésére** vonatkoznak. A kameraszerkesztő Összes mentés / Ez a mentés választója csak a kamerabeállításokra hat. A **HUD megjelenésének visszaállítása** visszaadja a HUD alapértékeit. Szerkesztési módon kívül a HUD zárolt, és nem fogja el az építési kattintásokat.

Lásd az [Irányítás](hu-Controls), [Smart Séta](hu-Smart-Walking), [Smart fejlesztés](hu-Smart-Upgrade), [Smart Visszaállítás](hu-Smart-Restore) és [Smart Camera](hu-Smart-Camera) oldalakat.

---

_Utolsó frissítés: 2026-10-20 · Smart! v35.0.0 / Smart Camera v2.0.0 (kiadási tervezet)_

---

<!-- localized-navigation -->

**Smart!**

[Kezdőlap](hu-Home) · [Gyors kezdés](hu-Quick-Start) · [Videók és útmutatók](hu-Videos-and-Tutorials) · [Irányítás](hu-Controls) · [Kontroller és Steam Deck](hu-Controller-and-Steam-Deck) · [Smart panel és HUD](hu-Smart-Panel-and-HUD) · [GYIK](hu-FAQ) · [Funkciógaléria](hu-Feature-Gallery) · [Építménygaléria](hu-Buildable-Gallery)

**Funkciók**

[Smart segítség](hu-Smart-Assistance) · [Rácsos ismétlés](hu-Grid-Scaling) · [Transzformációk](hu-Transforms) · [Automatikus csatlakozás](hu-Auto-Connect) · [Teherliftes automatikus csatlakozás](hu-Lift-Assisted-Auto-Connect) · [Teherliftrácsok](hu-Conveyor-Lift-Grids) · [Szivattyúk](hu-Water-Extractors) · [Tervrajzok](hu-Blueprints) · [Kiterjesztés](hu-Extend) · [Smart Séta](hu-Smart-Walking) · [Smart Visszaállítás](hu-Smart-Restore) · [Smart fejlesztés](hu-Smart-Upgrade) · [Smart bontás](hu-Smart-Dismantle) · [Smart Camera](hu-Smart-Camera) · [Kameraintegráció modkészítőknek](hu-Smart-Camera-Integration)

**Referencia**

[Fogalomtár](hu-Glossary) · [Támogatott épületek](hu-Supported-Buildings) · [Beállítások kézikönyve](hu-Settings-Reference) · [Kompatibilitás és többjátékos mód](hu-Compatibility-and-Multiplayer) · [GYIK](hu-FAQ) · [Történet és közreműködők](hu-History-and-Credits) · [A fejlesztés támogatása](hu-Support-Development) · [Hibaelhárítás](hu-Troubleshooting) · [Képernyőkép-ellenőrzőlista](hu-Screenshot-Checklist)
