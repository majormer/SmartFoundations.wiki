[English](Smart-Restore) · [Deutsch](de-Smart-Restore) · [Español](es-Smart-Restore) · [Français](fr-Smart-Restore) · [Italiano](it-Smart-Restore) · [日本語](ja-Smart-Restore) · [한국어](ko-Smart-Restore) · [Polski](pl-Smart-Restore) · [Português (Brasil)](pt-BR-Smart-Restore) · [Русский](ru-Smart-Restore) · [Türkçe](tr-Smart-Restore) · [简体中文](zh-Hans-Smart-Restore) · [繁體中文](zh-Hant-Smart-Restore) · [Български](bg-Smart-Restore) · [Magyar](hu-Smart-Restore) · [Norsk](no-Smart-Restore) · [Українська](uk-Smart-Restore) · [Tiếng Việt](vi-Smart-Restore) · [العربية](ar-Smart-Restore) · [فارسی](fa-Smart-Restore) · [ไทย](th-Smart-Restore)

> De felles skjermbildene viser det engelske grensesnittet.

# Smart Gjenopprett

Smart Gjenopprett lagrer Smart!-arbeidet ditt, slik at du kan bruke det senere, dele det eller plassere en hel fabrikkmodul på samme måte hver gang. Åpne **K → Gjenopprett** i det felles [Smart-panelet](no-Smart-Panel-and-HUD). De to underfanene er **Rutenettforvalg** og **Moduler**.

Det er svaret på «Jeg brukte evigheter på å stille inn dette oppsettet — hvordan får jeg det tilbake?»

![Gjenopprett-oppgaven med underfanene Rutenettforvalg og Moduler](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/restore.png)

## Rutenettforvalg

Et Rutenettforvalg lagrer alt du har stilt inn i Smart-panelet som et navngitt forvalg du kan laste tilbake med ett klikk:

- Rutenettstørrelse (X, Y, Z).
- Avstand, Trinn, Forskyvning og Rotasjon.
- Bygningen og dens valgte produksjonsoppskrift.
- Innstillinger for Auto-tilkobling.

Bruk Rutenettforvalg-fanen til å:

- **Lagre fra panel** — gi gjeldende paneloppsett et navn og lagre det som forvalg.
- **Last til panel** — last et lagret forvalg tilbake til panelet for finjustering før bygging, eller bruk det som det er.
- **Eksporter kode / Importer kode** — del et forvalg som kode, eller last inn et forvalg noen har delt med deg.

Hvert forvalg viser et lettfattelig sammendrag av innholdet (bygning, rutenett, transformasjoner, oppskrift), slik at du lett kan skille dem fra hverandre.

## Moduler

En Modul fanger en hel **Utvidelse-manifold** — en tilkoblet enhet av bygninger med bånd, rør, heiser, fordelere og strøm — som du kan plassere gjentatte ganger.

- Etter at du forhåndsviser eller bygger en Smart [Utvidelse](no-Extend), havner den i **Utvidelsesutklippstavlen** øverst i fanen. **Lagre som modul** gjør det fangede oppsettet om til en navngitt, gjenbrukbar Modul.
- **Last modul** for en lagret Modul for å gjenoppbygge det oppsettet: byggepistolen kan åpne sin kildebygning automatisk og vise en live-forhåndsvisning du kan **stemple** (skyte for å plassere, gjentatte ganger) og **skrolle for å skalere** på farten.
- Fordi en gjenopprettet Modul ikke er låst til én side på samme måte som en ny Skalert Utvidelse, kan du **skalere løpet i begge retninger** langs aksen før plassering – skroll én vei for å vokse den ene veien, den andre veien for å vokse den andre.
- **Eksporter kode / Importer kode** deler Moduler på samme måte som forhåndsinnstillinger.

Hver Modul viser et sammendrag av delene (antall bånd, rør, fordelere og så videre), slik at du vet hva den gjenskaper.

![Moduler-fanen viser et innfanget Konstruktør-oppsett og den tilhørende lagrede oppføringen ved siden av kildebygningene.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/saved-modules-constructor.png)

Moduler-fanen viser et innfanget Konstruktør-oppsett og den tilhørende lagrede oppføringen ved siden av kildebygningene.

## Lag og lagrede Moduler

Bruk **Rutenett Z** til å gjenta den lagrede modulen i flere etasjer, og **Z-avstand** til å justere etasjeintervallet. Hvert lag gjenskaper sine fangede fabrikker og infrastruktur til normal materialkostnad.

Lagring etter en skalert Utvidelse fanger **én hel modul**, slik at den kan gjentas på nytt i Gjenopprett. Hvis en eldre modul har ekstra stolper/kabler eller ikke kan identifisere kabelendene, fang den på nytt fra et fungerende oppsett. Eksisterende lagrede oppsett skrives ikke om automatisk.

