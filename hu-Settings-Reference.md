[English](Settings-Reference) · [Deutsch](de-Settings-Reference) · [Español](es-Settings-Reference) · [Français](fr-Settings-Reference) · [Italiano](it-Settings-Reference) · [日本語](ja-Settings-Reference) · [한국어](ko-Settings-Reference) · [Polski](pl-Settings-Reference) · [Português (Brasil)](pt-BR-Settings-Reference) · [Русский](ru-Settings-Reference) · [Türkçe](tr-Settings-Reference) · [简体中文](zh-Hans-Settings-Reference) · [繁體中文](zh-Hant-Settings-Reference) · [Български](bg-Settings-Reference) · [Magyar](hu-Settings-Reference) · [Norsk](no-Settings-Reference) · [Українська](uk-Settings-Reference) · [Tiếng Việt](vi-Settings-Reference) · [العربية](ar-Settings-Reference) · [فارسی](fa-Settings-Reference) · [ไทย](th-Settings-Reference)

# Beállítások kézikönyve

Ez az oldal elmagyarázza a Smart! beállításainak célját. A nevek verziónként kissé eltérhetnek.

A **Főmenü → Modok → Smart!** alatt találod őket. Az itt végzett változtatások **mentések és játékmenetek között is megmaradnak**. (A billentyűk külön vannak — lásd az [Irányítást](hu-Controls).)

## Futószalagok automatikus csatlakozása

Ezekkel a beállításokkal szabályozhatod a futószalag-előnézeteket.

- Futószalagok automatikus csatlakozásának engedélyezése vagy tiltása.
- Elosztójellegű logisztika, például elosztók és egyesítők bevonása.
- Fő futószalagszint kiválasztása.
- Gépcsatlakozási futószalagszint kiválasztása.
- Útvonalstílus kiválasztása: alapértelmezett, ívelt vagy egyenes.
- Gépcsatlakozási magasságkezelés: **Csak futószalagok**, **Teherlift az elosztónál** vagy **Lift az épületnél**. Az alapérték Csak futószalagok.
- Egymásra rakható szalagtartó működés engedélyezése.

## Csővezetékek automatikus csatlakozása

Ezekkel a beállításokkal szabályozhatod a csőelőnézeteket.

- Csővezetékek automatikus csatlakozásának engedélyezése vagy tiltása.
- Fő csővezetékszint kiválasztása.
- Gépcsatlakozási csővezetékszint kiválasztása.
- Útvonalstílus: automatikus, 2D automatikus, egyenes, ívelt, szabad vagy vízszintesből függőleges.
- Csőjelzőstílus kiválasztása, ahol elérhető.

A kapcsolati beállítások élők: a szint, stílus és útvonalvezetés változása azonnal frissíti az előnézetet. Az elhelyezési Alkalmaz opció külön szabályozza a rács geometriáját.

## Hipertranszport automatikus csatlakozás

Külön kapcsoló a hipertranszport-előnézetekhez, a csővezetékek automatikus csatlakozásától függetlenül.

- **Hipertranszport automatikus csatlakozás** — a hipertranszport csövek automatikus összekötése. **Alapértelmezetten bekapcsolva.** (Hozzáadva: 33.1.0.)
- Hipertranszport útvonalvezetési mód kiválasztása.

## Elektromos automatikus csatlakozás

Ezekkel a beállításokkal szabályozhatod az elektromos vezetékek előnézetét.

- Elektromos automatikus csatlakozás engedélyezése vagy tiltása.
- Csatlakozási mód kiválasztása.
- Csatlakozási hatótáv beállítása.
- Oszlopcsatlakozók lefoglalása, hogy a Smart! ne töltsön meg minden helyet.
- **Elektromos lánckapcsolás ismétléskor** — a Fejlesztett hálózati csatlakozók feloldása után gyár vagy generátor Smart X tengelye menti ismétlésekor minden példány közvetlenül a következőhöz csatlakozik külön oszlop helyett; így külön Kiterjesztés nélkül készül szokásos elosztósor. A Smart panel felülírhatja az aktuális építéshez, és a HUD mutatja a tényleges választást. Betartja az egyes csatlakozók szabad kapacitását. **Alapértelmezetten bekapcsolva.** (Hozzáadva: 34.2.0.)

## Tervrajzok automatikus csatlakozása

Külön kapcsoló a **saját** tervrajzaid ismételt példányai közötti kapcsolatokhoz — a fenti futószalag- és csővezeték-csatlakozástól függetlenül, így a tervrajzpéldányok hagyományos automatikus csatlakozás nélkül is összeköthetők.

