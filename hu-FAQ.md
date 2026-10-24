[English](FAQ) · [Deutsch](de-FAQ) · [Español](es-FAQ) · [Français](fr-FAQ) · [Italiano](it-FAQ) · [日本語](ja-FAQ) · [한국어](ko-FAQ) · [Polski](pl-FAQ) · [Português (Brasil)](pt-BR-FAQ) · [Русский](ru-FAQ) · [Türkçe](tr-FAQ) · [简体中文](zh-Hans-FAQ) · [繁體中文](zh-Hant-FAQ) · [Български](bg-FAQ) · [Magyar](hu-FAQ) · [Norsk](no-FAQ) · [Українська](uk-FAQ) · [Tiếng Việt](vi-FAQ) · [العربية](ar-FAQ) · [فارسی](fa-FAQ) · [ไทย](th-FAQ)

# Gyakran ismételt kérdések

Ez a GYIK a Smart! jelenlegi működésére és az újraépítés időszakának gyakori Discord-kérdéseire épül, a Satisfactory 1.1-hez készült 2025. október 21-i nyilvános kiadástól kezdve.

A Smart! szakaszosan épült újjá. Ha emlékszel egy 2025 végén hiányzó funkcióra, az azóta visszatérhetett.

## Visszatért a Smart! a régi Smarthoz?

Igen. Az eredeti Smart funkciókészlete visszatért, de az újraépítés során darabonként. Néhány későbbi kiadás olyan új funkciókat is hozott, amelyek az eredeti Smartban soha nem léteztek.

Ezeket nem egyszerűen átmásoltuk. Minden visszatérő funkciót felülvizsgáltunk, újjáépítettünk a jelenlegi Satisfactory/Unreal-verzióhoz, és gyakran továbbfejlesztettünk. Például az Automatikus csatlakozás már nem csupán a régi egyenes szalagokat hozza létre: a Smart! megfelelő szalaggörbéket generál, a funkciócsalád pedig csővezetékes és elektromos automatikus csatlakozással bővült.

- 2025. október 21.: a Smart! rácsos ismétléssel, térközzel, lépcsőzéssel, eltolással, HUD-dal, nyilakkal és billentyűkiosztás-támogatással tért vissza.
- 2025. november 18.: visszatért a futószalagok automatikus csatlakozása.
- 2025. november 22–25.: követte a csővezetékek és az áram automatikus csatlakozása.
- 2025. december 13.: visszatért a Kiterjesztés.
- 2026. február 21.: új funkcióként megjelent a Smart fejlesztés és a Smart bontás.
- 2026. február 23.: megjelent a Rácsos Kiterjesztés, amely az eredeti Smart által nem támogatott módon ötvözi az ismétlést és Kiterjesztést.
- 2026. május 3.: a továbbfejlesztett Smart Visszaállítás megosztható készleteket és Kiterjesztés-topológia-visszaállítást hozott.

Ha egy régi hozzászólás azt mondja, hogy „a Smartban még nincs Kiterjesztés” vagy „a csövek még nem támogatottak”, nézd meg a dátumát. Ez az újraépítés egy részében igaz volt, a jelenlegi kiadásra azonban nem.

## Hiányzik még bármi az eredeti Smartból?

Nem. Az eredeti Smart funkciókészletét tekintve a jelenlegi Smart! visszaállította az emlékezetes fő funkciókat: ismétlés, transzformációk, automatikus csatlakozás, Kiterjesztés, Visszaállítás-jellegű készletek és kiegészítő kamera támogatása.

A dedikált szerveres többjátékos mód — az utolsó nagy darab — a 32.0.0-ban jelent meg.

## Csalómod a Smart!?

Nem. A Smart! szokásos Satisfactory-épületeket és normál anyagköltségeket használ.

A mod az ismétlődő elhelyezési munkát csökkenti, nem kerüli meg az előrehaladást. Csak kézzel is elhelyezhető dolgokat építhet, és a megosztott készleteket importálás vagy alkalmazás előtt a jelenlegi feloldásaidhoz ellenőrzi.

## Eltávolíthatom a Smart!-ot egy mentésből?

A Smart! úgy készült, hogy alapjátékbeli építményeket hagyjon maga után. Gyárad betöltésének nem szabad egyedi, kizárólag Smart-épületektől függenie.

Ments a modösszeállítás módosítása előtt. Ha a Smart Camera modot használtad, azt a kiegészítő modot külön távolítsd el.

## Működik a Smart! többjátékos módban?

