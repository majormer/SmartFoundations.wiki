[English](Controller-and-Steam-Deck) · [Deutsch](de-Controller-and-Steam-Deck) · [Español](es-Controller-and-Steam-Deck) · [Français](fr-Controller-and-Steam-Deck) · [Italiano](it-Controller-and-Steam-Deck) · [日本語](ja-Controller-and-Steam-Deck) · [한국어](ko-Controller-and-Steam-Deck) · [Polski](pl-Controller-and-Steam-Deck) · [Português (Brasil)](pt-BR-Controller-and-Steam-Deck) · [Русский](ru-Controller-and-Steam-Deck) · [Türkçe](tr-Controller-and-Steam-Deck) · [简体中文](zh-Hans-Controller-and-Steam-Deck) · [繁體中文](zh-Hant-Controller-and-Steam-Deck) · [Български](bg-Controller-and-Steam-Deck) · [Magyar](hu-Controller-and-Steam-Deck) · [Norsk](no-Controller-and-Steam-Deck) · [Українська](uk-Controller-and-Steam-Deck) · [Tiếng Việt](vi-Controller-and-Steam-Deck) · [العربية](ar-Controller-and-Steam-Deck) · [فارسی](fa-Controller-and-Steam-Deck) · [ไทย](th-Controller-and-Steam-Deck)

# Håndkontrollere og Steam Deck (eksperimentelt)

> ⚠️ **Eksperimentelt / bidrag fra fellesskapet.** Smart! ble laget for tastatur og mus og har ingen
> offisielle *tastebindinger* for håndkontroller — du tilordner tastene med **Steam Input** (Steams redigering av
> kontrolloppsett per spill). Fra **34.2.0** leveres én innstilling spesielt for håndkontrollere:
> **Trykk for å veksle transformasjonsmoduser** (se nedenfor), som lar en radialmeny i Steam Input styre
> Smart!-modusene direkte. Tilbakemeldinger og bedre oppsett er svært velkomne i
> #help-kanalen på [Discord](https://discord.gg/SgXY4CwXYw).

## Hvorfor dette fungerer uten konflikter

Byggemodus i Satisfactory bruker bare **frontknapper, avtrekkere, styrekors og styrespaker**. Den
lar Steam Decks mest nyttige flater være **helt ledige**: begge **styreflatene**, alle fire
**bakknappene** (L4/L5/R4/R5) og **gyroen**. Legg alle Smart!-bindinger på disse ubrukte flatene,
og la standardknappene være urørt, så gir Smart! **ingen konflikt** med vanlig bygging og bevegelse.

> Hvis vanlige kontrollerhandlinger «slutter å virke» etter oppsettet, skyldes det nesten alltid
> at en *standardknapp* ble omtilordnet i Steam Input — ikke moden. Behold ABXY / avtrekkere / styrekors
> på standardene, og legg bare Smart!-bindinger på styreflater, bakknapper og gyro.

## Den viktigste bindingen: Smart-panelet

Det mest nyttige du kan gjøre er å binde **én knapp til Smart-panelet** (standardtast `K`).
Panelet er et komplett skjermskjema som navigeres med styrespak + `A`, og det gir tilgang til **alle** Smart!-
funksjoner — alle skaleringsakser, avstand, trinn, forskyvning, rotasjon, oppskrift, gjenoppretting og brytere —
**uten å holde inne taster**. Gjør du ikke noe annet, gjør dette alene Smart! brukbar med håndkontroller.

## Oppgavenavigasjon i Smart! 35

Samme `K`-binding åpner nå fellesvinduet for Skalering / Gang / Oppgradering / Gjenopprett. Tilgjengelige oppgaver avhenger av valgt bygning. Behold en pekerkontroll for oppgavefaner, tallkontroller og små hjelpeknapper. Bind `F8` hvis du vil bruke HUD-/Camera-oppsettsredigering. Dette erstatter ikke eksisterende Steam Input-oppsett; bruk av håndkontroller er fortsatt eksperimentell.

## Anbefalt Steam Deck-oppsett