- **Tervrajzok példányközi automatikus csatlakozása** — az ismételt tervrajzok közötti futószalagok, csővezetékek, hipertranszport csövek, sínek, irányított járműútvonalak és megfelelő elektromos kapcsolatok automatikus összekötése. **Alapértelmezetten bekapcsolva.** (Hozzáadva: 34.2.0.)

Az elektromos példányközi kapcsolatokhoz **Elektromos automatikus csatlakozás** is kell. Minden kábel megfelelő, szabad kapacitású oszlopcsatlakozót használ; a belső vezetékek és a fali csatlakozó két oldala külön számítanak.

## Tervrajzelhelyezési biztonsági korlát

A **Tervrajzelhelyezési biztonsági korlát** az Építési viselkedés alatt alapértelmezés szerint engedélyezve van. Egy távoli többjátékos kliens esetén blokkolja a 2 000 épületnél többet becsült tervrajzrácsot, az eredetit és az összes másolatot számítva. Élőben letilthatja ezt a beállítást egy nagyobb elhelyezés kísérletéhez, megnövekedett fagyás, lecsatlakozás és hiba kockázatával. A normál anyag-, elhelyezési és építési terhelés ellenőrzések továbbra is érvényesek. Építsen kisebb szakaszokban, ha egy elhelyezést elutasítanak. Nem szükséges a világ újratöltése.

## Tervrajzok alapértelmezett térközei

Az **Építési viselkedés** alatt a **Tervrajz alapértelmezett X/Y/Z térköz (m)** választja ki egy új tervrajz-építési munkamenet kezdeti tengelyenkénti hézagát. Az alapérték **1 m**, az elfogadott tartomány **0-100 m**. A nulla hézagmentes illesztést enged; nagyon kis távolság nem biztosít helyet összekötő szalagoknak vagy csöveknek.

A panel térközfelülírásai az aktuális tervrajzmunkamenetig érvényesek, ismételt elhelyezéskor is. Másik tervrajz kiválasztása vagy az építőfegyver elrakása új munkamenetet indít az alapértékeiddel. Megfelelő, még szabad liftvégek egy közös Z térközzel és alapjátékban érvényes szalaglejtéssel igazíthatják a rétegzett példányokat. Ilyen végek nélkül az alapértelmezett Z térköz marad. Lásd a [Tervrajzok](hu-Blueprints) oldalt. A beállítások élők; nem kell világ-újratöltés.

## Automatikus csatlakozási viselkedés

- **Közeli logisztika hatótávja** — milyen messzire érnek el az elosztók, egyesítők, csőkereszteződések és csőpadlónyílások a gyárcsatlakozók felé automatikus kapcsolódáskor. Csökkentsd, hogy az Automatikus csatlakozás ne érjen át szomszédos gyárcsoportokba. **Alapérték 25 m** (a korábbi rögzített működés). (Hozzáadva: 34.2.0.)

## Kiterjesztés

- Kiterjesztés engedélyezése vagy tiltása.
- Áram másolásának engedélyezése vagy tiltása Kiterjesztéskor, ahol támogatott.
- Épületről épületre haladó elektromos lánc a sáv mentén (Fejlesztett hálózati csatlakozók feloldása után).
- Elektromos lánc oszlop nélküli forrásokon új elosztósor indításakor.

## Ismétlés

- Az automatikus rögzítés rácsváltoztatáskor lezárja a hologramot, hogy a nagy előnézet ne mozduljon el véletlenül. **Alapértelmezetten bekapcsolva** (32.1.2 óta) — kapcsold ki, ha szabadon mozgatnád a hologramot; az alapjáték rögzítőbillentyűje feloldja az egyes rögzítéseket.
- **Játékoshoz viszonyított irányítás** — a nézésed irányát követi fix égtájtengelyek helyett: a görgő arra növeli az építést, amerre nézel, a numerikus billentyűzet iránytűvé válik (távolabb/közelebb, jobbra/balra, fel/le). Ismétlésre, térközre, lépcsőzésre, eltolásra és forgatásra vonatkozik. **Alapértelmezetten kikapcsolva** — a klasszikus vezérlőid változatlanok, amíg be nem kapcsolod, és a Smart panel mindig fix X/Y/Z rendszert használ. Teljes leírás: [Irányítás](hu-Controls). (Hozzáadva: 34.1.0.)
- **Transzformációs módok kapcsolása megnyomással** — egy transzformációs billentyű (Térköz, Lépcsők, Eltolás, Forgatás vagy gyáron Recept) megnyomása bekapcsolja, újabb megnyomása kikapcsolja, másik billentyű módot vált. Kontrollerekhez, Steam Deckhez és akadálymentes konfigurációkhoz készült — a Steam Input radiális/érintőmenüi rövid megnyomást küldenek, tartást nem. Elrakás, épületváltás és panelnyitás mindig elengedi a módot. **Alapértelmezetten kikapcsolva** — bekapcsolásig érintetlen a hagyományos nyomva tartás, ismét kikapcsolva azonnal visszatér. Radiális menükhöz lásd a [Kontroller és Steam Deck](hu-Controller-and-Steam-Deck) oldalt. (Hozzáadva: 34.2.0.)