Igen. A Smart! dedikált szervereken is működik többjátékos módban (Windows és Linux). Minden funkció — ismétlés, Automatikus csatlakozás, Kiterjesztés, Smart Séta, Smart fejlesztés, Smart Visszaállítás és Smart bontás — kliensként is használható normál építési költségekkel, és minden Smart! által elhelyezett elem szokásos, szinkronizált épület, amelyet más játékosok látnak, használhatnak és bonthatnak.

Ugyanazt a Smart!-verziót telepítsd a szerverre és minden kliensre; a modkezelő egyezteti őket. A többjátékos támogatás újabb, mint az egyjátékos, ezért kérjük, jelentsd, ha valami eltérően működik. Lásd a [Kompatibilitás és többjátékos mód](hu-Compatibility-and-Multiplayer) oldalt.

## Működik a Smart! a Satisfactory 1.2-vel?

A Smart! 35.0.0 Satisfactory 1.2.4 / CL 502094 vagy újabb verzióhoz és SML 3.12.x-hez készült. Régebbi játékverziók nem támogatottak; a játékot és modokat együtt frissítsd.

## Miért nem töltődik be a Smart! a dedikált szerveremen az 1.2-frissítés után?

A Satisfactory 1.2-től minden modnak az SML kivételével a `FactoryGame/Mods/GameFeatures/` mappában kell lennie az 1.1 által használt lapos `FactoryGame/Mods/` struktúra helyett. A Satisfactory Mod Manager az 1.2-re frissítéskor automatikusan áthelyezi meglévő modjaidat, de ha kézzel telepítesz a dedikált szerverre (fájlmásolással a modkezelő helyett), az áthelyezés nem történik meg magától. A szerver a régi helyen keres, a mod nem töltődik be, és minden tőle függő kiegészítő mod (például Smart Camera) is hibázik.

Megoldás: a szerveren helyezd át a `Mods/SmartFoundations` mappát a `Mods/GameFeatures/SmartFoundations` alá (hozd létre a `GameFeatures` mappát, ha hiányzik), vagy bízd a szervertelepítést a modkezelőre, hogy ez minden frissítéskor automatikusan megtörténjen.

## Miért nem történik semmi a vezérlőkkel?

Először az egyszerű dolgokat ellenőrizd:

- Kezedben van az építőfegyver.
- Van aktív építményhologramod.
- A vezérlő továbbra is hozzá van rendelve a Beállítások > Billentyűkiosztás > „Smart! mod irányítása” alatt.
- Nem keresőmezőbe vagy más felületbe gépelsz.
- A kiválasztott építményt támogatja a használni kívánt Smart funkció.

A Smart! sok művelethez építőfegyveres billentyűtippeket is mutat, amelyek követik a jelenlegi kiosztásodat.

## Miért forgat az egérgörgő ismétlés helyett?

Ez normális. A Smart! az alapjáték forgatására hagyja az egérgörgőt, hacsak nem aktív Smart mód vagy módosító.

Alapértelmezett görgőmódosítók:

- Tartsd az `X` billentyűt az X állításához.
- Tartsd a `Z` billentyűt az Y állításához.
- Tartsd az `X + Z` billentyűket a Z állításához.
- Tartsd a `;` billentyűt a Térközhöz.
- Tartsd az `I` billentyűt a Lépcsőkhöz.
- Tartsd az `Y` billentyűt az Eltoláshoz.
- Tartsd a `,` billentyűt a Forgatáshoz.

A Smart panelt a `K` billentyűvel is használhatod, ha látható vezérlőket szeretnél.

## Miért a Fejlesztés panelt nyitja a `K` a Smart panel helyett?

A Smart! a `K` billentyűt használja a paneles vezérléshez, de a panel attól függ, mit tartasz a kezedben.

A K közös ablakot nyit, amelynek feladatai a kiválasztott építményt követik. Cső, szalag vagy vezeték alapértelmezésben Fejlesztést nyithat. A lift Ismétlést is támogat. Sínek és járműútvonalak Sétára váltanak. Használd az elérhető füleket; a nem elérhető feladatok elmagyarázzák, mire van szükség.

A villanypóznák és fali csatlakozók szándékosan továbbra is a Smart panelt nyitják, hogy ismételhesd őket. Fejlesztésükhöz elektromos vezetékről nyisd meg a Smart fejlesztést, vagy használd a panel keresési módjait.

## Rögzíthetek vagy finoman mozgathatok Smart rácsot?

