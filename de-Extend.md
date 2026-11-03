[English](Extend) · [Deutsch](de-Extend) · [Español](es-Extend) · [Français](fr-Extend) · [Italiano](it-Extend) · [日本語](ja-Extend) · [한국어](ko-Extend) · [Polski](pl-Extend) · [Português (Brasil)](pt-BR-Extend) · [Русский](ru-Extend) · [Türkçe](tr-Extend) · [简体中文](zh-Hans-Extend) · [繁體中文](zh-Hant-Extend) · [Български](bg-Extend) · [Magyar](hu-Extend) · [Norsk](no-Extend) · [Українська](uk-Extend) · [Tiếng Việt](vi-Extend) · [العربية](ar-Extend) · [فارسی](fa-Extend) · [ไทย](th-Extend)

> Die gemeinsam verwendeten Screenshots zeigen die englische Benutzeroberfläche.

# Erweitern

Erweitern dient dazu, etwas zu kopieren, das bereits funktioniert.

Anstatt eine weitere leere Reihe zu bauen, zielst du auf ein bestehendes Fabrikmodul und Smart! zeigt eine Vorschau der nächsten Kopie dieses Moduls.

## Wann Erweitern verwenden

Verwende Erweitern, wenn du bereits Folgendes gebaut hast:

- Einen Konstruktor mit Förderbändern und Strom.
- Ein Schmelzofen-Liniensegment.
- Ein Verteilermodul.
- Einen mit Rohren verbundenen Produktionsblock.

Lass dann Smart! das Muster fortsetzen.

## Grundlegende Verwendung

1. Baue ein funktionierendes Modul manuell und rüste denselben Gebäudetyp im FICSIT-Bauwerkzeug aus.
2. Öffne **K → Erweitern** und drücke **Quelle auswählen**.
3. Klicke auf das bestehende Quellengebäude in der Welt außerhalb des Panels. Kompatible Quellen werden während der Auswahl hervorgehoben. **Escape** bricht die Auswahl ab; Klicks innerhalb des Panels bleiben in der Oberfläche.
4. Überprüfe den Quellennamen, die erfassten verbundenen Objekte und die Wiederholungszähler. Verwende **Richtung ändern** und die Platzierungssteuerungen, um die Vorschau zu gestalten.
5. Schließe das Panel, inspiziere die vorgeschlagenen Kopien und die Materialkosten, und feuere dann das FICSIT-Bauwerkzeug ab, um normal zu bauen.

Das Auswählen einer Quelle konstruiert nichts. Ein Fehlklick behält die vorherige Vorschau bei. Das Ersetzen einer Quelle oder einer nicht trivialen, nicht gebauten Platzierung erfordert eine Bestätigung, bevor sie verworfen wird. Die ausgewählte Quelle bleibt zur Inspektion angeheftet, bis die Platzierung abgebrochen, gebaut oder das Rezept geändert wird.

**Hover-Verknüpfung:** Halte das passende Gebäude ausgewählt, ziele direkt auf eine bestehende Quelle, um Erweitern automatisch auszulösen. Das HUD identifiziert die Quelle und zeigt die aktuelle Panel-Taste für **Erweitern** an. Du kannst diese Verknüpfung weiterhin verwenden, ohne den Reiter zu öffnen.

Der Reiter wird für kompatible Fabrikgebäude und Wasserextraktoren angeboten. Wenn er nicht verfügbar ist, rüste zuerst das passende Quellengebäude aus.

![Der Erweitern-Reiter identifiziert die ausgewählte Quelle und die erfassten verbundenen Objekte neben den gemeinsamen Platzierungssteuerungen.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-panel.png)

Der **Erweitern**-Reiter zeigt den ausgewählten Schmelzofen und seine erfassten verbundenen Objekte. **Quelle auswählen** wählt ein anderes passendes Gebäude; **Richtung ändern** ändert die Fortsetzungsseite. Die vorhandenen Raster- und Transformationssteuerungen gestalten die vorgeschlagenen Kopien. Die feste Quelle bleibt an ihrem Platz.

