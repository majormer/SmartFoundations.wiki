[English](Grid-Scaling) · [Deutsch](de-Grid-Scaling) · [Español](es-Grid-Scaling) · [Français](fr-Grid-Scaling) · [Italiano](it-Grid-Scaling) · [日本語](ja-Grid-Scaling) · [한국어](ko-Grid-Scaling) · [Polski](pl-Grid-Scaling) · [Português (Brasil)](pt-BR-Grid-Scaling) · [Русский](ru-Grid-Scaling) · [Türkçe](tr-Grid-Scaling) · [简体中文](zh-Hans-Grid-Scaling) · [繁體中文](zh-Hant-Grid-Scaling) · [Български](bg-Grid-Scaling) · [Magyar](hu-Grid-Scaling) · [Norsk](no-Grid-Scaling) · [Українська](uk-Grid-Scaling) · [Tiếng Việt](vi-Grid-Scaling) · [العربية](ar-Grid-Scaling) · [فارسی](fa-Grid-Scaling) · [ไทย](th-Grid-Scaling)

> A közös képernyőképek az angol felületet mutatják.

# Rácsos ismétlés

A Rácsos ismétlés a Smart! fő funkciója. Egyetlen építőfegyveres előnézetből sok építményt hoz létre.

Használd például ezekhez:

- Nagy alapfelületek.
- Gépsorok.
- Tárolófalak.
- Ismétlődő falak, rámpák, korlátok és más egyszerű építmények.

![Rácsdarabszámok és a hozzájuk tartozó alapelőnézet](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## Használat

1. Válassz ki egy építményt.
2. Célozz oda, ahová az első építményt szeretnéd tenni.
3. Növeld az X, Y vagy Z értékét, amíg az előnézet a kívánt elrendezést mutatja.
4. Egy kattintással építsd meg az egész rácsot.

A Smart! a megerősítés előtt megmutatja a teljes előnézetet. Minden másolt építmény anyagba kerül.

## Paneles, görgős és billentyűzetes irányítás

- **Panel:** nyisd meg a **K → Ismétlés** lapot, add meg a **Rács** X/Y/Z darabszámait, és használd a tengelyek iránygombjait. Ha az azonnali elhelyezési módosítás ki van kapcsolva, nyomd meg az **Alkalmaz** gombot.
- **Egérgörgő:** tartsd az `X` billentyűt az X-hez, a `Z` billentyűt az Y-hoz, vagy az `X + Z` billentyűket a Z-hez, majd görgess.
- **Numerikus billentyűzet:** az X-hez `8/5`, az Y-hoz `6/4`, a Z-hez `9/3` használható.

A játék közbeni HUD mutatja a rácsot és az aktív beállítást. A játékoshoz viszonyított mód megváltoztatja, hogyan választanak irányt a világbeli vezérlők; a panelen megmarad a rács X/Y/Z rendszere. Lásd az [Irányítás](hu-Controls) és [Transzformációk](hu-Transforms) oldalakat.

## Az X, Y és Z jelentése

| Tengely | Közérthetően |
|------|-------------------|
| X | Előre/hátra a kiinduló építménytől |
| Y | Balra/jobbra a kiinduló építménytől |
| Z | Felfelé/lefelé elhelyezett rétegek |

A pontos irány az építmény elforgatását követi. Ha elforgatod a hologramot, a rács vele fordul.

## Negatív értékek

A panel tengelyenkénti +/− iránygombjaival vagy a megfelelő irányvezérlőkkel az ellenkező irányba növelheted a rácsot. Ez akkor hasznos, ha a kiindulópont az elrendezés túlsó oldalán van, és magad felé szeretnéd növelni.

A teljes liftelhelyezési munkafolyamathoz lásd a [Teherliftrácsokat](hu-Conveyor-Lift-Grids).

## Kiválasztott formák és különleges tengelyek

Az Mk.1–Mk.6 Teherliftek az első vég, magasság és felső irány kiválasztása után ismételhetők. A példányok megtartják a lift alakját és áramlását; mindegyiknek saját megfelelő alapjátékbeli csatlakozás kell. Az alapjáték oszlopai az elfogadott dőlésüket használják a példányokhoz és térközhöz. A csővezeték- és hipertranszport-fali tartók a kiválasztott szülőforgatást követik, a függőleges sorokat is beleértve. A nyilak és a játékoshoz viszonyított vezérlők ugyanazt a koordinátarendszert használják; a panel X/Y/Z mezőket tart meg.

A gerendák megtartják a kiválasztott hosszt és módot, a létrák az alapjátékbeli szakasztávolságot, az Ugrópadok a kiválasztott kilövési szöget. A táblarácsok **Automatikus / Nincs** tartókat kínálnak; a pozicionáláshoz használd a szokásos finommozgatást. Az alapjáték szerelési és elhelyezési engedélyei továbbra is érvényesek.

## Nagy rácsok

A Smart! nagy léptékű ismétlésre készült. A nagy előnézetek támogatott esetben könnyebb megjelenítést használnak, és a rács növelése csak az új részt adja hozzá — a már elhelyezett elemek helyben maradnak, nem rajzolódik újra az egész előnézet. Közvetlenül nagyon nagy rácsra váltva az néhány pillanat alatt fokozatosan töltődik fel, ahelyett hogy a játék megállna, amíg minden egyszerre megjelenik. (A rendkívül nagy rácsokat továbbra is korlátozza, mennyit tud a játékmotor egyszerre kezelni; a Smart! figyelmeztet a határ közelében. Ha az elhelyezés túl nagy ahhoz, hogy a játék egy kattintással elfogadja, a Smart! most „Túl nagy elhelyezés” üzenettel visszautasítja, nem némán hibázik — az előnézet megmarad, így csökkentsd néhány lépéssel, helyezd el, majd onnan folytasd a rácsot.)

## Támogatott építmények

A Smart! ismert méretű, szokásos elhelyezési viselkedésű építményekkel működik legjobban. Egyes különleges Satisfactory-hologramok összetettebbek, ezért külön Smart!-támogatást igényelhetnek.

Az oszlopszerű építmények is ismételhetők — Futószalag tartóoszlopok, Csővezeték tartóoszlopok és Csővezeték fali tartóállványok —, és a Smart! az egész soron átviszi magasságukat (valamint a csőtartó felső szögét). Tartósor ismétlésekor a Smart! a köztes futószalagot vagy csőszakaszt is megépítheti; lásd az [Automatikus csatlakozást](hu-Auto-Connect).

Az egy- és kétoldalas Mk.1-Mk.3 fali csatlakozók 1 m-es alapértelmezett távolsággal támogatják a rácsos ismétlést. Elektromos előnézetük betartja az egyes oldalak csatlakozókapacitását.

Ha egy építmény nem ismétlődik megfelelően, először próbáld ki kisebb tesztben, és hibajelentésben add meg az építmény nevét.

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
