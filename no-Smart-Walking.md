[English](Smart-Walking) · [Deutsch](de-Smart-Walking) · [Español](es-Smart-Walking) · [Français](fr-Smart-Walking) · [Italiano](it-Smart-Walking) · [日本語](ja-Smart-Walking) · [한국어](ko-Smart-Walking) · [Polski](pl-Smart-Walking) · [Português (Brasil)](pt-BR-Smart-Walking) · [Русский](ru-Smart-Walking) · [Türkçe](tr-Smart-Walking) · [简体中文](zh-Hans-Smart-Walking) · [繁體中文](zh-Hant-Smart-Walking) · [Български](bg-Smart-Walking) · [Magyar](hu-Smart-Walking) · [Norsk](no-Smart-Walking) · [Українська](uk-Smart-Walking) · [Tiếng Việt](vi-Smart-Walking) · [العربية](ar-Smart-Walking) · [فارسی](fa-Smart-Walking) · [ไทย](th-Smart-Walking)

> De felles skjermbildene viser det engelske grensesnittet.

# Smart Gang

Gang lager en sammenkoblet rute, ett segment om gangen. Bruk den til parallelle transportbånd, rør, hyperrør, jernbanespor og Kjøretøybaner. Den forhåndsviser ruten før bygging og krever vanlige materialer for nye deler.

![Rørgang med tre baner, sving og stigning på en ryddig plattform](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-bus.png)

## Start en ny rute

1. Velg en **Stabelbar beltestøtte**, **Stabelbar rørstøtte** eller **Stabelbar hyperrørstøtte** for den aktuelle typen. For skinner eller Kjøretøybaner velger du tilsvarende byggeobjekt fra grunnspillet.
2. Sikt mot en gyldig startplassering og åpne **K → Gang**. Rene rutebyggeobjekter åpner denne oppgaven direkte.
3. Legg til og styr segmenter. Kontroller hele forhåndsvisningen og avfyr byggepistolen for å bygge.

## Gjenoppta eksisterende parallelle linjer

Et rør eller bånd alene er ikke inngangspunktet. **Velg tilsvarende stabelbare støtte**, selv når du vil fortsette fra et eksisterende rør eller bånd.

1. Lukk panelet og velg støtten.
2. Sikt på et **åpent endepunkt** på den eksisterende linjen, eller dens kompatible stabelbare støtte ved endepunktet.
3. Åpne **K → Gang** uten å plassere en ny startstøtte.
4. Kontroller **Gjenoppta**-sammendraget: baner, nivåer og avstand skal beskrive linjene du ville fortsette.
5. Forleng den nye ruten og kontroller forbindelsene før bygging.

Smart kan kjenne igjen et regelmessig tverrsnitt som fire linjer ved siden av hverandre, et 3×3-oppsett eller et kompatibelt manuelt plassert rutenett. Starten må være horisontal, og endene må være åpne og entydige. Vegg-/gulvfester er utelukket. Et opptatt endepunkt eller uregelmessig oppsett er ikke et gyldig mål for gjenopptak. Fortsettelsen kan stige etter den horisontale starten.

Eksisterende linjer og støtter blir stående; du betaler bare for nytt byggverk.

## Legg til baner og arbeid bakover

Øk antall baner eller nivåer i det gjenopptatte oppsettet for å legge til flere linjer. Gjenoppta for eksempel fire baner og øk til seks: de fire opprinnelige forblir intakte, mens Smart legger til manglende startstøtter og nye rutedeler for de ekstra banene. Utvidelsen er ikke begrenset til to ekstra baner.

Etter bygging kan du gjenoppta fra den åpne starten av en ekstra bane og gå bakover mot kilden. Transportbåndflyt bevares per bane, også i oppsett der båndene går i motsatte retninger. Kontroller flytpilene; det å gå motsatt vei må ikke snu transportretningen til et eksisterende bånd.

## Styr og rediger

| Kontroll | Gang-handling |
|---|---|
| Fremrykning / Skalering X | Legg til segment; reduser for å fjerne siste segment |
| Skalering Y / Z | Juster baner / nivåer der det støttes |
| Avstand | Segmentets fremrykningsavstand |
| Rotasjon | Sving |
| Trinn | Stig eller synk |
| Forskyvning | Flytt sidelengs |

Se [Kontroller](no-Controls) for standardvalg. Gang er **segmentrelativ**; spillerrelativ skalering endrer ikke betydningen av disse rutekontrollene. Smart Camera kan følge det fremste segmentet mens du blir ved starten.

Gang-fanen viser hvert segments **Fremrykning, Sving, Stigning, Forskyvning** og **Forhåndsvis utgang**-retning. Rediger et tidligere segment for å forme resten av forhåndsvisningen på nytt. Når **Bruk segmentendringer umiddelbart** er av, venter synlige verdier på Bruk. Tilkoblingsvalg som nivå, ruteføring og støttede flyt-/stilvalg er direkte og merket separat.

![Segmenttabell for Gang, forhåndsvisningsretning og direkte tilkoblingsvalg](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-segments.png)

## Regler for hver type

- Bånd beholder grunnspillets flyt-, spenn- og hellingsgrenser. Bruk heiser separat der et bånd ikke kan stige.
- Rør og hyperrør følger sine egne ruteføringsgrenser fra grunnspillet. De har ikke vareflytretning som transportbånd.
- Jernbanekurver bruker ruteføring som i grunnspillet, og **maksimum 100 m gjelder hele den buede skinnen**, ikke bare rettlinjet avstand mellom endene. Forkort svingen eller del den i flere segmenter ved behov. Separate linjer beholder separate stoppbukker.
- Kjøretøybaner er retningsbestemte ruter. Koble riktig ledig ende og bruk riktig kjøreretning. For å teste en ferdig rute med et kjøretøy må du sørge for nødvendige stasjonstilkoblinger, drivstoff, strøm og kjøreplan; en synlig bane alene er ikke en fungerende transporttjeneste.

## Bygg eller avbryt

Avfyr for å bygge den nye ruten. Manglende materialer, endrede endepunkter eller et ugyldig segment hindrer bygging; korriger forhåndsvisningen før du prøver igjen. Avbryt eller legg bort pistolen for å forkaste en ubygd rute. Oppgavebytte varsler når ruten ville gå tapt.

Gang forhåndsviser lokalt, mens byggingen kontrolleres av den autoritative spillinstansen i flerspiller. Eksisterende ruteobjekter forblir vanlige Satisfactory-bygninger. Se [Kompatibilitet og flerspiller](no-Compatibility-and-Multiplayer).

## Eksempler på transportforhåndsvisning

![En kurve og innkjøring med Jernbane-Gang på en ryddig plattform.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/rail-walking.png)

En kurve og innkjøring med Jernbane-Gang på en ryddig plattform.

![En hevet sidevisning skiller det rette kjøretøybanesegmentet fra den buede fortsettelsen.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vehicle-walking.png)

En hevet sidevisning skiller det rette kjøretøybanesegmentet fra den buede fortsettelsen.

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
