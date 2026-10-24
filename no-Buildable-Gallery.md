[English](Buildable-Gallery) · [Deutsch](de-Buildable-Gallery) · [Español](es-Buildable-Gallery) · [Français](fr-Buildable-Gallery) · [Italiano](it-Buildable-Gallery) · [日本語](ja-Buildable-Gallery) · [한국어](ko-Buildable-Gallery) · [Polski](pl-Buildable-Gallery) · [Português (Brasil)](pt-BR-Buildable-Gallery) · [Русский](ru-Buildable-Gallery) · [Türkçe](tr-Buildable-Gallery) · [简体中文](zh-Hans-Buildable-Gallery) · [繁體中文](zh-Hant-Buildable-Gallery) · [Български](bg-Buildable-Gallery) · [Magyar](hu-Buildable-Gallery) · [Norsk](no-Buildable-Gallery) · [Українська](uk-Buildable-Gallery) · [Tiếng Việt](vi-Buildable-Gallery) · [العربية](ar-Buildable-Gallery) · [فارسی](fa-Buildable-Gallery) · [ไทย](th-Buildable-Gallery)

> De felles skjermbildene viser det engelske grensesnittet.

# Byggegalleri

Disse eksemplene fokuserer på byggeobjekter med særskilt plassering eller valgt tilstand. Vanlige fabrikker som deler kontrollene trenger ikke egne eksempler for hver maskin eller hvert nivå. Se [Støttede bygninger](no-Supported-Buildings) for omfang og [Funksjonsgalleri](no-Feature-Gallery) for komplette arbeidsflyter.

## Transportbåndheiser

[Rutenett med transportbåndheiser](no-Conveyor-Lift-Grids) gjentar valgt høyde og retning fra grunnspillet.

![Transportbåndheiser beholder valgt høyde og retning i rutenettet.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-grid.png)

Transportbåndheiser beholder valgt høyde og retning i rutenettet.

## Veggstøtter

Grunnspillets veggstøtter for rør og hyperrør har rotasjonstrinn på 45°. Rutenettets Y følger valgt rotasjon på forelderen, også ved vertikale strekninger. Panelaksene forblir absolutte X/Y/Z; spillerrelative kontroller tilordner hjulet og tastene til disse aksene. Se [Kontroller](no-Controls) og [Auto-tilkobling](no-Auto-Connect).

![Rørledningstøtter for vegg ved 45°, med forbindelsesrøret orientert i samme retning.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/pipe-wall-rotation.png)

Rørledningstøtter for vegg ved 45°, med forbindelsesrøret orientert i samme retning.

![Hyperrør-veggstøtter og tilkoblingsforhåndsvisningen deres ved 45°.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/hypertube-wall-rotation.png)

Hyperrør-veggstøtter og tilkoblingsforhåndsvisningen deres ved 45°.

## Bjelker, stiger og Sprettplater

Velg først grunnspillets lengde, høyde eller utskytingsvinkel. Kopiene beholder den valgte tilstanden.

![Valgt bjelkelengde gjentas i hele rutenettet.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/beam-length.png)

Valgt bjelkelengde gjentas i hele rutenettet.

![Valgt stigehøyde gjentas i stedet for å nullstilles for hver kopi.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/ladder-height.png)

Valgt stigehøyde gjentas i stedet for å nullstilles for hver kopi.

![Kopier av Sprettplaten beholder valgt utskytingsvinkel; forhåndsvisningen av banen forblir synlig.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/jump-pad-angle.png)

Kopier av Sprettplaten beholder valgt utskytingsvinkel; forhåndsvisningen av banen forblir synlig.

## Skilt

Begge bilder viser samme X/Z-rutenett rett forfra. Innstillingen for skiltstøtter endrer de aktuelle støttene fra grunnspillet uten å endre rutenettet.

![Samme flate X/Z-rutenett med skilt, med skiltstøtter satt til Auto.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/sign-supports-auto.png)

Samme flate X/Z-rutenett med skilt, med skiltstøtter satt til Auto.

![Samme skiltrutenett og synsvinkel, med skiltstøtter satt til Ingen.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/sign-supports-none.png)

Samme skiltrutenett og synsvinkel, med skiltstøtter satt til Ingen.

## Søyler fra grunnspillet

Rutenettet følger søylens valgte koordinatsystem fra grunnspillet. Panelaksene er byggeobjektets akser; tilbakemeldinger fra hjul/taster må stemme med dem. Eksternt vippet byggeplaninnhold er et separat tilfelle.

![Søylekopier fra grunnspillet beholder valgt sammensatt orientering. Dette er ikke en påstand om helling i lengderetningen.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/native-pillar-frame.png)

Søylekopier fra grunnspillet beholder valgt sammensatt orientering. Dette er ikke en påstand om helling i lengderetningen.

## Vifter, ventiler og takhjørner

En hevet synsvinkel gjør gulvgeometri og gjentakelse synlig. Grunnspillets monteringsbegrensninger gjelder fortsatt.

![En hevet visning gjør de fire gulvmonterte Viftene synlige.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/fan-grid.png)

En hevet visning gjør de fire gulvmonterte Viftene synlige.

![Fire Ventiler fra grunnspillet sett ovenfra ved siden av plasseringskontrollene.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vent-grid.png)

Fire Ventiler fra grunnspillet sett ovenfra ved siden av plasseringskontrollene.

