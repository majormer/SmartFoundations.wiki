[English](Extend) · [Deutsch](de-Extend) · [Español](es-Extend) · [Français](fr-Extend) · [Italiano](it-Extend) · [日本語](ja-Extend) · [한국어](ko-Extend) · [Polski](pl-Extend) · [Português (Brasil)](pt-BR-Extend) · [Русский](ru-Extend) · [Türkçe](tr-Extend) · [简体中文](zh-Hans-Extend) · [繁體中文](zh-Hant-Extend) · [Български](bg-Extend) · [Magyar](hu-Extend) · [Norsk](no-Extend) · [Українська](uk-Extend) · [Tiếng Việt](vi-Extend) · [العربية](ar-Extend) · [فارسی](fa-Extend) · [ไทย](th-Extend)

> A közös képernyőképek az angol felületet mutatják.

# Kiterjesztés

A Kiterjesztés olyasmi másolására való, ami már működik.

Újabb üres sor építése helyett egy meglévő gyármodulra célzol, és a Smart! megmutatja a modul következő példányának előnézetét.

## Mikor használd a Kiterjesztést?

Használd a Kiterjesztést, ha már megépítetted ezeket:

- Egy fabrikátor szalagokkal és árammal.
- Egy kohósor szakasza.
- Egy elosztórendszer-modul.
- Egy csővezetékkel bekötött termelőblokk.

Ezután hagyd, hogy a Smart! folytassa a mintát.

## Alapvető használat

1. Építs kézzel egy működő modult, és válaszd ugyanazt az épülettípust az építőfegyverben.
2. Nyisd meg a **K → Kiterjesztés** lapot, és nyomd meg a **Forrás kiválasztása** gombot.
3. Kattints a meglévő forrásépületre a világban, a panelen kívül. Kiválasztáskor a kompatibilis források kiemelést kapnak. Az **Escape** megszakítja a kijelölést; a panelen belüli kattintások a kezelőfelületen maradnak.
4. Ellenőrizd a forrás nevét, a rögzített kísérőelemeket és az ismétlések számát. Az **Irányváltás** és az elhelyezési vezérlők segítségével formázd az előnézetet.
5. Zárd be a panelt, vizsgáld meg a javasolt példányokat és az anyagköltséget, majd az építőfegyverrel építsd meg szokásosan.

A forrás kiválasztása nem épít semmit. Mellékattintáskor megmarad az előző előnézet. Forrás vagy jelentősebb meg nem épített elhelyezés cseréje megerősítést kér annak eldobása előtt. A kiválasztott forrás ellenőrzésre rögzítve marad az elhelyezés megszakításáig, megépítéséig vagy a receptváltásig.

**Rámutatásos gyorsút:** a megfelelő épület kiválasztásával célozz közvetlenül egy meglévő forrásra a Kiterjesztés automatikus indításához. A HUD azonosítja a forrást, és megmutatja a **Kiterjesztés** aktuális panelbillentyűjét. Ezt a gyorsutat a fül megnyitása nélkül is használhatod.

A fül kompatibilis gyárépületeknél és Szivattyúknál érhető el. Ha nem látható, először válaszd ki a megfelelő forrásépületet.

![A Kiterjesztés fül megmutatja a kiválasztott forrást és rögzített kísérőelemeit a közös elhelyezési vezérlők mellett.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-panel.png)

A **Kiterjesztés** fül a kiválasztott Kohót és rögzített kísérőelemeit mutatja. A **Forrás kiválasztása** másik megfelelő épületet választ; az **Irányváltás** a folytatás oldalát módosítja. A meglévő rács- és transzformációvezérlők formázzák a javasolt példányokat. A megépített forrás a helyén marad.

## Hagyományos Kiterjesztés-példa

![Egy aktív Kiterjesztés-modul a meglévő Kohó-forrás mellett, másolt futószalagokkal és szalagtartókkal.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-regular.png)

A megépített Kohó a meglévő forrás. A cián Kohó, futószalagok és tartók a javasolt példányt jelentik; a HUD felirata **Kiterjesztés 1×1**. Ez meg nem épített előnézet.

## Irányváltás

Aktív Kiterjesztésnél az egérgörgő váltja a kiterjesztés irányát, ha nem tartasz lenyomva másik Smart módbillentyűt.

## Paneles, görgős és billentyűzetes irányítás

