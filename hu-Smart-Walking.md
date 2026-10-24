[English](Smart-Walking) · [Deutsch](de-Smart-Walking) · [Español](es-Smart-Walking) · [Français](fr-Smart-Walking) · [Italiano](it-Smart-Walking) · [日本語](ja-Smart-Walking) · [한국어](ko-Smart-Walking) · [Polski](pl-Smart-Walking) · [Português (Brasil)](pt-BR-Smart-Walking) · [Русский](ru-Smart-Walking) · [Türkçe](tr-Smart-Walking) · [简体中文](zh-Hans-Smart-Walking) · [繁體中文](zh-Hant-Smart-Walking) · [Български](bg-Smart-Walking) · [Magyar](hu-Smart-Walking) · [Norsk](no-Smart-Walking) · [Українська](uk-Smart-Walking) · [Tiếng Việt](vi-Smart-Walking) · [العربية](ar-Smart-Walking) · [فارسی](fa-Smart-Walking) · [ไทย](th-Smart-Walking)

> A közös képernyőképek az angol felületet mutatják.

# Smart Séta

A Séta szakaszonként hoz létre összekötött útvonalat. Használd párhuzamos futószalagokhoz, csővezetékekhez, hipertranszport csövekhez, sínekhez és járműútvonalakhoz. Építés előtt előnézetet ad, és a szokásos anyagköltséget számítja fel az új építésre.

![Háromsávos csőséta kanyarral és emelkedéssel egy üres platformon](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-bus.png)

## Új útvonal indítása

1. Válassz **Egymásra rakható futószalag állványt**, **Egymásra rakható csővezeték állványt** vagy **Egymásra rakható hipertranszport cső állványt** a kívánt típushoz. Sínekhez vagy járműútvonalakhoz válaszd a megfelelő alapjátékbeli építményt.
2. Célozz érvényes kezdőhelyre, majd nyisd meg a **K → Séta** lapot. A kizárólag útvonalas építmények közvetlenül ezt nyitják meg.
3. Adj hozzá és irányíts szakaszokat. Ellenőrizd a teljes előnézetet, majd az építőfegyverrel építsd meg.

## Meglévő párhuzamos vonalak folytatása

A cső vagy szalag önmagában nem belépési pont. **Válaszd ki a megfelelő egymásra rakható tartót**, akkor is, ha meglévő csőtől vagy szalagtól szeretnél továbbhaladni.

1. Zárd be a panelt, és válaszd ki ezt a tartót.
2. Célozz a meglévő vonal **szabad végpontjára**, vagy a végpontnál lévő kompatibilis egymásra rakható tartójára.
3. Nyisd meg a **K → Séta** lapot új kezdőtartó elhelyezése nélkül.
4. Ellenőrizd a **Folytatás** összegzését: a sávoknak, szinteknek és térköznek a folytatni kívánt vonalakat kell leírniuk.
5. Vidd tovább az új útvonalat, és építés előtt ellenőrizd a kapcsolatokat.

A Smart felismerhet szabályos keresztmetszetet, például négy egymás melletti vonalat, 3×3-as köteget vagy kompatibilis kézzel épített rácsot. A kezdetnek vízszintesnek, a végpontoknak szabadnak és egyértelműnek kell lenniük. A fali/padlós csatlakozások kizártak. Foglalt végpont vagy szabálytalan elrendezés nem érvényes folytatási célpont. A folytatás a vízszintes kezdet után emelkedhet.

A meglévő vonalak és tartók helyükön maradnak; csak az új építésért kell fizetni.

## Sávok hozzáadása és visszafelé haladás

További vonalakhoz növeld a folytatott köteg sáv- vagy szintszámát. Például folytass négy sávot, és növeld hatra: az eredeti négy sértetlen marad, a Smart pedig biztosítja a hozzáadott sávok hiányzó kezdőtartóit és új útvonaldarabjait. A bővítés nem korlátozódik két további sávra.