![Innvendige takhjørner gjentatt med sin valgte form fra grunnspillet.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/roof-corners.png)

Innvendige takhjørner gjentatt med sin valgte form fra grunnspillet.

### Veggmonterte vifter og ventiler

Velg først en gyldig veggmontering, og juster deretter rutenett og avstand i **K → Skalering** eller med musehjul/talltastatur. HUD viser de samme antallene og avstandene.

![To forhåndsvisninger av Stor vifte montert på en vegg, med 1 m ekstra Y-avstand. Smart! gjentar den valgte monteringsretningen.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/fan-wall-grid.png)

To forhåndsvisninger av Stor vifte montert på en vegg, med 1 m ekstra Y-avstand. Smart! gjentar den valgte monteringsretningen.

![To veggmonterte forhåndsvisninger av Stor ventil med samme avstand på 1 m. Grunnspillets plasseringsbegrensninger gjelder fortsatt.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vent-wall-grid.png)

To veggmonterte forhåndsvisninger av Stor ventil med samme avstand på 1 m. Grunnspillets plasseringsbegrensninger gjelder fortsatt.

## Gulvhull

Plasser et Gulvhull for transportbåndheis på en gyldig fundamentflate, og bruk deretter **K → Skalering** eller de vanlige rutenettkontrollene til å gjenta det. Se hullene ovenfra slik at målposisjonene er synlige. Dette gjentar gulvhullene; det lager ikke en sammenkoblet heis gjennom dem.

![To forhåndsvisninger av Gulvhull for transportbåndheis gjentas over fundamentflaten. HUD viser et rutenett på 2×1×1; hullene er ennå ikke bygd.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/floor-hole-grid.png)

To forhåndsvisninger av Gulvhull for transportbåndheis gjentas over fundamentflaten. HUD viser et rutenett på 2×1×1; hullene er ennå ikke bygd.

## Personalheis

Smart! kan gjenta en ny heisenhet med valgt høyde og etasjestopp, slik at du slipper å sette opp hver kopi separat. Når du senere forlenger en eksisterende Smart-bygd sjakt med spillets vanlige kontroller, blir den i sin opprinnelige Smart-demonteringsgruppe, også etter lagring og innlasting.

Etasjestopp er en del av enheten; de kan ikke skaleres uavhengig. Bruk grunnspillets kontroller til å forlenge sjakten. Vanlige plasseringsregler, materialkostnader og strømkrav gjelder.

![En forhåndsvisning av Personalheis i 2×1×1 gjentar den valgte konstruksjonen på 5 m. Skaleringspanelet styrer rutenettet og avstanden.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/elevator-selected-height.png)

En forhåndsvisning av Personalheis i 2×1×1 gjentar den valgte konstruksjonen på 5 m. Skaleringspanelet styrer rutenettet og avstanden.

## Vannsamlere

Se [Vannsamlere](no-Water-Extractors) for horisontal skalering, Utvidelse og Gjenopprett. Hver kopi må bestå kontrollene av vanndybde og terreng; kopiene bevarer registrert, tilkoblet geometri.

![En horisontal Smart-forhåndsvisning av to vannsamlere ved skaleringskontrollene, med vertikal gjentakelse deaktivert.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-horizontal-grid.png)

Denne **2×1×1**-forhåndsvisningen gjentar to Vannsamlere horisontalt i faktisk vann. Begge plasseringene bestod plasseringskontrollen; **Rutenett Z** og **Avstand Z** er deaktivert. De blå forhåndsvisningene er ubygde, og ingen rørmanifold vises. Seriekoblet strøm er aktivert i dette eksemplet.

![To horisontalt gjentatte Vannsamlere med korte Automatiske tilkoblingsgrener inn i én felles rørledning.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-connected-manifold.png)

To horisontalt gjentatte Vannsamlere med korte Automatiske tilkoblingsgrener inn i én felles rørledning.

## FICSMAS

Disse typene krever sine vanlige sesongoppskrifter fra grunnspillet. Smart gjør ikke arrangementet tilgjengelig hele året. Eksemplene viser Sukkerstenger, Julekranser, Snømenn, Snødispensere, Store trær og Snøkanoner; valgte former, materialkostnader og plasseringsbegrensninger fra grunnspillet gjelder fortsatt.

![Forhåndsvisninger av sesongens Sukkerstenger.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/candy-canes.png)

Forhåndsvisninger av sesongens Sukkerstenger.

![Forhåndsvisninger av Julekranser sett ovenfra, slik at ringformen er synlig.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/wreath-grid.png)

Forhåndsvisninger av Julekranser sett ovenfra, slik at ringformen er synlig.

![Forhåndsvisninger av sesongens Snømenn.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/snowmen.png)

Forhåndsvisninger av sesongens Snømenn.

![Hevet visning av forhåndsvisninger av sesongens Snødispensere.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/snow-dispenser-grid.png)

Hevet visning av forhåndsvisninger av sesongens Snødispensere.

![Hele sesongtreet fra grunnspillet. Gult er grunnspillets advarsel om klaring, ikke en annen trevariant.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/giant-tree.png)

Hele sesongtreet fra grunnspillet. Gult er grunnspillets advarsel om klaring, ikke en annen trevariant.

![Forhåndsvisninger av sesongens Snøkanoner.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/snow-cannons.png)

Forhåndsvisninger av sesongens Snøkanoner.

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