Igen. A Smart! együttműködik a Satisfactory alapjátékbeli rögzítésével és finommozgatásával. Rögzítsd a szülőhologramot (alapértelmezésben `H`), és mozgasd a nyílbillentyűkkel; az egész Smart rács együtt mozog vele — a példányok követik. A rögzítés közbeni alapjátékbeli lebegtetés ugyanígy működik. (A finommozgatás és lebegtetés az alapjáték építőfegyverének funkciói, nem Smart!-funkciók; a Smart! csak követi a rögzített szülőt.)

A Smart! **Automatikus rögzítés** beállítása a rács módosítása után magától rögzíti a hologramot, hogy a nagy előnézet ne mozduljon el. Az alapjáték rögzítőbillentyűjével feloldhatod.

## Mi az Infinite Nudge-probléma?

**Javítva a v33.2.0-ban.** Régebbi Smart!-verziók ütköztek az Infinite Nudge-dzsal: Smart!-módosító (X/Z) tartásakor az ismétlés egyidejűleg elforgathatta a hologramot, mert az Infinite Nudge a Smart! átmeneti rögzítését „görgős forgatásra kész” állapotnak olvasta. A v33.2.0 óta a Smart! csak akkor veszi át a görgőt, amikor ténylegesen kezeli az épületet (módosítót tartasz, vagy Automatikus rögzítés tart egy rácsot); a kézzel rögzített épület továbbra is a megszokott módon működik az Infinite Nudge-dzsal.

Ha v33.2.0 vagy újabb verzión továbbra is furcsa görgő-/forgatásviselkedést látsz Infinite Nudge vagy más építőfegyver-mod mellett, jelentsd — az új ütközés lenne, nem a fent leírt.

## Miért hagyott ki az Automatikus csatlakozás szalagot, csövet vagy áramot?

Az Automatikus csatlakozás csak érvényesnek ítélt kapcsolatokat épít.

Gyakori okok egy kapcsolat kihagyására:

- Az Automatikus csatlakozás globálisan vagy az adott kapcsolattípushoz ki van kapcsolva.
- A dupla `Num 0` kikapcsolta erre a játékmenetre.
- A kiválasztott szint zárolt, nem elérhető vagy nem a várt.
- A csatlakozó túl messze van.
- A szög érvénytelen alapjátékbeli szalag-, cső- vagy vezetékelhelyezéshez.
- A villanypóznán nincs szabad csatlakozóhely.
- Az építmény csatlakozóelrendezését a Smart! még nem tudja biztonságosan kezelni.

Próbálj ki kis tesztelrendezést ugyanazokkal az elemekkel. Ha a kicsi működik, általában távolság, szög, csatlakozóirány vagy oszlopkapacitás okozza a problémát.

## Miért nem indul a Kiterjesztés?

A Kiterjesztéshez érvényes forrás és megfelelő kiválasztott építmény kell.

Ellenőrizd:

- A Kiterjesztés engedélyezett.
- Ugyanolyan épülettípust tartasz, mint amire célzol.
- A forrás termelőépület vagy támogatott Kiterjesztés-célpont.
- A forráselrendezésnek van helye a kiterjesztés irányában.
- A kapcsolt szalagok, csövek vagy elektromos részek olyan elrendezést alkotnak, amelyet a Smart! biztonságosan klónozhat.
- Nem kapcsoltad ki átmenetileg az Automatikus csatlakozást és Kiterjesztést dupla `Num 0`-val.

Egyes részek később kaptak támogatást, mint maga a Kiterjesztés. Például az oszlopok, padlónyílások, falnyílások, szelepek és pumpák az első Kiterjesztés-kiadás után fejlődtek.

## Ismételhetem rácsban a Kiterjesztést?

Igen. A Rácsos Kiterjesztés 2026. február 23-án jelent meg.

Aktiváld a Kiterjesztést érvényes forráson, majd X/Y ismétléssel adj hozzá példányokat és sorokat. A Z ismétlés függőleges rétegeket ad, a Z térköz az emeletközt állítja. Minden réteg a vízszintes modult ismétli; a Smart! nem köt automatikusan szalagokat vagy csöveket az emeletek közé.

## Tud a Smart! kanyarodó vagy emelkedő szalag- és csőútvonalakat építeni?

Igen. A Smart Séta egyetlen összekötött szalag- vagy csőútvonalat fektet, amely kanyarodik, emelkedik és célhoz vezet, egyenes, egyenletes rács helyett.

