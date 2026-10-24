[English](FAQ) · [Deutsch](de-FAQ) · [Español](es-FAQ) · [Français](fr-FAQ) · [Italiano](it-FAQ) · [日本語](ja-FAQ) · [한국어](ko-FAQ) · [Polski](pl-FAQ) · [Português (Brasil)](pt-BR-FAQ) · [Русский](ru-FAQ) · [Türkçe](tr-FAQ) · [简体中文](zh-Hans-FAQ) · [繁體中文](zh-Hant-FAQ) · [Български](bg-FAQ) · [Magyar](hu-FAQ) · [Norsk](no-FAQ) · [Українська](uk-FAQ) · [Tiếng Việt](vi-FAQ) · [العربية](ar-FAQ) · [فارسی](fa-FAQ) · [ไทย](th-FAQ)

# Vanlige spørsmål

Disse spørsmålene bygger på gjeldende Smart!-oppførsel og vanlige Discord-spørsmål fra gjenoppbyggingsperioden, fra den offentlige utgivelsen for Satisfactory 1.1 den 21. oktober 2025.

Smart! ble gjenoppbygd i etapper. Hvis du husker at en funksjon manglet sent i 2025, kan den ha kommet tilbake siden.

## Er Smart! tilbake som den gamle Smart?

Ja. Det opprinnelige Smart-funksjonssettet er tilbake, men kom tilbake bit for bit under gjenoppbyggingen. Noen senere utgivelser la også til nye funksjoner som opprinnelige Smart aldri hadde.

Funksjonene ble ikke bare kopiert fremover. Hver funksjon ble gjennomgått, gjenoppbygd for gjeldende Satisfactory-/Unreal-versjon og ofte forbedret. Auto-tilkobling gjenskaper for eksempel ikke bare gammel rettlinjet båndoppførsel: Smart! genererer nå riktige båndkurver, og Auto-tilkobling er utvidet til rør og strøm.

- 21. oktober 2025: Smart! kom tilbake med rutenettskalering, avstand, trinn, forskyvning, HUD, piler og støtte for tastebindinger.
- 18. november 2025: Auto-tilkobling av bånd kom tilbake.
- 22.–25. november 2025: Auto-tilkobling av rør og strøm fulgte.
- 13. desember 2025: Utvidelse kom tilbake.
- 21. februar 2026: Smart-oppgradering og Smart-demontering ble lagt til som nye funksjoner.
- 23. februar 2026: Skalert Utvidelse ble lagt til som ny funksjon, og kombinerte skalering og Utvidelse på en måte opprinnelige Smart ikke støttet.
- 3. mai 2026: Forbedret Smart Gjenopprett la til delbare forvalg og gjenoppretting av Utvidelse-topologi.

Hvis en gammel kommentar sier «Smart har ikke Utvidelse ennå» eller «rør støttes ikke ennå», sjekk datoen. Det var sant under deler av gjenoppbyggingen, men ikke i dagens utgivelse.

## Mangler fortsatt noe fra opprinnelige Smart?

Nei. Når det gjelder opprinnelige Smart-funksjoner, har dagens Smart! gjenopprettet hovedfunksjonene spillerne husker: skalering, transformasjoner, auto-tilkobling, Utvidelse, Gjenopprett-lignende forvalg og støtte for tilleggskamera.

Flerspiller på dedikerte servere — den siste store delen — kom i 32.0.0.

## Er Smart! en juksemod?

Nei. Smart! bruker vanlige Satisfactory-bygninger og normale materialkostnader.

Moden skal fjerne gjentatt plasseringsarbeid, ikke omgå fremdrift. Den skal bare bygge ting du kan plassere manuelt, og delte forvalg kontrolleres mot det du har låst opp før de kan importeres eller brukes.

## Kan jeg fjerne Smart! fra en lagring?

Smart! er laget for å etterlate byggeobjekter fra grunnspillet. Fabrikken din skal ikke være avhengig av egne Smart-bygninger for å kunne lastes.

Lagre før du endrer modoppsettet. Hvis du brukte Smart Camera, fjern den tilleggmoden separat.

