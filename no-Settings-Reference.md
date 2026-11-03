[English](Settings-Reference) · [Deutsch](de-Settings-Reference) · [Español](es-Settings-Reference) · [Français](fr-Settings-Reference) · [Italiano](it-Settings-Reference) · [日本語](ja-Settings-Reference) · [한국어](ko-Settings-Reference) · [Polski](pl-Settings-Reference) · [Português (Brasil)](pt-BR-Settings-Reference) · [Русский](ru-Settings-Reference) · [Türkçe](tr-Settings-Reference) · [简体中文](zh-Hans-Settings-Reference) · [繁體中文](zh-Hant-Settings-Reference) · [Български](bg-Settings-Reference) · [Magyar](hu-Settings-Reference) · [Norsk](no-Settings-Reference) · [Українська](uk-Settings-Reference) · [Tiếng Việt](vi-Settings-Reference) · [العربية](ar-Settings-Reference) · [فارسی](fa-Settings-Reference) · [ไทย](th-Settings-Reference)

# Innstillingsreferanse

Denne siden forklarer hva Smart!-innstillingene brukes til. Navn kan variere litt mellom versjoner.

Du finner dem under **Hovedmeny → Moder → Smart!**. Endringer her **bevares mellom lagringer og økter**. (Tastebindinger er separate — se [Kontroller](no-Controls).)

## Auto-tilkobling av bånd

Bruk disse innstillingene til å styre båndforhåndsvisninger.

- Aktiver eller deaktiver Auto-tilkobling av bånd.
- Inkluder fordelerlogistikk som splittere og samlere.
- Velg hovedbåndnivå.
- Velg båndnivå for maskintilkoblinger.
- Velg rutestil: standard, kurve eller rett.
- Velg høydehåndtering for maskintilkoblinger: **Kun bånd**, **Transportbåndheis ved fordeler** eller **Transportbåndheis ved bygning**. Kun bånd er standard.
- Aktiver oppførsel for stabelbare båndstøtter.

## Auto-tilkobling av rør

Bruk disse innstillingene til å styre rørforhåndsvisninger.

- Aktiver eller deaktiver Auto-tilkobling av rør.
- Velg hovedrørnivå.
- Velg rørnivå for maskintilkoblinger.
- Velg rutestil: auto, 2D-auto, rett, kurve, fri eller horisontal-til-vertikal.
- Velg rørindikatorstil der det er tilgjengelig.

Tilkoblingsvalg er direkte: nivå-, stil- og ruteendringer oppdaterer forhåndsvisningen straks. Plasseringens Bruk-valg styrer rutenettgeometri separat.

## Auto-tilkobling av hyperrør

En egen bryter for hyperrørforhåndsvisninger, uavhengig av Auto-tilkobling av rør.

- **Auto-tilkobling av hyperrør** — aktiver eller deaktiver automatisk sammenkobling av hyperrør. **På som standard.** (Lagt til i 33.1.0.)
- Velg ruteføringsmodus for hyperrør.

## Auto-tilkobling av strøm

Bruk disse innstillingene til å styre strømkabelforhåndsvisninger.

- Aktiver eller deaktiver Auto-tilkobling av strøm.
- Velg tilkoblingsmodus.
- Still tilkoblingsrekkevidden.
- Reserver stolpetilkoblinger slik at Smart! ikke fyller hver plass.
- **Seriekoblet strøm ved skalering** — når Oppgraderte strømtilkoblinger er låst opp, kobles hver fabrikk- eller generatorkopi langs X-aksen i Smart direkte til neste i stedet for en stolpe til hver. Det tilsvarer et vanlig manifoldoppsett uten en separat Utvidelse-runde. Smart-panelet kan overstyre valget for gjeldende bygg, og HUD viser det aktive valget. Ledig kapasitet på hver kobling respekteres. **På som standard.** (Lagt til i 34.2.0.)

## Auto-tilkobling av byggeplaner

En egen bryter for skjøtene mellom skalerte kopier av dine **egne** byggeplaner — uavhengig av Auto-tilkobling av bånd og rør ovenfor, slik at byggeplankopier fortsatt kan kobles sammen når vanlig auto-tilkobling er av.