Indítsd kifejezetten a **K → Kiterjesztés → Forrás kiválasztása** paranccsal, vagy használd a rámutatásos gyorsutat. A Kiterjesztés fül az elhelyezési vezérlőket használja a rácsdarabszámokhoz, térközhöz és támogatott transzformációkhoz. A [Rácsos ismétlés](hu-Grid-Scaling) görgős/numerikus vezérlőit is használhatod. Módosító nélkül a görgő a Kiterjesztés irányát választja. A játék közbeni HUD jelzi a sorozatot/sorokat és az aktív állítást, így építés előtt ellenőrizheted, mi változik.

## Rácsos Kiterjesztés

A Rácsos Kiterjesztés a Kiterjesztést a rácsvezérlőkkel kombinálja. Akkor használd, ha ugyanabból a modulból több példányt vagy sort szeretnél.

Az X a hosszirány, az Y a további sorok, a **Z a függőleges rétegek** számára szolgál. A Z térköz az emeletek távolságát állítja. Minden emelet megismétli a rögzített vízszintes gyár- és logisztikai elrendezést; a Smart! nem kapcsolja automatikusan össze az emeletek közötti szalagokat vagy csöveket.

Térközzel, lépcsőzéssel és vízszintes forgatással formázhatod az eredményt. Építés előtt minden réteget ellenőrizz.

### Rácsos Kiterjesztés-példa

![Három aktív Rácsos Kiterjesztés-modul ugyanazon meglévő Kohó-forrás mellett.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-scaled.png)

Ugyanaz a forrás most három cián modulpéldányt hoz létre, szalagútvonalaikkal és tartóikkal együtt. A HUD felirata **Kiterjesztés 3×1**, az anyagköltség pedig a példányokkal nő. A megépített forrás helyben marad.

## Szivattyúk

A [Szivattyúk](hu-Water-Extractors) vízszintes Kiterjesztést és Visszaállítást támogatnak. Minden másolt példánynak át kell mennie az ismétlésnél használt vízmélység- és terepellenőrzésen. Ez nem engedélyez függőleges szivattyúrácsokat vagy más nyersanyagkitermelők szabad elhelyezését.

## Mit másol a Kiterjesztés?

A forrásmodultól és aktuális támogatástól függően a Kiterjesztés másolhatja ezeket:

- Épületek.
- Futószalagok és teherliftek.
- Elosztók és egyesítők.
- Csővezetékek és kereszteződések.
- Kapcsolódó padlós, egymásra rakható, fali és mennyezeti szalagtartók, valamint padlós, egymásra rakható és fali csőtartók.
- Receptek.
- Áramcsatlakozások.

Építés előtt mindig ellenőrizd az előnézetet. Csak a támogatott csatlakoztatott részek másolódnak; a közeli objektumok nem lesznek automatikusan a modul részei. A példányok megőrzik a rögzített tartópozíciókat és kiválasztott beállításokat.

A másolt receptek, Energiaszilánkok és Somersloopok az elhelyező játékos készletét használják. A már telepített tárgyak megmaradnak; a szilánkok vagy loopok elfogyása miatt a másolt gépben kevesebb telepített tárgy maradhat.

Játékos által hosztolt szerveren a kliens Kiterjesztése vagy Visszaállítása elkülöníti saját beállításait és építési állapotát a házigazda előnézetétől. Mindkét játékos ugyanazt a Smart!-verziót használja.

## Ívek és befejezetlen műveletek

Egy ívelt Kiterjesztés nem helyezhet el modult a forráson vagy egy korábbi másolaton. Ha a HUD átfedést jelent egy korábbi másolattal, csökkentse a darabszámot, vagy módosítsa a forgatást, a térközt vagy a lépcsőket. Ez az ellenőrzés a modulok ismételt elhelyezését akadályozza meg; nem általános ütközésdetektor.

A másolatok nem duplikálják a meglévő futószalagok rakományát. Vizsgálja meg az idézett anyagokat és a keletkező kapcsolatokat. Ha egy művelet befejezetlen rendezést jelent, ellenőrizze a világot az ismétlés előtt; egy már befejezett rész megmaradhat.

## A rögzített elrendezés ellenőrzése

A Kiterjesztés megőrzi a rögzített útvonalak alakját. Ismétlés előtt a géptest mellett a teljes csatlakoztatott modult is ellenőrizd: hosszú forráscsövek vagy szalagok keresztezhetik a szomszédos példányokat, ha az ismétlési távolság túl kicsi az elrendezéshez.

Összekapcsolt gyárelrendezések példáiért lásd a [Funkciógalériát](hu-Feature-Gallery).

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
