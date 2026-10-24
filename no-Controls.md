[English](Controls) · [Deutsch](de-Controls) · [Español](es-Controls) · [Français](fr-Controls) · [Italiano](it-Controls) · [日本語](ja-Controls) · [한국어](ko-Controls) · [Polski](pl-Controls) · [Português (Brasil)](pt-BR-Controls) · [Русский](ru-Controls) · [Türkçe](tr-Controls) · [简体中文](zh-Hans-Controls) · [繁體中文](zh-Hant-Controls) · [Български](bg-Controls) · [Magyar](hu-Controls) · [Norsk](no-Controls) · [Українська](uk-Controls) · [Tiếng Việt](vi-Controls) · [العربية](ar-Controls) · [فارسی](fa-Controls) · [ไทย](th-Controls)

> De felles skjermbildene viser det engelske grensesnittet.

# Kontroller

Smart!-kontrollene finnes under **Innstillinger > Tastebindinger > «Smart!-modkontroller»**, slik at du kan endre tastene. (Smart! Camera-tastene ligger i den tilstøtende delen **«Smart! Camera-kontroller»**.)

## Velg en kontrollmetode

| Funksjon | Smart-panel | Verdenskontroller og tilbakemelding |
|---|---|---|
| Rutenett og transformasjoner | **K → Skalering**: direkte antall, avstand, trinn, forskyvning og rotasjon | Modifikator + hjul eller talltastatur; HUD viser gjeldende mål og verdi |
| Auto-tilkobling | Aktuell tilkoblingsdel; `U` åpner tilkoblingsinnstillinger på støttede byggeobjekter | Genererte ruter og flytpiler vises i forhåndsvisningen; vanlig avfyring med byggepistolen bygger dem |
| Utvidelse | **K → Utvidelse → Velg kilde**; kildesammendrag, retning og plasseringskontroller | Å sikte på samsvarende kilde er fortsatt en snarvei; hjul uten modifikator veksler retning; skaleringskontroller gjentar modulen |
| Gang | **K → Gang**: segment-, rute- og tilkoblingskontroller | Styr med dokumenterte Gang-kontroller; HUD viser aktivt segment og rute |
| Oppgradering | **K → Oppgradering**: Radius/Nettverk, mål, skanning, nivåer og materialgjennomgang | Nettverkets **Velg mål** tar midlertidig imot ett klikk i verden; HUD er ikke et oppgraderingsskjema |
| Gjenopprett | **K → Gjenopprett**: Rutenettforvalg og Moduler | Etter lasting justerer du forhåndsvisningen med skaleringskontroller; `U` + `Num 9/3` veksler nylige gjenopprettinger |
| HUD-/Camera-oppsett | `F8` åpner oppsettsredigering | Dra/endre størrelse når opplåst; **Ferdig / Lås** lagrer; kameramodus/zoom har også egne taster |

Bare kontroller som gjelder valgt byggeobjekt tilbys. HUD gir direkte tilbakemelding, ikke et ekstra panel for innskriving. Standardtastene nedenfor kan endres; se hver funksjonsside for arbeidsflyt og begrensninger.

