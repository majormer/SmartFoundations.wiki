[English](Blueprints) · [Deutsch](de-Blueprints) · [Español](es-Blueprints) · [Français](fr-Blueprints) · [Italiano](it-Blueprints) · [日本語](ja-Blueprints) · [한국어](ko-Blueprints) · [Polski](pl-Blueprints) · [Português (Brasil)](pt-BR-Blueprints) · [Русский](ru-Blueprints) · [Türkçe](tr-Blueprints) · [简体中文](zh-Hans-Blueprints) · [繁體中文](zh-Hant-Blueprints) · [Български](bg-Blueprints) · [Magyar](hu-Blueprints) · [Norsk](no-Blueprints) · [Українська](uk-Blueprints) · [Tiếng Việt](vi-Blueprints) · [العربية](ar-Blueprints) · [فارسی](fa-Blueprints) · [ไทย](th-Blueprints)

> Die gemeinsam verwendeten Screenshots zeigen die englische Benutzeroberfläche.

# Smart! Baupläne

Wiederhole einen gespeicherten Bauplan in einem Smart Raster und verbinde kompatible Endpunkte zwischen benachbarten Kopien. Jede Kopie bleibt ein separater nativer Bauplan; Smart fügt die Verbindungen zwischen ihnen zu den normalen Baukosten hinzu.

## Plane die beabsichtigten Verbindungen

Lasse **offene Enden** an den Kanten, die du verbinden möchtest: Enden von Förderbändern, Pipelines, Hypertubes oder Schienen, oder gerichtete Endpunkte von Fahrzeugpfaden. Ein Maschinen- oder Verteiler-Port allein ist keine Aufforderung, jeden passenden Port in der Nähe zu verbinden. Bewahre klare, kompatible Endpunkte auf und prüfe die Bauvorschau.

1. Speichere das wiederholbare Modul im nativen Bauplan-Designer.
2. Wähle diesen Bauplan im FICSIT-Bauwerkzeug aus.
3. Erhöhe das Raster und passe den Abstand an.
4. Überprüfe die Naht-Vorschauen und die gesamten Materialkosten, dann baue.

## Unterstützte Nähte

| Familie | Was zu prüfen ist |
|---|---|
| Förderbänder | Kompatible offene Enden und Item-Fluss; Standard-Spannweiten-, Kurven- und Steigungsgrenzen |
| Pipelines | Offene passende Enden; Standard-Routing und Längenbeschränkungen |
| Hypertubes | Kompatible offene Enden; eine durchgehende Route und ein mit Strom versorgter Eingang für die Reise |
| Schienen | Freie passende Endpunkte; Standard-gültige Kurven mit einer 100-m-Grenze für die gesamte Spline |
| Fahrzeugpfade | Kompatible gerichtete freie Enden; bewahre die Reiserichtung und die Standard-Pfadgültigkeit |
| Strom | Passende berechtigte Sockets mit Kapazität; aktiviere auch die Strom-Auto-Verbindung |

Verbindungen können benachbarte Zeilen und Spalten verbinden. Vertikale Pipeline-/Hypertube-Endpunkte können kompatible gestapelte Kopien verbinden. Bestehende interne Verbindungen bleiben erhalten; Endpunkte, die belegt, mehrdeutig oder ungültig sind, sind keine Erlaubnis, eine Route zu erfinden.

## Baupläne mit Förderlift-Enden stapeln

Ohne berechtigte offene Förderlift-Enden verwenden gestapelte Kopien den konfigurierten Standard-**Z-Abstand**.

Mit Förderlift-Enden sucht Smart nach kompatiblen ungelösten Förderlift-Endpunkten, die in entgegengesetzte Richtungen zeigen und einen kompatiblen Förderbandfluss haben. Es versucht, gestapelte Kopien mit **einem gemeinsamen Z-Abstand für das gesamte Raster** auszurichten. Ein verbindendes Förderband kann leicht geneigt sein, wenn die Standard-Förderbandregeln dies erlauben; die Endpunkte müssen keine perfekt waagerechte gerade Linie bilden.

Dies ist kein separater Z-Versatz für jede Spur, und es verbindet nicht jeden Maschinen-Port. Widersprüchliche oder mehrdeutige Enden können nicht mehrere verschiedene Ebenenhöhen definieren. Prüfe den ausgewählten Abstand und die Naht-Vorschau, statt anzunehmen, dass jedes Ende verbunden werden kann. Förderlift-Platzierung, Förderbandneigung, Länge, Freischaltungen und Materialien behalten ihre Standard-Beschränkungen bei.

## Abstand und Einstellungen

Unter **Gebäudeverhalten** stelle separate **Bauplan-Standard X/Y/Z-Abstand (m)**-Werte ein. Die Standardwerte sind 1 m; 0 erlaubt bündiges Kacheln. Die aktuellen Panel-Abstandseinstellungen ersetzen diese Standardwerte für die Bauplan-Sitzung; das Ändern des Bauplans oder das Einstecken des Werkzeugs stellt die konfigurierten Standardwerte wieder her. Die Förderlift-End-Ausrichtung kann ein gemeinsames Z-Intervall für berechtigte gestapelte Layouts wie oben beschrieben bestimmen.

