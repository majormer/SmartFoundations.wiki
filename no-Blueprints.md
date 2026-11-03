[English](Blueprints) · [Deutsch](de-Blueprints) · [Español](es-Blueprints) · [Français](fr-Blueprints) · [Italiano](it-Blueprints) · [日本語](ja-Blueprints) · [한국어](ko-Blueprints) · [Polski](pl-Blueprints) · [Português (Brasil)](pt-BR-Blueprints) · [Русский](ru-Blueprints) · [Türkçe](tr-Blueprints) · [简体中文](zh-Hans-Blueprints) · [繁體中文](zh-Hant-Blueprints) · [Български](bg-Blueprints) · [Magyar](hu-Blueprints) · [Norsk](no-Blueprints) · [Українська](uk-Blueprints) · [Tiếng Việt](vi-Blueprints) · [العربية](ar-Blueprints) · [فارسی](fa-Blueprints) · [ไทย](th-Blueprints)

> De felles skjermbildene viser det engelske grensesnittet.

# Smart!-byggeplaner

Gjenta en lagret byggeplan i et Smart-rutenett, og koble kompatible endepunkter mellom nabokopier. Hver kopi forblir en egen byggeplan fra grunnspillet; Smart legger til forbindelsene mellom dem til normal byggekostnad.

## Utform forbindelsene du ønsker

La **åpne ender** stå langs kantene du vil koble sammen: bånd-, rør-, hyperrør- eller skinneender, eller retningsbestemte endepunkter for kjøretøybaner. En maskin- eller fordelerport er ikke alene en beskjed om å koble alle passende porter i nærheten. Behold tydelige, kompatible endepunkter og kontroller forhåndsvisningen.

1. Lagre den gjentakbare modulen i grunnspillets Byggeplanmaker.
2. Velg byggeplanen i byggepistolen.
3. Øk rutenettet og juster avstanden.
4. Kontroller forhåndsvisningen av skjøtene og samlet materialkostnad, og bygg deretter.

## Støttede skjøter

| Type | Hva du skal kontrollere |
|---|---|
| Bånd | Kompatible åpne ender og vareflyt; grunnspillets grenser for spenn, kurve og helling |
| Rør | Åpne, samsvarende ender; grunnspillets grenser for ruteføring og lengde |
| Hyperrør | Kompatible åpne ender; sammenhengende rute og strømsatt inngang for reise |
| Jernbanespor | Ledige, samsvarende endepunkter; gyldige kurver med 100 m-grense for hele skinnekurven |
| Kjøretøybaner | Kompatible, retningsbestemte frie ender; bevar kjøreretning og grunnspillets banegyldighet |
| Strøm | Samsvarende, kvalifiserte kontakter med kapasitet; aktiver også Auto-tilkobling av strøm |

Forbindelser kan koble naborekker og -kolonner sammen. Vertikale rør-/hyperrørender kan koble kompatible, stablede kopier. Eksisterende interne forbindelser bevares; opptatte, tvetydige eller ugyldige ender er ikke tillatelse til å finne på en rute.

## Stable byggeplaner med heisender

Uten kvalifiserte åpne transportbåndheisender bruker stablede kopier innstilt standard **Z-avstand**.

Med heisender ser Smart etter kompatible, uløste endepunkter som vender motsatt vei og har kompatibel transportbåndflyt. Den forsøker å justere stablede kopier med **én felles Z-avstand for hele rutenettet**. Et forbindelsesbånd kan helle litt når grunnspillets båndregler tillater det; endepunktene trenger ikke danne en helt vannrett linje.

Dette er ikke en egen Z-forskyvning per bane, og det kobler ikke til alle maskinporter. Motstridende eller tvetydige ender kan ikke angi flere ulike laghøyder. Kontroller valgt avstand og skjøteforhåndsvisning i stedet for å anta at alle ender kan kobles. Heisplassering, båndhelling, lengde, opplåsinger og materialer beholder grunnspillets begrensninger.

## Avstand og innstillinger

