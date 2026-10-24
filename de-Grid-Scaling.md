[English](Grid-Scaling) · [Deutsch](de-Grid-Scaling) · [Español](es-Grid-Scaling) · [Français](fr-Grid-Scaling) · [Italiano](it-Grid-Scaling) · [日本語](ja-Grid-Scaling) · [한국어](ko-Grid-Scaling) · [Polski](pl-Grid-Scaling) · [Português (Brasil)](pt-BR-Grid-Scaling) · [Русский](ru-Grid-Scaling) · [Türkçe](tr-Grid-Scaling) · [简体中文](zh-Hans-Grid-Scaling) · [繁體中文](zh-Hant-Grid-Scaling) · [Български](bg-Grid-Scaling) · [Magyar](hu-Grid-Scaling) · [Norsk](no-Grid-Scaling) · [Українська](uk-Grid-Scaling) · [Tiếng Việt](vi-Grid-Scaling) · [العربية](ar-Grid-Scaling) · [فارسی](fa-Grid-Scaling) · [ไทย](th-Grid-Scaling)

> Die gemeinsam verwendeten Screenshots zeigen die englische Benutzeroberfläche.

# Raster-Skalierung

Raster-Skalierung ist die Hauptfunktion von Smart!. Sie ermöglicht es, aus einer FICSIT-Bauwerkzeug-Vorschau viele Gebäude zu erstellen.

Verwende es für:

- Große Fundament-Plattformen.
- Reihen von Maschinen.
- Lager-Wände.
- Wiederholte Wände, Rampen, Barrieren und andere einfache Gebäude.

![Rasteranzahlen und ihre entsprechenden Fundament-Vorschauen](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/scaling.png)

## So verwendest du es

1. Rüste ein Gebäude aus.
2. Ziele auf die Stelle, an der das erste Gebäude platziert werden soll.
3. Erhöhe X, Y oder Z, bis die Vorschau dem gewünschten Layout entspricht.
4. Klicke einmal, um das gesamte Raster zu bauen.

Smart! zeigt die vollständige Vorschau an, bevor du bestätigst. Jedes kopierte Gebäude kostet Materialien.

## Panel-, Rad- und Tastatursteuerungen

- **Panel:** Öffne **K → Skalierung**, gib die X/Y/Z-**Raster**-Anzahlen ein und verwende die Richtungstaste für jede Achse. Drücke **Anwenden**, wenn sofortige Platzierungsänderungen deaktiviert sind.
- **Mausrad:** Halte `X` für X, `Z` für Y oder `X + Z` für Z gedrückt und scrolle dann.
- **Ziffernblock:** Verwende `8/5` für X, `6/4` für Y und `9/3` für Z.

Das Laufzeit-HUD meldet das Raster und die aktive Anpassung. Spielerrelativ ändert, wie Weltsteuerungen die Richtung wählen; das Panel behält Raster X/Y/Z bei. Siehe [Steuerelemente](de-Controls) und [Transformationen](de-Transforms).

## Verständnis von X, Y und Z

| Achse | In einfachen Worten |
|------|-------------------|
| X | Vorwärts/Rückwärts vom Startgebäude |
| Y | Links/Rechts vom Startgebäude |
| Z | Auf/Ab-Ebenen |

Die genaue Richtung folgt der Drehung des Gebäudes. Wenn du das Hologramm drehst, dreht sich das Raster mit.

## Negative Werte

Verwende die +/- Richtungstasten pro Achse im Panel oder die entsprechenden Richtungssteuerungen, um ein Raster in die entgegengesetzte Richtung zu erweitern. Dies ist nützlich, wenn der Startpunkt auf der gegenüberliegenden Seite eines Layouts liegt und du möchtest, dass das Raster auf dich zu wächst.

Für den vollständigen Workflow zur Platzierung von Förderlifts siehe [Förderlift-Raster](de-Conveyor-Lift-Grids).

## Ausgewählte Formen und spezielle Achsen

Förderlift Mk.1–Mk.6 können wiederholt werden, nachdem das erste Ende, die Höhe und die obere Richtung ausgewählt wurden. Kopien behalten die Form und den Fluss des Förderlifts bei; jeder benötigt seine eigene geeignete Standard-Befestigung. Standard-Stützen verwenden ihre akzeptierte Neigung für Kopien und Abstände. Pipeline- und Hypertube-Wandhalterungen folgen der ausgewählten Elternrotation, einschließlich vertikaler Verläufe. Die Pfeile und Spielerrelativ-Steuerungen verwenden denselben Rahmen; das Panel behält X/Y/Z-Felder bei.

Träger behalten die ausgewählte Länge und den Modus bei, Leitern behalten den Standard-Segmentabstand bei und Sprungflächen behalten ihren ausgewählten Abschusswinkel bei. Schild-Raster bieten **Auto / Keine** Stützen; verwende normales Präzises Bewegen, um sie zu positionieren. Standard-Befestigung und Platzierungsrechte gelten weiterhin.

## Große Raster

Smart! ist darauf ausgelegt, in großem Maßstab zu bauen. Große Vorschauen verwenden, wo unterstützt, leichtere Darstellungen, und das Vergrößern eines Rasters fügt nur den neuen Teil hinzu – alles, was du bereits platziert hast, bleibt an Ort und Stelle, anstatt dass die gesamte Vorschau neu gezeichnet wird. Wenn du direkt zu einem sehr großen Raster springst, wird es sich nach und nach innerhalb eines Augenblicks aufbauen, anstatt einzufrieren, während alles auf einmal erscheint. (Extrem große Raster sind immer noch durch die Kapazität der Spiel-Engine begrenzt; Smart! warnt dich, wenn du dich dieser Grenze näherst. Wenn eine Platzierung zu groß ist, als dass das Spiel sie mit einem Klick akzeptieren kann, verweigert Smart! sie nun mit einer Meldung "Platzierung zu groß", anstatt still zu scheitern – deine Vorschau bleibt erhalten, also verkleinere sie einfach um ein oder zwei Stufen, platziere sie und fahre das Raster von dort aus fort.)

## Unterstützte Bauobjekte

Smart! funktioniert am besten mit Bauobjekten des Grundspiels, die eine bekannte Größe und normales Platzierungsverhalten haben. Einige spezielle Satisfactory-Hologramme sind komplexer und benötigen möglicherweise eine dedizierte Smart!-Unterstützung.

Auch Stützen als Bauobjekte skalieren – Förderbandstützen, Pipeline-Stützen und Pipeline-Wandhalterungen – und Smart! überträgt ihre Höhe (und den oberen Winkel einer Pipeline-Stütze) über die gesamte Linie. Wenn du eine Linie von Stützen skalierst, kann Smart! auch den Förderband- oder Rohrverlauf zwischen ihnen bauen; siehe [Auto-Connect](de-Auto-Connect).

Ein- und zweiseitige Wandstromverteiler Mk.1-Mk.3 unterstützen die Rasterskalierung mit einem Standardintervall von 1 m. Ihre Stromvorschauen berücksichtigen die Verbindungskapazität jeder Auslassseite.

Wenn ein Bauobjekt nicht korrekt skaliert wird, versuche es zuerst mit einem kleineren Test und melde den Namen des Bauobjekts in einem Issue.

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
