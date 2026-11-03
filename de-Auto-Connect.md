[English](Auto-Connect) · [Deutsch](de-Auto-Connect) · [Español](es-Auto-Connect) · [Français](fr-Auto-Connect) · [Italiano](it-Auto-Connect) · [日本語](ja-Auto-Connect) · [한국어](ko-Auto-Connect) · [Polski](pl-Auto-Connect) · [Português (Brasil)](pt-BR-Auto-Connect) · [Русский](ru-Auto-Connect) · [Türkçe](tr-Auto-Connect) · [简体中文](zh-Hans-Auto-Connect) · [繁體中文](zh-Hant-Auto-Connect) · [Български](bg-Auto-Connect) · [Magyar](hu-Auto-Connect) · [Norsk](no-Auto-Connect) · [Українська](uk-Auto-Connect) · [Tiếng Việt](vi-Auto-Connect) · [العربية](ar-Auto-Connect) · [فارسی](fa-Auto-Connect) · [ไทย](th-Auto-Connect)

> Die gemeinsam verwendeten Screenshots zeigen die englische Benutzeroberfläche.

# Auto-Connect

Auto-Connect versucht, Förderbänder, Pipelines, Hypertubes und Stromleitungen für eine Smart!-Vorschau zu erstellen, wenn die Verbindung offensichtlich ist.

Es ist bewusst vorsichtig. Wenn sich Smart! nicht sicher ist, ob die Verbindung gültig ist, überspringt es diese, anstatt ein unordentliches oder fehlerhaftes Layout zu bauen.

## Verbindungen ändern

Öffne **K → Skalierung** und nutze den entsprechenden Abschnitt **Auto-Connect** für das ausgewählte Bauobjekt. Bei unterstützten Logistik-Bauobjekten öffnet `U` die Verbindungseinstellungen. Globale Standardwerte findest du unter **Optionen → Mod-Einstellungen → Smart!**; die aktuellen Vorschauauswahlen sind im Panel. Verbindungseinstellungen werden live aktualisiert, unabhängig von **Platzierung sofort anwenden**.

Nutze das Panel, das Mausrad oder den Ziffernblock, um das Raster zu gestalten; inspiziere die generierten Verbindungen und Richtungspfeile in der Welt, bevor du baust. HUD meldet Platzierungswerte, anstatt ein weiteres Formular für Verbindungseinstellungen bereitzustellen. Siehe [Steuerung](de-Controls) für Standardtasten und Spieler-relatives Verhalten.

## Förderband-Auto-Connect

Nutze Förderband-Auto-Connect beim Skalieren von:

- Förderbandsplitter.
- Förderband-Fusionatoren.
- Förderbandstützen.
- Maschinenreihen mit nahen Eingängen oder Ausgängen.

Smart! kann Förderbänder zwischen kompatiblen Verteilern und von Verteilern zu nahen Maschinen als Vorschau anzeigen.

Siehe die schrittweise Anleitung [Lift-gestütztes Auto-Connect](de-Lift-Assisted-Auto-Connect).

### Verteilerzweige

Ein Splitter- oder Fusionsatorzweig muss auf den Maschinenanschluss zeigen, den er bedient. Smart! erlaubt einen Zweig pro Fabrik und sendet keine zwei Zweige auf dieselbe Seite einer Maschinenreihe. Gegenüberliegende Maschinenreihen können gegenüberliegende Zweige nutzen. Diese Regeln gelten auch für Smart sowie die Varianten Programmierbar und Priorität. Drehen oder verschieben Sie den Verteiler, wenn der gewünschte Anschluss nach außen zeigt; ein ungenutzter, nach außen zeigender Anschluss ist normal und erzeugt für sich allein keine Warnung.

### Lift-gestützte Maschinenverbindungen

Wähle **Nur Förderbänder** (Standard), **Förderlift am Verteiler** oder **Förderlift am Gebäude** im Panel oder in den globalen Förderband-Auto-Connect-Einstellungen. Die Förderlift-Optionen behandeln den Höhenunterschied, während die flache Förderbandebene an der Maschinenverbindung beibehalten wird. Nutze Versatz und Z-Skalierung, um Förderbandsplitter oder Förderband-Fusionatoren in verschiedenen Höhen und Abständen entlang einer Manufaktor-Linie zu platzieren.

Smart nutzt die bestehenden Regeln zur Portauswahl, bewahrt den Fluss und berechnet Kosten für die neuen Förderlifte und Bänder. Passende native direkte Andockstellen benötigen kein zusätzliches Band und verursachen keine Kosten. Ein Förderlift umgeht keine Freischaltungen, native Anbringungsregeln oder ungültige Routen.

![Lift am Gebäude: Türkisfarbene Lift- und Förderbandvorschauen verbinden die erhöhten Förderbandsplitter mit den Eingängen der vorhandenen Konstruktoren.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/lift-at-building-side.png)

Lift am Gebäude: Türkisfarbene Lift- und Förderbandvorschauen verbinden die erhöhten Förderbandsplitter mit den Eingängen der vorhandenen Konstruktoren.

## Pipeline-Auto-Connect

Nutze Pipeline-Auto-Connect beim Skalieren von:

- Pipeline-Kreuzungen.
- Pipeline-Stützen (Boden und Wand).
- Flüssigkeitsmaschinen.
- Flüssigkeitsspeichern.

Smart! kann Pipeline-Verbindungen als Vorschau anzeigen, wenn die Pipeline-Endpunkte kompatibel sind.

