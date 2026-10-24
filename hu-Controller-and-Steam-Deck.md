[English](Controller-and-Steam-Deck) · [Deutsch](de-Controller-and-Steam-Deck) · [Español](es-Controller-and-Steam-Deck) · [Français](fr-Controller-and-Steam-Deck) · [Italiano](it-Controller-and-Steam-Deck) · [日本語](ja-Controller-and-Steam-Deck) · [한국어](ko-Controller-and-Steam-Deck) · [Polski](pl-Controller-and-Steam-Deck) · [Português (Brasil)](pt-BR-Controller-and-Steam-Deck) · [Русский](ru-Controller-and-Steam-Deck) · [Türkçe](tr-Controller-and-Steam-Deck) · [简体中文](zh-Hans-Controller-and-Steam-Deck) · [繁體中文](zh-Hant-Controller-and-Steam-Deck) · [Български](bg-Controller-and-Steam-Deck) · [Magyar](hu-Controller-and-Steam-Deck) · [Norsk](no-Controller-and-Steam-Deck) · [Українська](uk-Controller-and-Steam-Deck) · [Tiếng Việt](vi-Controller-and-Steam-Deck) · [العربية](ar-Controller-and-Steam-Deck) · [فارسی](fa-Controller-and-Steam-Deck) · [ไทย](th-Controller-and-Steam-Deck)

# Kontroller és Steam Deck (kísérleti)