Építés után folytasd egy hozzáadott sáv szabad kezdetétől, és sétálj visszafelé a forrásához. A szalagáramlás sávonként megmarad, ellenkező irányban haladó szalagokból álló kötegekben is. Ellenőrizd az áramlási nyilakat; a séta irányának megfordítása nem fordíthatja meg egy meglévő szalag szállítási irányát.

## Irányítás és szerkesztés

| Vezérlő | Séta művelet |
|---|---|
| Előrehaladás / X ismétlés | Szakasz hozzáadása; csökkentéssel az utolsó szakasz törlése |
| Y / Z ismétlés | Sávok / szintek állítása, ahol támogatott |
| Térköz | Szakasz előrehaladási távolsága |
| Forgatás | Fordulás |
| Lépcsők | Emelkedés vagy ereszkedés |
| Eltolás | Oldalirányú elmozdulás |

Az alapértékeket lásd az [Irányítás](hu-Controls) oldalon. A Séta **szakaszhoz viszonyított**; a játékoshoz viszonyított ismétlés nem változtatja meg ezeket az útvonaljelentéseket. A Smart Camera követheti a vezető szakaszt, miközben te a kezdetnél maradsz.

A Séta fül minden szakasz **Előrehaladás, Fordulás, Emelkedés, Eltolás** értékét és **Kimenő irány előnézete** irányát felsorolja. Egy korábbi szakasz módosításával átformálhatod az előnézet további részét. Kikapcsolt **Szakaszmódosítások azonnali alkalmazása** esetén a látható értékek az Alkalmaz gombig függőben maradnak. A szint, útvonalvezetés és támogatott áramlási/stílusbeállítások élők, külön megjelölve.

![Séta szakasztáblázat, előnézeti irány és élő kapcsolati beállítások](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-segments.png)

## Típusonkénti szabályok

- A szalagok megtartják az alapjáték áramlási, fesztáv- és lejtéskorlátait. Használj külön teherliftet, ahol a szalag nem tud feljutni.
- A csővezetékek és hipertranszport csövek saját alapjátékbeli útvonalvezetési korlátaikat követik. Nincs futószalagszerű tárgyáramlási irányuk.
- A vasúti ívek alapjátékhoz hasonló útvonalvezetést használnak, és a **100 m-es maximum a teljes ívelt sínre vonatkozik**, nem csak a végpontok közötti egyenes távolságra. Szükség esetén rövidítsd a kanyart, vagy bontsd több szakaszra. A külön vonalak külön ütközőbakokat tartanak meg.
- A járműútvonalak irányított útvonalak. A megfelelő szabad végpontot csatlakoztasd, és használd a helyes haladási irányt. Kész útvonal járműves teszteléséhez biztosítsd a szükséges alapjátékbeli állomáskapcsolatokat, üzemanyagot, áramot és menetrendet; a látható útvonal önmagában nem működő szállítás.

## Megépítés vagy megszakítás

Süsd el a fegyvert az új útvonal megépítéséhez. Hiányzó anyagok, elavult végpontok vagy az alapjátékban érvénytelen szakasz megakadályozzák az építést; új próbálkozás előtt javítsd az előnézetet. Megszakítással vagy az építőfegyver elrakásával eldobhatod a meg nem épített útvonalat. Feladatváltáskor figyelmeztetést kapsz, ha elveszne az útvonal.

A Séta helyben ad előnézetet, többjátékos módban az építést a hiteles játékpéldány ellenőrzi. A meglévő útvonalelemek szokásos Satisfactory-épületek maradnak. Lásd a [Kompatibilitás és többjátékos mód](hu-Compatibility-and-Multiplayer) oldalt.

## Szállítási előnézetpéldák

![Vasúti Séta-ív és a hozzá vezető szakasz egy üres platformon.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/rail-walking.png)

Vasúti Séta-ív és a hozzá vezető szakasz egy üres platformon.

![Az emelt oldalnézet elválasztja az egyenes járműútvonal-szakaszt az ívelt folytatásától.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vehicle-walking.png)

Az emelt oldalnézet elválasztja az egyenes járműútvonal-szakaszt az ívelt folytatásától.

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
