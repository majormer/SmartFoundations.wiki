[English](Smart-Restore) · [Deutsch](de-Smart-Restore) · [Español](es-Smart-Restore) · [Français](fr-Smart-Restore) · [Italiano](it-Smart-Restore) · [日本語](ja-Smart-Restore) · [한국어](ko-Smart-Restore) · [Polski](pl-Smart-Restore) · [Português (Brasil)](pt-BR-Smart-Restore) · [Русский](ru-Smart-Restore) · [Türkçe](tr-Smart-Restore) · [简体中文](zh-Hans-Smart-Restore) · [繁體中文](zh-Hant-Smart-Restore) · [Български](bg-Smart-Restore) · [Magyar](hu-Smart-Restore) · [Norsk](no-Smart-Restore) · [Українська](uk-Smart-Restore) · [Tiếng Việt](vi-Smart-Restore) · [العربية](ar-Smart-Restore) · [فارسی](fa-Smart-Restore) · [ไทย](th-Smart-Restore)

> A közös képernyőképek az angol felületet mutatják.

# Smart Visszaállítás

A Smart Visszaállítás elmenti a Smart!-tal végzett munkádat későbbi használathoz, megosztáshoz vagy egy teljes gyármodul azonos módon történő ismételt elhelyezéséhez. Nyisd meg a **K → Visszaállítás** lapot a közös [Smart panelen](hu-Smart-Panel-and-HUD). Két alfüle a **Rácsbeállítások** és a **Modulok**.

Ez a válasz arra, hogy „Rengeteg időt töltöttem ennek az elrendezésnek a beállításával — hogyan kaphatom vissza?”

![Visszaállítás feladat Rácsbeállítások és Modulok alfülekkel](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/restore.png)

## Rácsbeállítások

Egy Rácsbeállítás mindent elment, amit a Smart panelen beállítottál, egy elnevezett készletbe, amelyet egy kattintással visszatölthetsz:

- Rácsméret (X, Y, Z).
- Térköz, Lépcsők, Eltolás és Forgatás.
- Az épület és kiválasztott termelési receptje.
- Az Automatikus csatlakozás beállításai.

A Rácsbeállítások fülön használhatod ezeket:

- **Mentés a panelről** — nevezd el az aktuális panelbeállítást, és mentsd el készletként.
- **Betöltés a panelre** — tölts vissza egy mentett készletet finomhangoláshoz az építés előtt, vagy alkalmazd változatlanul.
- **Kód exportálása / Kód importálása** — ossz meg egy készletet kódként, vagy tölts be más által megosztott készletet.

Minden készlet közérthető összefoglalót mutat tartalmáról (épület, rács, transzformációk, recept), így egy pillantással megkülönböztetheted őket.

## Modulok

A Modul egy teljes **Kiterjesztés-elosztórendszert** rögzít — épületek összekötött egységét szalagokkal, csövekkel, liftekkel, elosztóépületekkel és árammal —, amelyet ismételten elhelyezhetsz.

- Miután előnézetet készít vagy felépít egy Smart [Kiterjesztés](hu-Extend) műveletet, az a lap tetején lévő **Kiterjesztés vágólapra** kerül. A **Mentés Modulként** a rögzített elrendezést névvel ellátott, újrahasználható Modullá alakítja.
- Használja a **Modul betöltése** lehetőséget egy mentett Modulhoz az elrendezés újraépítéséhez: az építőpisztoly automatikusan megnyithatja a forrásépületet, és élő előnézetet jelenít meg, amelyet **pecsételhet** (tűz a helyezéshez, ismételten) és **görgéssel méretezhet** repülés közben.
- Mivel egy visszaállított Modul nincs úgy rögzítve egy oldalhoz, mint egy friss Méretezett Kiterjesztés, a sorozatot **bármelyik irányban átméretezheti** a tengelye mentén a helyezés előtt — görgessen az egyik irányba az egyik irányban történő növeléshez, a másik irányba a másik irányban történő növeléshez.
- Az **Export Code / Import Code** ugyanúgy osztja meg a Modulokat, mint az előbeállításokat.

Minden Modul összefoglalja részeit (hány szalag, cső, elosztóépület stb.), így tudod, mit épít újra.

![A Modulok lap a rögzített Fabrikátor-elrendezést és a hozzá tartozó mentett bejegyzést mutatja a forrásépületek mellett.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/saved-modules-constructor.png)

A Modulok lap a rögzített Fabrikátor-elrendezést és a hozzá tartozó mentett bejegyzést mutatja a forrásépületek mellett.

## Rétegek és mentett Modulok

A **Rács Z** segítségével ismételd a mentett modult további emeleteken, a **Z térközzel** pedig állítsd az emeletközt. Minden réteg a szokásos anyagköltséggel építi újra rögzített gyárait és infrastruktúráját.

Rácsos Kiterjesztés után a mentés **egyetlen teljes modult** rögzít, hogy a Visszaállításban újra ismételhető legyen. Ha egy régebbi modul extra oszlopokat/kábeleket tartalmaz, vagy nem tudja azonosítani kábelvégeit, rögzítsd újra működő elrendezésből. A meglévő mentett elrendezések nem íródnak át automatikusan.

