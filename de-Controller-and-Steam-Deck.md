[English](Controller-and-Steam-Deck) · [Deutsch](de-Controller-and-Steam-Deck) · [Español](es-Controller-and-Steam-Deck) · [Français](fr-Controller-and-Steam-Deck) · [Italiano](it-Controller-and-Steam-Deck) · [日本語](ja-Controller-and-Steam-Deck) · [한국어](ko-Controller-and-Steam-Deck) · [Polski](pl-Controller-and-Steam-Deck) · [Português (Brasil)](pt-BR-Controller-and-Steam-Deck) · [Русский](ru-Controller-and-Steam-Deck) · [Türkçe](tr-Controller-and-Steam-Deck) · [简体中文](zh-Hans-Controller-and-Steam-Deck) · [繁體中文](zh-Hant-Controller-and-Steam-Deck) · [Български](bg-Controller-and-Steam-Deck) · [Magyar](hu-Controller-and-Steam-Deck) · [Norsk](no-Controller-and-Steam-Deck) · [Українська](uk-Controller-and-Steam-Deck) · [Tiếng Việt](vi-Controller-and-Steam-Deck) · [العربية](ar-Controller-and-Steam-Deck) · [فارسی](fa-Controller-and-Steam-Deck) · [ไทย](th-Controller-and-Steam-Deck)

# Controller & Steam Deck (Experimentell)

