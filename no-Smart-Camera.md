[English](Smart-Camera) · [Deutsch](de-Smart-Camera) · [Español](es-Smart-Camera) · [Français](fr-Smart-Camera) · [Italiano](it-Smart-Camera) · [日本語](ja-Smart-Camera) · [한국어](ko-Smart-Camera) · [Polski](pl-Smart-Camera) · [Português (Brasil)](pt-BR-Smart-Camera) · [Русский](ru-Smart-Camera) · [Türkçe](tr-Smart-Camera) · [简体中文](zh-Hans-Smart-Camera) · [繁體中文](zh-Hant-Smart-Camera) · [Български](bg-Smart-Camera) · [Magyar](hu-Smart-Camera) · [Norsk](no-Smart-Camera) · [Українська](uk-Smart-Camera) · [Tiếng Việt](vi-Smart-Camera) · [العربية](ar-Smart-Camera) · [فارسی](fa-Smart-Camera) · [ไทย](th-Smart-Camera)

> De felles skjermbildene viser det engelske grensesnittet.

# Spillerveiledning for Smart Camera 2.0

> **Upublisert utkast.** Klargjort for den samordnede Smart! 35.0.0-utgivelsen. Denne kandidaten er ikke kompatibel med gjeldende Smart!-pakke på SMR. Smart Camera kan fungere alene; den samordnede Smart!-versjonen er 35.0.0.

Smart Camera gir deg ekstra visninger mens du bygger. Den følger et vanlig hologram uten Smart!, tar imot innramming av rutenett/front fra Smart når en kompatibel Smart! er aktiv, og lar andre moder levere uavhengige kameravisninger. Den endrer ikke plasseringstillatelser, ressurskostnader eller bygningsdata i verden.

## Kom i gang

1. Last et spill og velg et vanlig byggeobjekt med byggepistolen. Den innebygde visningen følger hologrammet; transportbåndheiser bruker endepunktvisningen.
2. Når en kompatibel Smart! er installert og aktiv, leverer Smart sin build-preview-visning. Likeverdige standard-/Smart-visninger vises ikke dobbelt.
3. Åpne **Moder → Smart! Camera** for å stille inn den innebygde visningen og registrerte kameraer. Andre moders visningsnavn/kameraer kommer automatisk etter registrering i den lastede verdenen; du trenger ikke skrive ID-er eller lage profil manuelt.
4. Deaktiver **Innebygd byggepistolvisning** hvis du bare vil ha kameraer fra andre moder. Registrerte visninger har egne Aktivert-kontroller.

### Innebygd visning med Smart!-hjelpen avslått

![Den innebygde visningen i Smart Camera følger ett Stor vifte-hologram mens byggehjelpen i Smart! er slått av.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-built-in.png)

Den innebygde visningen i Smart Camera følger ett Stor vifte-hologram mens byggehjelpen i Smart! er slått av.

I dette eksemplet er Smart! installert, men hjelpen for økten er deaktivert. Den innfelte visningen leveres av Smart Camera selv, ikke av rutenettkameraet til Smart!. Velg bygningen på nytt etter at du slår av hjelpen.

## Kontroller

| Standardkontroll | Handling |
|---|---|
| `[` | Veksle vinkelen til det aktive byggekameraet, inkludert Av |
| Hold `]` + musehjul | Juster byggekameraavstand; rull opp for nærmere, ned for lenger unna |
| `F8` | Åpne direkte Redigeringsmodus for oppsett |
| Dra tittellinjen til en visning | Flytt den registrerte visningen |
| Dra et L-formet hjørne | Endre størrelsen på den registrerte visningen |
| **Ferdig / Lås** | Lagre ventende oppsettsendringer og gå tilbake til bygging |

Endre de tre Camera-handlingenes taster under grunnspillets **Innstillinger → Tastebindinger → Smart! Camera-kontroller**. Kontrollene krever ikke talltastatur. Utenfor Redigeringsmodus fanger visningen ikke vanlige byggeklikk. Moder som leverer absolutte kameraposisjoner eier sine siktekontroller; Cameras byggevinkel-/zoomtaster erstatter dem ikke.