## Fungerer Smart! i flerspiller?

Ja. Smart! fungerer i flerspiller på dedikerte servere (Windows og Linux). Alle funksjoner — skalering, Auto-tilkobling, Utvidelse, Smart Gang, Smart-oppgradering, Smart Gjenopprett og Smart-demontering — fungerer når du spiller som klient, med normale byggekostnader, og alt Smart! plasserer er en vanlig replikert bygning som andre spillere kan se, bruke og demontere.

Installer samme Smart!-versjon på serveren og alle klientene; modbehandleren holder dem like. Flerspiller er nyere enn enkeltspiller, så rapporter gjerne om noe fungerer annerledes i en økt enn alene. Se [Kompatibilitet og flerspiller](no-Compatibility-and-Multiplayer).

## Virker Smart! med Satisfactory 1.2?

Smart! 35.0.0 er rettet mot Satisfactory 1.2.4 / CL 502094 eller nyere med SML 3.12.x. Eldre spillversjoner støttes ikke; oppdater spillet og modene sammen.

## Hvorfor lastes ikke Smart! på den dedikerte serveren etter oppdatering til 1.2?

Fra Satisfactory 1.2 må alle moder unntatt SML ligge i `FactoryGame/Mods/GameFeatures/` i stedet for den flate `FactoryGame/Mods/`-strukturen fra 1.1. Satisfactory Mod Manager flytter eksisterende moder automatisk når de oppdateres for 1.2, men hvis du installerer manuelt på den dedikerte serveren (kopierer filer selv i stedet for å bruke modbehandleren), skjer ikke flyttingen av seg selv. Serveren fortsetter å lete på gammel plass, moden lastes ikke, og tilleggmoder som avhenger av den (for eksempel Smart Camera), mislykkes også.

Løsning: flytt selv `Mods/SmartFoundations` til `Mods/GameFeatures/SmartFoundations` på serveren (opprett `GameFeatures` hvis mappen mangler), eller la modbehandleren håndtere serverinstallasjonen slik at det skjer automatisk ved hver oppdatering.

## Hvorfor gjør kontrollene mine ingenting?

Kontroller det enkle først:

- Du holder byggepistolen.
- Du har et aktivt byggehologram.
- Handlingen har fortsatt en tast under Innstillinger > Tastebindinger > «Smart!-modkontroller».
- Du skriver ikke i et søkefelt eller annet grensesnitt.
- Valgt byggeobjekt støttes av Smart-funksjonen du prøver å bruke.

Smart! viser også byggepistolens tastehint for mange handlinger, og hintene følger dine gjeldende tastebindinger.

## Hvorfor roterer musehjulet i stedet for å skalere?

Det er normalt. Smart! lar musehjulet styre vanlig rotasjon når ingen Smart-modus eller modifikator er aktiv.

Standardmodifikatorer for musehjulet:

- Hold `X` for å justere X.
- Hold `Z` for å justere Y.
- Hold `X + Z` for å justere Z.
- Hold `;` for Avstand.
- Hold `I` for Trinn.
- Hold `Y` for Forskyvning.
- Hold `,` for Rotasjon.

Du kan også bruke Smart-panelet med `K` hvis du foretrekker synlige kontroller.

## Hvorfor åpner `K` Oppgradering-panelet i stedet for Smart-panelet?

Smart! bruker `K` til panelbaserte kontroller, men panelet avhenger av hva du holder.

K åpner et fellesvindu der oppgavene følger valgt byggeobjekt. Et rør, bånd eller en ledning kan åpne Oppgradering som standard. En heis støtter også Skalering. Jernbanespor og Kjøretøybaner åpner Gang som standard. Bruk tilgjengelige faner; utilgjengelige oppgaver forklarer hva som trengs.

Strømstolper og vegguttak fortsetter bevisst å åpne Smart-panelet, slik at du kan skalere dem. For å oppgradere dem, åpne Smart-oppgradering fra en strømledning eller bruk panelets skannemoduser.

## Kan jeg holde eller finjustere et Smart-rutenett?

