[English](Smart-Walking) · [Deutsch](de-Smart-Walking) · [Español](es-Smart-Walking) · [Français](fr-Smart-Walking) · [Italiano](it-Smart-Walking) · [日本語](ja-Smart-Walking) · [한국어](ko-Smart-Walking) · [Polski](pl-Smart-Walking) · [Português (Brasil)](pt-BR-Smart-Walking) · [Русский](ru-Smart-Walking) · [Türkçe](tr-Smart-Walking) · [简体中文](zh-Hans-Smart-Walking) · [繁體中文](zh-Hant-Smart-Walking) · [Български](bg-Smart-Walking) · [Magyar](hu-Smart-Walking) · [Norsk](no-Smart-Walking) · [Українська](uk-Smart-Walking) · [Tiếng Việt](vi-Smart-Walking) · [العربية](ar-Smart-Walking) · [فارسی](fa-Smart-Walking) · [ไทย](th-Smart-Walking)

> Die gemeinsam verwendeten Screenshots zeigen die englische Benutzeroberfläche.

# Smart Gehen

Gehen erstellt eine verbundene Route segmentweise. Verwende es für Förderband-Busse, Pipelines, Hypertubes, Schienen und Fahrzeugpfade. Es zeigt die Route vor dem Bauen als Vorschau an und berechnet die normalen Materialkosten für neue Konstruktionen.

![Dreispurige Pipeline-Route mit einer Kurve und einem Anstieg auf einer freien Plattform](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-bus.png)

## Eine neue Route starten

1. Rüste eine **Modulare Förderbandstütze**, **Modulare Pipelinestütze** oder **Modulare Hypertubestütze** für diese Familie aus. Für Schienen oder Fahrzeugpfade wähle das entsprechende Standard-Bauteil.
2. Ziele auf eine gültige Startplatzierung und öffne dann **K → Gehen**. Nur-Routen-Bauteile öffnen diese Aufgabe direkt.
3. Füge Segmente hinzu und steuere sie. Überprüfe die gesamte Vorschau und feuere dann das FICSIT-Bauwerkzeug ab, um sie zu bauen.

## Einen bestehenden Bus fortsetzen

Eine Pipeline oder ein Förderband allein zu halten, ist nicht der Einstiegspunkt. **Rüste die passende modulare Stütze aus**, auch wenn du von einer bestehenden Pipeline oder einem bestehenden Förderband aus fortsetzen möchtest.

1. Schließe das Panel und rüste diese Stütze aus.
2. Ziele auf einen **offenen Endpunkt** der bestehenden Leitung oder ihre kompatible modulare Stütze am Endpunkt.
3. Öffne **K → Gehen**, ohne eine neue Startstütze zu platzieren.
4. Überprüfe die **Fortsetzen**-Zusammenfassung: Spuren, Ebenen und Abstände sollten den Bus beschreiben, den du fortsetzen möchtest.
5. Verlängere die neue Route und inspiziere die Verbindungen vor dem Bauen.

Smart kann einen regulären Querschnitt wie vier nebeneinander liegende Linien, einen 3×3-Bus oder ein kompatibles manuell platziertes Raster erkennen. Der Start muss horizontal sein und die Endpunkte müssen offen und eindeutig sein. Wand-/Bodenbefestigungen sind ausgeschlossen. Ein belegter Endpunkt oder eine unregelmäßige Anordnung ist kein gültiges Fortsetzungsziel. Die Fortsetzung kann nach dem horizontalen Start ansteigen.

Bestehende Leitungen und Stützen bleiben an Ort und Stelle; nur neue Konstruktionen werden berechnet.

## Spuren hinzufügen und rückwärts arbeiten

Erhöhe die Anzahl der Spuren oder Ebenen des fortgesetzten Busses, um weitere Linien hinzuzufügen. Zum Beispiel: Setze vier Spuren fort und wachse auf sechs: Die ursprünglichen vier bleiben intakt, während Smart die fehlenden Startstützen und neuen Routenteile für die hinzugefügten Spuren liefert. Die Erweiterung ist nicht auf zwei zusätzliche Spuren beschränkt.