## Vinkler og heiser

Byggemodusene er **Venstre45, Front45, Høyre45, Bak45, Ovenfra, Forover vannrett** og bare for heiser **Periskop**; **Av** skjuler byggevisningen. Periskop ser utover fra valgt transportbåndheisende og hjelper deg å kontrollere retning og justering mens du stiller høyden. Den hoppes over når du veksler en vanlig forhåndsvisning uten heis. Justerbar byggekameraavstand er 5–50m.

En eksplisitt vinkeloverstyring kan erstatte automatisk heisinnramming. For å gjenopprette automatikk uten å miste oppsettet velger du **Bruk modens innramming og avstand** i vinkelmenyen for alle lagringer, eller **Bruk global innramming og avstand** for denne lagringen. Endring av oppsett alene bevarer arvet innramming og avstand.

## Flytt og endre størrelsen på visninger

Trykk **F8** mens en visning er synlig. Hver aktive visning får sin mod-/kameratittel og fire hjørnehåndtak. Dra den dit den hjelper byggingen; slipp for å avslutte forhåndsvisningsbevegelsen. Kameraets verdensposisjon og hologrammets plassering er uavhengige av overleggets rektangel på skjermen.

![Tittellinje og størrelseshåndtak for direkte oppsettsredigering](https://raw.githubusercontent.com/majormer/SmartCamera/master/docs/images/2.0/edit-mode.png)

Redigeringen bruker sist valgte omfang **Alle lagringer / Denne lagringen**, først Alle lagringer. Velg **Alle lagringer / Denne lagringen** i redigeringen, eller velg omfanget i Camera-innstillinger før **Rediger visningsoppsett etter Fortsett**. Endret redigeringsomfang beholder gjeldende forhåndsvisninger. En eksplisitt Alle lagringer-endring omfatter denne lagringen og alle andre eksisterende lagrede profiler for kameraet. Flytting eller størrelsesendring med Alle lagringer valgt oppdaterer posisjon og størrelse i disse profilene. Andre innstillinger, som lysstyrke eller Aktivert, beholder egne verdier. Velg Denne lagringen for å endre oppsett bare i denne verdenen. Trykk **Ferdig / Lås** for å lagre alle ventende endringer, eller **Avbryt** / Escape for å forkaste dem. Med Smart! installert fullfører samme Ferdig/Lås og Avbryt også forhåndsvisningen av HUD-utseendet; HUD-valgene gjelder fortsatt på tvers av lagringer. F8 på nytt lagrer og avslutter. Inaktive visninger blir i innstillingene, men trenger et aktivt motiv for å vises i direkte oppsettsredigering.

## Innstillinger og lagring

Registrerte kameraer viser **Aktivert**, **Aktiv/Inaktiv**, skjerm-X/Y, bredde/høyde, skala, oppdateringsfrekvens og lysstyrke. Aktuelle byggevisninger viser også vinkel og avstand. Verdier brukes direkte og lagres umiddelbart; verdenen trenger ikke lastes på nytt.

| Innstilling | Betydning og område |
|---|---|
| Posisjon X / Y | Normalisert skjermposisjon 0–1 fra øvre venstre hjørne |
| Bredde / høyde | Gjengivelsesmål på 64–2048 piksler per akse |
| Skala | Visningsskala 0.1–2; faktisk skjermstørrelse er dimensjoner × skala |
| Oppdateringsfrekvens | 5–60 opptak/sek; 20 er anbefalt standard |
| Lysstyrke | -3 til +3 EV; positive verdier gjør bildet lysere. Reduser hvis bildet virker utvasket. |
| Visningsavstand til bygning | 500–5000 cm (5–50m), når modden som bruker kameraet, bruker bygningsvinkler |

Start med forslagene fra forbrukermoden, og juster bare det du trenger. Høyere oppløsning, oppdateringsfrekvens og flere aktive visninger kan øke gjengivelseskostnaden.

**Alle lagringer** bruker det redigerte feltet globalt og på kameraets eksisterende lagrede overstyringer. Deaktivering under Alle lagringer slår for eksempel også av kameraet i gjeldende verden, selv om du tidligere lagret et oppsett der. Endret lysstyrke overskriver ikke vindusplasseringer, og endret plassering aktiverer ikke et deaktivert kamera. **Denne lagringen** redigerer bare profilen til lastet spillagring; andre lagringer og globale verdier berøres ikke. Senere endringer bruker omfanget du velger eksplisitt. Valgene er lokale for din installasjon/spiller; de er ikke replikerte innstillinger for alle på serveren. Et lagringsnavn er ikke identitetsnøkkelen, så ikke gi filer nytt navn for å administrere Camera-profiler.

**Bruk modens forslag** under Alle lagringer nullstiller hele kameraprofilen på tvers av lagringer, inkludert lagrede overstyringer. **Bruk globale innstillinger** under Denne lagringen fjerner bare denne lagringens overstyring. Andre kameraer endres ikke. Arvevalget for innramming/avstand nullstiller bare disse to kontrollene og beholder oppsettet. Eldre numeriske profiler beholder sine eksplisitte innstillinger til de justeres eller nullstilles.

## Flere moder

Hver mod kan registrere flere kameraer med stabile streng-ID-er med navnerom. Lesbare mod- og kameranavn er synlige også når visningen er inaktiv. Manglende motiv, deaktivert visning eller åpen meny kan gjøre den inaktiv uten å fjerne innstillingsoppføringen.

Det medfølgende **Space Elevator Camera**-eksemplet bruker `SpaceElevatorCamera:player-look`. Utgangspunktet holder seg over grunnspillets Romheis; spillerens rotasjon dreier visningen gjennom 360°, og blikk opp/ned endrer helningen. Spillerbevegelse flytter den ikke. Ingen romheis betyr ingen gjengitt eksempelvisning. Dette er en separat eksempelforbruker, ikke innebygd Camera-oppførsel eller en avhengighet av Smart!.

![Layoutredigeringen viser to uavhengige visninger: byggeforhåndsvisningen til Smart! og Space Elevator Camera. Tittellinjene og hjørnehåndtakene markerer visningene som redigeres.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-multiple-views.png)

Layoutredigeringen viser to uavhengige visninger: byggeforhåndsvisningen til Smart! og Space Elevator Camera. Tittellinjene og hjørnehåndtakene markerer visningene som redigeres.

Den lille byggevisningen holder de to vifteforhåndsvisningene i bildet, mens den uavhengige Romheis-visningen ser utover en annen del av verden. Flytt og endre størrelsen på hvert vindu separat i redigeringsmodus; **Ferdig / Lås** lagrer det valgte oppsettet.

## Menyer, flerspiller og feilsøking

Grunnspillets pause-/samhandlingsmenyer skjuler bildene og stanser opptak. Fortsett gjenoppretter aktuelle visninger. Redigeringsmodus er et bevisst unntak, slik at du kan justere visningsrammene mens kameraene er aktive.

Gjengivelse skjer på hver lokal klient, både alene og i flerspiller; en dedikert server gjengir ikke disse visningene. Bruk samsvarende utgitte pakker som modbehandleren krever. Vanlige lagringer kan fortsatt brukes uten Camera eller Smart!.

Hvis ingen visning kommer opp, kontroller den lastede verdens registreringsliste, Aktivert-status, innebygd bryter, aktivt motiv og vinkel (Av skjuler en byggevisning). Er heisinnrammingen uventet, gjenopprett arv av innramming/avstand. Hvis en forbrukermods kamera forsvinner, har den kanskje ikke et gyldig motiv lenger. Maskinvarespesifikke rapporter om svart oppstart og eldre rapporter om siste bygning følges separat; veiledningen lover ikke at alle rapporterte grafikk-/nettverksproblemer er løst.

Utviklere: se [veiledningen for forbruker-API](no-Smart-Camera-Integration) og [hele eksempelpluginen](https://github.com/majormer/SmartCamera/tree/master/docs/examples/SpaceElevatorCamera).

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