Ja. Smart! fungerer med Satisfactorys vanlige Hold og finjustering. Hold foreldrehologrammet (standard `H`) og flytt det med piltastene, så følger hele Smart-rutenettet med — kopiene følger forelderen. Vanlig levitasjon mens du holder virker på samme måte. (Finjustering og levitasjon er byggepistolfunksjoner fra grunnspillet, ikke Smart!-funksjoner; Smart! får bare rutenettet til å følge den holdte forelderen.)

Smart! har også **Automatisk hold**, som låser hologrammet etter at du endrer rutenettet slik at en stor forhåndsvisning ikke glir unna. Du kan frigjøre låsen med grunnspillets Hold-tast.

## Hva er problemet med Infinite Nudge?

**Rettet i v33.2.0.** Eldre Smart!-versjoner hadde en konflikt med Infinite Nudge: å holde en Smart!-modifikator (X/Z) for skalering kunne samtidig rotere hologrammet, fordi Infinite Nudge tolket den midlertidige låsen til Smart! som «klar til hjulrotasjon». Fra v33.2.0 bruker Smart! bare hjulet når den faktisk håndterer bygningen (en modifikator holdes, eller Automatisk hold låser et skalert rutenett) — en bygning du selv låser fungerer fortsatt med Infinite Nudge som før.

Hvis du bruker v33.2.0 eller nyere og fortsatt ser merkelig hjul-/rotasjonsoppførsel med Infinite Nudge eller en annen byggepistolmod, rapporter det — det ville være en ny konflikt, ikke den som er beskrevet ovenfor.

## Hvorfor hoppet Auto-tilkobling over bånd, rør eller strøm?

Auto-tilkobling bygger bare forbindelser den mener er gyldige.

Vanlige grunner til at en forbindelse hoppes over:

- Auto-tilkobling er deaktivert globalt eller for denne tilkoblingstypen.
- Øktens deaktivering ble utløst med dobbelttrykk på `Num 0`.
- Valgt nivå er låst, utilgjengelig eller ikke det du forventet.
- Koblingen er for langt unna.
- Vinkelen er ugyldig for grunnspillets bånd-, rør- eller ledningsplassering.
- En strømstolpe mangler ledige tilkoblingsplasser.
- Byggeobjektet har et koblingsoppsett Smart! ennå ikke kan håndtere trygt.

Prøv et lite testoppsett med de samme delene. Hvis det virker, er årsaken vanligvis avstand, vinkel, koblingsretning eller stolpekapasitet.

## Hvorfor starter ikke Utvidelse?

Utvidelse trenger en gyldig kilde og et samsvarende valgt byggeobjekt.

Kontroller:

- Utvidelse er aktivert.
- Du holder samme bygningstype som du sikter på.
- Kilden er en produksjonsbygning eller støttet Utvidelse-mål.
- Kildeoppsettet har plass i utvidelsesretningen.
- Tilkoblede bånd, rør eller strømdeler danner et oppsett Smart! kan klone trygt.
- Du har ikke midlertidig deaktivert Auto-tilkobling og Utvidelse med dobbelttrykk på `Num 0`.

Noen deler fikk støtte senere enn selve Utvidelse. For eksempel ble strømstolper, gulvhull, vegghull, ventiler og pumper forbedret etter første Utvidelse-utgivelse.

## Kan jeg skalere Utvidelse?

Ja. Skalert Utvidelse ble introdusert 23. februar 2026.

Aktiver Utvidelse på en gyldig kilde, og bruk X/Y-skalering til å legge til kopier og rekker. Z-skalering legger til vertikale lag, og Z-avstand stiller etasjeintervallet. Hvert lag gjentar den horisontale modulen; Smart! kobler ikke automatisk bånd eller rør mellom etasjene.

## Kan Smart! bygge bånd- eller rørstrekninger som svinger eller stiger?

Ja. Smart Gang legger én sammenkoblet bånd- eller rørstrekning som runder hjørner, stiger og føres til et mål, i stedet for et rett, ensartet rutenett.