| Flate | Smart!-binding |
|---|---|
| **R5** (bakknapp) | **Smart-panel** — tastatur `K` (tilgang til alle funksjoner) |
| **L4** (hold) | X-aksemodifikator — hold tastatur `X` |
| **L5** (hold) | Y-aksemodifikator — hold tastatur `Z` |
| **L4 + L5** (hold begge) | Z-akse — `X`+`Z` sammen |
| **R4** (hold) | Massedemontering — hold `Left Ctrl` |
| **Høyre styreflate — sveip** | Musehjulemulering → justerer holdt akse / aktiv modus (og vanlig rotasjon når ingen modus er aktiv) |
| **Venstre styreflate — radialmeny** | Talltastatur: `Num 8`/`Num 5` (X ±), `Num 6`/`Num 4` (Y ±), `Num 9`/`Num 3` (Z ±), `Num 0` (veksle akse), `Num 1` (vis/skjul piler) |
| **Høyre styreflate — klikk** | «Smart-moduser»-radialmeny: `;` `I` `Y` `,` `U` — slå på **Trykk for å veksle transformasjonsmoduser**, så blir valgt modus aktiv (se nedenfor) |
| **Gyro** *(valgfritt)* | Musesikting for presis retning på byggepistolen |

Med bare bakknappene og to styreflater får du all trinnvis skalering (venstre radialmeny), kontinuerlig
skalering (bakknapp + høyre hjul), akseveksling, pilbryter, massedemontering og — via panelet
på R5 — alt annet. Vanlige bevegelses-/byggekontroller blir på standardknappene.

## Trinnvis oppsett (Steam Input)

1. I Steam velger du Satisfactory → **⚙ (Kontrollerinnstillinger)** → **Rediger oppsett**.
2. Start fra den innebygde **Spillkontroller**-malen for å beholde vanlige byggekontroller.
3. Slå på **Bakknapper** for byggingens handlingssett.
4. Tilordne bakknappene: **R5** → `K`; **L4** → `X` (hold); **L5** → `Z` (hold); **R4** → `Left Ctrl`
   (hold). (L4 + L5 sammen sender naturlig `X`+`Z` = Z-aksen.)
5. **Venstre styreflate** → legg til **Radialmeny**, 8 punkter, bundet til `Num 8`, `Num 5`, `Num 6`, `Num 4`,
   `Num 9`, `Num 3`, `Num 0`, `Num 1`. Kall dem X+, X−, Y+, Y−, Z+, Z−, Veksle akse, Piler.
6. **Høyre styreflate** → sett **berøring** til **Musehjul** (styrer direkte skalering og
   verdiendringer). Sett eventuelt **klikk** til en ekstra radialmeny for moduser (se nedenfor).
7. *(Valgfritt)* sett **Gyro** til «Som mus», aktivert med en knapp eller styreflateberøring for finsikting.
8. **Lagre**, og gjerne **Eksporter/Publiser** som et fellesskapsoppsett andre kan hente.

## Transformasjonsmoduser med håndkontroller: trykk for å veksle

