[English](Smart-Camera) · [Deutsch](de-Smart-Camera) · [Español](es-Smart-Camera) · [Français](fr-Smart-Camera) · [Italiano](it-Smart-Camera) · [日本語](ja-Smart-Camera) · [한국어](ko-Smart-Camera) · [Polski](pl-Smart-Camera) · [Português (Brasil)](pt-BR-Smart-Camera) · [Русский](ru-Smart-Camera) · [Türkçe](tr-Smart-Camera) · [简体中文](zh-Hans-Smart-Camera) · [繁體中文](zh-Hant-Smart-Camera) · [Български](bg-Smart-Camera) · [Magyar](hu-Smart-Camera) · [Norsk](no-Smart-Camera) · [Українська](uk-Smart-Camera) · [Tiếng Việt](vi-Smart-Camera) · [العربية](ar-Smart-Camera) · [فارسی](fa-Smart-Camera) · [ไทย](th-Smart-Camera)

> A közös képernyőképek az angol felületet mutatják.

# Smart Camera 2.0 játékosútmutató

> **Nem közzétett tervezet.** Az összehangolt Smart! 35.0.0 kiadáshoz készült. Ez a kiadásjelölt nem kompatibilis a Smart! jelenlegi SMR-csomagjával. A Smart Camera önállóan is működhet; az összehangolt Smart!-verzió a 35.0.0.

A Smart Camera további nézeteket ad építés közben. Smart! nélkül egy szokásos hologramot követ, kompatibilis Smart! használatakor fogadja a Smart rács-/végszakasz-képkivágását, és más modoknak független kameranézeteket enged biztosítani. Nem változtatja meg az elhelyezési engedélyeket, erőforrásköltségeket vagy világod építményadatait.

## Első használat

1. Tölts be játékot, és válassz szokásos építményt az építőfegyverrel. A beépített nézet követi a hologramot; a teherliftek végpontnézetüket használják.
2. Telepített és aktív kompatibilis Smart! esetén a Smart a build-preview nézetét adja. Az egyenértékű alap-/Smart-nézetek nem jelennek meg kétszer.
3. A **Modok → Smart! Camera** alatt állítsd a beépített nézetet és regisztrált kamerákat. Más modok közérthető nevei/kamerái automatikusan megjelennek, miután regisztráltak a betöltött világban; nem kell beírt azonosító vagy kézi profil.
4. Kapcsold ki a **Beépített építőfegyver-nézetet**, ha csak más modok kameráit szeretnéd. A regisztrált nézetek külön Engedélyezve vezérlőkkel rendelkeznek.

### Beépített nézet kikapcsolt Smart! segítséggel

![A Smart Camera beépített nézete egyetlen Nagy ventilátor hologramját követi, miközben a Smart! építési segítsége ki van kapcsolva.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-built-in.png)

A Smart Camera beépített nézete egyetlen Nagy ventilátor hologramját követi, miközben a Smart! építési segítsége ki van kapcsolva.

Ebben a példában a Smart! telepítve van, de a munkamenetre szóló segítsége ki van kapcsolva. A kis nézetet maga a Smart Camera biztosítja, nem a Smart! rácskamerája. A segítség kikapcsolása után válaszd ki újra az épületet.

## Irányítás

| Alapértelmezett vezérlő | Művelet |
|---|---|
| `[` | Az aktív építési kamera szögének váltása, a Kikapcsolva állapottal együtt |
| `]` nyomva tartása + egérgörgő | Az építési kamera távolságának állítása; felfelé közelít, lefelé távolít |
| `F8` | Belépés az élő elrendezés Szerkesztési módjába |
| Nézet címsorának húzása | Az adott regisztrált nézet mozgatása |
| Bármely L alakú sarok húzása | Az adott regisztrált nézet átméretezése |
| **Kész / Rögzítés** | Függő elrendezésmódosítások mentése és visszatérés az építéshez |

A három Camera műveletet az alapjáték **Beállítások → Billentyűkiosztás → Smart! Camera irányítása** részében rendelheted át. Nem igényelnek numerikus billentyűzetet. Szerkesztési módon kívül a nézet nem fogja el a szokásos építési kattintásokat. Az abszolút kamerabeállítást szolgáltató modok saját célzóvezérlőiket kezelik; a Camera építési szög-/nagyítóbillentyűi nem helyettesítik őket.

## Szögek és liftek

Az építési módok: **Bal45, Elöl45, Jobb45, Hátul45, Felülnézet, Előre vízszintesen**, és csak liftnél **Periszkóp**; a **Kikapcsolva** elrejti az építési nézetet. A Periszkóp a kiválasztott teherliftvégpontból kifelé néz, segítve az irány és igazítás ellenőrzését magasságállítás közben. Szokásos, nem liftes előnézet váltásakor kimarad. Az építési kamera távolsága 5–50m között állítható.

Egy kifejezett szögfelülírás felválthatja az automatikus liftképkivágást. Az automatikus működés visszaállításához az elrendezés elvesztése nélkül válaszd az **A mod képkivágásának és távolságának használata** lehetőséget az összes mentés szögmenüjében, vagy a **Globális képkivágás és távolság használata** opciót ehhez a mentéshez. Az elrendezés önmagában történő módosítása megtartja az örökölt képkivágást és távolságot.