- **Auto-tilkobling av byggeplanskjøter** — aktiver eller deaktiver automatisk sammenkobling av bånd, rør, hyperrør, jernbanespor, retningsbestemte Kjøretøybaner og kvalifiserte strømforbindelser mellom skalerte byggeplankopier. **På som standard.** (Lagt til i 34.2.0.)

Strømskjøter krever i tillegg **Auto-tilkobling av strøm**. Hver kabel bruker en samsvarende strømstolpekontakt med ledig kapasitet; interne ledninger og de to sidene av et vegguttak teller separat.

## Sikkerhetsgrense for plassering av tegninger

**Sikkerhetsgrense for plassering av tegninger** under Bygging atferd er aktivert som standard. For en ekstern flerspillerklient blokkerer den et byggeplannettverk estimert til over 2 000 bygninger, der originalen og alle kopier telles. Du kan deaktivere denne innstillingen live for å prøve en større plassering, med økt risiko for frysing, frakobling og feil. Vanlige kontroller for materialer, plassering og byggepayload gjelder fortsatt. Bygg i mindre seksjoner hvis en plassering avslås. Ingen verdenso lasting er nødvendig.

## Standardavstand for byggeplaner

Under **Byggeoppførsel** velger **Standard X/Y/Z-avstand for byggeplaner (m)** startgapet for hver akse i en ny byggeplanøkt. Standard er **1 m**, og området er **0-100 m**. Null tillater plassering kant i kant; svært små gap kan mangle plass til bånd- eller rørskjøter.

Panelets avstandsoverstyringer varer gjennom gjeldende byggeplanøkt, også ved gjentatte plasseringer. Å velge en annen byggeplan eller legge bort pistolen starter en ny økt med standardene dine. Kvalifiserte, uløste heisender kan justere stablede kopier med én felles Z-avstand og gyldige båndhellinger. Uten slike ender brukes standard Z-avstand. Se [Byggeplaner](no-Blueprints). Innstillingene leses direkte; verdenen trenger ikke lastes på nytt.

## Auto-tilkoblingsoppførsel

- **Rekkevidde for nærliggende logistikk** — hvor langt splittere, samlere, rørkryss og rørgulvhull når mot fabrikkporter ved auto-tilkobling. Senk den for å hindre at Auto-tilkobling når inn i nabofabrikkgrupper. **Standard er 25 m** (tidligere fast oppførsel). (Lagt til i 34.2.0.)

## Utvidelse

- Aktiver eller deaktiver Utvidelse.
- Aktiver eller deaktiver strømkopiering under Utvidelse der det støttes.
- Seriekoble strøm fra bygning til bygning langs banen (når Oppgraderte strømtilkoblinger er låst opp).
- Seriekoble strøm på kilder uten stolper når du starter en ny manifold.

## Skalering

- Automatisk hold ved rutenettendring låser hologrammet etter at rutenettet endres, så en stor forhåndsvisning ikke flyttes ved et uhell. **På som standard** (fra 32.1.2) — slå det av her hvis du vil flytte hologrammet fritt; grunnspillets Hold-tast frigjør hver enkelt lås.
- **Spillerrelative kontroller** — byggingen følger retningen du ser i i stedet for faste kompassakser: musehjulet utvider bygget mot blikkretningen, og talltastaturet blir et kompass (bort/mot, høyre/venstre, opp/ned). Gjelder skalering, avstand, trinn, forskyvning og rotasjon. **Av som standard** — klassiske kontroller er uendret til du slår det på, og Smart-panelet beholder alltid faste X/Y/Z. Se [Kontroller](no-Controls) for full gjennomgang. (Lagt til i 34.1.0.)
- **Trykk for å veksle transformasjonsmoduser** — trykk en transformasjonstast (Avstand, Trinn, Forskyvning, Rotasjon eller Oppskrift på en fabrikk) for å slå modusen på; trykk igjen for å slå av; trykk en annen for å bytte modus. Laget for håndkontrollere, Steam Deck og tilgjengelighetsoppsett — Steam Input-radial-/berøringsmenyer sender korte trykk og kan ikke holde en tast. Å legge bort pistolen, bytte bygning eller åpne et panel frigjør alltid modusen. **Av som standard** — klassisk hold-for-bruk er uendret til du slår det på, og gjenopprettes umiddelbart når du slår av. Se [Kontroller og Steam Deck](no-Controller-and-Steam-Deck) for radialmenyoppsett. (Lagt til i 34.2.0.)

