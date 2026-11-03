[English](Extend) · [Deutsch](de-Extend) · [Español](es-Extend) · [Français](fr-Extend) · [Italiano](it-Extend) · [日本語](ja-Extend) · [한국어](ko-Extend) · [Polski](pl-Extend) · [Português (Brasil)](pt-BR-Extend) · [Русский](ru-Extend) · [Türkçe](tr-Extend) · [简体中文](zh-Hans-Extend) · [繁體中文](zh-Hant-Extend) · [Български](bg-Extend) · [Magyar](hu-Extend) · [Norsk](no-Extend) · [Українська](uk-Extend) · [Tiếng Việt](vi-Extend) · [العربية](ar-Extend) · [فارسی](fa-Extend) · [ไทย](th-Extend)

> De felles skjermbildene viser det engelske grensesnittet.

# Utvidelse

Utvidelse brukes til å kopiere noe som allerede fungerer.

I stedet for å bygge enda en tom rekke sikter du på en eksisterende fabrikkmodul, og Smart! forhåndsviser neste kopi av modulen.

## Når du bør bruke Utvidelse

Bruk Utvidelse når du allerede har bygd:

- Én konstruktør med bånd og strøm.
- Én del av en smelterrekke.
- Én manifoldmodul.
- Én produksjonsblokk med rørtilkoblinger.

La deretter Smart! fortsette mønsteret.

## Grunnleggende bruk

1. Bygg én fungerende modul manuelt og velg samme bygningstype i byggepistolen.
2. Åpne **K → Utvidelse** og trykk **Velg kilde**.
3. Klikk den eksisterende kildebygningen i verden utenfor panelet. Kompatible kilder markeres mens du velger. **Escape** avbryter valget; klikk inne i panelet forblir i grensesnittet.
4. Kontroller kildenavn, fangede følgedeler og antall gjentakelser. Bruk **Endre retning** og plasseringskontrollene til å forme forhåndsvisningen.
5. Lukk panelet, kontroller foreslåtte kopier og materialkostnad, og avfyr så byggepistolen for å bygge normalt.

Å velge kilde bygger ingenting. Et bomklikk beholder forrige forhåndsvisning. Bytte av kilde eller en større ubygd plassering ber om bekreftelse før den forkastes. Den valgte kilden forblir festet for kontroll til plasseringen avbrytes, bygges eller oppskriften endres.

**Siktesnarvei:** med tilsvarende bygning valgt kan du sikte direkte på en eksisterende kilde for å starte Utvidelse automatisk. HUD identifiserer kilden og viser gjeldende paneltast for **Utvidelse**. Du kan fortsette å bruke snarveien uten å åpne fanen.

Fanen er tilgjengelig for kompatible fabrikkbygninger og Vannsamlere. Er den utilgjengelig, velg tilsvarende kildebygning først.

![Utvidelse-fanen identifiserer valgt kilde og fangede følgedeler ved siden av de felles plasseringskontrollene.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-panel.png)

**Utvidelse**-fanen viser valgt Smelter og dens fangede følgedeler. **Velg kilde** velger en annen samsvarende bygning; **Endre retning** endrer fortsettelsessiden. De eksisterende rutenett- og transformasjonskontrollene former foreslåtte kopier. Den solide kilden står på plass.

## Eksempel på vanlig Utvidelse

![Én aktiv Utvidelse-modul ved siden av den eksisterende Smelter-kilden, med kopierte bånd og transportbåndstøtter.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-regular.png)

Den solide Smelteren er den eksisterende kilden. Den cyanblå Smelteren, båndene og støttene er den foreslåtte kopien; HUD viser **Utvidelse 1×1**. Dette er en ubygd forhåndsvisning.

## Endre retning

Når Utvidelse er aktiv, veksler musehjulet utvidelsesretning så lenge ingen annen Smart-modustast holdes inne.

## Panel-, hjul- og tastaturkontroller

