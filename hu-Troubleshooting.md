[English](Troubleshooting) · [Deutsch](de-Troubleshooting) · [Español](es-Troubleshooting) · [Français](fr-Troubleshooting) · [Italiano](it-Troubleshooting) · [日本語](ja-Troubleshooting) · [한국어](ko-Troubleshooting) · [Polski](pl-Troubleshooting) · [Português (Brasil)](pt-BR-Troubleshooting) · [Русский](ru-Troubleshooting) · [Türkçe](tr-Troubleshooting) · [简体中文](zh-Hans-Troubleshooting) · [繁體中文](zh-Hant-Troubleshooting) · [Български](bg-Troubleshooting) · [Magyar](hu-Troubleshooting) · [Norsk](no-Troubleshooting) · [Українська](uk-Troubleshooting) · [Tiếng Việt](vi-Troubleshooting) · [العربية](ar-Troubleshooting) · [فارسی](fa-Troubleshooting) · [ไทย](th-Troubleshooting)

# Hibaelhárítás

A Discord és a kiadástörténet általánosabb gyakori kérdéseihez lásd a [GYIK](hu-FAQ) oldalt.

## A Smart! vezérlői nem csinálnak semmit

Ellenőrizd:

- Kezedben van az építőfegyver.
- Van aktív építményhologramod.
- A Smart! vezérlői hozzá vannak rendelve a Beállítások > Billentyűkiosztás > „Smart! mod irányítása” alatt.
- Nem keresőmezőbe vagy más felületbe írsz.
- A Smart! mod engedélyezett.

Alapértelmezett panelbillentyű: `K`.

## Az egérgörgő ismétlés helyett forgat

Ez várható, ha nincs aktív Smart mód. A Smart! az alapjáték forgatására hagyja a görgőt, hacsak nem tartasz Smart módosítót vagy módbillentyűt.

Egérgörgős ismétléshez:

- Tartsd az `X` billentyűt az X-hez.
- Tartsd a `Z` billentyűt az Y-hoz.
- Tartsd az `X + Z` billentyűket a Z-hez.

Transzformációk állításához egérgörgővel:

- Tartsd a `;` billentyűt a Térközhöz.
- Tartsd az `I` billentyűt a Lépcsőkhöz.
- Tartsd az `Y` billentyűt az Eltoláshoz.
- Tartsd a `,` billentyűt a Forgatáshoz.

## Az Automatikus csatlakozás kihagyott valamit

Az Automatikus csatlakozás kihagyja azokat a kapcsolatokat, amelyeket nem tud biztonságosan létrehozni.

Ilyenkor a Smart! HUD célzás közben rövid összegzést mutat — például *„2 szalagkapcsolat kihagyva: túl meredek”* —, így látod, mi nem kapcsolódott és miért. Egyes Automatikus csatlakozás-útvonalak elhagyják az érvénytelen kapcsolatot; teljesen ellenőrzött útvonalat igénylő munkafolyamatok az egész elhelyezést blokkolhatják. Olvasd el az aktuális előnézeti üzenetet és költséget.

Szalag és cső bárhol kapcsolódhat, ahol maga a játék kézzel engedné az elhelyezését, ezért a „túl meredek” vagy „érvénytelen alak” már csak valóban vezethetetlen szalagot vagy csövet jelent, nem pusztán kényelmetlen csatlakozószöget. Kihagyott kapcsolatnál általában ugyanaz a kézi szalag vagy cső sem épülne meg.

Gyakori okok:

- Az Automatikus csatlakozás ki van kapcsolva.
- A szintbeállítás nem megfelelő.
- A csatlakozó **túl messze** van.
- A szalag **túl meredek** az építéshez (maga a játék is elutasítaná).
- A szalag alakja **érvénytelen** (a vezetett ív nem építhető meg).
- A csatlakozó iránya inkompatibilis.
- Egy elosztóépületek közötti **sáv** nem fejezhető be.
- A villanypóznán nincs szabad csatlakozóhely.

Ha túl meredek vagy távoli kapcsolat marad ki, a rács kissé távolabb mozgatása az épülettől vagy a szintek magasságkülönbségének csökkentése általában hatótávba hozza. Próbálj kisebb tesztelrendezést, hogy kiderüljön, melyik rész okozza a gondot.

## A Kiterjesztés nem indul

Ellenőrizd:

- A Kiterjesztés engedélyezett.
- Meglévő forrásépületre célzol.
- Megfelelő építményt tartasz a kezedben.
- Van hely abban az irányban, amerre a Smart! kiterjesztene.
- Nem kapcsoltad ki a Smart Automatikus csatlakozást és Kiterjesztést erre a játékmenetre dupla `Num 0`-val.

## A Smart fejlesztés elakadtnak vagy kockázatosnak tűnik

Nagy szalag- és liftfejlesztés befejezése után várj egy kicsit. A szalaghálózatoknak idő kellhet a rendeződéshez.

Ha nagyon nagy fejlesztés után a diagnosztika továbbra is hibásnak tűnik, ments és tölts újra, mielőtt további javítással próbálkozol.

## A Séta nem érhető el kiválasztott csőnél vagy szalagnál

Zárd be a panelt, válaszd a megfelelő **egymásra rakható tartót**, célozz meglévő szabad végpontra, majd nyisd újra a **K → Séta** lapot. Ellenőrizd a Folytatás összegzését. Előtte ne helyezz új kezdőtartót. Fali/padlós csatlakozások és kétértelmű vagy foglalt végpontok nem indíthatnak folytatott köteget. Lásd a [Smart Séta](hu-Smart-Walking) oldalt.

## A Camera engedélyezése vagy elrendezése változatlannak látszik

Az alapjáték menüi elrejtik a kameraképeket. Engedélyezve módosítása után folytasd a játékot. Camera 2.0-ban a kifejezett **Összes mentés** szerkesztés az aktuális világ mentett felülírásait is érinti; helyi kivételhez válaszd az **Ez a mentés** lehetőséget. A menübeállítások azonnal mentődnek, a húzott elrendezés-/HUD-módosításokhoz **Kész / Rögzítés** kell. A közös Mégse eldobja a függő elrendezésszerkesztéseket. E beállításokhoz nem kell világ-újratöltés.

## Hibák jelentése

Hibajelentéskor add meg:

- Mit próbáltál építeni.
- Az építmény nevét.
- A rácsméretet.
- Melyik Smart funkció volt aktív.
- Részt vett-e Automatikus csatlakozás vagy Kiterjesztés.
- Egyjátékos vagy többjátékos mód.
- Többjátékos módban házigazda vagy kliens.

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