Under **Byggeoppførsel** angir du egne verdier for **Standard X/Y/Z-avstand for byggeplaner (m)**. Standard er 1 m; 0 tillater plassering kant i kant. Overstyrt avstand i panelet varer gjennom byggeplanøkten; bytte av byggeplan eller å legge bort pistolen gjenoppretter standardvalgene. Justering etter heisender kan bestemme ett felles Z-intervall for kvalifiserte stablede oppsett som beskrevet ovenfor.

**Auto-tilkobling av byggeplanskjøter** er uavhengig av vanlig Auto-tilkobling av nærliggende bånd/rør. Strømskjøter krever i tillegg **Auto-tilkobling av strøm**. Interne ledninger teller mot kontaktkapasiteten, og hver side av et vegguttak har egne plasser. Separate interne kretser forblir separate.

## Eierskap, grenser og flerspiller

Hver kopi kan fortsatt demonteres uavhengig. Inne i grunnspillets Byggeplanmaker tilhører tillatt Smart-bygging den Byggeplanmakeren; Smart tillater ikke plassering av bygninger som den avviser.

**Sikkerhetsgrense for plassering av tegninger** under Bygging atferd er aktivert som standard. For en ekstern flerspillerklient blokkerer den et byggeplannettverk estimert til over 2 000 bygninger, der originalen og alle kopier telles. Du kan deaktivere denne innstillingen live for å prøve en større plassering, med økt risiko for frysing, frakobling og feil. Vanlige kontroller for materialer, plassering og byggepayload gjelder fortsatt. Bygg i mindre seksjoner hvis en plassering avslås.

Flerspiller bruker autoritativ kontroll og vanlige kostnader. Et endret endepunkt eller utilstrekkelige ressurser kan ugyldiggjøre en tidligere gyldig forhåndsvisning. Se [Auto-tilkobling](no-Auto-Connect) og [Kompatibilitet og flerspiller](no-Compatibility-and-Multiplayer).

## Eksempel med stablede heisender


![To fabrikketasjer laget som Byggeplan, hver med en Konstruktør og utvendige transportbåndheiser. Smart! kobler den nedre etasjens utgående heis til den øvre etasjens inngående heis.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-factory-floors.png)

To fabrikketasjer laget som Byggeplan, hver med en Konstruktør og utvendige transportbåndheiser. Smart! kobler den nedre etasjens utgående heis til den øvre etasjens inngående heis.

Plasser heisene utenfor fabrikketasjen slik at sjaktene og husene ikke kolliderer med de gjentatte bygningene. La kompatible inn- og utgående ender stå åpne ved etasjegrensene. Smart! kan bruke disse endene til å velge én felles etasjeavstand og koble sammen kopiene. Bildet viser forbindelsesoppsettet; produksjonsoppskrifter og strøm må fortsatt konfigureres.

## Skjøter for Togskinne og Kjøretøyløype

![I forgrunnen kobler Smart! sammen to Byggeplan-moduler med Togskinne ved hjelp av det midterste sporet. Begge ytterendene og begge skjøtene er synlige.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-rail-seam.png)

I forgrunnen kobler Smart! sammen to Byggeplan-moduler med Togskinne ved hjelp av det midterste sporet. Begge ytterendene og begge skjøtene er synlige.

La et ledig Togskinne-endepunkt stå ved hver planlagte grense. Forbindelsessporet må overholde spillets grenser for kurve og lengde. Det er ikke nok at sporene ser ut til å flukte: sjekk at forhåndsvisningen faktisk kobler sammen begge endene.

![Retningsbestemte Kjøretøyløype-strekninger kobler sammen tilstøtende Byggeplan-kopier. Pilene viser de motsatte kjøreretningene i de to parallelle feltene.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-vehicle-seam.png)

Retningsbestemte Kjøretøyløype-strekninger kobler sammen tilstøtende Byggeplan-kopier. Pilene viser de motsatte kjøreretningene i de to parallelle feltene.

Velg en Kjøretøyløype for å se retningspilene. Koble en utgående ende til en kompatibel inngående ende; nærhet alene skaper ikke en retningsbestemt rute. Fargene her viser rutestrekningene med byggeverktøyet, ikke en ny Gang-rute. Nærbildet fokuserer på skjøtene mellom kopiene.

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
