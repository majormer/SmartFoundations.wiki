[English](Smart-Upgrade) · [Deutsch](de-Smart-Upgrade) · [Español](es-Smart-Upgrade) · [Français](fr-Smart-Upgrade) · [Italiano](it-Smart-Upgrade) · [日本語](ja-Smart-Upgrade) · [한국어](ko-Smart-Upgrade) · [Polski](pl-Smart-Upgrade) · [Português (Brasil)](pt-BR-Smart-Upgrade) · [Русский](ru-Smart-Upgrade) · [Türkçe](tr-Smart-Upgrade) · [简体中文](zh-Hans-Smart-Upgrade) · [繁體中文](zh-Hant-Smart-Upgrade) · [Български](bg-Smart-Upgrade) · [Magyar](hu-Smart-Upgrade) · [Norsk](no-Smart-Upgrade) · [Українська](uk-Smart-Upgrade) · [Tiếng Việt](vi-Smart-Upgrade) · [العربية](ar-Smart-Upgrade) · [فارسی](fa-Smart-Upgrade) · [ไทย](th-Smart-Upgrade)

> Die gemeinsam verwendeten Screenshots zeigen die englische Benutzeroberfläche.

# Smart Upgrade

Smart Upgrade hilft dir, ältere Infrastruktur zu ersetzen, nachdem du bessere Stufen freigeschaltet hast.

Nutze es, wenn du viele Förderbänder, Förderlifte, Pipelines oder Strommasten upgraden möchtest, ohne jedes einzelne manuell zu ersetzen.

## Was es upgraden kann

| Typ | Unterstützt |
|------|-----------|
| Förderbänder | Ja, Mk1-Mk6 |
| Förderlifte | Ja, Mk1-Mk6 |
| Pipelines | Ja, Mk1-Mk2 |
| Strommasten | Ja, Mk1-Mk3 |
| Wandstromverteiler | Ja, Mk1-Mk3 |
| Miner | Nur Upgrade; der native Rohstoffknoten bleibt erhalten |
| Hochspannungsmasten | Nur Scan-/Traversierungskontext |

## Grundablauf

1. Öffne **K → Upgrade**, während ein unterstütztes Gebäude ausgewählt ist. Förderbänder, Pipelines und Drähte/Stromleitungen können diese Aufgabe direkt öffnen.
2. Wähle einen Scan-Modus.
3. Scanne nahe Objekte oder ein verbundenes Netzwerk.
4. Wähle die Familie und die Zielstufe — und bei einem Netzwerk-Scan optional eine einzelne Quellstufe, um nur diese Stufe zu upgraden.
5. Prüfe die Materialkosten.
6. Führe das Upgrade aus.

Strommasten und Wandstromverteiler öffnen weiterhin das normale Smart Panel, wenn sie ausgewählt sind, damit sie skaliert werden können. Um sie zu upgraden, öffne Smart Upgrade von einem Draht/einer Stromleitung aus oder nutze Scan-Modi.

## Scan-Modi

Smart Upgrade kann scannen:

- Einen Radius um dich herum.
- Die gesamte Karte durch Verwendung von Radius `0`.
- Ein verbundenes Netzwerk, beginnend bei einem platzierbaren Objekt.

Die Netzwerk-Traversierung ist nützlich, wenn du eine Förderbandlinie, Pipeline oder ein Stromnetzwerk upgraden möchtest, ohne andere, nicht zum Netzwerk gehörende Objekte in der Nähe zu berühren. Für **Netzwerk** drücke **Ziel auswählen** und klicke dann das beabsichtigte platzierbare Objekt in der Welt außerhalb des Panels. Das Panel selbst lässt keine Klicks durch. Ein Klick auf ein Ziel schließt die Auswahl ab; Escape bricht sie ab. Ein ungültiger Treffer behält das vorherige Ziel bei. Die Auswahl eines neuen Ziels löscht den alten Scan und den Kostenvoranschlag, also scanne erneut vor dem Upgrade. Die ausgewählte Stufe bestimmt nicht das Zielnetzwerk. Die Traversierung folgt Pipelines durch Kreuz- und T-Kreuzungen und aktualisiert sich nach einem Upgrade.