## Nézetek mozgatása és átméretezése

Látható nézet esetén nyomj **F8**-at. Minden aktív nézet megkapja mod-/kameracímét és négy sarokfogantyúját. Húzd az építést segítő helyre; az előnézeti művelet befejezéséhez engedd el. A kamera világbeli helye és a hologram alapjátékbeli elhelyezése független a képernyőn megjelenő téglalaptól.

![Élő elrendezési címsor és átméretező fogantyúk](https://raw.githubusercontent.com/majormer/SmartCamera/master/docs/images/2.0/edit-mode.png)

A szerkesztő a legutóbb kiválasztott **Összes mentés / Ez a mentés** hatókört használja, kezdetben az Összes mentést. Válaszd ki az **Összes mentés / Ez a mentés** hatókört a szerkesztőben, vagy a Camera beállításaiban a **Nézetelrendezés szerkesztése folytatás után** előtt. A szerkesztő hatókörének módosítása megtartja az aktuális előnézeteket. Az Összes mentés kifejezett szerkesztése ezt a mentést és a kamera minden más meglévő mentett profilját is érinti. Az Összes mentés kiválasztása mellett a mozgatás vagy méretezés ezekben a profilokban módosítja a helyet és méretet. Más beállítások, például fényerő vagy Engedélyezve, megtartják saját értékeiket. Az Ez a mentés csak e világ elrendezését változtatja. A **Kész / Rögzítés** minden függő szerkesztést ment, a **Mégse** / Escape eldobja őket. Telepített Smart! esetén ugyanezek a Kész/Rögzítés és Mégse műveletek a HUD megjelenésének előnézetét is lezárják; a HUD-beállítások továbbra is minden mentésre érvényesek. Az F8 újbóli megnyomása ment és kilép. Az inaktív nézetek a beállításokban maradnak, de aktív alany kell ahhoz, hogy megjelenjenek az élő elrendezésszerkesztőben.

## Beállítások és megőrzés

A regisztrált kameráknál **Engedélyezve**, **Aktív/Inaktív**, képernyő X/Y, szélesség/magasság, méret, frissítési gyakoriság és fényerő látható. A megfelelő építési nézetek szöget és távolságot is mutatnak. Az értékek élőben érvényesülnek és azonnal mentődnek; nem kell világ-újratöltés.

| Beállítás | Jelentés és tartomány |
|---|---|
| X / Y pozíció | Normalizált képernyőpozíció 0–1 között, a bal felső saroktól |
| Szélesség / magasság | A renderelési cél méretei: tengelyenként 64–2048 képpont |
| Méretarány | Megjelenítési méretarány: 0.1–2; tényleges képernyőméret = méretek × méretarány |
| Frissítési gyakoriság | 5–60 felvétel/mp; az ajánlott alapérték 20 |
| Fényerő | -3 és +3 EV között; a pozitív értékek világosítanak. Csökkentsd, ha a kép fakónak tűnik. |
| Épületnézet távolsága | 500–5000 cm (5–50m), ha a kamerát használó mod épülethez igazított szögeket használ |

Kezdj a szolgáltatást használó mod javaslataival, majd csak azt állítsd, amire szükséged van. A nagyobb felbontás, frissítési gyakoriság és több aktív nézet növelheti a megjelenítési terhelést.

Az **Összes mentés** a szerkesztett mezőt globálisan és a kamera meglévő mentett felülírásaiban is alkalmazza. Például egy kamera kikapcsolása az Összes mentés alatt az aktuális világban is kikapcsolja, akkor is, ha korábban külön elrendezést mentettél ott. A fényerő módosítása nem írja felül a mentett ablakpozíciókat, és a hely módosítása nem kapcsol be kikapcsolt kamerát. Az **Ez a mentés** csak a betöltött alapjátékbeli mentés profilját szerkeszti; más mentések és globális értékek érintetlenek. A későbbi szerkesztések a kifejezetten kiválasztott hatókört használják. A beállítások helyiek a telepítésedhez/játékosodhoz; nem a szerver minden játékosára szinkronizáltak. A mentés neve nem az azonosítókulcs, ezért ne fájlátnevezéssel kezeld a Camera profilokat.

Az **A mod javaslatainak használata** az Összes mentés alatt visszaállítja a kamera teljes profilját minden mentésben, a mentett felülírásokkal együtt. A **Globális beállítások használata** az Ez a mentés alatt csak az adott mentés felülírását törli. Más kamerák változatlanok. A képkivágás/távolság öröklési opció csak ezt a két vezérlőt állítja vissza, az elrendezést megőrzi. A régi numerikus profilok megtartják kifejezett beállításaikat módosításig vagy visszaállításig.

## Több mod

Minden mod több kamerát regisztrálhat stabil, névtérrel ellátott szöveges azonosítókkal. A közérthető mod- és kameranevek inaktív nézetnél is láthatók. Hiányzó alany, kikapcsolt nézet vagy nyitott alapjátékbeli menü inaktívvá teheti anélkül, hogy beállításbejegyzése eltűnne.

A mellékelt **Space Elevator Camera** példa a `SpaceElevatorCamera:player-look` azonosítót használja. Kiindulópontja az alapjátékbeli Űrlift fölött marad; a játékos fordulása 360°-ban forgatja a nézetet, fel-/lenézése módosítja a dőlést. A játékos mozgása nem tolja el. Lift nélkül nincs megjelenített példanézet. Ez külön példafogyasztó, nem beépített Camera-viselkedés vagy Smart!-függőség.

![Az elrendezésszerkesztő két független nézetet mutat: a Smart! építési előnézetét és a Space Elevator Camera nézetét. A címsávok és a sarokfogantyúk jelölik a szerkesztett nézeteket.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-multiple-views.png)

Az elrendezésszerkesztő két független nézetet mutat: a Smart! építési előnézetét és a Space Elevator Camera nézetét. A címsávok és a sarokfogantyúk jelölik a szerkesztett nézeteket.

A kis építési nézet a két ventilátor-előnézetet tartja képben, míg a független Űrlift-nézet a világ másik részére néz. Szerkesztési módban minden ablakot külön mozgathatsz és méretezhetsz át; a **Kész / Rögzítés** menti a kiválasztott elrendezést.

## Menük, többjátékos mód és hibaelhárítás

Az alapjáték szünet-/interakciós menüi elrejtik a képeket és felfüggesztik a felvételeket. A Folytatás visszaadja a megfelelő nézeteket. A Szerkesztési mód szándékos kivétel, hogy élő téglalapokat állíthass.

A megjelenítés minden helyi kliensen történik, önálló és többjátékos kliensen is; a dedikált szerver nem jeleníti meg e nézeteket. A modkezelő előírásai szerint egyező kiadott csomagokat használj. A szokásos mentések Camera vagy Smart! nélkül is használhatók.

Ha nem látszik nézet, ellenőrizd a betöltött világ regisztrációs listáját, az Engedélyezve állapotot, beépített kapcsolót, aktív alanyt és szöget (a Kikapcsolva elrejti az építési nézetet). Ha a lift képkivágása váratlan, állítsd vissza a képkivágás/távolság öröklését. Ha egy fogyasztómod kamerája eltűnik, lehet, hogy nincs érvényes alanya. A hardverspecifikus fekete indulás és korábbi legutóbbiépület-jelentések külön követettek; az útmutató nem ígéri minden jelentett grafikai/hálózati hiba megoldását.

Fejlesztőknek: lásd a [fogyasztói API útmutatót](hu-Smart-Camera-Integration) és a [teljes mintaplugin](https://github.com/majormer/SmartCamera/tree/master/docs/examples/SpaceElevatorCamera) forrását.

---

_Utolsó frissítés: 2026-10-22 · Smart! v35.0.0 / Smart Camera v2.0.0 (kiadási tervezet)_

---

<!-- localized-navigation -->

**Smart!**

[Kezdőlap](hu-Home) · [Gyors kezdés](hu-Quick-Start) · [Videók és útmutatók](hu-Videos-and-Tutorials) · [Irányítás](hu-Controls) · [Kontroller és Steam Deck](hu-Controller-and-Steam-Deck) · [Smart panel és HUD](hu-Smart-Panel-and-HUD) · [GYIK](hu-FAQ) · [Funkciógaléria](hu-Feature-Gallery) · [Építménygaléria](hu-Buildable-Gallery)

**Funkciók**

[Smart segítség](hu-Smart-Assistance) · [Rácsos ismétlés](hu-Grid-Scaling) · [Transzformációk](hu-Transforms) · [Automatikus csatlakozás](hu-Auto-Connect) · [Teherliftes automatikus csatlakozás](hu-Lift-Assisted-Auto-Connect) · [Teherliftrácsok](hu-Conveyor-Lift-Grids) · [Szivattyúk](hu-Water-Extractors) · [Tervrajzok](hu-Blueprints) · [Kiterjesztés](hu-Extend) · [Smart Séta](hu-Smart-Walking) · [Smart Visszaállítás](hu-Smart-Restore) · [Smart fejlesztés](hu-Smart-Upgrade) · [Smart bontás](hu-Smart-Dismantle) · [Smart Camera](hu-Smart-Camera) · [Kameraintegráció modkészítőknek](hu-Smart-Camera-Integration)

**Referencia**

[Fogalomtár](hu-Glossary) · [Támogatott épületek](hu-Supported-Buildings) · [Beállítások kézikönyve](hu-Settings-Reference) · [Kompatibilitás és többjátékos mód](hu-Compatibility-and-Multiplayer) · [GYIK](hu-FAQ) · [Történet és közreműködők](hu-History-and-Credits) · [A fejlesztés támogatása](hu-Support-Development) · [Hibaelhárítás](hu-Troubleshooting) · [Képernyőkép-ellenőrzőlista](hu-Screenshot-Checklist)