## Reguläres Erweitern-Beispiel

![Ein aktives Erweitern-Modul neben seiner bestehenden Schmelzofen-Quelle, mit kopierten Förderbändern und Förderbandstützen.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-regular.png)

Der feste Schmelzofen ist die bestehende Quelle. Der cyanfarbene Schmelzofen, die Förderbänder und die Stützen sind die vorgeschlagene Kopie; das HUD zeigt **Erweitern 1×1**. Dies ist eine nicht gebaute Vorschau.

## Richtung ändern

Wenn Erweitern aktiv ist, schaltet das Mausrad die Erweiterungsrichtung um, solange keine andere Smart-Modustaste gehalten wird.

## Panel-, Rad- und Tastatursteuerungen

Starte explizit über **K → Erweitern → Quelle auswählen** oder verwende die Hover-Verknüpfung. Der Erweitern-Reiter nutzt die Platzierungssteuerungen für Rasteranzahlen, Abstand und unterstützte Transformationen. Du kannst auch dieselben Rad-/Ziffernblock-Steuerungen wie bei [Raster-Skalierung](de-Grid-Scaling) verwenden. Ohne gedrückte Modifikatortaste wählt das Rad die Erweitern-Richtung. Das Laufzeit-HUD identifiziert die Zeilen/Reihen und die aktive Anpassung, damit du prüfen kannst, was sich ändern wird, bevor du baust.

## Skaliertes Erweitern

Skaliertes Erweitern kombiniert Erweitern mit Rastersteuerungen. Verwende es, wenn du mehrere Kopien oder mehrere Reihen desselben Moduls möchtest.

Verwende X für die Reihe, Y für zusätzliche Reihen und **Z für vertikale Ebenen**. Der Z-Abstand passt den Abstand zwischen den Etagen an. Jede Etage wiederholt das erfasste horizontale Fabrik- und Logistiklayout; Smart! verbindet Förderbänder oder Rohre zwischen Etagen nicht automatisch.

Abstand, Stufen und horizontale Drehung können das Ergebnis gestalten. Überprüfe jede Ebene vor dem Bauen.

### Skaliertes Erweitern-Beispiel

![Drei aktive Module für skaliertes Erweitern neben derselben bestehenden Schmelzofen-Quelle.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/extend-scaled.png)

Dieselbe Quelle erzeugt nun drei cyanfarbene Modulkopien, einschließlich ihrer Förderbandrouten und Stützen. Das HUD zeigt **Erweitern 3×1** und die Materialkosten steigen mit den Kopien. Die feste Quelle bleibt an ihrem Platz.

## Wasserextraktoren

[Wasserextraktoren](de-Water-Extractors) unterstützen horizontales Erweitern und Wiederherstellen. Jedes untergeordnete Objekt muss dieselben Wassertiefen- und Geländekontrollen bestehen, die für die Skalierung verwendet werden. Dies aktiviert keine vertikalen Wasserextraktor-Raster oder freie Platzierung anderer Ressourcenextraktoren.

## Was Erweitern kopiert

Abhängig vom Quellmodul und der aktuellen Unterstützung kann Erweitern Folgendes kopieren:

- Gebäude.
- Förderbänder und Förderlifte.
- Förderbandsplitter und Förderband-Fusionatoren.
- Pipelines und Pipeline-Kreuzungen.
- Zugehörige Förderband-Boden-, stapelbare, Wand- und Deckenstützen sowie Pipeline-Boden-, stapelbare und Wandstützen.
- Rezepte.
- Stromverbindungen.

Überprüfe immer die Vorschau vor dem Bauen. Nur unterstützte verbundene Teile werden kopiert; nahe Objekte sind nicht automatisch Teil des Moduls. Kopien behalten erfasste Stützenpositionen und ausgewählte Einstellungen bei.

