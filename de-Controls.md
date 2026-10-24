[English](Controls) · [Deutsch](de-Controls) · [Español](es-Controls) · [Français](fr-Controls) · [Italiano](it-Controls) · [日本語](ja-Controls) · [한국어](ko-Controls) · [Polski](pl-Controls) · [Português (Brasil)](pt-BR-Controls) · [Русский](ru-Controls) · [Türkçe](tr-Controls) · [简体中文](zh-Hans-Controls) · [繁體中文](zh-Hant-Controls) · [Български](bg-Controls) · [Magyar](hu-Controls) · [Norsk](no-Controls) · [Українська](uk-Controls) · [Tiếng Việt](vi-Controls) · [العربية](ar-Controls) · [فارسی](fa-Controls) · [ไทย](th-Controls)

> Die gemeinsam verwendeten Screenshots zeigen die englische Benutzeroberfläche.

# Steuerung

Smart!-Steuerungen sind unter **Optionen > Tastenbelegungen > "Smart! Mod-Steuerungen"** verfügbar, sodass du sie neu belegen kannst. (Die Tasten von Smart! Camera befinden sich im angrenzenden Abschnitt **"Smart! Camera Steuerungen"**.)

## Wähle eine Steuerungsmethode

| Funktion | Smart Panel | Weltsteuerungen und Feedback |
|---|---|---|
| Raster und Transformationen | **K → Skalierung**: direkte Anzahlen, Abstand, Stufen, Versatz und Drehung | Modifikator + Mausrad oder Nummernblock; HUD zeigt aktuelles Ziel und Wert an |
| Auto-Verbindung | Anwendbarer Verbindungsbereich; `U` öffnet Verbindungseinstellungen bei unterstützbaren Bauteilen | Generierte Routen und Flusspfeile erscheinen in der Vorschau; normales Feuern des FICSIT-Bauwerkzeugs konstruiert sie |
| Erweitern | **K → Erweitern → Quelle auswählen**; Quellenübersicht, Richtung und Platzierungssteuerungen | Hover über passende Quelle bleibt eine Abkürzung; unmodifiziertes Mausrad wechselt die Richtung; Skalierungssteuerungen wiederholen das Modul |
| Gehen | **K → Gehen**: Segment-, Routen- und Verbindungssteuerungen | Steuere mit den dokumentierten Gehen-Steuerungen; HUD meldet das aktive Segment und die Route |
| Upgrade | **K → Upgrade**: Radius/Netzwerk, Ziel, Scan, Stufen und Materialprüfung | **Ziel auswählen** im Netzwerk akzeptiert vorübergehend einen Klick in der Welt; HUD ist kein Upgrade-Formular |
| Wiederherstellen | **K → Wiederherstellen**: Raster-Presets und Module | Nach dem Laden passe die Vorschau mit Skalierungssteuerungen an; `U` + `Num 9/3` durchläuft letzte Wiederherstellungen |
| HUD/Kamera-Layout | `F8` öffnet Layout-Bearbeitung | Ziehen/Größe ändern, während entsperrt; **Fertig / Sperren** bestätigt; Kameramodus/Zoom haben auch eigene Tasten |

Nur Steuerungen, die auf das gehaltene Bauteil anwendbar sind, werden angeboten. Das HUD ist Live-Feedback, kein weiteres direktes Eingabepanel. Die untenstehenden Standardwerte können neu belegt werden; siehe jede Funktionsseite für deren Workflow und Einschränkungen.

