[English](Smart-Panel-and-HUD) · [Deutsch](de-Smart-Panel-and-HUD) · [Español](es-Smart-Panel-and-HUD) · [Français](fr-Smart-Panel-and-HUD) · [Italiano](it-Smart-Panel-and-HUD) · [日本語](ja-Smart-Panel-and-HUD) · [한국어](ko-Smart-Panel-and-HUD) · [Polski](pl-Smart-Panel-and-HUD) · [Português (Brasil)](pt-BR-Smart-Panel-and-HUD) · [Русский](ru-Smart-Panel-and-HUD) · [Türkçe](tr-Smart-Panel-and-HUD) · [简体中文](zh-Hans-Smart-Panel-and-HUD) · [繁體中文](zh-Hant-Smart-Panel-and-HUD) · [Български](bg-Smart-Panel-and-HUD) · [Magyar](hu-Smart-Panel-and-HUD) · [Norsk](no-Smart-Panel-and-HUD) · [Українська](uk-Smart-Panel-and-HUD) · [Tiếng Việt](vi-Smart-Panel-and-HUD) · [العربية](ar-Smart-Panel-and-HUD) · [فارسی](fa-Smart-Panel-and-HUD) · [ไทย](th-Smart-Panel-and-HUD)

> Die gemeinsam verwendeten Screenshots zeigen die englische Benutzeroberfläche.

# Smart-Panel und HUD

Drücke **K**, während ein unterstütztes Bauteil ausgewählt ist. Die Werkzeuge von Smart teilen sich ein Fenster mit den Steuerelementen, die auf dein aktuelles Gebäude zutreffen.

![Gemeinsame Aufgaben-Tabs und ausgerichtete Platzierungssteuerelemente](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## Wähle eine Aufgabe

| Tab | Verwende es für |
|---|---|
| **Skalierung** | Wiederhole das ausgewählte Gebäude und bearbeite sein Raster, seinen Abstand, seine Stufen, seinen Versatz und seine Drehung |
| **Erweitern** | Wähle ein bestehendes passendes Fabrikmodul aus, inspiziere verbundene Objekte und wiederhole es |
| **Gehen** | Steuere eine verbundene Route oder setze einen kompatiblen bestehenden Bus fort |
| **Upgrade** | Scanne bestehende Infrastruktur, wähle eine Stufe und überprüfe die Ersatzkosten |
| **Wiederherstellen** | Speichere/Lade Raster-Presets oder erfasste Module |

Verfügbare Aufgaben richten sich nach dem ausgewählten Gebäude. Schienen und Fahrzeugpfade öffnen Gehen direkt und bieten keine normale Skalierung an. Ein reines Rohr-Rezept kann Upgrade öffnen; um eine Rohrroute mit Gehen zu starten oder fortzusetzen, rüste zuerst die passende **stapelbare Stütze** aus.

Der Wechsel zu Upgrade unterbricht eine aktive Route. Der Wechsel zu einer Aufgabe, die einen ungebauten Pfad verwerfen würde, fragt nach Bestätigung. Lies die Warnung, bevor du fortfährst; Ablehnen behält den Pfad bei.

## Platzierung und Live-Einstellungen

Skalierung hält X/Y/Z in ausgerichteten Spalten. Diese Felder bleiben relativ zum Gebäude, auch wenn Spieler-relative Steuerelemente aktiviert sind. Die farbigen Pfeile zeigen die tatsächlichen Richtungen an.

**Platzierung sofort anwenden** steuert die Platzierungsgeometrie. Wenn deaktiviert, bearbeite das Raster und die Transformationen und drücke dann **Anwenden**, um die Weltvorschau zu aktualisieren. Anwenden konstruiert nichts. Schließen verwirft nicht angewendete Platzierungsänderungen. **Zurücksetzen** setzt die Platzierungssteuerelemente zurück.

Verbindungseinstellungen, Produktionsrezepte und die jeweiligen nativen Gebäudesteuerelemente sind **Live-Einstellungen**. Zum Beispiel: Das Ändern der Rohrführung baut die Vorschau sofort neu; das Drehen der Wandstütze ändert die Stütze selbst. Sie sind separat beschriftet und warten nicht auf den Platzierungs-Anwenden-Button. Überprüfe die Vorschau und die Materialkosten, bevor du das FICSIT-Bauwerkzeug abfeuerst.

## Hilfe und Fensterposition

Fahre mit der Maus über eine kleine **?**-Schaltfläche neben einem Gebäude- oder Abschnittsnamen für Hilfe. Klicke, um die Details aufgeklappt zu lassen; klicke erneut, um sie einzuklappen. Jede Aufgabe erklärt ihren eigenen Arbeitsablauf.

Ziehe die Titelleiste mit der linken Maustaste oder verwende die vorhandene Rechtsklick-Ziehgeste. Ein manuell verschobenes Panel merkt sich seine Position über Speicherstände hinweg. Die Mod-Einstellungen bieten eine Positions-Zurücksetzung.

## HUD während des Bauens

Das HUD zeigt den aktiven Wert, farbige Rasterzählungen und relevante Steuerungshinweise an. **Steuerung: Gebäudebezogen** oder **Steuerung: Spielerbezogen** gibt an, wie sich das Mausrad und die Richtungstasten verhalten. Die Beschriftung beschreibt die Steuerung, nicht das ausgewählte visuelle Design.

Während des Gehens identifiziert das HUD die Routenfamilie und das aktuelle Segment. Die Hinweise ändern sich zu Routenoperationen wie Vorwärtsbewegen, Abbiegen und Klettern. Neuzuweisungen der Steuerung werden in den Hinweisen berücksichtigt.

![Gemeinsames HUD und Kamera-Editor mit einer einzigen Aktion Fertig / Sperren](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/layout-editor.png)

## Verschieben, skalieren und gestalten des HUD

Betritt den Layout-**Bearbeitungsmodus** standardmäßig mit **F8** oder wähle **HUD-Layout nach Fortsetzen bearbeiten** in den Mod-Einstellungen. Ziehe die Titelleiste des HUD, um es zu verschieben, und nutze den Skalierungsgriff oder das Feld „Skalierung“, um die Größe zu ändern. Wähle aus den sechs Designs; die vorhandene mehrsprachige Schriftfamilie bleibt erhalten.

Mit installiertem Smart Camera umfasst dieselbe Bearbeitungssitzung die Kamerafenster. **Fertig / Sperren** speichert ausstehende HUD- und Kamera-Layout-Bearbeitungen gemeinsam. **Abbrechen** oder Escape verwirft die ausstehenden Bearbeitungen. Normale Bau-Eingaben und das übliche Skalierungs-HUD kehren zurück, wenn der Editor geschlossen wird.

Das Aussehen des HUD und die Panel-Positionen gelten **für alle Speicherstände deiner Installation**. Die Auswahl „Alle Speicherstände / Dieser Speicherstand“ im Kamera-Editor gilt nur für Kamera-Einstellungen. **HUD-Aussehen zurücksetzen** stellt die HUD-Standardwerte wieder her. Außerhalb des Bearbeitungsmodus ist das HUD gesperrt und fängt keine Bau-Klicks ab.

Siehe [Steuerung](de-Controls), [Smart Gehen](de-Smart-Walking), [Smart Upgrade](de-Smart-Upgrade), [Smart Wiederherstellen](de-Smart-Restore) und [Smart Camera](de-Smart-Camera).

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