## Rulletrinn

Finnes under **Byggeoppførsel** i modinnstillingene. Bestemmer hvor mye hvert hakk på musehjulet endrer en rutenetttransformasjon. De fire trinnene deles av Rutenettskalering, Utvidelse, Gjenopprett og Smart Gang, så justering her endrer følelsen overalt du ruller for å bygge. (Lagt til i 33.5.3.)

- **Avstandstrinn** (m) — meter avstand per rullehakk (også Utvidelse-avstand og fremrykning for Gang-segment).
- **Høydetrinn** (m) — meter trinnhøyde per hakk (også stigning for Gang-segment).
- **Forskyvningstrinn** (m) — meter forskyvning per hakk (også sideforskyvning for Gang-segment).
- **Rotasjonstrinn** (grader) — grader rotasjon per hakk (også sving for Gang-segment).

Standardene er 0.5 m og 5°. Avstandstrinn godtar 0.1–8 m; rotasjon godtar 0.5–90°.

## Smart-panel

- **Bruk plassering umiddelbart** styrer rutenett-/transformasjonsgeometri. Når det er av, oppdaterer Bruk forhåndsvisningen; lukking forkaster ubrukte plasseringsendringer.
- **Bruk segmentendringer umiddelbart** er tilsvarende geometrikontroll for Gang.
- Tilkoblingsvalg, oppskrifter og aktuelle bygningskontroller fra grunnspillet er fortsatt direkte og merket separat.
- Et manuelt flyttet panel husker plasseringen mellom lagringer; bruk tilbakestilling av plassering for å gjenopprette den.

## Smart-oppgradering

- **Bevar demonteringsgrupper** er På som standard. Støttede erstatninger beholder den opprinnelige gruppen; av hopper over overføring fra Smart uten å fjerne grunnspillets medlemskap.

## HUD

- Vis eller skjul HUD.
- Endre HUD-skala.
- Endre HUD-plassering.
- Velg ett av seks HUD-temaer.
- Velg **Rediger HUD-oppsett etter Fortsett**, og flytt/endre størrelse, forhåndsvis, lagre eller avbryt.
- **Tilbakestill HUD-utseende** gjenoppretter standardene. HUD-utseende og panelplassering gjelder alle lagringer lokalt; Camera-omfang endrer dem ikke.

## Smart Camera 2.0-omfang

I **Moder → Smart! Camera** vises visningene automatisk under mod- og kameranavnene som leverer dem, også inaktive visninger. Den innebygde byggepistolvisningen har en uavhengig aktiveringskontroll. Posisjon per visning er normalisert 0–1, oppløsning er 64–2048 piksler per akse, skala er 0.1–2, opptaksfrekvens er 5–60/sek og lysstyrke er −3 til +3 EV. Aktuell byggekameraavstand er 5–50 m. Kamerainnstillinger brukes straks; meny-skjulte visninger oppdateres når du fortsetter. **Alle lagringer** endrer bare feltet som redigeres i globale og eksisterende lagrede profiler for kameraet, også gjeldende verden. **Denne lagringen** endrer bare gjeldende spillagringsprofil. Andre felt og kameraer forblir urørt.

**Bruk modens forslag** i Alle lagringer tilbakestiller kameraet på tvers av lagringer. **Bruk globale innstillinger** i Denne lagringen fjerner bare gjeldende overstyring. Innramming-/avstandstilbakestilling endrer bare de to feltene. Oppsettsendringer forhåndsvises frem til felles **Ferdig / Lås**; Avbryt forkaster ventende oppsetts-/HUD-endringer. Se [Smart Camera](no-Smart-Camera).

## Piler

- Vis eller skjul retningspiler.
- Aktiver bane-animasjon.
- Vis eller skjul X/Y/Z-etiketter.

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