**Skalierte Pipeline-Stützen bauen eine Pipeline-Strecke.** Wenn du eine Reihe von Pipeline-Stützen oder Pipeline-Wandhalterungen skalierst, verlegt Smart! eine verbundene Pipeline-Strecke zwischen den Kopien – genau wie eine skalierte Reihe von Förderbandstützen eine Förderbandstrecke baut. Die Flüssigkeit fließt durch die gesamte Strecke, und der eigene Einrastpunkt jeder Stütze bleibt frei, sodass du weiterhin manuell eine Pipeline daran anschließen kannst. Die Höhe der Bodenstütze und der Winkel des Oberteils werden über die gesamte Linie übernommen, sodass eine geneigte Strecke konsistent bleibt.

Generierte Pipelines erben die Farbe von einer verbundenen Quell-Pipeline. Ein Verbinder erbt die Farbe nur, wenn die Farben der verbundenen Pipelines übereinstimmen; das Verschieben einer Vorschau zu einer Verbindung ohne Farbquelle stellt die ursprüngliche Farbe wieder her.

Verbindungseinstellungen sind live: Das Ändern der Pipeline-Stufe, des Stils oder des Routings aktualisiert die Vorschau sofort. **Platzierung sofort anwenden** steuert die Rastergeometrie, nicht diese Einstellungen.

![Ein gedrehtes Raster aus Pipeline-Wandhalterungen mit der Vorschau der verbindenden Rohrleitung.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/pipe-wall-rotation.png)

Ein gedrehtes Raster aus Pipeline-Wandhalterungen mit der Vorschau der verbindenden Rohrleitung.

### Rohrleitungskreuzungszweige

Zweige von Rohrleitungskreuzungen folgen denselben Regeln für Ausrichtung und Maschinenseite. Anschlüsse von T- und Kreuzverteilern behalten ihre tatsächlichen Richtungen bei, wenn sie gedreht werden. Smart! überspringt einen ungeeigneten Zweig, behält aber gültige Verbindungen bei. Routenlängen- und Förderbandneigungsprüfungen verwenden die geltenden nativen Baugrenzen, anstelle einer universellen Grenze von 25 m für Rohre oder 30 Grad für Förderbänder.

## Hypertube-Auto-Connect

Nutze Hypertube-Auto-Connect beim Skalieren von:

- Modulare Hypertubestütze.
- Hypertube-Wandhalterung.

**Skalierte Hypertube-Stützen bauen eine Hypertube-Strecke.** Wenn du eine Reihe aus Stützen des Typs Modulare Hypertubestütze skalierst, verlegt Smart! eine verbundene Hypertube-Strecke zwischen den Kopien – genau wie eine skalierte Reihe von Förderbandstützen eine Förderbandstrecke oder Pipeline-Stützen eine Pipeline-Strecke bauen. Die Strecke folgt dem Abstand und der Höhe der Linie und kann steil ansteigen, und der eigene Einrastpunkt jeder Stütze bleibt frei, sodass du weiterhin manuell eine Hypertube daran anschließen kannst.

Hypertube-Auto-Connect hat seinen **eigenen Aktivierungsschalter und Routing-Modus**, unabhängig von Pipelines – stelle sie im Smart-Panel, in den Auto-Connect-Einstellungen während des Bauens (halte `U` gedrückt) oder in der Mod-Konfiguration ein. Siehe [Einstellungen-Referenz](de-Settings-Reference).

## Gedrehte Wandstützen-Strecken

Kopien von Pipeline- und Hypertube-Wandstützen folgen der vollständigen Drehung des Elternobjekts. Die **Wanddrehung** im Panel bietet native **45°-Schritte**, einschließlich einer vertikalen Strecke. Dies ist getrennt von der Raster-Drehung, die eine Sequenz von Kopien biegt.

In den Steuerungsoptionen „Gebäude relativ“ folgt Y der gedrehten Wandlinie. In den Steuerungsoptionen „Spieler relativ“ folgt die vertikale Eingabe der am stärksten vertikalen unterstützten Richtung: Bei einer vertikalen Wandlinie vergrößert **X+Z + Mausrad** die Linie vertikal, während **Z + Mausrad** sie seitlich vergrößert. Das Panel behält seine X/Y/Z-Spalten bei; nutze die Pfeile, um diese Achsen anzuzeigen. Förderband-Wandanschlüsse behalten ihre Standard-Orientierungsbeschränkungen bei und nutzen Förderlifte für den vertikalen Transport.

![Kopien der Hypertube-Wandhalterung behalten den gewählten Winkel bei; die Vorschau zeigt die verbindende Strecke.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/hypertube-wall-rotation.png)

Kopien der Hypertube-Wandhalterung behalten den gewählten Winkel bei; die Vorschau zeigt die verbindende Strecke.

## Strom-Auto-Verbindung

Nutze die Strom-Auto-Verbindung beim Skalieren von:

- Strommasten.
- Ein- und beidseitigen Wandstromverteilern, Mk.1–Mk.3.
- Reihen von Maschinen mit Stromversorgung.

Smart! kann Masten mit benachbarten Masten verbinden und je nach Einstellungen und Kapazität Maschinen mit Masten verbinden. Der Auto-Modus schließt eine durchgehende Kette über horizontale und vertikale Verteiler-Raster. Beidseitige Verteiler zählen die verfügbaren Slots jeder Seite separat und können benachbarte nicht verbundene Gebäude von jeder Seite aus versorgen. Die Standard-Kabelreichweite und die freischaltabhängigen Socket-Kapazitäten gelten weiterhin.

## Wenn eine Verbindung fehlt

Prüfe:

- Auto-Verbindung ist im Smart Panel aktiviert.
- Das Förderband, die Pipeline oder die Stromstufe ist verfügbar.
- Die Entfernung ist angemessen.
- Die Anschlüsse zeigen in kompatible Richtungen.
- Die Strommasten haben noch freie Verbindungs-Slots.

Einige Layouts erfordern danach immer noch eine manuelle Verbindung. Das ist normal.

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