![Skaleringspanelet tilbyr direkte plasseringsverdier ved siden av forhåndsvisningen i verden.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

Panelet lar deg skrive inn verdier direkte; musehjul og tastatur justerer den samme plasseringen, mens HUD gir tilbakemelding.

## Standardtaster

| Tast | Hva den gjør |
|-----|--------------|
| `K` | Åpner eller lukker fellesvinduet for Skalering / Utvidelse / Gang / Oppgradering / Gjenopprett |
| `F8` | Redigerer HUD-oppsett; med Smart Camera installert redigeres HUD og kameraoppsett sammen |
| `Num Decimal` | Slår Smart-byggehjelp av/på for økten |
| `Num 8` | Øker aktiv verdi |
| `Num 5` | Reduserer aktiv verdi |
| `Num 6` | Øker Y-antall i rutenettet |
| `Num 4` | Reduserer Y-antall i rutenettet |
| `Num 9` | Øker Z-antall i rutenettet |
| `Num 3` | Reduserer Z-antall i rutenettet |
| `X` | Hold for å justere X med felleskontrollene eller musehjulet |
| `Z` | Hold for å justere Y med felleskontrollene eller musehjulet |
| `X + Z` | Hold begge for å justere Z med felleskontrollene eller musehjulet |
| `;` | Hold Avstand-modus |
| `I` | Hold Trinn-modus |
| `Y` | Hold Forskyvning-modus |
| `,` | Hold Rotasjon-modus |
| `Num 0` | Veksler den aktive modusens akse |
| `U` | Oppskriftsvalg på produksjonsbygninger; tilkoblingsinnstillinger eller skiltstøtter på aktuelle objekter |
| `Num 1` | Viser/skjuler retningspiler |
| `Mouse Wheel` | Justerer aktiv Smart-modus, eller vanlig rotasjon når ingen Smart-modus er aktiv |

## Deaktiver Smart midlertidig

Trykk **Num Decimal** for å slå Smart-byggehjelp av/på for gjeldende økt. Deaktivering avbryter den aktive Smart-forhåndsvisningen. Velg en oppskrift på nytt for normal plassering, også byggeplaner som er for store for Smart. Trykk samme tast for å aktivere hjelpen igjen.

De lagrede modinnstillingene forblir urørt. Valget overlever oppskriftsbytte og at du legger bort pistolen, og hver flerspiller styrer sin egen hjelp. Endre **Slå Smart av/på (økt)** i Innstillinger hvis tastaturet mangler talltastatur. Dette er adskilt fra dobbelttrykk på Num 0 nedenfor.

Se [Smart-hjelp](no-Smart-Assistance) for hele arbeidsflyten.

## Grunnleggende skalering

Når du bare skalerer et rutenett:

- `Num 8` / `Num 5` endrer X.
- `Num 6` / `Num 4` endrer Y.
- `Num 9` / `Num 3` endrer Z.

For skalering med musehjulet holder du `X`, `Z` eller begge.

## Modustaster

Noen taster holdes inne for midlertidig å endre hva øk-/reduser-kontrollene gjør.

| Hold | Modus | Bruk den til |
|------|------|------------|
| `;` | Avstand | Legge til eller fjerne mellomrom |
| `I` | Trinn | Heve hver rekke eller kolonne |
| `Y` | Forskyvning | Forskyve rekker eller lag |
| `,` | Rotasjon | Lage en horisontal bue |
| `U` | Oppskrift | Velge eller tømme en oppskrift |

Mens du holder en av disse modusene, bruker du `Num 8`, `Num 5` eller musehjulet til å justere verdien. Trykk `Num 0` — eller **trykk raskt på modustasten du holder på nytt** — for å bytte hvilken akse modusen redigerer, uten å strekke deg til talltastaturet.

## Forskyvning: Stablet og Flat

Forskyvning har fire mønstre i to familier:

- **Stablet** — en vertikal stabel som heller mens den stiger.
- **Flat** — en rekke som forskyves sidelengs langs strekningen.

`Num 0` veksler mellom Stablet og Flat, nytt trykk på Forskyvning-tasten (`Y`) skifter retning innen familien, og `Num 9` / `Num 3` hopper rett til Stablet eller Flat.

## Spillerrelative kontroller (valgfritt)

Slå på **Spillerrelative kontroller** i modinnstillingene (Byggeoppførsel), så følger byggingen retningen du ser i i stedet for faste kompassakser:

- **Musehjulet** utvider bygget mot retningen du ser.
- Talltastaturet blir et **kompass**: `Num 8` / `Num 5` bort fra og mot deg, `Num 6` / `Num 4` til høyre og venstre, `Num 9` / `Num 3` opp og ned.
- Mens du holder en transformasjonsmodus, navngir HUD det hjulet styrer — **Fremover**, **Sidelengs** eller **Vertikalt** — og et raskt nytt trykk på modustasten veksler mellom dem.

Dette er av som standard, så klassiske kontroller er uendret til du slår det på. Smart-panelet beholder alltid faste X/Y/Z.

## Roterte støtter og rutekontroller

For vertikale rør-/hyperrørveggstrekninger med Spillerrelativ på skalerer **X+Z + hjul** vertikalt og **Z + hjul** sidelengs. Panelet viser fortsatt bygningens X/Y/Z; pilene viser de roterte retningene. Søylekontroller fra grunnspillet følger tilsvarende det godkjente skråstilte koordinatsystemet.

Gang bruker segmentrelative kontroller for fremrykning, baner, nivåer, sving, stigning og forskyvning. Spillerrelativ omdefinerer ikke disse rutebetydningene. Start eller gjenoppta parallelle linjer ved å velge deres **tilsvarende stabelbare støtte**, ikke selve rør-/båndoppskriften. Se [Smart Gang](no-Smart-Walking).

Kamerastandarder: `[` veksler byggevinkler, `]` + hjul justerer avstand, og **F8** åpner/lukker oppsettsredigering. Hver handling kan få ny tast. Utenfor Redigeringsmodus fanger ikke overlegg plasseringsklikk. Kameraer med absolutte verdensposisjoner bruker siktekontrollene fra leverandørmoden fremfor byggevinkeltastene.

## Gjenta en nylig gjenoppretting

Hold `U` og trykk `Num 9` for å bla gjennom Smart Gjenopprett-forvalgene du har brukt denne økten (nyeste først), eller `Num 3` for å gå tilbake. Hvert aktiveres som ved **Bruk** i Smart-panelet — så gjentatt plassering blir sikt, klikk, `U` + `Num 9`, sikt, klikk.

## Dobbelttrykk på Num 0

Dobbelttrykk på `Num 0` uten modustast inne slår Smart Auto-tilkobling og Utvidelse av/på for økten. Det er nyttig når Smart! prøver å hjelpe, men du vil ha én vanlig plassering.

---

_Sist oppdatert: 2026-10-22 · Smart! v35.0.0 / Smart Camera v2.0.0 (utkast til utgivelse)_

---

<!-- localized-navigation -->

**Smart!**

[Hjem](no-Home) · [Hurtigstart](no-Quick-Start) · [Videoer og veiledninger](no-Videos-and-Tutorials) · [Kontroller](no-Controls) · [Håndkontrollere og Steam Deck](no-Controller-and-Steam-Deck) · [Smart-panelet og HUD](no-Smart-Panel-and-HUD) · [Vanlige spørsmål](no-FAQ) · [Funksjonsgalleri](no-Feature-Gallery) · [Byggegalleri](no-Buildable-Gallery)

**Funksjoner**

[Smart-hjelp](no-Smart-Assistance) · [Rutenettskalering](no-Grid-Scaling) · [Transformasjoner](no-Transforms) · [Auto-tilkobling](no-Auto-Connect) · [Auto-tilkobling med transportbåndheiser](no-Lift-Assisted-Auto-Connect) · [Rutenett med transportbåndheiser](no-Conveyor-Lift-Grids) · [Vannsamlere](no-Water-Extractors) · [Byggeplaner](no-Blueprints) · [Utvidelse](no-Extend) · [Smart Gang](no-Smart-Walking) · [Smart Gjenopprett](no-Smart-Restore) · [Smart-oppgradering](no-Smart-Upgrade) · [Smart-demontering](no-Smart-Dismantle) · [Smart Camera](no-Smart-Camera) · [Kameraintegrasjon for modutviklere](no-Smart-Camera-Integration)

**Oppslagsverk**

[Ordliste](no-Glossary) · [Støttede bygninger](no-Supported-Buildings) · [Innstillingsreferanse](no-Settings-Reference) · [Kompatibilitet og flerspiller](no-Compatibility-and-Multiplayer) · [Vanlige spørsmål](no-FAQ) · [Historie og bidragsytere](no-History-and-Credits) · [Støtt utviklingen](no-Support-Development) · [Feilsøking](no-Troubleshooting) · [Sjekkliste for skjermbilder](no-Screenshot-Checklist)