![Das Skalierungs-Panel bietet direkte Platzierungswerte neben der Vorschau in der Spielwelt.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

Im Panel kannst du Werte direkt eingeben; Mausrad und Tastatur ändern dieselbe Platzierung, während das HUD Rückmeldung gibt.

## Standard-Tasten

| Taste | Was sie tut |
|-----|--------------|
| `K` | Öffnet oder schließt das gemeinsame Fenster für Skalierung / Erweitern / Gehen / Upgrade / Wiederherstellen |
| `F8` | Bearbeitet HUD-Layout; mit installiertem Smart Camera werden HUD- und Kamera-Layouts gemeinsam bearbeitet |
| `Num Decimal` | Schaltet die Smart-Baueingabeunterstützung für diese Sitzung um |
| `Num 8` | Erhöht den aktiven Wert |
| `Num 5` | Verringert den aktiven Wert |
| `Num 6` | Erhöht die Y-Rasteranzahl |
| `Num 4` | Verringert die Y-Rasteranzahl |
| `Num 9` | Erhöht die Z-Rasteranzahl |
| `Num 3` | Verringert die Z-Rasteranzahl |
| `X` | Halten, um X mit den gemeinsamen Steuerungen oder dem Mausrad anzupassen |
| `Z` | Halten, um Y mit den gemeinsamen Steuerungen oder dem Mausrad anzupassen |
| `X + Z` | Halte beide, um Z mit den gemeinsamen Steuerungen oder dem Mausrad anzupassen |
| `;` | Halten für den Abstandsmodus |
| `I` | Halten für den Stufenmodus |
| `Y` | Halten für den Versatzmodus |
| `,` | Halten für den Drehungsmodus |
| `Num 0` | Wechselt die Achse des aktiven Modus |
| `U` | Rezeptauswahl bei Produktionsgebäuden; Verbindungseinstellungen oder Schildstützen bei anwendbaren Bauteilen |
| `Num 1` | Schaltet Richtungspfeile um |
| `Mouse Wheel` | Passt den aktiven Smart-Modus an, oder vanilla Drehung, wenn kein Smart-Modus aktiv ist |

## Smart vorübergehend deaktivieren

Drücke **Num Dezimal**, um die Smart-Baueingabeunterstützung für deine aktuelle Sitzung umzuschalten. Das Deaktivieren bricht die aktive Smart-Vorschau ab. Wähle erneut ein Rezept aus, um normal zu platzieren, einschließlich vanilla Baupläne, die für eine Smart-Platzierung zu groß sind. Drücke dieselbe Taste, um die Unterstützung wieder zu aktivieren.

Deine gespeicherten Mod-Einstellungen bleiben erhalten. Die Auswahl übersteht Rezeptänderungen und das Einstecken des Werkzeugs, und jeder Multiplayer-Spieler steuert seine eigene Unterstützung. Weise **Toggle Smart (Sitzung)** in den Optionen neu zu, wenn deine Tastatur keinen Ziffernblock hat. Dies ist getrennt von der unten beschriebenen Doppel-Tap-Num-0-Verknüpfung.

Siehe [Smart Assistance](de-Smart-Assistance) für den vollständigen Workflow.

## Grundlegende Skalierung

Wenn du nur ein Raster skalierst:

- `Num 8` / `Num 5` ändert X.
- `Num 6` / `Num 4` ändert Y.
- `Num 9` / `Num 3` ändert Z.

Halte `X`, `Z` oder beide gedrückt, um mit dem Mausrad zu skalieren.

## Modus-Tasten

Einige Tasten werden gehalten, um vorübergehend zu ändern, was die Erhöhen/Verringern-Steuerungen tun.

| Halten | Modus | Verwendung |
|------|------|------------|
| `;` | Abstand | Hinzufügen oder Entfernen von Lücken |
| `I` | Stufen | Anheben jeder Zeile oder Spalte |
| `Y` | Versatz | Verschieben von Zeilen oder Ebenen |
| `,` | Drehung | Erstellen eines horizontalen Bogens |
| `U` | Rezept | Auswählen oder Löschen eines Rezepts |

Während du einen dieser Modi hältst, verwende `Num 8`, `Num 5` oder das Mausrad, um den Wert anzupassen. Drücke `Num 0` — oder tippe schnell **erneut auf die Modus-Taste, die du hältst** —, um zu wechseln, welche Achse der Modus bearbeitet, ohne zum Ziffernblock greifen zu müssen.

## Versatz: Stapel und Flach

Versatz hat vier Muster, die in zwei Familien gruppiert sind:

- **Stapel** — ein vertikaler Stapel, der sich beim Ansteigen neigt.
- **Flach** — eine Reihe, die seitlich driftet, während sie verläuft.

`Num 0` wechselt zwischen Stapel und Flach, erneutes Tippen auf die Versatz-Taste (`Y`) wechselt die Richtung innerhalb der Familie, und `Num 9` / `Num 3` springen direkt zu Stapel oder Flach.

## Spielerrelative Steuerung (optional)

Aktiviere **Spielerrelative Steuerung** in den Mod-Einstellungen (Gebäudeverhalten), und das Gebäude folgt der Richtung, in die du schaust, anstelle fester Kompassachsen:

- Das **Mausrad** vergrößert den Bau in die Richtung, in die du blickst.
- Der Ziffernblock wird zu einem **Kompass**: `Num 8` / `Num 5` weg von und zu dir hin, `Num 6` / `Num 4` nach rechts und links, `Num 9` / `Num 3` nach oben und unten.
- Während du einen Transformationsmodus hältst, gibt HUD an, was das Rad steuert — **Vorwärts**, **Seitlich** oder **Vertikal** — und ein schnelles erneutes Tippen auf die Modus-Taste wechselt zwischen ihnen.

Es ist standardmäßig deaktiviert, sodass deine klassischen Steuerungen unverändert bleiben, bis du es aktivierst. Das Smart-Panel bleibt immer auf festen X/Y/Z-Achsen.

## Gedrehte Stützen und Routensteuerungen

Für vertikale Pipeline-/Hypertube-Wandverläufe mit aktivierter Spielerrelativer Steuerung skaliert **X+Z + Rad** vertikal und **Z + Rad** seitlich. Das Panel zeigt weiterhin die Gebäude-X/Y/Z-Werte an; Pfeile zeigen die gedrehten Richtungen an. Native Stützensteuerungen folgen ebenfalls dem akzeptierten geneigten Rahmen.

Gehen verwendet segmentrelative Steuerungen für Vorrücken, Spuren, Ebenen, Kurven, Anstieg und Verschiebung. Spielerrelative Steuerung bildet diese Routenbedeutungen nicht um. Starte oder setze einen Leitungsbus fort, indem du seine **passende stapelbare Stütze** hältst, nicht das Rohr-/Bandrezept selbst. Siehe [Smart Gehen](de-Smart-Walking).

Kamera-Standardeinstellungen: `[` durchläuft Gebäudewinkel, `]` + Rad passt die Entfernung an, und **F8** betritt/verlässt das Layout-Editing. Jede Aktion kann neu belegt werden. Außerhalb des Bearbeitungsmodus fangen Overlays keine Platzierungsklicks ab. Kameras, die mit absoluten Weltposen geliefert werden, verwenden die Zielsteuerungen des liefernden Mods anstelle der Gebäudewinkel-Tasten.

## Eine kürzliche Wiederherstellung wiederholen

Halte `U` und drücke `Num 9`, um durch die Smart-Wiederherstellungs-Presets zu blättern, die du in dieser Sitzung angewendet hast (neueste zuerst), oder `Num 3`, um zurückzublättern. Jeder wird genau wie das Drücken von **Anwenden** im Smart-Panel scharfgeschaltet — also ist das wiederholte Platzieren derselben Wiederherstellung einfach Zielen, Klicken, `U` + `Num 9`, Zielen, Klicken.

## Doppel-Tap Num 0

Doppeltes Tippen auf `Num 0`, ohne eine Modus-Taste zu halten, schaltet Smart Auto-Verbinden und Erweitern für die aktuelle Sitzung um. Dies ist nützlich, wenn Smart! versucht zu helfen, du aber eine normale Platzierung möchtest.

---

_Zuletzt aktualisiert: 2026-10-22 · Smart! v35.0.0 / Smart Camera v2.0.0 (Entwurfsfassung)_

---

<!-- localized-navigation -->

**Smart!**

[Startseite](de-Home) · [Schnellstart](de-Quick-Start) · [Videos und Tutorials](de-Videos-and-Tutorials) · [Steuerung](de-Controls) · [Controller & Steam Deck](de-Controller-and-Steam-Deck) · [Smart-Panel und HUD](de-Smart-Panel-and-HUD) · [FAQ](de-FAQ) · [Funktionsgalerie](de-Feature-Gallery) · [Galerie der Bauobjekte](de-Buildable-Gallery)

**Funktionen**

[Smart-Assistenz](de-Smart-Assistance) · [Raster-Skalierung](de-Grid-Scaling) · [Transformationen](de-Transforms) · [Auto-Connect](de-Auto-Connect) · [Lift-gestütztes Auto-Connect](de-Lift-Assisted-Auto-Connect) · [Förderlift-Raster](de-Conveyor-Lift-Grids) · [Wasserextraktoren](de-Water-Extractors) · [Baupläne](de-Blueprints) · [Erweitern](de-Extend) · [Smart-Gehen](de-Smart-Walking) · [Smart-Wiederherstellen](de-Smart-Restore) · [Smart-Upgrade](de-Smart-Upgrade) · [Smart-Demontieren](de-Smart-Dismantle) · [Smart Camera](de-Smart-Camera) · [Kamera-Integration für Mod-Autoren](de-Smart-Camera-Integration)

**Referenz**

[Glossar](de-Glossary) · [Unterstützte Gebäude](de-Supported-Buildings) · [Einstellungen-Referenz](de-Settings-Reference) · [Kompatibilität und Mehrspieler](de-Compatibility-and-Multiplayer) · [FAQ](de-FAQ) · [Geschichte und Danksagungen](de-History-and-Credits) · [Entwicklung unterstützen](de-Support-Development) · [Fehlerbehebung](de-Troubleshooting) · [Screenshot-Checkliste](de-Screenshot-Checklist)
