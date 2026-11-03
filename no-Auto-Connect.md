[English](Auto-Connect) · [Deutsch](de-Auto-Connect) · [Español](es-Auto-Connect) · [Français](fr-Auto-Connect) · [Italiano](it-Auto-Connect) · [日本語](ja-Auto-Connect) · [한국어](ko-Auto-Connect) · [Polski](pl-Auto-Connect) · [Português (Brasil)](pt-BR-Auto-Connect) · [Русский](ru-Auto-Connect) · [Türkçe](tr-Auto-Connect) · [简体中文](zh-Hans-Auto-Connect) · [繁體中文](zh-Hant-Auto-Connect) · [Български](bg-Auto-Connect) · [Magyar](hu-Auto-Connect) · [Norsk](no-Auto-Connect) · [Українська](uk-Auto-Connect) · [Tiếng Việt](vi-Auto-Connect) · [العربية](ar-Auto-Connect) · [فارسی](fa-Auto-Connect) · [ไทย](th-Auto-Connect)

> De felles skjermbildene viser det engelske grensesnittet.

# Auto-tilkobling

Auto-tilkobling prøver å lage bånd, rør, hyperrør og strømledninger for en Smart!-forhåndsvisning når forbindelsen er åpenbar.

Den er bevisst forsiktig. Hvis Smart! ikke er sikker på at forbindelsen er gyldig, hopper den over den i stedet for å bygge et rotete eller ødelagt oppsett.

## Hvor du endrer forbindelser

Åpne **K → Skalering**, og bruk den aktuelle **Auto-tilkobling**-delen for valgt byggeobjekt. På støttede logistikkobjekter åpner `U` tilkoblingsinnstillingene. Globale standardvalg ligger under **Innstillinger → Modinnstillinger → Smart!**; valgene for gjeldende forhåndsvisning er i panelet. Tilkoblingsvalg oppdateres direkte, uavhengig av **Bruk plassering umiddelbart**.

Bruk panelet, hjulet eller talltastaturet til å forme rutenettet; kontroller de genererte forbindelsene og retningspilene i verden før du bygger. HUD viser plasseringsverdier i stedet for å være enda et skjema for tilkoblingsinnstillinger. Se [Kontroller](no-Controls) for standardtaster og spillerrelativ oppførsel.

## Auto-tilkobling av bånd

Bruk Auto-tilkobling av bånd når du skalerer:

- Splittere.
- Samlere.
- Transportbåndstøtter.
- Maskinrekker med nærliggende innganger eller utganger.

Smart! kan forhåndsvise bånd mellom kompatible fordelere og fra fordelere til nærliggende maskiner.

Se den trinnvise veiledningen [Auto-tilkobling med transportbåndheiser](no-Lift-Assisted-Auto-Connect).

### Fordelerforgreninger

En splitter- eller samlerforgrening må vende mot maskintilkoblingen den tjener. Smart! tillater én forgrening per fabrikk og sender ikke to forgreninger mot samme side av en maskinrekke. Motstilte maskinrekker kan bruke motstilte forgreninger. Disse reglene gjelder også for Smart- og Prioritetsvarianter. Roter eller flytt fordeleren hvis ønsket port vender bort; en ubrukt port som vender bort er normalt og gir ikke i seg selv en advarsel.

### Maskintilkoblinger med transportbåndheiser

Velg **Kun bånd** (standard), **Transportbåndheis ved fordeler** eller **Transportbåndheis ved bygning** i panelet eller de globale innstillingene for Auto-tilkobling av bånd. Heisalternativene håndterer høydeforskjellen mens det flate båndet holdes på nivå med maskintilkoblingen. Bruk forskyvning og Z-skalering til å plassere splittere eller samlere i ulike høyder og avstander langs en rekke Produsenter.

Smart bruker de eksisterende reglene for portvalg, bevarer flytretningen og tar betalt for nye heiser og bånd. Samsvarende direktekoblinger fra grunnspillet trenger ikke ekstra bånd og belaster deg heller ikke for ett. En heis omgår ikke opplåsinger, grunnspillets festeregler eller en ugyldig rute.

![Transportbåndheis ved bygning: turkise forhåndsvisninger av heiser og bånd kobler de hevede fordelerne til inngangene på de eksisterende Konstruktørene.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-building-side.png)

Transportbåndheis ved bygning: turkise forhåndsvisninger av heiser og bånd kobler de hevede fordelerne til inngangene på de eksisterende Konstruktørene.

## Auto-tilkobling av rør

Bruk Auto-tilkobling av rør når du skalerer:

- Rørkryss.
- Rørstøtter på bakken og veggen.
- Væskemaskiner.
- Væskebuffere.

Smart! kan forhåndsvise rørforbindelser der rørendene er kompatible.

