[English](Smart-Upgrade) · [Deutsch](de-Smart-Upgrade) · [Español](es-Smart-Upgrade) · [Français](fr-Smart-Upgrade) · [Italiano](it-Smart-Upgrade) · [日本語](ja-Smart-Upgrade) · [한국어](ko-Smart-Upgrade) · [Polski](pl-Smart-Upgrade) · [Português (Brasil)](pt-BR-Smart-Upgrade) · [Русский](ru-Smart-Upgrade) · [Türkçe](tr-Smart-Upgrade) · [简体中文](zh-Hans-Smart-Upgrade) · [繁體中文](zh-Hant-Smart-Upgrade) · [Български](bg-Smart-Upgrade) · [Magyar](hu-Smart-Upgrade) · [Norsk](no-Smart-Upgrade) · [Українська](uk-Smart-Upgrade) · [Tiếng Việt](vi-Smart-Upgrade) · [العربية](ar-Smart-Upgrade) · [فارسی](fa-Smart-Upgrade) · [ไทย](th-Smart-Upgrade)

> De felles skjermbildene viser det engelske grensesnittet.

# Smart-oppgradering

Smart-oppgradering hjelper deg å erstatte eldre infrastruktur når du låser opp bedre nivåer.

Bruk den når du vil oppgradere mange bånd, heiser, rør eller strømstolper uten å erstatte dem én etter én manuelt.

## Hva den kan oppgradere

| Type | Støttet |
|------|-----------|
| Transportbånd | Ja, Mk1-Mk6 |
| Transportbåndheiser | Ja, Mk1-Mk6 |
| Rør | Ja, Mk1-Mk2 |
| Strømstolper | Ja, Mk1-Mk3 |
| Vegguttak | Ja, Mk1-Mk3 |
| Borerigger | Bare oppgradering; beholder grunnspillets ressursforekomst |
| Kraftmaster | Bare som sammenheng for skanning/gjennomgang |

## Grunnleggende arbeidsflyt

1. Åpne **K → Oppgradering** med en støttet bygning valgt. Bånd, rør og strømledninger kan åpne oppgaven direkte.
2. Velg skannemodus.
3. Skann nærliggende objekter eller et tilkoblet nettverk.
4. Velg type og målnivå — og eventuelt ett kildenivå ved nettverksskanning for å oppgradere bare det.
5. Kontroller materialkostnaden.
6. Kjør oppgraderingen.

Strømstolper og vegguttak åpner fortsatt det vanlige Smart-panelet når de velges, slik at de kan skaleres. For å oppgradere dem åpner du Smart-oppgradering fra en strømledning eller bruker skannemodusene.

## Skannemoduser

Smart-oppgradering kan skanne:

- En radius rundt deg.
- Hele kartet med radius `0`.
- Et tilkoblet nettverk fra et startbyggeobjekt.

Nettverksgjennomgang er nyttig når du vil oppgradere én båndlinje, rørlinje eller ett strømnett uten å berøre andre ting i nærheten. For **Nettverk** trykker du **Velg mål** og klikker ønsket byggeobjekt i verden utenfor panelet. Panelet slipper ikke klikk gjennom. Ett målklikk fullfører valget; Escape avbryter. Et ugyldig treff beholder forrige mål. Et nytt mål tømmer forrige skanning og kostnad, så skann igjen før oppgradering. Valgt nivå i hånden bestemmer ikke målnettverket. Gjennomgangen følger rør gjennom kryss og T-kryss og oppdateres etter en oppgradering.

## Målretting mellom nivåer

En nettverksskanning viser nivåene som finnes i den tilkoblede strekningen og lar deg velge hvilke som skal oppgraderes:

- Klikk et bestemt nivå — for eksempel **Mk.2** — for å oppgradere **bare** det til målnivået. Gjør Mk.2-bånd til Mk.3 og la Mk.4 være urørt.
- Velg **Alle nivåer** for å endre alle avvikende bånd-, heis- eller rørnivåer til valgt mål. Dette kan oppgradere noen nivåer og nedgradere andre i samme kjøring.

Dette tilsvarer nivåkontrollen radiusskanning allerede hadde.

## Nedgradering av logistikk

Velg et lavere opplåst målnivå for å nedgradere bånd, transportbåndheiser eller rør. En bestemt kildenivårad endrer bare det nivået; **Alle nivåer** endrer hvert avvikende logistikknivå i det valgte nettverket.

Strømstolper og vegguttak kan fortsatt bare oppgraderes, også når Alle nivåer velges. Nedgraderinger bruker samme beregning av erstatningskostnad og refusjon som nedenfor.

## Kostnader og refusjoner

Smart-oppgradering beregner kostnaden for den nye delen og trekker fra refusjonen for den gamle. Den bruker lageret ditt og sentrallageret etter dine vanlige innstillinger.

Hvis refusjonen gir overskudd du ikke har plass til, kan Smart! opprette en demonteringskasse i nærheten.

## Behold demonteringsgrupper

**Bevar demonteringsgrupper** er på som standard. Støttede erstatninger beholder den opprinnelige Smart-gruppen, også grupper med bare én bygning. Grunnspillets eierskap i en Byggeplanmaker beholdes. Slår du valget av, hopper Smart over overføring av medlemskap; det fjerner ikke medlemskap grunnspillets erstatning allerede bevarer.

Borerigger og strøm-/kapasitetstyper kan bare oppgraderes. Logistikknedgradering er tilgjengelig for bånd, heiser og rør. En avvist erstatning eller manglende ressurser lar originalen stå.

## Advarsel om transportbånd

Smart! koordinerer erstatning av bånd og heiser med spillets eget eierskap til transportbånd og vareoverføring. Eksisterende last tilhører erstatningsoperasjonen; den må ikke dupliseres eller forkastes. En feilet forhåndskontroll lar originalen være urørt. Når konstruksjonen har startet, er en ufullstendig eller avbrutt operasjon ikke et løfte om full tilbakerulling. Hvis Smart! rapporterer ufullstendig utførelse, inspiser resultatet og behold spillloggen før du prøver igjen. En lagring/lasting er ikke en garantert reparasjon.

## Eksempler fra spillet

![Et valgt Radius-resultat viser målnivå og materialoppgjør før Oppgradering.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/upgrade-materials.png)

Et valgt Radius-resultat viser målnivå og materialoppgjør før Oppgradering.

![Nettverksoppgradering har et valgt, eksisterende bånd og utfylte skanneresultater. Skanning bruker ingen materialer.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/upgrade-network.png)

Nettverksoppgradering har et valgt, eksisterende bånd og utfylte skanneresultater. Skanning bruker ingen materialer.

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