Kopierte Rezepte, Energiefragmente und Somersloops werden aus dem Inventar des platzierenden Spielers entnommen. Bereits installierte Gegenstände bleiben erhalten; wenn die Fragmente oder Somersloops ausgehen, kann eine kopierte Maschine weniger installierte Gegenstände haben.

Auf einem Listen-Server bleiben die Einstellungen und der Konstruktionsstatus der Extend- oder Restore-Funktion eines Clients getrennt von der gehaltenen Vorschau des Hosts. Beide Spieler sollten dieselbe Smart!-Version verwenden.

## Kurven und unvollständige Vorgänge

Eine gekrümmte Erweiterung kann kein Modul zurück auf die Quelle oder eine frühere Kopie setzen. Wenn HUD eine Überlappung mit einer früheren Kopie meldet, reduzieren Sie die Anzahl oder ändern Sie Drehung, Abstand oder Stufen. Diese Prüfung verhindert wiederholte Modulplatzierungen; sie ist kein allgemeiner Kollisionserkennungsdetektor.

Kopien duplizieren keine Fracht von vorhandenen Förderbändern. Überprüfen Sie die angezeigten Materialien und die resultierenden Verbindungen. Wenn ein Vorgang eine unvollständige Abwicklung meldet, prüfen Sie die Welt, bevor Sie ihn wiederholen; ein bereits abgeschlossener Teil kann verbleiben.

## Überprüfe das erfasste Layout

Extend bewahrt die erfassten Routenformen. Überprüfe das gesamte verbundene Modul sowie den Maschinenkörper, bevor du es wiederholst: Lange Quellrohre oder Förderbänder können bei zu geringem Wiederholungsintervall in benachbarte Kopien hineinragen.

Siehe die [Funktionsgalerie](de-Feature-Gallery) für Beispiele verbundener Fabriklayouts.

---

_Zuletzt aktualisiert: 2026-11-02 · Smart! v35.1.0 / Smart Camera v2.0.0_

---

<!-- localized-navigation -->

**Smart!**

[Startseite](de-Home) · [Schnellstart](de-Quick-Start) · [Videos und Tutorials](de-Videos-and-Tutorials) · [Steuerung](de-Controls) · [Controller & Steam Deck](de-Controller-and-Steam-Deck) · [Smart-Panel und HUD](de-Smart-Panel-and-HUD) · [FAQ](de-FAQ) · [Funktionsgalerie](de-Feature-Gallery) · [Galerie der Bauobjekte](de-Buildable-Gallery)

**Funktionen**

[Smart-Assistenz](de-Smart-Assistance) · [Raster-Skalierung](de-Grid-Scaling) · [Transformationen](de-Transforms) · [Auto-Connect](de-Auto-Connect) · [Lift-gestütztes Auto-Connect](de-Lift-Assisted-Auto-Connect) · [Förderlift-Raster](de-Conveyor-Lift-Grids) · [Wasserextraktoren](de-Water-Extractors) · [Baupläne](de-Blueprints) · [Erweitern](de-Extend) · [Smart-Gehen](de-Smart-Walking) · [Smart-Wiederherstellen](de-Smart-Restore) · [Smart-Upgrade](de-Smart-Upgrade) · [Smart-Demontieren](de-Smart-Dismantle) · [Smart Camera](de-Smart-Camera) · [Kamera-Integration für Mod-Autoren](de-Smart-Camera-Integration)

**Referenz**

[Glossar](de-Glossary) · [Unterstützte Gebäude](de-Supported-Buildings) · [Einstellungen-Referenz](de-Settings-Reference) · [Kompatibilität und Mehrspieler](de-Compatibility-and-Multiplayer) · [FAQ](de-FAQ) · [Geschichte und Danksagungen](de-History-and-Credits) · [Entwicklung unterstützen](de-Support-Development) · [Fehlerbehebung](de-Troubleshooting) · [Screenshot-Checkliste](de-Screenshot-Checklist)
