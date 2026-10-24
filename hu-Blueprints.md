[English](Blueprints) · [Deutsch](de-Blueprints) · [Español](es-Blueprints) · [Français](fr-Blueprints) · [Italiano](it-Blueprints) · [日本語](ja-Blueprints) · [한국어](ko-Blueprints) · [Polski](pl-Blueprints) · [Português (Brasil)](pt-BR-Blueprints) · [Русский](ru-Blueprints) · [Türkçe](tr-Blueprints) · [简体中文](zh-Hans-Blueprints) · [繁體中文](zh-Hant-Blueprints) · [Български](bg-Blueprints) · [Magyar](hu-Blueprints) · [Norsk](no-Blueprints) · [Українська](uk-Blueprints) · [Tiếng Việt](vi-Blueprints) · [العربية](ar-Blueprints) · [فارسی](fa-Blueprints) · [ไทย](th-Blueprints)

> A közös képernyőképek az angol felületet mutatják.

# Smart! tervrajzok

Ismételj egy mentett tervrajzot Smart rácsban, és kösd össze a szomszédos példányok kompatibilis végpontjait. Minden példány külön alapjátékbeli tervrajz marad; a Smart normál építési költséggel adja hozzá a köztük lévő kapcsolatokat.

## Tervezd meg a kívánt kapcsolatokat

Hagyj **szabad végeket** az összekötni kívánt széleken: futószalag-, csővezeték-, hipertranszport- vagy vasútvégeket, illetve irányított járműútvonal-végpontokat. Egy gép vagy elosztóépület csatlakozója önmagában nem kérés az összes közeli megfelelő csatlakozó összekötésére. Hagyj egyértelmű, kompatibilis végpontokat, és ellenőrizd az előnézetet.

1. Mentsd az ismételhető modult az alapjáték Tervrajztervezőjében.
2. Válaszd ki a tervrajzot az építőfegyverben.
3. Növeld a rácsot, és állítsd a térközt.
4. Ellenőrizd a példányközi kapcsolatok előnézetét és a teljes anyagköltséget, majd építsd meg.

## Támogatott példányközi kapcsolatok

| Típus | Mit ellenőrizz? |
|---|---|
| Futószalagok | Kompatibilis szabad végek és tárgyáramlás; alapjátékbeli fesztáv-, ív- és lejtéskorlátok |
| Csővezetékek | Szabad, illeszkedő végek; alapjátékbeli útvonal- és hosszkorlátok |
| Hipertranszport csövek | Kompatibilis szabad végek; összefüggő útvonal és áramellátott bejárat az utazáshoz |
| Vasúti sínek | Szabad, illeszkedő végpontok; az alapjátékban érvényes ívek, a teljes görbére vonatkozó 100 m-es korláttal |
| Járműútvonalak | Kompatibilis irányított szabad végek; az útirány és az alapjátékbeli érvényesség megőrzése |
| Áram | Megfelelő, használható, szabad kapacitású csatlakozók; az Elektromos automatikus csatlakozást is engedélyezd |

A kapcsolatok szomszédos sorokat és oszlopokat is összeköthetnek. A függőleges csővezeték-/hipertranszport-végpontok egymásra helyezett kompatibilis példányokat köthetnek össze. A meglévő belső kapcsolatok megmaradnak; a foglalt, kétértelmű vagy érvénytelen végpontok nem adnak engedélyt kitalált útvonalra.

## Tervrajzok egymásra helyezése teherliftvégekkel

Megfelelő szabad teherliftvégek nélkül az egymásra helyezett példányok a beállított alapértelmezett **Z térközt** használják.

Teherliftvégek esetén a Smart kompatibilis, még nem csatlakoztatott liftvégpontokat keres, amelyek ellentétes irányba néznek, és a futószalag-áramlásuk összeillik. A rétegzett példányokat **egyetlen, a teljes rácsra közös Z térközzel** próbálja igazítani. Az összekötő futószalag kissé lejthet, ha az alapjáték szalagszabályai engedik; a végpontoknak nem kell tökéletesen vízszintes egyenest alkotniuk.

Ez nem külön Z eltolás minden sávnak, és nem köt össze minden gépcsatlakozót. Az ütköző vagy kétértelmű végek nem határozhatnak meg több eltérő rétegmagasságot. Ellenőrizd a kiválasztott térközt és a kapcsolati előnézetet, ne feltételezd, hogy minden vég összeköthető. A liftelhelyezés, szalaglejtés, hossz, feloldások és anyagok alapjátékbeli korlátai megmaradnak.

## Térköz és beállítások