Nach dem Bauen setze vom offenen Start einer hinzugefügten Spur fort und gehe rückwärts zu ihrer Quelle. Der Förderstrom bleibt pro Spur erhalten, einschließlich Bussen, deren Förderbänder in entgegengesetzte Richtungen laufen. Inspeziere die Flusspfeile; das Umkehren der Gehrichtung darf die Transportrichtung eines bestehenden Förderbands nicht umkehren.

## Steuern und bearbeiten

| Steuerung | Gehen-Operation |
|---|---|
| Vorwärts / Skalierung X | Segment hinzufügen; verringern, um das letzte Segment zu entfernen |
| Skalierung Y / Z | Bus-Spuren / -Ebenen anpassen, wo unterstützt |
| Abstand | Vorwärtsdistanz des Segments |
| Drehung | Kurve |
| Stufen | Anstieg oder Abstieg |
| Versatz | Seitliche Verschiebung |

Siehe [Steuerung](de-Controls) für Standardwerte. Gehen ist **segmentrelativ**; Spielerrelative Skalierung ändert diese Routenbedeutungen nicht. Smart Camera kann dem führenden Segment folgen, während du am Start bleibst.

Der Gehen-Tab listet die **Vorwärts-, Kurven-, Anstiegs-, Verschiebungs-** und **Vorschau-Endpunkt**-Richtung jedes Segments auf. Bearbeite ein früheres Segment, um den Rest der Vorschau umzugestalten. Wenn **Segmentbearbeitungen sofort anwenden** deaktiviert ist, bleiben die sichtbaren Werte ausstehend, bis Anwenden gewählt wird. Verbindungsoptionen wie Stufe, Routing und unterstützte Fluss-/Stilpräferenzen sind live und separat beschriftet.

![Gehen-Segmenttabelle, Vorschau-Richtung und live Verbindungsoptionen](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/walking-segments.png)

## Familienregeln

- Förderbänder behalten Standard-Fluss-, Spannweiten- und Steigungsbeschränkungen. Verwende Förderlifte separat, wo ein Förderband keinen Anstieg schaffen kann.
- Pipelines und Hypertubes folgen ihren eigenen Standard-Routing-Beschränkungen. Sie haben keine Förderband-artige Item-Flussrichtung.
- Schienenkurven verwenden Standard-Routing und die **maximalen 100 m gelten für die gesamte gebogene Strecke**, nicht nur für die gerade Distanz zwischen den Endpunkten. Verkürze eine Kurve oder teile sie bei Bedarf in mehr Segmente auf. Getrennte Linien behalten getrennte Prellböcke.
- Fahrzeugpfade sind gerichtete Routen. Verbinde den passenden freien Endpunkt und verwende die korrekte Fahrtrichtung. Um eine fertige Route mit einem Fahrzeug zu testen, stelle die Standard-Stationsverbindungen, Treibstoff, Strom und den Zeitplan bereit, die es benötigt; ein sichtbarer Pfad allein ist kein laufender Transportdienst.

## Bauen oder abbrechen

Feuere ab, um die neue Route zu bestätigen. Fehlende Materialien, veraltete Endpunkte oder ein Standard-ungültiges Segment verhindern den Bau; korrigiere die Vorschau, bevor du es erneut versuchst. Abbrechen oder Einstecken verwirft eine ungebaute Route. Das Wechseln der Aufgabe warnt, wenn diese Route verloren gehen würde.

Die Vorschau für Gehen erfolgt lokal, und die Konstruktion wird im Mehrspielermodus vom autoritativen Spiel überprüft. Vorhandene Routenobjekte bleiben normale Satisfactory-Gebäude. Siehe [Kompatibilität und Mehrspielermodus](de-Compatibility-and-Multiplayer).

## Beispiele für Transportvorschauen

![Eine Gehen-Kurve für Schienen und ihre Zufahrt auf einer freien Plattform.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/rail-walking.png)

Eine Gehen-Kurve für Schienen und ihre Zufahrt auf einer freien Plattform.

![Eine erhöhte Seitenansicht trennt das gerade Fahrzeugpfad-Segment von seiner gekrümmten Fortsetzung.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/vehicle-walking.png)

Eine erhöhte Seitenansicht trennt das gerade Fahrzeugpfad-Segment von seiner gekrümmten Fortsetzung.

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