## Görgetési lépésközök

A modbeállítások **Építési viselkedés** részében találhatók. Azt határozzák meg, mennyit változtat egy görgőfokozat a rácstranszformáción. Ezt a négy lépésközt a Rácsos ismétlés, Kiterjesztés, Visszaállítás és Smart Séta közösen használja, így itt állítva minden görgetéses építést befolyásolsz. (Hozzáadva: 33.5.3.)

- **Térközlépés** (m) — fokozatonként hozzáadott méter térköz (Kiterjesztés-térköz és Séta-szakasz előrehaladás is).
- **Lépcsőzéslépés** (m) — fokozatonkénti magassági lépés méterben (Séta-szakasz emelkedése is).
- **Eltoláslépés** (m) — fokozatonkénti eltolás méterben (Séta-szakasz oldaleltolása is).
- **Forgatáslépés** (fok) — fokozatonkénti forgatás (Séta-szakasz fordulása is).

Az alapértékek 0.5 m és 5°. A távolságlépések 0.1–8 m, a forgatás 0.5–90° között állítható.

## Smart panel

- Az **Elhelyezés azonnali alkalmazása** a rács/transzformáció geometriáját szabályozza. Kikapcsolva az Alkalmaz frissíti az előnézetet; bezáráskor az alkalmazatlan elhelyezési módosítások elvesznek.
- A **Szakaszmódosítások azonnali alkalmazása** a megfelelő Séta-geometriavezérlő.
- A kapcsolati beállítások, receptek és alkalmazható alapjátékbeli épületvezérlők élők maradnak, külön jelölve.
- A kézzel mozgatott panel mentések között megjegyzi a helyét; a pozíció-visszaállítással állíthatod alaphelyzetbe.

## Smart fejlesztés

- A **Bontási csoportok megőrzése** alapértelmezésben be van kapcsolva. A támogatott cserék megtartják eredeti csoportjukat; kikapcsolva a Smart nem viszi át, de az alapjátékbeli tagságot nem törli.

## HUD

- HUD megjelenítése vagy elrejtése.
- HUD méretének változtatása.
- HUD helyének változtatása.
- Választás a hat HUD-téma közül.
- Belépés a **HUD elrendezésének szerkesztése folytatás után** módba, majd mozgatás/méretezés, előnézet, mentés vagy megszakítás.
- A **HUD megjelenésének visszaállítása** alapértékeket ad. A HUD megjelenése és a panelpozíciók helyben minden mentésre érvényesek; a Camera hatóköre ezt nem változtatja meg.

## Smart Camera 2.0 hatókörök

A **Modok → Smart! Camera** alatt a nézetek automatikusan megjelennek szolgáltató modjuk és kameranevük szerint, az inaktív nézetek is. A beépített építőfegyver-nézetnek független engedélyező vezérlője van. Nézetenként a pozíció normalizált 0–1, a felbontás 64–2048 képpont tengelyenként, a méret 0.1–2, a felvételi sebesség 5–60/mp, a fényerő −3 és +3 EV közötti. Az alkalmazható építési kameratávolságok 5–50 m. A Camera beállításai azonnal érvényesülnek; a menük által elrejtett nézetek Folytatáskor frissülnek. Az **Összes mentés** csak a szerkesztett mezőt módosítja a kamera globális és meglévő mentett profiljaiban, az aktuális világban is. Az **Ez a mentés** csak az aktuális alapjátékbeli mentési profilt módosítja. Független mezők és más kamerák érintetlenek maradnak.

Az **A mod javaslatainak használata** az Összes mentés alatt minden mentésben visszaállítja a kamerát. A **Globális beállítások használata** az Ez a mentés alatt csak az aktuális felülírást törli. A képkivágás/távolság visszaállítása csak ezt a két mezőt változtatja. Az elrendezésszerkesztés a közös **Kész / Rögzítés** műveletig előnézet; a Mégse eldobja a függő elrendezés-/HUD-változásokat. Lásd a [Smart Camera](hu-Smart-Camera) oldalt.

## Nyilak

- Iránynyilak megjelenítése vagy elrejtése.
- Keringő animáció engedélyezése.
- X/Y/Z feliratok megjelenítése vagy elrejtése.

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