> ⚠️ **Experimentell / Community-Beitrag.** Smart! wurde für Tastatur + Maus entwickelt und
> hat keine offiziellen Controller-*Belegungen* – du belegst seine Tasten mit **Steam Input**
> (Steam's Editor für spielbezogene Controller-Layouts). Ab **34.2.0** bietet die Mod eine Einstellung,
> die für Controller gemacht ist: **Tippen zum Umschalten der Transformationsmodi** (siehe unten),
> die es einem Steam Input Radialmenü ermöglicht, die Modi von Smart! nativ
> zu steuern. Feedback und bessere Layouts sind im [Discord](https://discord.gg/SgXY4CwXYw) #help-Kanal sehr willkommen.

## Warum dies ohne Konflikte funktioniert

Der Baumodus im Satisfactory-Grundspiel nutzt nur die **Aktionsknöpfe, Trigger, das Steuerkreuz und die Sticks**.
Er lässt die nützlichsten Oberflächen des Steam Deck **komplett frei**: beide **Trackpads**, alle vier
**Rückseitigen Paddel** (L4/L5/R4/R5) und **Gyro**. Lege jede Smart!-Belegung auf diese ungenutzten Oberflächen und
lass die nativen Knöpfe in Ruhe, und Smart! fügt **null Konflikte** mit normalem Bauen und Bewegen hinzu.

> Wenn du jemals siehst, dass native Controller-Aktionen nach dieser Einrichtung "kaputtgehen", liegt es fast immer daran,
> dass ein *nativer* Knopf in Steam Input neu belegt wurde – nicht an der Mod. Behalte ABXY / Trigger / Steuerkreuz
> auf ihren Standardwerten und füge Smart!-Belegungen nur zu den Trackpads, Paddeln und Gyro hinzu.

## Die wichtigste Belegung: das Smart-Panel

Das wirksamste, was du tun kannst, ist, **einen Knopf dem Smart-Panel** zuzuweisen (Standardtaste `K`).
Das Panel ist ein vollständiges Bildschirmformular, das du mit dem Stick + `A` navigierst, und es zeigt **jede** Smart!-Funktion
– alle Skalierungsachsen, Abstand, Stufen, Versatz, Drehung, Rezept, Wiederherstellen und Umschalter –
**ohne dass du überhaupt eine Taste halten musst**. Wenn du nichts anderes tust, macht allein dies Smart! auf einem Controller nutzbar.

## Smart! 35 Aufgaben-Navigation

Die gleiche `K`-Belegung öffnet nun das gemeinsame Fenster für Skalierung / Gehen / Upgrade / Wiederherstellen. Die verfügbaren Aufgaben hängen vom gehaltenen Gebäude ab. Halte eine Zeigerbelegung für Aufgaben-Tabs, numerische Steuerelemente und die kleinen Hilfe-Buttons bereit. Belege `F8`, wenn du den HUD/Kamera-Layout-Editor möchtest. Diese Ergänzungen ersetzen nicht dein bestehendes Steam Input Layout; die Controller-Nutzung bleibt experimentell.

## Empfohlenes Steam Deck Layout

| Oberfläche | Smart!-Belegung |
|---|---|
| **R5** (hinterer Paddle) | **Smart-Panel** — Tastatur `K` (voller Funktionszugriff) |
| **L4** (halten) | X-Achsen-Modifikator — Tastatur `X` halten |
| **L5** (halten) | Y-Achsen-Modifikator — Tastatur `Z` halten |
| **L4 + L5** (beide halten) | Z-Achse — `X`+`Z` zusammen |
| **R4** (halten) | Massen-Demontage — `Left Ctrl` halten |
| **Rechtes Trackpad – Wischen** | Mausrad-Emulation → passt die gehaltene Achse / den aktiven Modus an (und Vanilla-Drehen, wenn kein Modus aktiv ist) |
| **Linkes Trackpad – radial** | Der Ziffernblock: `Num 8`/`Num 5` (X ±), `Num 6`/`Num 4` (Y ±), `Num 9`/`Num 3` (Z ±), `Num 0` (Achse wechseln), `Num 1` (Pfeile umschalten) |
| **Rechtes Trackpad – Klick** | Radialmenü „Smart-Modi“: `;` `I` `Y` `,` `U` — aktiviere **Modi durch Tippen umschalten**, damit jede Auswahl den Modus festlegt (siehe unten) |
| **Gyro** *(optional)* | Mauszeigersteuerung für präzises Zielen mit dem FICSIT-Bauwerkzeug |

Mit nur den Paddles + zwei Trackpads erhältst du: alle diskreten Skalierungen (linkes Pad radial), kontinuierliche
Skalierung (Paddle + rechtes Pad-Rad), Achsenwechsel, Pfeilumschaltung, Massen-Demontage und — über das Panel
auf R5 — buchstäblich alles andere. Native Bewegungs-/Bausteuerung bleibt auf den normalen Tasten.

## Schritt-für-Schritt-Einrichtung (Steam Input)

1. Wähle in Steam Satisfactory → **⚙ (Controller-Einstellungen)** → **Layout bearbeiten**.
2. Beginne mit der integrierten **Gamepad**-Vorlage, damit native Bausteuerung erhalten bleibt.
3. Aktiviere **Hintergriff-Tasten** für den Bausatz.
4. Weise die Paddles zu: **R5** → `K`; **L4** → `X` (halten); **L5** → `Z` (halten); **R4** → `Left Ctrl`
   (halten). (L4 + L5 gleichzeitig gedrückt sendet automatisch `X`+`Z` = die Z-Achse.)
5. **Linkes Trackpad** → füge ein **Radialmenü** hinzu, 8 Elemente, gebunden an `Num 8`, `Num 5`, `Num 6`, `Num 4`,
   `Num 9`, `Num 3`, `Num 0`, `Num 1`. Beschrifte sie X+, X−, Y+, Y−, Z+, Z−, Achse wechseln, Pfeile.
6. **Rechtes Trackpad** → stelle das **Berührungs**-Verhalten auf **Mausrad** (dies steuert live Skalierung und
   Wertänderungen). Optional stelle das **Klick**-Verhalten auf ein zweites Radialmenü für Modi (siehe unten).
7. *(Optional)* stelle **Gyro** auf "Als Maus", hinter einer Taste oder Trackpad-Berührung gesperrt, für präzises Zielen.
8. **Speichern**, und wenn du möchtest, **Exportieren/Veröffentlichen** als Community-Layout, damit andere es übernehmen können.

## Transformationsmodi auf einem Controller: Durch Tippen umschalten

Smart!s Transformations**modi** — Abstand (`;`), Stufen (`I`), Versatz (`Y`), Drehung (`,`),
Rezept (`U` auf einer Fabrik) — sind normalerweise **Halten-zum-Aktivieren**: du hältst die Taste, während du scrollst.
Eine Steam Input Radialauswahl ist ein momentanes *Tippen*, also kann ein Radialmenü keine Taste für dich halten. Das
ist der Zweck der Einstellung **Modi durch Tippen umschalten** *(Mods → Smart! →
Gebäudeverhalten, standardmäßig aus; hinzugefügt in 34.2.0 —
[Issue #482](https://github.com/majormer/SmartFoundations/issues/482))*.

Mit der Einstellung **ein**:

- **Tippe eine Modus-Taste einmal** → der Modus wird **eingeschaltet** und bleibt an. Scrolle das rechte Trackpad
  (Mausrad), um anzupassen; das `Num 0` des Ziffernblock-Radials wechselt weiterhin die Achse/das Ziel des Modus.
- **Tippe dieselbe Taste erneut** → der Modus wird **ausgeschaltet** und das Hologramm wird freigegeben.
- **Tippe eine andere Modus-Taste** → es **wechselt** direkt den Modus — genau das, was ein „Smart-Modi“-Radial
  möchte. Ein Radial mit `;` `I` `Y` `,` `U` bietet dir die gesamte modale Oberfläche, Tipp für Tipp.
- Das HUD zeigt den aktiven Modus auf dieselbe Weise an wie bei einer gehaltenen Taste, sodass du immer siehst, was ein
  Scrollen ändern wird.

Dinge, die immer einen festgelegten Modus freigeben (damit du nicht darin stecken bleibst): das FICSIT-Bauwerkzeug
weglegen, den Baumodus verlassen, zu einem **anderen Gebäude** wechseln oder ein beliebiges Smart!-Panel öffnen.
Ein Gebäude platzieren und mit dem *gleichen* Gebäude fortfahren lässt den Modus an — genau wie das Halten
der Taste während der Platzierung.

Einige Grenzen, die du kennen solltest:

- `U` wird nur auf **Fabriken** festgelegt (Rezept-Modus). Auf Förderbandsplittern/-fusionatoren, Kreuzungen, Stützen und
  Strommasten öffnet `U` den Auto-Connect-Einstellungsansicht und bleibt Halten-zum-Verwenden — binde es an ein
  Paddle, das du halten kannst, wenn du diese Oberfläche oft nutzt (oder nutze das Smart-Panel, das alles abdeckt).
- Mit der Einstellung **aus** verhält sich alles genau wie immer — Halten, plus die
  schnelle erneute Tippen-einer-gehaltenen-Taste-Geste, die das Ziel wechselt. (Beim Umschalten durch Tippen beendet erneutes Tippen
  den Modus stattdessen; nutze `Num 0` auf dem linken Pad-Radial, um Ziele zu wechseln.)
- **Wenn sich etwas falsch anfühlt, schalte die Einstellung einfach aus** — sie ist vollständig eigenständig, und
  das klassische Halteverhalten kehrt sofort zurück. Bitte teile uns dann in #help mit, was passiert ist.

Das **Smart-Panel** (R5 → `K`) bleibt die Alternative ohne Einrichtung: jeder Modus und Wert in einem
Formular, kein Halten, kein Festlegen, funktioniert unabhängig von dieser Einstellung.

## Steam Controller (Original) Variante

Der ursprüngliche Steam Controller verfügt nur über **zwei** Griffpaddel, einen Stick und zwei Trackpads (das linke
anklickbar), daher stützt er sich stärker auf das Panel:

- **Linker Griff** → `X` (Achsenmodifikator)  •  **Rechter Griff** → `K` (Smart Panel)
- **Linkes Trackpad (Klick-Radial)** → das Nummernblock-Radial (wie oben)
- **Rechtes Trackpad** → Mausrad (Live-Anpassung) — es ist bereits das "Maus"-Pad
- Verwende einen **Moduswechsel** (linken Griff halten), um ein zweites Radial für die Modustasten + `Left Ctrl`
  Demontieren freizugeben

## Bekannte Eigenheiten

- **Eingabeaufforderungen können flackern** zwischen Controller- und Tastatur/Maus-Symbolen: Smart!-Bindungen sind
  Tastaturtasten, die von Steam Input gesendet werden, daher erkennt Satisfactory "gemischte" Eingaben. Nur kosmetisch.
- **Trackpad-Scrolling kann sich ruckartig anfühlen** (Auf/Ab-Umkehr), abhängig von deinen Mausrad-Einstellungen —
  versuche, die Mausrad-Empfindlichkeit zu senken oder das Pad auf einen Scroll-Rad-*Bereich* statt auf Wischen umzustellen.
  Eine Alternative mit richtungsweisendem Wischen wird in Betracht gezogen.
- Etwas anderes gefunden? Teile es uns in #help mit — diese Seite entwickelt sich mit deinen Berichten weiter.

## Danksagungen

Die Community hat dies vorangetrieben — vielen Dank an **BartekS**, dessen `Smart! combos` Steam-Layout und
Experimente die obige Zuordnung geprägt haben, und an **The teacher** für den Fokus auf Deck-Spiel in großen Fabriken.
Wenn du ein besseres Layout erstellst, teile es bitte in #help.

---

_Zuletzt aktualisiert: 2026-10-20 · Smart! v35.0.0 / Smart Camera v2.0.0 (Entwurfsfassung)_

---

<!-- localized-navigation -->

**Smart!**

[Startseite](de-Home) · [Schnellstart](de-Quick-Start) · [Videos und Tutorials](de-Videos-and-Tutorials) · [Steuerung](de-Controls) · [Controller & Steam Deck](de-Controller-and-Steam-Deck) · [Smart-Panel und HUD](de-Smart-Panel-and-HUD) · [FAQ](de-FAQ) · [Funktionsgalerie](de-Feature-Gallery) · [Galerie der Bauobjekte](de-Buildable-Gallery)

**Funktionen**

[Smart-Assistenz](de-Smart-Assistance) · [Raster-Skalierung](de-Grid-Scaling) · [Transformationen](de-Transforms) · [Auto-Connect](de-Auto-Connect) · [Lift-gestütztes Auto-Connect](de-Lift-Assisted-Auto-Connect) · [Förderlift-Raster](de-Conveyor-Lift-Grids) · [Wasserextraktoren](de-Water-Extractors) · [Baupläne](de-Blueprints) · [Erweitern](de-Extend) · [Smart-Gehen](de-Smart-Walking) · [Smart-Wiederherstellen](de-Smart-Restore) · [Smart-Upgrade](de-Smart-Upgrade) · [Smart-Demontieren](de-Smart-Dismantle) · [Smart Camera](de-Smart-Camera) · [Kamera-Integration für Mod-Autoren](de-Smart-Camera-Integration)

**Referenz**

[Glossar](de-Glossary) · [Unterstützte Gebäude](de-Supported-Buildings) · [Einstellungen-Referenz](de-Settings-Reference) · [Kompatibilität und Mehrspieler](de-Compatibility-and-Multiplayer) · [FAQ](de-FAQ) · [Geschichte und Danksagungen](de-History-and-Credits) · [Entwicklung unterstützen](de-Support-Development) · [Fehlerbehebung](de-Troubleshooting) · [Screenshot-Checkliste](de-Screenshot-Checklist)