> ⚠️ **Kísérleti / közösségi hozzájárulás.** A Smart! billentyűzetre és egérre készült, nincs
> hivatalos kontrolleres *kiosztása* — a billentyűit a **Steam Input** segítségével rendeled hozzá (a Steam játékonkénti
> kontrollerkiosztás-szerkesztője). A **34.2.0** óta azonban van kifejezetten kontrollerekhez készült beállítás:
> **Transzformációs módok kapcsolása megnyomással** (lásd alább), amely lehetővé teszi, hogy Steam Input radiális menü vezérelje
> közvetlenül a Smart! módjait. Örömmel fogadjuk a visszajelzéseket és jobb kiosztásokat a
> [Discord](https://discord.gg/SgXY4CwXYw) #help csatornáján.

## Miért működik ütközés nélkül?

A Satisfactory alapjáték építési módja csak az **előlapi gombokat, ravaszokat, iránykeresztet és karokat** használja.
A Steam Deck leghasznosabb felületeit **teljesen szabadon** hagyja: mindkét **érintőpadot**, mind a négy
**hátlapi gombot** (L4/L5/R4/R5) és a **giroszkópot**. Ezekre a szabad felületekre tedd a Smart! kiosztását,
az alapgombokat hagyd érintetlenül, így a Smart! **egyáltalán nem ütközik** a szokásos építéssel és mozgással.

> Ha beállítás után „elromlanak” az alapjáték kontrolleres műveletei, annak szinte mindig az az oka,
> hogy egy *alapjátékbeli* gombot átállítottál a Steam Inputban, nem a mod. Az ABXY / ravaszok / iránykereszt
> maradjon alapértelmezett, a Smart! gombjait csak az érintőpadokra, hátlapra és giroszkópra tedd.

## A legfontosabb hozzárendelés: a Smart panel

A leghasznosabb lépés **egyetlen gomb hozzárendelése a Smart panelhez** (alapbillentyű `K`).
A panel teljes képernyős űrlapként kar + `A` használatával kezelhető, és **minden** Smart!-funkciót elérhetővé tesz
— minden ismétlési tengelyt, térközt, lépcsőzést, eltolást, forgatást, receptet, visszaállítást és kapcsolót —
**bármiféle billentyűtartás nélkül**. Ha mást nem is teszel, ez önmagában használhatóvá teszi a Smart!-ot kontrollerrel.

## Smart! 35 feladatnavigáció

Ugyanaz a `K` hozzárendelés most a közös Ismétlés / Séta / Fejlesztés / Visszaállítás ablakot nyitja meg. Az elérhető feladatok a kézben lévő épülettől függenek. Legyen mutatóvezérlésed a feladatfülekhez, számmezőkhöz és kis súgógombokhoz. A HUD/Camera elrendezésszerkesztőhöz rendeld hozzá az `F8`-at. Ezek nem cserélik le a meglévő Steam Input kiosztásodat; a kontrolleres használat továbbra is kísérleti.

## Ajánlott Steam Deck kiosztás

| Felület | Smart! hozzárendelés |
|---|---|
| **R5** (hátlapi gomb) | **Smart panel** — billentyűzet `K` (teljes funkcióelérés) |
| **L4** (tartás) | X tengelymódosító — billentyűzet `X` tartása |
| **L5** (tartás) | Y tengelymódosító — billentyűzet `Z` tartása |
| **L4 + L5** (mindkettő tartása) | Z tengely — `X`+`Z` együtt |
| **R4** (tartás) | Tömeges bontás — `Left Ctrl` tartása |
| **Jobb érintőpad — simítás** | Egérgörgő-emuláció → a tartott tengely / aktív mód állítása (aktív mód nélkül alapjátékbeli forgatás) |
| **Bal érintőpad — radiális** | Numerikus billentyűzet: `Num 8`/`Num 5` (X ±), `Num 6`/`Num 4` (Y ±), `Num 9`/`Num 3` (Z ±), `Num 0` (tengelyváltás), `Num 1` (nyilak kapcsolása) |
| **Jobb érintőpad — kattintás** | „Smart módok” radiális menü: `;` `I` `Y` `,` `U` — kapcsold be a **Transzformációs módok kapcsolása megnyomással** beállítást, és minden választás bekapcsolva tartja a módját (lásd alább) |
| **Giroszkóp** *(opcionális)* | Egércélzás a pontos építőfegyver-irányításhoz |

Pusztán a hátlapi gombokkal és két érintőpaddal elérhető: minden diszkrét ismétlés (bal radiális menü), folyamatos
ismétlés (hátlapi gomb + jobb oldali görgő), tengelyváltás, nyilak kapcsolása, tömeges bontás, és az R5-re tett
panelen keresztül minden más is. Az alapjáték mozgási/építési vezérlői a szokásos gombokon maradnak.

## Beállítás lépésről lépésre (Steam Input)

1. Steamben válaszd a Satisfactory → **⚙ (Kontrollerbeállítások)** → **Kiosztás szerkesztése** lehetőséget.
2. A beépített **Gamepad** sablonból indulj, hogy az alapjáték építési vezérlői megmaradjanak.
3. Kapcsold be a **Hátlapi markolatgombokat** az építési műveletkészlethez.
4. Rendeld hozzá: **R5** → `K`; **L4** → `X` (tartás); **L5** → `Z` (tartás); **R4** → `Left Ctrl`
   (tartás). (Az L4 + L5 együtt természetesen `X`+`Z` jelet küld = Z tengely.)
5. **Bal érintőpad** → adj hozzá 8 elemű **Radiális menüt**, hozzárendelései: `Num 8`, `Num 5`, `Num 6`, `Num 4`,
   `Num 9`, `Num 3`, `Num 0`, `Num 1`. Felirataik: X+, X−, Y+, Y−, Z+, Z−, Tengelyváltás, Nyilak.
6. **Jobb érintőpad** → az **érintés** viselkedése legyen **Egérgörgő** (ez végzi az élő ismétlést és
   értékállítást). A **kattintás** opcionálisan egy második radiális módmenü legyen (lásd alább).
7. *(Opcionális)* a **Giroszkóp** legyen „Egérként”, gombhoz vagy érintőpad-érintéshez kötve a finom célzáshoz.
8. **Mentsd**, és ha szeretnéd, **Exportáld/Tedd közzé** közösségi kiosztásként, hogy mások is használhassák.

## Transzformációs módok kontrollerrel: kapcsolás megnyomással

A Smart! transzformációs **módjai** — Térköz (`;`), Lépcsők (`I`), Eltolás (`Y`), Forgatás (`,`),
Recept (`U` egy gyáron) — normálisan **tartással aktiválódnak**: görgetés közben nyomod a billentyűt.
A Steam Input radiális választása rövid *megnyomás*, ezért nem tud helyetted tartani egy billentyűt. Erre való
a **Transzformációs módok kapcsolása megnyomással** beállítás *(Modok → Smart! →
Építési viselkedés, alapértelmezésben kikapcsolva; 34.2.0-ban hozzáadva —
[#482 hibajegy](https://github.com/majormer/SmartFoundations/issues/482))*.

**Bekapcsolt** beállítás esetén:

- **Nyomd meg egyszer a módbillentyűt** → a mód **bekapcsol**, és úgy marad. Görgess a jobb érintőpadon
  (egérgörgő) az állításhoz; a numerikus radiális menü `Num 0` eleme továbbra is váltja a mód tengelyét/célját.
- **Nyomd meg újra ugyanazt** → a mód **kikapcsol**, és a hologram felszabadul.
- **Nyomj másik módbillentyűt** → közvetlenül **módot vált** — pontosan ezt igényli a „Smart módok”
  radiális menü. Egyetlen menü `;` `I` `Y` `,` `U` elemekkel minden módot elér, megnyomásonként.
- A HUD ugyanúgy mutatja az aktív módot, mint tartott billentyűnél, így mindig látod, mit
  változtat majd a görgetés.

Ezek mindig feloldják a bekapcsolva tartott módot (hogy ne ragadj benne): az építőfegyver elrakása,
az építési módból kilépés, **másik épületre** váltás vagy bármely Smart! panel megnyitása.
Épület elhelyezése után *ugyanazzal* az épülettel folytatva a mód bekapcsolva marad — épp úgy, mintha
az elhelyezés közben végig tartanád a billentyűt.

Néhány fontos korlát:

- Az `U` csak **gyáraknál** marad bekapcsolva (Recept mód). Elosztóknál/egyesítőknél, kereszteződéseknél, tartóknál és
  villanypóznáknál az `U` az Automatikus csatlakozás beállításbejáróját nyitja, és továbbra is tartani kell — rendeld
  tartásra alkalmas hátlapi gombhoz, ha gyakran használod (vagy használd a Smart panelt, amely mindent lefed).
- **Kikapcsolt** beállításnál minden a megszokott módon működik — tartások, valamint a tartott billentyű gyors
  újranyomása a célváltáshoz. (Megnyomásos kapcsolásnál ez kilép a módból; célváltáshoz használd a
  bal érintőpad radiális menüjében a `Num 0`-t.)
- **Ha bármi rossznak tűnik, csak kapcsold ki a beállítást** — teljesen önálló, és
  a klasszikus tartásos működés azonnal visszatér. Ezután írd meg a #help csatornán, mi történt.

A **Smart panel** (R5 → `K`) továbbra is a külön beállítás nélküli alternatíva: minden mód és érték egyetlen
űrlapon, tartás és rögzített mód nélkül, ettől a beállítástól függetlenül.

## Eredeti Steam Controller változat

Az eredeti Steam Controller csak **két** markolatgombot, egy kart és két érintőpadot kínál (a bal
kattintható), ezért jobban támaszkodik a panelre:

- **Bal markolat** → `X` (tengelymódosító)  •  **Jobb markolat** → `K` (Smart panel)
- **Bal érintőpad (kattintásos radiális menü)** → a numerikus számok menüje (mint fent)
- **Jobb érintőpad** → egérgörgő (élő állítás) — ez már eleve az „egér” pad
- **Módváltással** (bal markolat tartása) érj el második radiális menüt a módbillentyűkhöz és a `Left Ctrl`
  bontáshoz

## Ismert furcsaságok

- **A bemeneti jelzések villoghatnak** kontroller- és billentyűzet/egérikonok között: a Smart! kiosztása
  Steam Input által küldött billentyűket használ, így a Satisfactory „vegyes” bemenetet lát. Csak kozmetikai.
- **Az érintőpados görgetés ugrálhat** (fel/le váltás) az Egérgörgő beállításaitól függően —
  csökkentsd az érzékenységet, vagy állítsd a padot görgős *régióra* simítás helyett.
  Irányított simításos alternatívát is fontolgatunk.
- Találtál mást? Írd meg a #help csatornán — az oldal a jelentéseitekkel fejlődik.

## Köszönet

A közösség törte az utat — köszönet **BartekS** számára, akinek `Smart! combos` Steam-kiosztása és
kísérletei formálták a fenti hozzárendeléseket, valamint **The teacher** számára a nagy gyáras Deck-játék
ösztönzéséért. Ha jobb kiosztást készítesz, oszd meg a #help csatornán.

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