Az **Építési viselkedés** alatt külön **Tervrajz alapértelmezett X/Y/Z térköz (m)** értékeket állíthatsz. Az alapérték 1 m; a 0 hézagmentes illesztést enged. A panel aktuális térközfelülírásai a tervrajz használati munkamenetéig érvényesek; tervrajzváltás vagy az építőfegyver elrakása visszaállítja a beállított alapértékeket. A liftvég-igazítás közös Z intervallumot határozhat meg a megfelelő rétegzett elrendezésekhez, a fent leírtak szerint.

A **Tervrajzok példányközi automatikus csatlakozása** független a szokásos közeli futószalag-/csővezeték-csatlakozástól. Az elektromos példányközi kapcsolatokhoz az **Elektromos automatikus csatlakozás** is szükséges. A belső vezetékek beleszámítanak a csatlakozókapacitásba, és a fali csatlakozók minden oldalának saját helyei vannak. A különálló belső áramkörök külön maradnak.

## Hozzárendelés, korlátok és többjátékos mód

Minden példány külön bontható marad. Alapjátékbeli Tervezőn belül az engedélyezett Smart építmény ehhez a Tervezőhöz tartozik; a Smart nem engedélyez olyan épületet, amelyet a Tervező elutasít.

A biztonságos építési adatméretkorlát a tervrajzrácsokra is érvényes. Az elutasított, túl nagy elhelyezés megtartja előnézetét: csökkentsd a rácsot, és építs szakaszonként. Nagy alapjátékbeli tervrajz elhelyezéséhez kapcsold ki a [Smart segítséget](hu-Smart-Assistance), és válaszd ki újra.

A többjátékos mód hiteles oldali ellenőrzést és normál költségeket használ. Egy megváltozott végpont vagy elégtelen erőforrás érvénytelenné teheti a korábban érvényes előnézetet. Lásd az [Automatikus csatlakozás](hu-Auto-Connect) és [Kompatibilitás és többjátékos mód](hu-Compatibility-and-Multiplayer) oldalakat.

## Rétegzett liftvéges példa


![Két gyári Tervrajz-szint, mindegyiken egy Fabrikátorral és külső teherliftekkel. A Smart! az alsó szint kimeneti liftjét a felső szint bemeneti liftjéhez kapcsolja.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-factory-floors.png)

Két gyári Tervrajz-szint, mindegyiken egy Fabrikátorral és külső teherliftekkel. A Smart! az alsó szint kimeneti liftjét a felső szint bemeneti liftjéhez kapcsolja.

A teherlifteket a gyári szint külső oldalán helyezd el, hogy aknáik és házaik ne ütközzenek az ismételt épületekkel. A szintek határain hagyj szabadon kompatibilis bemeneti és kimeneti végeket. A Smart! ezek alapján közös szinttávolságot választhat, és összekapcsolhatja a másolatokat. A kép a kapcsolatok elrendezését mutatja; a gyártási recepteket és az áramellátást még be kell állítani.

## Vasúti sín- és Jármű útvonal-csatlakozások

![Az előtérben a Smart! a középső sínszakasszal köt össze két Vasúti sín Tervrajz-modult. Mindkét külső vég és mindkét csatlakozás látható.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-rail-seam.png)

Az előtérben a Smart! a középső sínszakasszal köt össze két Vasúti sín Tervrajz-modult. Mindkét külső vég és mindkét csatlakozás látható.

Minden tervezett határnál hagyj szabad Vasúti sín-végpontot. Az összekötő sínnek meg kell felelnie az alapjáték ív- és hosszkorlátainak. A látszólagos illeszkedés nem elég: ellenőrizd, hogy az előnézet valóban csatlakozik-e mindkét véghez.

![Irányított Jármű útvonal-szakaszok kapcsolják össze a szomszédos Tervrajz-másolatokat. A nyilak láthatóvá teszik a két párhuzamos sáv ellentétes haladási irányát.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-vehicle-seam.png)

Irányított Jármű útvonal-szakaszok kapcsolják össze a szomszédos Tervrajz-másolatokat. A nyilak láthatóvá teszik a két párhuzamos sáv ellentétes haladási irányát.

Válassz Jármű útvonalat az iránynyilak megjelenítéséhez. Kimenő véget kapcsolj kompatibilis bejövő véghez; a közelség önmagában nem hoz létre irányított útvonalat. A színek itt az építőeszközzel megjelenített útszakaszokat mutatják, nem egy új Séta-sorozatot. A közelkép a másolatok közötti csatlakozásokra összpontosít.

---

_Utolsó frissítés: 2026-10-22 · Smart! v35.0.0 / Smart Camera v2.0.0 (kiadási tervezet)_