A csőpadlónyílások megtartják rögzített felső és alsó csatlakozásaikat a megfelelő szinten. Az elektromos kábelek megőrzik a csatlakozóoldalakat és szabad helyeiket. A játék normál hatótávját túllépő kábel érvénytelenné teszi a Visszaállítás előnézetét; csökkentsd a térközt vagy módosítsd az elrendezést építés előtt. Megváltozott forráselrendezés vagy anyagköltség esetén is szükség lehet a forrás újraválasztására.

A Szivattyú-modulok vízszintesek maradnak, és minden másolt példánynál ellenőrzik a vízmélységet és terepet. A kapcsolódó útvonaltartók megtartják rögzített elhelyezésüket. A Visszaállítás nem engedélyezi más modok gyárépületeinek tetszőleges klónozását.

A **Betöltés a panelre** szerkeszthető elhelyezési értékeket tölt be; nem épít meg mentett rácsot. A **Modul betöltése** elhelyezésre előkészít egy rögzített elrendezést. Építés előtt olvasd el a kiválasztott bejegyzés összegzését és anyagköltségét.

## Paneles és világbeli irányítás

A **K → Visszaállítás** alatt menthetsz, választhatsz, tölthetsz be, importálhatsz vagy exportálhatsz elrendezéseket. Betöltés után az Ismétlés panellel vagy a görgős/numerikus vezérlőkkel állítsd az elhelyezést; a HUD mutatja az eredményül kapott rácsot és aktív beállítást. Az építőfegyverrel a kijelzett költségen építheted meg.

A legutóbb alkalmazott visszaállítások közötti váltáshoz a panel újranyitása nélkül tartsd az `U` billentyűt, és nyomj `Num 9`-et a következő készlethez vagy `Num 3`-at a visszalépéshez. Lásd az [Irányítás](hu-Controls) oldalt.

## A megosztás megőrzi az előrehaladást

A megosztott készleteket és Modulokat importálás vagy alkalmazás előtt a rendszer az aktuális feloldásaidhoz ellenőrzi. Ha még fel nem oldott épületre, receptre, szalag- vagy csőszintre, liftre, elosztóra, egyesítőre, elektromos elemre vagy más darabra van szükség, a Smart! elutasítja ahelyett, hogy olyat építhetnél, amit kézzel nem tudnál elhelyezni.

Így a megosztott beállítások tisztességesek maradnak: az importálás sosem ugorja át az előrehaladást.

## Futószalag tartalom és befejezés

A mentett Modulok az építést és a beállításokat írják le; nem duplikálják az élő futószalagok rakományát. Vizsgálja meg a teljes anyagajánlatot a helyezés előtt. Ha egy művelet befejezetlen műveletet jelent, vizsgálja meg, mit helyeztek el az újrapróbálkozás előtt; a megszakítás nem ígéri a már elvégzett építés visszavonását.

## Lásd még

- [Kiterjesztés](hu-Extend) — ennek elosztórendszereit rögzíti a Modulok fül.
- [Smart panel és HUD](hu-Smart-Panel-and-HUD) — itt található a Visszaállítás fül.
- [Rácsos ismétlés](hu-Grid-Scaling) és [Transzformációk](hu-Transforms) — ezeket menti a Rácsbeállítás.

---

_Utolsó frissítés: 2026-11-02 · Smart! v35.1.0 / Smart Camera v2.0.0_

---

<!-- localized-navigation -->

**Smart!**

[Kezdőlap](hu-Home) · [Gyors kezdés](hu-Quick-Start) · [Videók és útmutatók](hu-Videos-and-Tutorials) · [Irányítás](hu-Controls) · [Kontroller és Steam Deck](hu-Controller-and-Steam-Deck) · [Smart panel és HUD](hu-Smart-Panel-and-HUD) · [GYIK](hu-FAQ) · [Funkciógaléria](hu-Feature-Gallery) · [Építménygaléria](hu-Buildable-Gallery)

**Funkciók**

[Smart segítség](hu-Smart-Assistance) · [Rácsos ismétlés](hu-Grid-Scaling) · [Transzformációk](hu-Transforms) · [Automatikus csatlakozás](hu-Auto-Connect) · [Teherliftes automatikus csatlakozás](hu-Lift-Assisted-Auto-Connect) · [Teherliftrácsok](hu-Conveyor-Lift-Grids) · [Szivattyúk](hu-Water-Extractors) · [Tervrajzok](hu-Blueprints) · [Kiterjesztés](hu-Extend) · [Smart Séta](hu-Smart-Walking) · [Smart Visszaállítás](hu-Smart-Restore) · [Smart fejlesztés](hu-Smart-Upgrade) · [Smart bontás](hu-Smart-Dismantle) · [Smart Camera](hu-Smart-Camera) · [Kameraintegráció modkészítőknek](hu-Smart-Camera-Integration)

**Referencia**

[Fogalomtár](hu-Glossary) · [Támogatott épületek](hu-Supported-Buildings) · [Beállítások kézikönyve](hu-Settings-Reference) · [Kompatibilitás és többjátékos mód](hu-Compatibility-and-Multiplayer) · [GYIK](hu-FAQ) · [Történet és közreműködők](hu-History-and-Credits) · [A fejlesztés támogatása](hu-Support-Development) · [Hibaelhárítás](hu-Troubleshooting) · [Képernyőkép-ellenőrzőlista](hu-Screenshot-Checklist)
