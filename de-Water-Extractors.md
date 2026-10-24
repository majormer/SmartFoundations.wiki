[English](Water-Extractors) · [Deutsch](de-Water-Extractors) · [Español](es-Water-Extractors) · [Français](fr-Water-Extractors) · [Italiano](it-Water-Extractors) · [日本語](ja-Water-Extractors) · [한국어](ko-Water-Extractors) · [Polski](pl-Water-Extractors) · [Português (Brasil)](pt-BR-Water-Extractors) · [Русский](ru-Water-Extractors) · [Türkçe](tr-Water-Extractors) · [简体中文](zh-Hans-Water-Extractors) · [繁體中文](zh-Hant-Water-Extractors) · [Български](bg-Water-Extractors) · [Magyar](hu-Water-Extractors) · [Norsk](no-Water-Extractors) · [Українська](uk-Water-Extractors) · [Tiếng Việt](vi-Water-Extractors) · [العربية](ar-Water-Extractors) · [فارسی](fa-Water-Extractors) · [ไทย](th-Water-Extractors)

> Die gemeinsam verwendeten Screenshots zeigen die englische Benutzeroberfläche.

# Wasserextraktoren

Wasserextraktoren unterstützen horizontale Smart-Raster, Extend und Restore. Ihre Zielorte müssen gültige Wasserplatzierungen bleiben.

## Eine Reihe skalieren oder erweitern

Wähle einen Wasserextraktor und nutze X/Y-Rasteranzahlen und -abstände für ein horizontales Layout. Für Erweitern wähle den passenden Extraktor aus und ziele auf einen vorhandenen, inspiziere dann den kopierten Extraktor und die unterstützten Pipeline-Verbindungen, bevor du baust. Siehe [Extend](de-Extend) für Richtung und die Steuerung erfasster Module.

Jede Kopie nutzt die Wassertiefen- und Geländekontrollen, die bereits von der Smart-Skalierung angewendet werden. Ein gültiger erster Extraktor macht die anderen Zielorte nicht automatisch gültig. Das Verschieben der Reihe in flaches Wasser oder auf Gelände kann sie ungültig machen.

![Eine horizontale Vorschau von zwei Extraktoren mit Smart neben den Skalierungssteuerungen, wobei die vertikale Wiederholung deaktiviert ist.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-horizontal-grid.png)

Diese **2×1×1**-Vorschau wiederholt zwei Wasserextraktoren horizontal in echtem Wasser. Beide Zielorte haben die Platzierungsvalidierung bestanden; **Raster Z** und **Abstand Z** sind deaktiviert. Die blauen Vorschauen sind noch nicht gebaut, und kein Rohrverteiler wird angezeigt. Die Strom-Reihenschaltung ist in diesem Beispiel aktiviert.

## Ausgänge verbinden

Richte nach dem Platzieren des horizontalen Extraktorrasters eine passende Reihe von Pipeline-Kreuzungen an den Ausgängen aus. Prüfe bei aktiviertem Rohr-Auto-Connect die kurzen Abzweige und die gemeinsame Pipeline vor dem Bauen. Halte die gesamte Strecke von Ufer und Felsen frei. Die normalen Platzierungsregeln und Materialkosten gelten.

![Zwei horizontal wiederholte Wasserextraktoren mit kurzen Auto-Connect-Abzweigen zu einer gemeinsamen Pipeline.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/water-connected-manifold.png)

Zwei horizontal wiederholte Wasserextraktoren mit kurzen Auto-Connect-Abzweigen zu einer gemeinsamen Pipeline.

Dieses Beispiel zeigt die verbundene Anordnung. Versorge die Extraktoren mit Strom, um sie zu betreiben.

## Wähle die Steuerungen

Für ein horizontales Raster öffne **K → Skalierung** und gib **Raster X/Y** und **Abstand X/Y** ein, oder nutze die [Mausrad- und Ziffernblock-Skalierungssteuerungen](de-Controls). Das Laufzeit-HUD meldet das Raster und den aktiven Abstand, während die Weltvorschau zeigt, wo jeder Extraktor platziert wird. Vertikale Rastersteuerungen aktivieren keine weitere Wasserschicht.

Richte für die Funktion „Erweitern“ das FICSIT-Bauwerkzeug auf einen kompatiblen vorhandenen Wasserextraktor mit dem passenden Rezept, und passe die erfasste Reihe über das Panel oder die Weltsteuerungen an. Verwende für ein gespeichertes Modul den unten beschriebenen Wiederherstellungs-Workflow. Prüfe in jedem Fall jedes Ziel und die zugehörige Pipeline-Führung, bevor du das FICSIT-Bauwerkzeug auslöst.

## Gespeicherte Anordnung wiederherstellen

Erfasse das unterstützte „Erweitern“-Layout als Modul, und verwende **K → Wiederherstellen → Module → Modul laden**, um es erneut als Vorschau anzuzeigen. Überprüfe erneut jedes Ziel und die vollständigen Materialkosten; die Wiederherstellung validiert weiterhin die Platzierungen der Wasserextraktoren.

Wasserextraktoren bleiben horizontal: Vertikale Raster und vertikale „Erweitern“-/Wiederherstellungs-Ebenen sind ausgeschlossen. Andere Ressourcen-Extraktoren erhalten durch diese Unterstützung keine Skalierung der freien Platzierung. Miner können stattdessen [Smart Upgrade](de-Smart-Upgrade) auf ihren ursprünglichen Ressourcenknoten verwenden.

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