Válassz egymásra rakható futószalag-állványt szalagokhoz vagy csővezeték-állványt csövekhez, a `K` billentyűvel nyisd meg a Smart panelt, majd válaszd a **Séta** fület. A meglévő ismétlési vezérlőkkel léptesd a vezető szakaszt előre darabonként, majd az építőfegyverrel egyszerre építsd meg az egész útvonalat normál költségen.

Egyjátékos módban és dedikált szerver kliensén is működik. Lásd a [Smart Séta](hu-Smart-Walking) oldalt.

## Miért nem támogatottak a bányászok vagy egyes különleges építmények?

A Smart! olyan dolgokra összpontosít, amelyek a játékszabályok megváltoztatása nélkül biztonságosan többszörözhetők.

A nyersanyagkitermelők, például a bányászok korlátozottak, mert elhelyezésük rögzített világbeli lelőhelyektől függ.

A Szivattyúk vízszintes ismétlést, Kiterjesztést és Visszaállítást támogatnak, minden másolt példánynál vízmélység- és terepellenőrzéssel. A függőleges ismétlés tiltva marad. A bányászok eredeti lelőhelyükön Smart fejlesztéssel fejleszthetők. Más különleges építmények korlátozottak lehetnek, ha elhelyezésük illesztési ponttól, világállapottól vagy a hagyományos gyárépületekkel ellentétben nem biztonságosan klónozható alapjátékbeli viselkedéstől függ.

## Biztonságos a Smart fejlesztés?

A Smart fejlesztés csoportos fejlesztésre készült, de a nagy szalaghálózatok összetettek.

A jelenlegi verziók a korai Smart fejlesztés kiadásainál gondosabban építik újra az összekapcsolt szalag- és liftútvonalakat. Nagyon nagy fejlesztés előtt mégis ments, és adj egy pillanatot a játéknak a befejezés után.

A Triage panel egy korábbi verzió átmeneti eszköze volt sérült mentések javításához. Már nem érhető el. Az ezt tartalmazó régi Smart!-verziók inkompatibilisek a Satisfactory 1.2-vel.

Összeomlás vagy megállt szalag esetén add meg a használt fejlesztési módot, a hálózat hozzávetőleges méretét, a Smart!-verziót és hogy a probléma mentés/újratöltés után is fennáll-e.

## Mi a Smart bontás?

A Smart bontás csoportosítja a Smart! által együtt elhelyezett épületeket, hogy egyszerre bonthasd őket, mint egy elhelyezett tervrajzot.

A csoport kijelöléséhez és eltávolításához használd a játék tervrajzbontó módját.

## A Smart Camera a Smart! része?

A Smart Camera kiegészítő mod.

Kép-a-képben építési kamerát ad a pontos építéshez. A Smart Camera 2.0.0 vagy újabb önálló építőfegyver-nézeteket, több kameranézetet és élő elrendezésszerkesztést támogat. A két mod együttes használatakor Smart! 35.0.0 vagy újabb és Smart Camera 2.0.0 vagy újabb szükséges.

A Smart Camera alapértelmezett vezérlői:

- `[` váltja a kameramódot.
- Tartsd a `]` billentyűt, és görgess a nagyításhoz.
- Az `F8` megnyitja a közös HUD-/kameraelrendezés-szerkesztést; a Kész / Rögzítés menti a függő módosításokat.

Az Összes mentés kameramódosításai érintik a kamera meglévő mentett felülírásait; az Ez a mentés csak az aktuális világra hat. A HUD megjelenése mindig globális a helyi telepítéseden. Lásd a [Smart Camera](hu-Smart-Camera) oldalt.

## Mit tartalmazzon egy hibajelentés?

Adj elég részletet ahhoz, hogy más is újraalkothassa az elrendezést:

- Smart!-verzió.
- SML- és játékverzió.
- Egyjátékos mód, házigazda, kliens vagy dedikált szerver.
- A pontos építmény, amelyet kiválasztottál.
- Az érintett funkció: Ismétlés, Automatikus csatlakozás, Kiterjesztés, Smart fejlesztés, Visszaállítás vagy Smart Camera.
- Rácsméret és térköz, ha releváns.
- Képernyőképek vagy rövid videó.
- Összeomlási jelentés vagy napló, ha van.
- Telepítve van-e Infinite Nudge, Infinite Zoop vagy más építőfegyver-mod.

Kiterjesztés- vagy Automatikus csatlakozás-hibánál mellékelj képernyőképet a forráselrendezésről az elhelyezés előtt.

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