**Skalerte rørstøtter bygger en rørstrekning.** Når du skalerer en rekke Rørledningstolper eller Rørledningstøtter for vegg, legger Smart! en sammenkoblet rørstrekning mellom kopiene — slik en skalert rekke Transportbåndstolper bygger en båndstrekning. Væsken flyter gjennom hele strekningen, og hver støttes eget festepunkt forblir ledig, slik at du fortsatt kan koble til et rør manuelt. Bakkestøttens høyde og vinkelen på toppstykket videreføres langs hele rekken, slik at en skrå strekning holder samme form.

Genererte rør arver maling fra et tilkoblet kilderør. En rørdel arver maling bare når de tilkoblede rørene samsvarer; flytter du forhåndsvisningen til en forbindelse uten malingskilde, gjenopprettes den opprinnelige malingen.

Tilkoblingsinnstillingene er direkte: endring av rørnivå, stil eller ruteføring oppdaterer forhåndsvisningen umiddelbart. **Bruk plassering umiddelbart** styrer rutenettgeometri, ikke disse valgene.

![Et rotert rutenett med Rørledningstøtte for vegg og en forhåndsvisning av forbindelsesrøret.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/pipe-wall-rotation.png)

Et rotert rutenett med Rørledningstøtte for vegg og en forhåndsvisning av forbindelsesrøret.

### Rørkryssforgreninger

Rørkryssforgreninger følger de samme reglene for retning og maskinside. T-kryss- og krysskryssporter beholder sine faktiske retninger ved rotasjon. Smart! hopper over en uegnet forgrening mens gyldige tilkoblinger beholdes. Rutekontroll for lengde og transportbåndhellning bruker de gjeldende native byggegrensene, i stedet for en universell grense på 25 m for rør eller 30 grader for bånd.

## Auto-tilkobling av hyperrør

Bruk Auto-tilkobling av hyperrør når du skalerer:

- Stabelbare hyperrørstøtter.
- Hyperrør-veggstøtter.

**Skalerte hyperrørstøtter bygger en hyperrørstrekning.** Når du skalerer en rekke Stabelbare hyperrørstøtter, legger Smart! en sammenkoblet hyperrørstrekning mellom kopiene — slik en skalert rekke Transportbåndstolper bygger bånd, eller Rørledningstolper bygger rør. Strekningen følger rekkens avstand og høyde og kan stige bratt, mens hver støttes eget festepunkt forblir ledig, slik at du fortsatt kan koble til et hyperrør manuelt.

Auto-tilkobling av hyperrør har **sin egen aktiveringsbryter og ruteføringsmodus**, uavhengig av rør — still dem fra Smart-panelet, Auto-tilkoblingsinnstillingene under bygging (hold `U`), eller modinnstillingene. Se [Innstillingsreferanse](no-Settings-Reference).

## Roterte veggstøttestrekninger

Underordnede rør- og hyperrørveggstøtter følger hele forelderens rotasjon. Panelets **Veggrotasjon** tilbyr grunnspillets **45°-trinn**, også for vertikale strekninger. Dette er adskilt fra rutenettets Rotasjon, som bøyer en serie kopier.

Med bygningsrelative kontroller følger Y den roterte veggstrekningen. Med spillerrelative kontroller følger vertikal inndata den mest vertikale støttede retningen: for en vertikal veggstrekning vokser **X+Z + hjul** vertikalt, mens **Z + hjul** vokser sidelengs. Panelet beholder X/Y/Z-kolonnene; bruk pilene for å se aksene. Veggkoblinger for transportbånd beholder grunnspillets retningsbegrensninger og bruker heiser til vertikal transport.

![Kopiene av Hyperrør-veggstøtte beholder den valgte vinkelen, med en forhåndsvisning av forbindelsesruten.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/hypertube-wall-rotation.png)

Kopiene av Hyperrør-veggstøtte beholder den valgte vinkelen, med en forhåndsvisning av forbindelsesruten.

## Auto-tilkobling av strøm

Bruk Auto-tilkobling av strøm når du skalerer:

- Strømstolper.
- Enkel- og dobbeltsidige vegguttak, Mk.1-Mk.3.
- Rekker med strømdrevne maskiner.

Smart! kan koble stolper til nærliggende stolper og, avhengig av innstillinger og kapasitet, koble maskiner til stolper. Automatisk modus lager en sammenhengende kjede gjennom horisontale og vertikale uttaksrutenett. Dobbeltsidige uttak teller ledige plasser på hver side separat og kan forsyne nærliggende, utilkoblede bygninger fra begge sider. Grunnspillets kabelrekkevidde og opplåsingsavhengige kontaktkapasitet gjelder fortsatt.

## Hvis en forbindelse mangler

Kontroller:

- Auto-tilkobling er aktivert i Smart-panelet.
- Bånd-, rør- eller strømnivået er tilgjengelig.
- Avstanden er rimelig.
- Koblingene vender i kompatible retninger.
- Strømstolpene har fortsatt ledige tilkoblingsplasser.

Noen oppsett trenger fortsatt en manuell forbindelse etterpå. Det er normalt.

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