Hold en Stabelbar beltestøtte (for bånd) eller Stabelbar rørstøtte (for rør), trykk `K` for Smart-panelet, og velg **Gang**-fanen. Styr det fremste segmentet fremover én del om gangen med eksisterende skaleringskontroller, og avfyr byggepistolen for å bygge hele strekningen samtidig til normal kostnad.

Det fungerer i enkeltspiller og som klient på en dedikert server. Se [Smart Gang](no-Smart-Walking).

## Hvorfor støttes ikke Borerigger eller noen spesielle byggeobjekter?

Smart! fokuserer på ting som kan mangfoldiggjøres trygt uten å endre spillreglene.

Ressursutvinnere som Borerigger er begrenset fordi plasseringen avhenger av faste ressursforekomster i verden.

Vannsamlere støtter horisontal skalering, Utvidelse og Gjenopprett, med kontroll av vanndybde og terreng for hver kopi. Vertikal skalering er fortsatt deaktivert. Borerigger kan oppgraderes på sine vanlige ressursforekomster med Smart-oppgradering. Andre spesielle byggeobjekter begrenses når plasseringen avhenger av festepunkter, verdenstilstand eller oppførsel fra grunnspillet som ikke kan klones trygt som vanlige fabrikkbygninger.

## Er Smart-oppgradering trygg?

Smart-oppgradering er laget for gruppeoppgraderinger, men store transportbåndnettverk er kompliserte.

For bånd og heiser bygger gjeldende versjoner sammenhengende transportbåndstrekninger mer forsiktig om enn i tidlige versjoner av Smart-oppgradering. Lagre likevel før svært store oppgraderinger og gi spillet et øyeblikk etter at oppgraderingen er ferdig.

Triage-panelet var et midlertidig verktøy i en tidligere versjon for å reparere ødelagte lagringer. Det er ikke tilgjengelig lenger. Eldre Smart!-versjoner med det er inkompatible med Satisfactory 1.2.

Hvis du får krasj eller stoppede bånd, oppgi oppgraderingsmodus, omtrentlig nettverksstørrelse, Smart!-versjon og om problemet består etter lagring/ny lasting.

## Hva er Smart-demontering?

Smart-demontering grupperer bygninger som Smart! har plassert sammen, slik at du kan demontere gruppen samtidig, som en plassert byggeplan.

Bruk spillets demonteringsmodus for byggeplaner til å velge og fjerne gruppen.

## Er Smart Camera en del av Smart!?

Smart Camera er en tilleggmod.

Den gir et bilde-i-bilde-byggekamera for presis bygging. Smart Camera 2.0.0 eller nyere støtter frittstående byggepistolvisninger, flere kameravisninger og direkte oppsettsredigering. Bruk Smart! 35.0.0 eller nyere og Smart Camera 2.0.0 eller nyere når begge modene brukes sammen.

Standardkontroller for Smart Camera:

- `[` veksler kameramodus.
- Hold `]` og bruk musehjulet til å zoome.
- `F8` åpner felles HUD-/kameraoppsettsredigering; Ferdig / Lås lagrer ventende endringer.

Kameraendringer for Alle lagringer inkluderer eksisterende lagrede overstyringer for kameraet; Denne lagringen påvirker bare gjeldende verden. HUD-utseendet er alltid globalt på den lokale installasjonen. Se [Smart Camera](no-Smart-Camera).

## Hva bør jeg ta med i en feilrapport?

Ta med nok detaljer til at andre kan gjenskape oppsettet:

- Smart!-versjon.
- SML- og spillversjon.
- Enkeltspiller, vert, klient eller dedikert server.
- Nøyaktig hvilket byggeobjekt du holdt.
- Berørt funksjon: Skalering, Auto-tilkobling, Utvidelse, Smart-oppgradering, Gjenopprett eller Smart Camera.
- Rutenettstørrelse og avstand hvis relevant.
- Skjermbilder eller kort video.
- Krasjrapport eller logg hvis det finnes.
- Om Infinite Nudge, Infinite Zoop eller annen byggepistolmod er installert.

For problemer med Utvidelse eller Auto-tilkobling, ta med skjermbilde av kildeoppsettet før plassering.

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