Smart! sine transformasjons**moduser** — Avstand (`;`), Trinn (`I`), Forskyvning (`Y`), Rotasjon (`,`),
Oppskrift (`U` på en fabrikk) — er normalt **hold-for-aktivering**: du holder tasten mens du ruller.
Et radialvalg i Steam Input er et kort *trykk*, så radialmenyen kan ikke holde tasten for deg. Derfor
finnes **Trykk for å veksle transformasjonsmoduser** *(Moder → Smart! →
Byggeoppførsel, av som standard; lagt til i 34.2.0 —
[sak #482](https://github.com/majormer/SmartFoundations/issues/482))*.

Når innstillingen er **på**:

- **Trykk modustasten én gang** → modusen slås **på** og forblir på. Rull på høyre styreflate
  (musehjul) for å justere; `Num 0` i tallradialmenyen veksler fortsatt modusens akse/mål.
- **Trykk samme tast igjen** → modusen slås **av** og hologrammet frigjøres.
- **Trykk en annen modustast** → den **bytter** modus direkte — akkurat det en «Smart-moduser»-
  radialmeny trenger. Én meny med `;` `I` `Y` `,` `U` gir deg alle modusene, trykk for trykk.
- HUD viser aktiv modus som ved holdt tast, så du alltid ser hva
  rulling endrer.

Dette frigjør alltid en låst modus (så du ikke blir sittende fast): å legge bort byggepistolen,
forlate byggemodus, bytte til en **annen bygning** eller åpne et Smart!-panel.
Å plassere en bygning og fortsette med *samme* bygning beholder modusen — som om du holdt
tasten gjennom plasseringen.

Noen grenser å kjenne til:

- `U` låses bare på **fabrikker** (Oppskrift-modus). På splittere/samlere, kryss, støtter og
  strømstolper åpner `U` Auto-tilkoblingsinnstillingene og må fortsatt holdes — bind den til
  en bakknapp du kan holde hvis du bruker det mye (eller bruk Smart-panelet, som dekker alt).
- Med innstillingen **av** oppfører alt seg som før — hold, pluss
  raskt nytt trykk på holdt tast for å veksle mål. (Med trykk-for-veksling avsluttes modusen
  i stedet; bruk `Num 0` i venstre radialmeny til å veksle mål.)
- **Hvis noe kjennes feil, slå bare av innstillingen** — den er helt avgrenset, og
  klassisk hold-oppførsel kommer tilbake med en gang. Fortell oss så i #help hva som skjedde.

**Smart-panelet** (R5 → `K`) er fortsatt alternativet uten oppsett: alle moduser og verdier i ett
skjema, uten hold eller låsing, uansett denne innstillingen.

## Variant for opprinnelig Steam Controller

Den opprinnelige Steam Controller har bare **to** bakknapper, én styrespak og to styreflater (den venstre
kan klikkes), så den bruker panelet mer:

- **Venstre bakknapp** → `X` (aksemodifikator)  •  **Høyre bakknapp** → `K` (Smart-panel)
- **Venstre styreflate (radialmeny ved klikk)** → tallradialmenyen som ovenfor
- **Høyre styreflate** → musehjul (direkte justering) — den er allerede «museflaten»
- Bruk et **Modusskifte** (hold venstre bakknapp) for å åpne en annen radialmeny for modustaster + `Left Ctrl`
  demontering

## Kjente særegenheter

- **Inndatahint kan flimre** mellom håndkontroller- og tastatur-/museikoner: Smart!-bindinger er
  tastaturtaster sendt av Steam Input, så Satisfactory ser «blandet» inndata. Bare kosmetisk.
- **Styreflaterulling kan føles hakkete** (opp/ned skifter) avhengig av Musehjul-innstillingene —
  prøv lavere følsomhet eller en rullehjul-*region* på flaten i stedet for
  sveip. Et alternativ med retningssveip vurderes.
- Fant du noe annet? Si fra i #help — siden utvikles med rapportene dine.

## Bidragsytere

Fellesskapet gikk foran — stor takk til **BartekS**, hvis `Smart! combos`-Steam-oppsett og
eksperimentering formet tilordningen ovenfor, og **The teacher** for å drive frem store fabrikker på
Deck. Lager du et bedre oppsett, del det gjerne i #help.

---

_Sist oppdatert: 2026-10-20 · Smart! v35.0.0 / Smart Camera v2.0.0 (utkast til utgivelse)_

---

<!-- localized-navigation -->

**Smart!**

[Hjem](no-Home) · [Hurtigstart](no-Quick-Start) · [Videoer og veiledninger](no-Videos-and-Tutorials) · [Kontroller](no-Controls) · [Håndkontrollere og Steam Deck](no-Controller-and-Steam-Deck) · [Smart-panelet og HUD](no-Smart-Panel-and-HUD) · [Vanlige spørsmål](no-FAQ) · [Funksjonsgalleri](no-Feature-Gallery) · [Byggegalleri](no-Buildable-Gallery)

**Funksjoner**

[Smart-hjelp](no-Smart-Assistance) · [Rutenettskalering](no-Grid-Scaling) · [Transformasjoner](no-Transforms) · [Auto-tilkobling](no-Auto-Connect) · [Auto-tilkobling med transportbåndheiser](no-Lift-Assisted-Auto-Connect) · [Rutenett med transportbåndheiser](no-Conveyor-Lift-Grids) · [Vannsamlere](no-Water-Extractors) · [Byggeplaner](no-Blueprints) · [Utvidelse](no-Extend) · [Smart Gang](no-Smart-Walking) · [Smart Gjenopprett](no-Smart-Restore) · [Smart-oppgradering](no-Smart-Upgrade) · [Smart-demontering](no-Smart-Dismantle) · [Smart Camera](no-Smart-Camera) · [Kameraintegrasjon for modutviklere](no-Smart-Camera-Integration)

**Oppslagsverk**

[Ordliste](no-Glossary) · [Støttede bygninger](no-Supported-Buildings) · [Innstillingsreferanse](no-Settings-Reference) · [Kompatibilitet og flerspiller](no-Compatibility-and-Multiplayer) · [Vanlige spørsmål](no-FAQ) · [Historie og bidragsytere](no-History-and-Credits) · [Støtt utviklingen](no-Support-Development) · [Feilsøking](no-Troubleshooting) · [Sjekkliste for skjermbilder](no-Screenshot-Checklist)
