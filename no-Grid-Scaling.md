[English](Grid-Scaling) · [Deutsch](de-Grid-Scaling) · [Español](es-Grid-Scaling) · [Français](fr-Grid-Scaling) · [Italiano](it-Grid-Scaling) · [日本語](ja-Grid-Scaling) · [한국어](ko-Grid-Scaling) · [Polski](pl-Grid-Scaling) · [Português (Brasil)](pt-BR-Grid-Scaling) · [Русский](ru-Grid-Scaling) · [Türkçe](tr-Grid-Scaling) · [简体中文](zh-Hans-Grid-Scaling) · [繁體中文](zh-Hant-Grid-Scaling) · [Български](bg-Grid-Scaling) · [Magyar](hu-Grid-Scaling) · [Norsk](no-Grid-Scaling) · [Українська](uk-Grid-Scaling) · [Tiếng Việt](vi-Grid-Scaling) · [العربية](ar-Grid-Scaling) · [فارسی](fa-Grid-Scaling) · [ไทย](th-Grid-Scaling)

> De felles skjermbildene viser det engelske grensesnittet.

# Rutenettskalering

Rutenettskalering er hovedfunksjonen i Smart!. Den gjør én forhåndsvisning fra byggepistolen til mange byggeobjekter.

Bruk den til:

- Store fundamentflater.
- Maskinrekker.
- Lagervegger.
- Gjentatte vegger, ramper, barrierer og andre enkle byggeobjekter.

![Antall i rutenettet og tilhørende fundamentforhåndsvisning](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## Slik bruker du den

1. Velg et byggeobjekt.
2. Sikt der du vil plassere det første.
3. Øk X, Y eller Z til forhåndsvisningen samsvarer med ønsket oppsett.
4. Klikk én gang for å bygge hele rutenettet.

Smart! viser hele forhåndsvisningen før du bekrefter. Hvert kopierte byggeobjekt koster materialer.

## Panel-, hjul- og tastaturkontroller

- **Panel:** åpne **K → Skalering**, angi X/Y/Z-antall for **Rutenett**, og bruk retningsknappen for hver akse. Trykk **Bruk** hvis umiddelbare plasseringsendringer er av.
- **Musehjul:** hold `X` for X, `Z` for Y eller `X + Z` for Z, og rull.
- **Talltastatur:** bruk `8/5` for X, `6/4` for Y og `9/3` for Z.

HUD under spilling viser rutenettet og aktiv justering. Spillerrelativ endrer hvordan verdenskontrollene velger retning; panelet beholder rutenettets X/Y/Z. Se [Kontroller](no-Controls) og [Transformasjoner](no-Transforms).

## Forstå X, Y og Z

| Akse | Enkelt forklart |
|------|-------------------|
| X | Fremover/bakover fra det første byggeobjektet |
| Y | Venstre/høyre fra det første byggeobjektet |
| Z | Lag oppover/nedover |

Den nøyaktige retningen følger byggeobjektets rotasjon. Roterer du hologrammet, følger rutenettet med.

## Negative verdier

Bruk panelets +/−-retningsknapper for hver akse, eller de tilsvarende retningskontrollene, til å utvide rutenettet motsatt vei. Det er nyttig når startpunktet er på andre siden av oppsettet og du vil la rutenettet vokse mot deg.

For hele arbeidsflyten for heisplassering, se [Rutenett med transportbåndheiser](no-Conveyor-Lift-Grids).

## Valgte former og spesialakser

Transportbåndheis Mk.1–Mk.6 kan gjentas etter at du har valgt første ende, høyde og toppretning. Kopiene beholder heisens form og flyt; hver trenger et egnet feste fra grunnspillet. Grunnspillets søyler bruker godkjent helning for kopier og avstand. Rør- og hyperrørveggstøtter følger valgt foreldrerotasjon, også vertikalt. Pilene og spillerrelative kontroller bruker samme koordinatsystem; panelet beholder X/Y/Z-feltene.

Bjelker beholder valgt lengde og modus, stiger beholder grunnspillets segmentavstand, og Sprettplater beholder valgt utskytingsvinkel. Skiltrutenett tilbyr **Auto / Ingen** støtter; bruk vanlig finjustering for plassering. Grunnspillets monterings- og plasseringstillatelser gjelder fortsatt.

## Store rutenett

Smart! er laget for stor skala. Store forhåndsvisninger bruker lettere representasjoner der det støttes, og utvidelse av rutenettet legger til den nye delen — alt du allerede har plassert blir stående i stedet for at hele forhåndsvisningen tegnes på nytt. Hopper du direkte til et svært stort rutenett, fylles det gradvis over et øyeblikk eller to i stedet for å fryse mens alt vises samtidig. (Ekstremt store rutenett begrenses fortsatt av hvor mye spillmotoren kan holde samtidig; Smart! varsler når du nærmer deg grensen. Hvis en plassering er for stor til at spillet godtar den med ett klikk, avviser Smart! den nå med «Plasseringen er for stor» i stedet for å mislykkes uten beskjed — forhåndsvisningen blir stående, så reduser den et trinn eller to, plasser og fortsett rutenettet derfra.)

## Støttede byggeobjekter

Smart! fungerer best med vanlige byggeobjekter med kjent størrelse og normal plasseringsoppførsel. Noen spesielle Satisfactory-hologrammer er mer kompliserte og kan trenge egen Smart!-støtte.

Stolpebaserte byggeobjekter kan også skaleres — Transportbåndstolper, Rørledningstolper og Rørledningstøtter for vegg — og Smart! viderefører høyden deres (og rørstøttens toppvinkel) langs hele rekken. Når du skalerer en rekke støtter, kan Smart! også bygge båndet eller røret mellom dem; se [Auto-tilkobling](no-Auto-Connect).

Enkel- og dobbeltsidige Vegguttak Mk.1-Mk.3 støtter rutenettskalering med 1 m standardintervall. Strømforhåndsvisningene respekterer tilkoblingskapasiteten på hver side.

Hvis et byggeobjekt ikke skaleres riktig, prøv en mindre test først og oppgi byggeobjektets navn i en feilrapport.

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