## Zielbestimmung von Stufe zu Stufe

Ein Netzwerk-Scan listet die Stufen auf, die er im verbundenen Verlauf gefunden hat, und lässt dich wählen, welche upgegradet werden soll:

- Klicke auf eine bestimmte Stufe — zum Beispiel **Mk.2** — um **nur** diese Stufe auf dein Ziel upzugraden. Erhöhe deine Mk.2-Förderbänder auf Mk.3 und lasse die Mk.4-Förderbänder unberührt.
- Wähle **Alle Stufen**, um jede unterschiedliche Förderband-, Förderlift- oder Pipeline-Stufe auf das ausgewählte Ziel zu bringen. Dies kann einige Stufen upgraden und andere im selben Verlauf downgraden.

Dies entspricht der Stufensteuerung, die der Radius-Scan bereits hatte.

## Downgraden der Logistik

Wähle eine niedrigere freigeschaltete Zielstufe, um Förderbänder, Förderlifte oder Pipelines downzugraden. Eine bestimmte Quellstufen-Zeile ändert nur diese Stufe; **Alle Stufen** ändert jede unterschiedliche Logistik-Stufe im ausgewählten Netzwerk.

Strommasten und Wandstromverteiler bleiben nur für Upgrades verfügbar, auch bei einer Auswahl von Alle Stufen. Downgrades nutzen die gleiche Ersetzungs- und Erstattungsberechnung wie unten beschrieben.

## Kosten und Erstattungen

Smart Upgrade berechnet die Kosten für das neue Objekt und zieht die Erstattung für das alte Objekt ab. Es nutzt dein Inventar und das zentrale Lager gemäß deinen normalen Präferenzen.

Wenn es durch Erstattungen zu Überlauf kommt, kann Smart! eine Demontage-Kiste in deiner Nähe erzeugen.

## Demontage-Gruppen beibehalten

**Demontage-Gruppen beibehalten** ist standardmäßig aktiviert. Unterstützte Ersetzungen behalten ihre ursprüngliche Smart-Gruppe, einschließlich Gruppen mit nur einem Gebäude. Die native Designer-Eigentümerschaft bleibt innerhalb eines Bauplan-Designers erhalten. Das Deaktivieren der Option überspringt die Übertragung der Mitgliedschaft in Smart; sie entfernt keine Mitgliedschaft, die bereits durch native Ersetzung beibehalten wurde.

Miner und Strom-/Kapazitätsfamilien sind nur als Upgrade verfügbar. Downgrades für Logistik sind weiterhin für Förderbänder, Förderlifte und Pipelines verfügbar. Eine abgelehnte Ersetzung oder unzureichende Ressourcen lassen das Original an Ort und Stelle.

## Förderband-Warnung

Smart! koordiniert den Austausch von Förderbändern und Liften mit nativem Förderbandbesitz und Item-Transfer. Vorhandene Fracht gehört zum Austauschvorgang; sie darf nicht dupliziert oder verworfen werden. Eine fehlgeschlagene Vorprüfung lässt das Original unberührt. Sobald die Konstruktion begonnen hat, ist ein unvollständiger oder abgebrochener Vorgang kein Versprechen auf eine vollständige Rückabwicklung. Wenn Smart! eine unvollständige Abwicklung meldet, prüfen Sie das Ergebnis und bewahren Sie das Spielprotokoll auf, bevor Sie es erneut versuchen. Ein Speichern/Neuladen ist keine garantierte Reparatur.

## Beispiele im Spiel

![Ein ausgewähltes Radius-Ergebnis zeigt das Zielstufe und die Materialabrechnung vor dem Upgrade.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/upgrade-materials.png)

Ein ausgewähltes Radius-Ergebnis zeigt das Zielstufe und die Materialabrechnung vor dem Upgrade.

![Netzwerk-Upgrade hat ein ausgewähltes bestehendes Förderband und ausgefüllte Scan-Ergebnisse. Das Scannen verbraucht keine Materialien.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/upgrade-network.png)

Netzwerk-Upgrade hat ein ausgewähltes bestehendes Förderband und ausgefüllte Scan-Ergebnisse. Das Scannen verbraucht keine Materialien.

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
