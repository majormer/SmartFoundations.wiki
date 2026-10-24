[English](Lift-Assisted-Auto-Connect) · [Deutsch](de-Lift-Assisted-Auto-Connect) · [Español](es-Lift-Assisted-Auto-Connect) · [Français](fr-Lift-Assisted-Auto-Connect) · [Italiano](it-Lift-Assisted-Auto-Connect) · [日本語](ja-Lift-Assisted-Auto-Connect) · [한국어](ko-Lift-Assisted-Auto-Connect) · [Polski](pl-Lift-Assisted-Auto-Connect) · [Português (Brasil)](pt-BR-Lift-Assisted-Auto-Connect) · [Русский](ru-Lift-Assisted-Auto-Connect) · [Türkçe](tr-Lift-Assisted-Auto-Connect) · [简体中文](zh-Hans-Lift-Assisted-Auto-Connect) · [繁體中文](zh-Hant-Lift-Assisted-Auto-Connect) · [Български](bg-Lift-Assisted-Auto-Connect) · [Magyar](hu-Lift-Assisted-Auto-Connect) · [Norsk](no-Lift-Assisted-Auto-Connect) · [Українська](uk-Lift-Assisted-Auto-Connect) · [Tiếng Việt](vi-Lift-Assisted-Auto-Connect) · [العربية](ar-Lift-Assisted-Auto-Connect) · [فارسی](fa-Lift-Assisted-Auto-Connect) · [ไทย](th-Lift-Assisted-Auto-Connect)

> Die gemeinsam verwendeten Screenshots zeigen die englische Benutzeroberfläche.

# Förderlift-gestützte Auto-Verbindung

Verwende Förderlifte, wenn sich ein Förderbandsplitter oder Förderband-Fusionator über oder unter seiner Maschinenverbindung befindet. Smart kann den Höhenunterschied mit einem Förderlift ausgleichen und das Förderband zur Maschinenverbindung waagerecht halten.

| Option für Fabrikverbindung | Ergebnis |
|---|---|
| **Nur Förderbänder** | Normales Förderband-Routing; Standard |
| **Förderlift am Verteiler** | Förderlift neben dem Splitter/Fusionator, mit einem flachen Förderband zur Maschine |
| **Förderlift am Gebäude** | Förderlift neben dem Gebäude, mit einem flachen Förderband vom Verteiler |

## Beispiel: Eine Manufaktor-Eingabeleitung

1. Platziere die Manufaktor-Reihe und wähle einen kompatiblen Splitter.
2. Öffne **K → Skalierung** und aktiviere Förderband-Auto-Verbindung.
3. Wähle unter **Fabrikverbindung** den Förderlift-Standort.
4. Verwende Rasteranzahlen, Abstand, Versatz und Z-Skalierung, um die Verteiler in den gewünschten Eingabehöhen und Abständen anzuordnen.
5. Überprüfe jeden Förderlift, das flache Förderband, die Flusspfeile und die vollständigen Materialkosten, bevor du baust.

Die gleichen Optionen gelten für kompatible Fusionator-/Ausgabe-Layouts. Bestehende Regeln zur Portauswahl entscheiden weiterhin, welche Ports geeignet sind; die Wahl eines Förderlift-Standorts fordert keine Verbindungen zu jedem nahegelegenen Maschinenport an.

Passende native direkte Andockungen lassen ein unnötiges Förderband und dessen Kosten weg. Andernfalls zahlst du für die neuen Förderbänder und Förderlifte. Freischaltungen, Befestigungsregeln, native Formbegrenzungen und verfügbare Ressourcen gelten weiterhin. Eine Route, die nicht sicher konstruiert werden kann, ist keine Erlaubnis, diese Regeln zu umgehen.

Globale Standardwerte befinden sich unter Förderband-Auto-Verbindung; die Verbindungsoptionen des aktuellen Baus sind im Panel live. Siehe [Auto-Verbindung](de-Auto-Connect), [Einstellungen-Referenz](de-Settings-Reference) und [Förderlift-Raster](de-Conveyor-Lift-Grids).

## Steuerung und Feedback

Die Wahl des Förderlift-Standorts ist eine Panel- oder Mod-Einstellungsoption, kein Mausrad-Modus. Verwende **K → Skalierung → Fabrikverbindung** für die aktuelle Vorschau oder Förderband-Auto-Verbindung in den Mod-Einstellungen für den Standard. Ordne das Verteiler-Raster über das Panel oder die Mausrad-/Ziffernblock-[Skalierungs](de-Grid-Scaling)- und [Transformations](de-Transforms)-Steuerungen an. `U` öffnet Verbindungseinstellungen bei kompatiblen Verteilern.

Das HUD meldet Raster- und Transformationswerte; die Weltvorschau muss die vorgeschlagenen Förderbänder, Förderlifte und Flusspfeile anzeigen. Die vollständigen Kosten werden vor dem Bau angezeigt. Schließe nicht allein aus schwebenden Splitter-Vorschauen auf eine gültige Förderlift-Route.

## Liftpositionen vergleichen

Diese vergleichbaren Seitenansichten zeigen dieselben zwei Konstruktoren und das erhöhte Förderbandsplitter-Raster. Türkisfarbene Teile sind die vorgesehenen Verbindungen; die Maschinen sind bereits gebaut.

![Lift am Gebäude: senkrechte Förderlifte neben den Konstruktoreingängen mit waagerechten Förderbändern von den erhöhten Förderbandsplittern.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-building-side.png)

**Lift am Gebäude:** Die Förderlifte stehen neben den Konstruktoreingängen. Waagerechte Förderbänder verlaufen von den erhöhten Förderbandsplittern zu den oberen Liftanschlüssen.

![Lift am Verteiler: senkrechte Förderlifte unter den Förderbandsplittern mit tiefer liegenden waagerechten Förderbändern zu den Konstruktoreingängen.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-distributor-side.png)

**Lift am Verteiler:** Die Förderlifte stehen unter den Förderbandsplittern. Die waagerechten Maschinenverbindungen verlaufen auf der niedrigeren Eingangshöhe. Dies sind noch ungebaute Vorschauen; prüfe vor dem Bauen die vollständigen Materialkosten.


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