Start direkte via **K → Utvidelse → Velg kilde**, eller bruk siktesnarveien. Utvidelse-fanen gjenbruker plasseringskontrollene for rutenettantall, avstand og støttede transformasjoner. Du kan også bruke samme hjul-/talltastaturkontroller som [Rutenettskalering](no-Grid-Scaling). Uten en modifikatortast velger hjulet utvidelsesretningen. HUD identifiserer strekning/rekker og aktiv justering, slik at du kan kontrollere hva som endres før du bygger.

## Skalert Utvidelse

Skalert Utvidelse kombinerer Utvidelse med rutenettkontroller. Bruk den når du vil ha flere kopier eller flere rekker av samme modul.

Bruk X for strekningen, Y for flere rekker og **Z for vertikale lag**. Z-avstand justerer avstanden mellom etasjer. Hver etasje gjentar det fangede horisontale fabrikk- og logistikkoppsettet; Smart! kobler ikke automatisk bånd eller rør mellom etasjene.

Avstand, trinn og horisontal rotasjon kan forme resultatet. Kontroller hvert lag før du bygger.

### Eksempel på Skalert Utvidelse

![Tre aktive Skalert Utvidelse-moduler ved siden av samme eksisterende Smelter-kilde.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-scaled.png)

Samme kilde gir nå tre cyanblå modulkopier, inkludert transportbåndrutene og støttene deres. HUD viser **Utvidelse 3×1**, og materialkostnaden øker med antall kopier. Den solide kilden forblir på plass.

## Vannsamlere

[Vannsamlere](no-Water-Extractors) støtter horisontal Utvidelse og Gjenopprett. Hver kopi må bestå de samme kontrollene av vanndybde og terreng som ved skalering. Dette tillater ikke vertikale vannsamler-rutenett eller fri plassering av andre ressursutvinnere.

## Hva Utvidelse kopierer

Avhengig av kildemodulen og gjeldende støtte kan Utvidelse kopiere:

- Bygninger.
- Bånd og heiser.
- Splittere og samlere.
- Rør og kryss.
- Tilhørende gulv-, stabelbare, vegg- og takstøtter for transportbånd, og gulv-, stabelbare og veggstøtter for rør.
- Oppskrifter.
- Strømforbindelser.

Kontroller alltid forhåndsvisningen før bygging. Bare støttede, tilkoblede deler kopieres; objekter i nærheten inngår ikke automatisk i modulen. Kopier beholder fangede støtteposisjoner og valgte innstillinger.

Kopierte oppskrifter, Kraftskår og Somersløkker bruker lageret til spilleren som plasserer. Allerede installerte gjenstander beholdes; mangel på skår eller løkker kan gi en kopiert maskin færre installerte gjenstander.

På en spillervertet server holder en klients Utvidelse eller Gjenopprett sine innstillinger og byggetilstand adskilt fra vertens valgte forhåndsvisning. Begge spillere bør bruke samme Smart!-versjon.

## Kurver og ufullstendige operasjoner

En buet Utvidelse kan ikke plassere en modul tilbake på kilden eller en tidligere kopi. Hvis HUD rapporterer overlapp med en tidligere kopi, reduser antallet eller endre rotasjon, avstand eller trinn. Denne kontrollen forhindrer gjentatt modulplassering; det er ikke en generell kollisjonsdetektor.

Kopier dupliserer ikke last fra eksisterende transportbånd. Inspekter de angitte materialene og de resulterende tilkoblingene. Hvis en operasjon rapporterer ufullstendig utførelse, sjekk verden før du gjentar den; en allerede fullført del kan forbli.

## Kontroller det fangede oppsettet

Utvidelse bevarer de fangede ruteformene. Kontroller hele den tilkoblede modulen i tillegg til selve maskinen før du gjentar den: lange kilderør eller bånd kan krysse nabokopier når gjentakingsintervallet er for lite for oppsettet.

Se [Funksjonsgalleriet](no-Feature-Gallery) for eksempler på sammenkoblede fabrikkoppsett.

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
