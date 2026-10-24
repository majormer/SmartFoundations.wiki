[English](Troubleshooting) · [Deutsch](de-Troubleshooting) · [Español](es-Troubleshooting) · [Français](fr-Troubleshooting) · [Italiano](it-Troubleshooting) · [日本語](ja-Troubleshooting) · [한국어](ko-Troubleshooting) · [Polski](pl-Troubleshooting) · [Português (Brasil)](pt-BR-Troubleshooting) · [Русский](ru-Troubleshooting) · [Türkçe](tr-Troubleshooting) · [简体中文](zh-Hans-Troubleshooting) · [繁體中文](zh-Hant-Troubleshooting) · [Български](bg-Troubleshooting) · [Magyar](hu-Troubleshooting) · [Norsk](no-Troubleshooting) · [Українська](uk-Troubleshooting) · [Tiếng Việt](vi-Troubleshooting) · [العربية](ar-Troubleshooting) · [فارسی](fa-Troubleshooting) · [ไทย](th-Troubleshooting)

# Feilsøking

For flere vanlige spørsmål fra Discord og utgivelseshistorien, se [Vanlige spørsmål](no-FAQ).

## Smart!-kontrollene gjør ingenting

Kontroller:

- Du holder byggepistolen.
- Du har et aktivt byggehologram.
- Smart!-kontrollene har fortsatt taster under Innstillinger > Tastebindinger > «Smart!-modkontroller».
- Du skriver ikke i et søkefelt eller annet grensesnitt.
- Smart!-moden er aktivert.

Standard paneltast: `K`.

## Musehjulet roterer i stedet for å skalere

Det er forventet når ingen Smart-modus er aktiv. Smart! lar musehjulet styre vanlig rotasjon med mindre du holder en Smart-modifikator eller modustast.

For å skalere med musehjulet:

- Hold inne `X` for X.
- Hold inne `Z` for Y.
- Hold inne `X + Z` for Z.

For å justere transformasjoner med musehjulet:

- Hold `;` for Avstand.
- Hold `I` for Trinn.
- Hold `Y` for Forskyvning.
- Hold `,` for Rotasjon.

## Auto-tilkobling hoppet over noe

Auto-tilkobling hopper over forbindelser den ikke kan lage trygt.

Da viser Smart!-HUD et kort sammendrag mens du sikter — for eksempel *«2 båndforbindelser hoppet over: for bratt»* — slik at du ser at noe mangler og hvorfor. Noen Auto-tilkoblingsveier utelater den ugyldige forbindelsen; arbeidsflyter som krever en fullstendig validert rute kan blokkere hele plasseringen. Les gjeldende forhåndsvisningsmelding og kostnad.

Bånd og rør kan kobles der spillet selv ville tillatt manuell plassering, så «for bratt» eller «ugyldig form» vises nå bare når båndet eller røret faktisk ikke kan føres — ikke bare fordi koblingene har en vrien vinkel. Hvis en forbindelse hoppes over, ville samme manuelle bånd eller rør vanligvis heller ikke kunne bygges.

Vanlige grunner:

- Auto-tilkobling er av.
- Nivåinnstillingen er feil.
- Koblingen er **for langt** unna.
- Båndet er **for bratt** til å bygges (spillet ville selv avvist det).
- Båndformen er **ugyldig** (den førte kurven kan ikke bygges).
- Koblingsretningen er inkompatibel.
- En **bane** mellom fordelere kunne ikke fullføres.
- Strømstolpen har ingen ledige tilkoblingsplasser.

Hvis en forbindelse hoppes over som for bratt eller for lang, kan det ofte hjelpe å flytte rutenettet litt lenger fra bygningen eller redusere høydeforskjellen mellom nivåene. Prøv et mindre testoppsett for å se hvilken del som skaper problemer i forhåndsvisningen.

## Utvidelse starter ikke

Kontroller:

- Utvidelse er aktivert.
- Du sikter på en eksisterende kildebygning.
- Du holder et samsvarende byggeobjekt.
- Det er plass i retningen Smart! prøver å utvide.
- Du har ikke dobbelttrykket `Num 0` for å deaktivere Smart Auto-tilkobling og Utvidelse for økten.

## Smart-oppgradering virker fastlåst eller risikabel

Ved store bånd- og heisoppgraderinger, vent et øyeblikk etter at oppgraderingen er ferdig. Transportbåndnettverk kan trenge tid til å stabiliseres.

Hvis diagnostikken fortsatt ser dårlig ut etter en svært stor oppgradering, lagre og last på nytt før du forsøker flere reparasjoner.

## Gang er utilgjengelig når jeg holder et rør eller bånd

Lukk panelet, velg tilsvarende **stabelbare støtte**, sikt mot et åpent eksisterende endepunkt, og åpne **K → Gang** igjen. Kontroller Gjenoppta-sammendraget. Ikke plasser ny startstøtte først. Vegg-/gulvfester og tvetydige eller opptatte endepunkter kan ikke starte et gjenopptatt linjeoppsett. Se [Smart Gang](no-Smart-Walking).

## Kameraets Aktivert-valg eller oppsett virker uendret

Grunnspillets menyer skjuler kamerabildene. Fortsett etter endring av Aktivert. I Camera 2.0 omfatter en eksplisitt **Alle lagringer**-endring lagrede overstyringer for gjeldende verden; velg **Denne lagringen** for et lokalt unntak. Menyinnstillinger lagres umiddelbart, mens dratte oppsetts-/HUD-endringer krever **Ferdig / Lås**. Felles Avbryt forkaster ventende oppsettsendringer. Disse innstillingene krever ikke ny lasting av verden.

## Rapportere feil

Ta med dette når du rapporterer en feil:

- Hva du prøvde å bygge.
- Navnet på byggeobjektet.
- Rutenettstørrelsen.
- Hvilken Smart-funksjon som var aktiv.
- Om Auto-tilkobling eller Utvidelse var involvert.
- Enkeltspiller eller flerspiller.
- Vert eller klient i flerspiller.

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