Rørgulvhull beholder sine fangede topp- og bunnfester i riktig etasje. Strømkabler bevarer hver uttaksside og dens ledige plasser. En kabel utenfor spillets normale rekkevidde gjør Gjenopprett-forhåndsvisningen ugyldig; reduser avstanden eller juster oppsettet før bygging. Et endret kildeoppsett eller materialkostnad kan også kreve at du velger kilden på nytt.

Vannsamler-Moduler forblir horisontale og kontrollerer vanndybde og terreng for hvert barn. Tilhørende rutestøtter beholder sin fangede plassering. Gjenopprett tillater ikke vilkårlig kloning av fabrikkbygninger fra andre moder.

**Last til panel** laster redigerbare plasseringsverdier; den bygger ikke et lagret rutenett. **Last modul** klargjør et fanget oppsett for plassering. Les valgt oppførings sammendrag og materialkostnad før du bygger.

## Panel- og verdenskontroller

Bruk **K → Gjenopprett** til å lagre, velge, laste, importere eller eksportere oppsett. Etter lasting bruker du Skaleringspanelet eller hjul-/talltastaturkontroller for å justere plasseringen; HUD viser det resulterende rutenettet og aktiv justering. Avfyr byggepistolen for å bygge til vist kostnad.

For å veksle mellom nylig brukte gjenopprettinger uten å åpne panelet igjen, hold `U` og trykk `Num 9` for neste nylige forvalg eller `Num 3` for å gå tilbake. Se [Kontroller](no-Controls).

## Deling bevarer fremdriften

Delte forvalg og Moduler kontrolleres mot det du har låst opp, før de kan importeres eller brukes. Hvis de trenger en bygning, oppskrift, bånd- eller rørnivå, heis, splitter, samler, strømdel eller annen del du ennå ikke har låst opp, avviser Smart! dem i stedet for å la deg bygge noe du ikke kunne plassert manuelt.

Dette holder delte oppsett ærlige: import hopper aldri over fremdrift.

## Transportbåndinnhold og fullføring

Lagrede Moduler beskriver konstruksjon og innstillinger; de dupliserer ikke levende transportbåndlast. Gå gjennom hele materialtilbudet før plassering. Hvis en operasjon rapporterer ufullstendig utførelse, inspiser hva som ble plassert før du prøver igjen; avbrytelse lover ikke å angre konstruksjon som allerede er utført.

## Se også

- [Utvidelse](no-Extend) — funksjonen som leverer manifoldene Moduler-fanen fanger.
- [Smart-panelet og HUD](no-Smart-Panel-and-HUD) — der Gjenopprett-fanen finnes.
- [Rutenettskalering](no-Grid-Scaling) og [Transformasjoner](no-Transforms) — det et Rutenettforvalg lagrer.

---

_Sist oppdatert: 2026-11-02 · Smart! v35.1.0 / Smart Camera v2.0.0_

---

<!-- localized-navigation -->

**Smart!**

[Hjem](no-Home) · [Hurtigstart](no-Quick-Start) · [Videoer og veiledninger](no-Videos-and-Tutorials) · [Kontroller](no-Controls) · [Håndkontrollere og Steam Deck](no-Controller-and-Steam-Deck) · [Smart-panelet og HUD](no-Smart-Panel-and-HUD) · [Vanlige spørsmål](no-FAQ) · [Funksjonsgalleri](no-Feature-Gallery) · [Byggegalleri](no-Buildable-Gallery)

**Funksjoner**

[Smart-hjelp](no-Smart-Assistance) · [Rutenettskalering](no-Grid-Scaling) · [Transformasjoner](no-Transforms) · [Auto-tilkobling](no-Auto-Connect) · [Auto-tilkobling med transportbåndheiser](no-Lift-Assisted-Auto-Connect) · [Rutenett med transportbåndheiser](no-Conveyor-Lift-Grids) · [Vannsamlere](no-Water-Extractors) · [Byggeplaner](no-Blueprints) · [Utvidelse](no-Extend) · [Smart Gang](no-Smart-Walking) · [Smart Gjenopprett](no-Smart-Restore) · [Smart-oppgradering](no-Smart-Upgrade) · [Smart-demontering](no-Smart-Dismantle) · [Smart Camera](no-Smart-Camera) · [Kameraintegrasjon for modutviklere](no-Smart-Camera-Integration)

**Oppslagsverk**

[Ordliste](no-Glossary) · [Støttede bygninger](no-Supported-Buildings) · [Innstillingsreferanse](no-Settings-Reference) · [Kompatibilitet og flerspiller](no-Compatibility-and-Multiplayer) · [Vanlige spørsmål](no-FAQ) · [Historie og bidragsytere](no-History-and-Credits) · [Støtt utviklingen](no-Support-Development) · [Feilsøking](no-Troubleshooting) · [Sjekkliste for skjermbilder](no-Screenshot-Checklist)