**Bauplan-Naht-Auto-Verbindung** ist unabhängig von der normalen Auto-Verbindung für nahe Förderbänder/Pipelines. Stromnähte erfordern zusätzlich die **Strom-Auto-Verbindung**. Interne Drähte zählen zur Socket-Kapazität, und jede Wandstromverteiler-Seite hat ihre eigenen Slots. Getrennte interne Stromkreise bleiben getrennt.

## Besitz, Grenzen und Mehrspieler

Jede Kopie bleibt unabhängig abbaubar. Innerhalb eines nativen Designers gehört die erlaubte Smart-Konstruktion zu diesem Designer; Smart erteilt keine Erlaubnis, ein Gebäude zu platzieren, das der Designer ablehnt.

Die **Sicherheitslimit für Blaupausenplatzierung** unter Gebäudeverhalten ist standardmäßig aktiviert. Für einen entfernten Mehrspieler-Client blockiert sie ein Bauplan-Raster mit einer geschätzten Anzahl von über 2.000 Gebäuden, wobei das Original und alle Kopien gezählt werden. Sie können diese Einstellung live deaktivieren, um eine größere Platzierung zu versuchen, mit erhöhtem Risiko für Einfrieren, Trennung und Fehler. Normale Material-, Platzierungs- und Konstruktionsnutzlastprüfungen gelten weiterhin. Bauen Sie in kleineren Abschnitten, wenn eine Platzierung abgelehnt wird.

Im Mehrspielermodus prüft die zuständige Spielinstanz die Konstruktion; es gelten normale Kosten. Ein geänderter Endpunkt oder unzureichende Ressourcen können eine zuvor gültige Bauvorschau ungültig machen. Siehe [Auto-Verbindung](de-Auto-Connect) und [Kompatibilität und Mehrspieler](de-Compatibility-and-Multiplayer).

## Beispiel für gestapelte Förderlift-Enden


![Zwei Fabriketagen als Baupläne, jeweils mit einem Konstruktor und außenliegenden Förderliften. Smart! verbindet den Ausgangslift der unteren Etage mit dem Eingangslift der oberen Etage.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-factory-floors.png)

Zwei Fabriketagen als Baupläne, jeweils mit einem Konstruktor und außenliegenden Förderliften. Smart! verbindet den Ausgangslift der unteren Etage mit dem Eingangslift der oberen Etage.

Platziere die Förderlifte außerhalb der Fabriketage, damit ihre Schächte und Gehäuse nicht mit den wiederholten Gebäuden kollidieren. Lass an den Etagengrenzen kompatible Ein- und Ausgangsenden offen. Smart! kann anhand dieser Enden einen gemeinsamen Etagenabstand bestimmen und die Kopien verbinden. Dieses Bild zeigt die Anordnung der Verbindungen; Produktionsrezepte und Stromversorgung müssen noch eingerichtet werden.

## Verbindungen zwischen Bauplänen mit Schienen und Fahrzeugrouten

![Im Vordergrund verbindet Smart! zwei Schienen-Bauplanmodule mit dem mittleren Gleisabschnitt. Beide äußeren Enden und beide Verbindungsstellen sind sichtbar.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-rail-seam.png)

Im Vordergrund verbindet Smart! zwei Schienen-Bauplanmodule mit dem mittleren Gleisabschnitt. Beide äußeren Enden und beide Verbindungsstellen sind sichtbar.

Lass an jeder vorgesehenen Grenze ein Schienenende frei. Das Verbindungsgleis muss die Kurven- und Längenbeschränkungen des Spiels einhalten. Eine optische Ausrichtung reicht nicht aus: Prüfe, ob die Vorschau tatsächlich beide Enden verbindet.

![Gerichtete Abschnitte einer Fahrzeugroute verbinden benachbarte Bauplankopien. Die Pfeile zeigen die entgegengesetzten Fahrtrichtungen der beiden parallelen Spuren.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/blueprint-vehicle-seam.png)

Gerichtete Abschnitte einer Fahrzeugroute verbinden benachbarte Bauplankopien. Die Pfeile zeigen die entgegengesetzten Fahrtrichtungen der beiden parallelen Spuren.

Wähle eine Fahrzeugroute zum Bauen aus, um ihre Richtungspfeile zu sehen. Verbinde ein abgehendes Ende mit einem kompatiblen ankommenden Ende; räumliche Nähe allein ergibt keine gerichtete Route. Die Farben zeigen hier die Streckenabschnitte im Bauwerkzeug, keinen neuen Gehen-Verlauf. Diese Nahaufnahme konzentriert sich auf die Verbindungen zwischen den Kopien.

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
