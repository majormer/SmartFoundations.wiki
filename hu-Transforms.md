[English](Transforms) · [Deutsch](de-Transforms) · [Español](es-Transforms) · [Français](fr-Transforms) · [Italiano](it-Transforms) · [日本語](ja-Transforms) · [한국어](ko-Transforms) · [Polski](pl-Transforms) · [Português (Brasil)](pt-BR-Transforms) · [Русский](ru-Transforms) · [Türkçe](tr-Transforms) · [简体中文](zh-Hans-Transforms) · [繁體中文](zh-Hant-Transforms) · [Български](bg-Transforms) · [Magyar](hu-Transforms) · [Norsk](no-Transforms) · [Українська](uk-Transforms) · [Tiếng Việt](vi-Transforms) · [العربية](ar-Transforms) · [فارسی](fa-Transforms) · [ไทย](th-Transforms)

> A közös képernyőképek az angol felületet mutatják.

# Transzformációk

A transzformációk megváltoztatják az ismételt rács alakját. Ezek alakítanak egy egyszerű sorból vagy téglalapból hézagokkal, magasságkülönbségekkel, eltolásokkal vagy ívekkel rendelkező elrendezést.

![Térköz, Lépcsők és Eltolás értékek az átalakított rács mellett](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/transforms.png)

## Válaszd ki a transzformációk állításának módját

A **K → Ismétlés → Elhelyezés** alatt közvetlenül add meg a **Térköz (m)**, **Lépcsők (m)**, **Eltolás (m)** és **Z eltolás (m)** értékét a Smart panelen. Az alatta lévő **Forgatás** sorral állítsd a példányonkénti szöget és az X/Y haladási tengelyt. A panel játékoshoz viszonyított irányítás esetén is megtartja a rács X/Y/Z tengelyeit.

Másik lehetőség az alábbi módosítóbillentyűk használata a görgővel vagy numerikus billentyűzettel. A játék közbeni HUD állításkor az aktív transzformációt, céltengelyt és értéket mutatja; nem külön értékbeviteli panel. Kikapcsolt **Elhelyezés azonnali alkalmazása** esetén a panel geometriai módosításai az **Alkalmaz** gombra várnak. Az alkalmazás frissíti az előnézetet; az építőfegyver elsütése megépíti.

## Térköz

A Térköz további távolságot ad az egyes példányok közé.

Használd például ezekhez:

- Gépsorok, amelyeknél hely kell a futószalagoknak.
- Szándékos hézagokkal elhelyezett alapok.
- Rendezettebb termelési elrendezések.

Irányítás:

- Tartsd lenyomva a `;` billentyűt.
- Használd a `Num 8`, `Num 5` billentyűt vagy az egérgörgőt.
- A `Num 0` billentyűvel válts az X, Y és Z térköz között.

## Lépcsők

A Lépcsők funkció minden sort vagy oszlopot megemel vagy lesüllyeszt.

Használd például ezekhez:

- Lépcsőzetes alapelrendezések.
- Teraszos gyárak.
- Rámpák és díszítő szerkezetek.

Irányítás:

- Tartsd lenyomva az `I` billentyűt.
- Használd a `Num 8`, `Num 5` billentyűt vagy az egérgörgőt.
- A `Num 0` billentyűvel válts az X és Y lépcsőzés között.

## Eltolás

Az Eltolás sorokat vagy rétegeket mozdít el.

Használd például ezekhez:

- Átlós hatású minták.
- Eltolt gépsorok.
- Dőlő vagy ferde többrétegű elrendezések.

Irányítás:

- Tartsd lenyomva az `Y` billentyűt.
- Használd a `Num 8`, `Num 5` billentyűt vagy az egérgörgőt.
- A `Num 0` billentyűvel válts a **Halom** és **Lapos** eltoláscsalád között; az `Y` újbóli megnyomásával válts irányt a családon belül (a `Num 9` / `Num 3` közvetlenül a Halom vagy Lapos módra ugrik).

## Forgatás

A Forgatás vízszintes ívre helyezi a példányokat — mindegyik kissé jobban fordul el a függőleges tengely körül, mint az előző.

Használd például ezekhez:

- Ívelt falak.
- Kör alakú alapminták.
- Díszítőívek.

Irányítás:

- Tartsd lenyomva a `,` billentyűt.
- A `Num 8`, `Num 5` billentyűvel vagy egérgörgővel állítsd a példányonkénti szöget.
- A `Num 0` megnyomásával (vagy a **Smart! panel Forgatás sorának X/Y választójával**) válaszd ki, melyik rácstengely mentén halmozódjon az elforgatás:
  - **X** (alapértelmezett) — a forgatás az oszlopok mentén halmozódik, így a **sorozat** meghosszabbodva ível.
  - **Y** — a forgatás a sorok mentén halmozódik, így a **sorok** ehelyett legyezőszerűen nyílnak szét a függőleges tengely körül.

A rács Forgatása vízszintes ívet hoz létre; nem ad függőleges boltozatkészítő eszközt. A csővezeték-/hipertranszport-fali tartók **Fal forgatása** vezérlője külön alapjátékbeli 45°-os állítás, amely magát a tartót forgatja, függőleges sorokat is lehetővé téve. Az alapjáték döntött oszlopai ismétléskor szintén megtartják a kiválasztott szülő-koordinátarendszert.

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
