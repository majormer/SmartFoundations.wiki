[English](Settings-Reference) · [Deutsch](de-Settings-Reference) · [Español](es-Settings-Reference) · [Français](fr-Settings-Reference) · [Italiano](it-Settings-Reference) · [日本語](ja-Settings-Reference) · [한국어](ko-Settings-Reference) · [Polski](pl-Settings-Reference) · [Português (Brasil)](pt-BR-Settings-Reference) · [Русский](ru-Settings-Reference) · [Türkçe](tr-Settings-Reference) · [简体中文](zh-Hans-Settings-Reference) · [繁體中文](zh-Hant-Settings-Reference) · [Български](bg-Settings-Reference) · [Magyar](hu-Settings-Reference) · [Norsk](no-Settings-Reference) · [Українська](uk-Settings-Reference) · [Tiếng Việt](vi-Settings-Reference) · [العربية](ar-Settings-Reference) · [فارسی](fa-Settings-Reference) · [ไทย](th-Settings-Reference)

# Einstellungen-Referenz

Diese Seite erklärt, wofür die Smart! Einstellungen sind. Die Namen können zwischen Versionen leicht variieren.

Finde sie im **Hauptmenü → Mods → Smart!**. Änderungen hier **bleiben zwischen Spielständen und Sitzungen erhalten**. (Tastaturbelegungen sind separat — siehe [Steuerung](de-Controls).)

## Förderband Auto-Verbinden

Verwende diese Einstellungen, um Förderband-Vorschauen zu steuern.

- Förderband Auto-Verbinden aktivieren oder deaktivieren.
- Verteilerartige Logistik wie Splitter und Fusionatoren einbeziehen.
- Haupt-Förderband-Stufe wählen.
- Förderband-Stufe für Maschinenverbindungen wählen.
- Routing-Stil wählen: Standard, Kurve oder Gerade.
- Handhabung der Maschinenverbindungshöhe wählen: **Nur Förderbänder**, **Förderlift am Verteiler** oder **Förderlift am Gebäude**. Nur Förderbänder ist der Standard.
- Stapelbare Förderbandstützen-Verhalten aktivieren.

## Rohr Auto-Verbinden

Verwende diese Einstellungen, um Rohr-Vorschauen zu steuern.

- Rohr Auto-Verbinden aktivieren oder deaktivieren.
- Haupt-Rohr-Stufe wählen.
- Rohr-Stufe für Maschinenverbindungen wählen.
- Routing-Stil wählen: Auto, Auto 2D, Gerade, Kurve, Nudel oder Horizontal-zu-Vertikal.
- Rohr-Indikator-Stil wählen, wo verfügbar.

Verbindungseinstellungen sind live: Änderungen an Stufe, Stil und Routing aktualisieren die Vorschau sofort. Die Platzierungs-Option Anwenden steuert die Rastergeometrie separat.

## Hypertube Auto-Verbinden

Ein separater Schalter für Hypertube-Vorschauen, unabhängig vom Rohr Auto-Verbinden.

- **Hypertube Auto-Verbinden** — Hypertube Auto-Verbinden aktivieren oder deaktivieren. **Standardmäßig aktiviert.** (Hinzugefügt in 33.1.0.)
- Hypertube-Routing-Modus wählen.

## Strom-Auto-Verbindung

Verwende diese Einstellungen, um Stromkabel-Vorschauen zu steuern.

- Strom Auto-Verbinden aktivieren oder deaktivieren.
- Verbindungsmodus wählen.
- Verbindungsbereich festlegen.
- Mastverbindungen reservieren, damit Smart! nicht jeden Slot füllt.
- **Strom daisy-chainen beim Skalieren** — wenn Verbesserte Stromanschlüsse freigeschaltet sind, verdrahtet das Skalieren einer Fabrik oder eines Generators entlang der X-Achse von Smart jede Kopie direkt mit der nächsten, anstatt einen Mast zu jeder zu führen, was dem üblichen Verteiler-Layout ohne separaten Erweitern-Durchgang entspricht. Das Smart Panel kann dies für den aktuellen Bau überschreiben, und das HUD meldet die effektive Wahl. Es respektiert die verfügbare Kapazität jedes Verbinders. **Standardmäßig aktiviert.** (Hinzugefügt in 34.2.0.)

## Bauplan-Auto-Verbindung

Ein separater Schalter für die Nähte zwischen skalierten Kopien deiner **eigenen** Baupläne – unabhängig von der oben genannten Förderband- und Rohr-Auto-Verbindung, sodass Kopien von Bauplänen ihre Verkabelung beibehalten können, auch wenn die reguläre Auto-Verbindung deaktiviert ist.

- **Bauplan-Naht-Auto-Verbindung** – Aktiviere oder deaktiviere die automatische Verbindung von Förderbändern, Rohren, Hypertubes, Schienen, gerichteten Fahrzeugpfaden und zulässigen Stromverbindungen zwischen skalierten Bauplan-Kopien. **Standardmäßig aktiviert.** (Hinzugefügt in 34.2.0.)

Strom-Nahtverbindungen erfordern zusätzlich **Strom-Auto-Verbindung**. Jedes Kabel verwendet eine passende Steckdose an einem Strommast mit verfügbarer Kapazität; interne Drähte und die beiden Seiten eines Wandstromverteilers zählen separat.

## Sicherheitslimit für Blaupausenplatzierung

Die **Sicherheitslimit für Blaupausenplatzierung** unter Gebäudeverhalten ist standardmäßig aktiviert. Für einen entfernten Mehrspieler-Client blockiert sie ein Bauplan-Raster mit einer geschätzten Anzahl von über 2.000 Gebäuden, wobei das Original und alle Kopien gezählt werden. Sie können diese Einstellung live deaktivieren, um eine größere Platzierung zu versuchen, mit erhöhtem Risiko für Einfrieren, Trennung und Fehler. Normale Material-, Platzierungs- und Konstruktionsnutzlastprüfungen gelten weiterhin. Bauen Sie in kleineren Abschnitten, wenn eine Platzierung abgelehnt wird. Kein Neuladen der Welt ist erforderlich.

## Standardwerte für Bauplan-Abstände

Unter **Gebäudeverhalten** wähle mit **Standard-X/Y/Z-Abstand für Baupläne (m)** den Startabstand für jede Achse einer neuen Bauplan-Sitzung. Der Standardwert beträgt jeweils **1 m** und akzeptiert **0–100 m**. Null ermöglicht bündiges Anlegen; sehr kurze Abstände lassen möglicherweise keinen Platz für Förderband- oder Rohrnähte.

Die Überschreibungen für Panel-Abstände gelten für die aktuelle Bauplan-Sitzung, einschließlich wiederholter Platzierungen. Die Auswahl eines anderen Bauplans oder das Einstecken des Werkzeugs startet eine neue Sitzung mit deinen Standardwerten. Zulässige ungelöste Förderlift-Enden können gestapelte Kopien unter Verwendung eines gemeinsamen Z-Abstands und nativ gültiger Förderband-Steigungen ausrichten. Ohne diese Enden bleibt der Standard-Z-Abstand aktiv. Siehe [Baupläne](de-Blueprints). Die Einstellungen werden live gelesen; ein Neuladen der Welt ist nicht erforderlich.

## Verhalten der Auto-Verbindung

- **Reichweite für nahe Logistik** – Wie weit Splitter, Fusionatoren, Rohr-Kreuzungen und Rohr-Bodenöffnungen bei der Auto-Verbindung in Richtung Fabrikanschlüsse reichen. Verringere diesen Wert, um zu verhindern, dass die Auto-Verbindung in benachbarte Fabrikgruppen reicht. **Standardmäßig 25 m** (das vorherige feste Verhalten). (Hinzugefügt in 34.2.0.)

## Erweitern

- Aktiviere oder deaktiviere Erweitern.
- Aktiviere oder deaktiviere das Kopieren von Stromverbindungen während des Erweiterns, wo unterstützt.
- Verkettung von Stromverbindungen Gebäude-zu-Gebäude entlang der Spur (sobald Verbesserte Stromanschlüsse freigeschaltet sind).
- Verkettung von Stromverbindungen bei Quellen ohne Masten beim Starten eines neuen Verteilers.

## Skalierung

- Auto-Halten bei Rasteränderung sperrt die Hologramm-Vorschau, nachdem du das Raster geändert hast, damit eine große Vorschau nicht versehentlich verschoben wird. **Standardmäßig aktiviert** (seit 32.1.2) – deaktiviere dies hier, wenn du möchtest, dass die Hologramm-Vorschau frei positionierbar bleibt; die native Halten-Taste hebt einzelne Sperren auf.
- **Steuerung relativ zum Spieler** – lässt das Gebäude der Blickrichtung folgen, anstatt festen Kompassachsen: Das Mausrad vergrößert den Bau in die Richtung, in die du schaust, und der Ziffernblock wird zum Kompass (weg/zum, rechts/links, hoch/runter). Gilt für Skalierung, Abstand, Stufen, Versatz und Drehung. **Standardmäßig deaktiviert** – deine klassischen Steuerungen bleiben unverändert, bis du dies aktivierst, und das Smart-Panel bleibt immer auf festen X/Y/Z-Achsen. Siehe [Steuerung](de-Controls) für die vollständige Aufschlüsselung. (Hinzugefügt in 34.1.0.)
- **Tippen zum Umschalten der Transformationsmodi** – Tippe eine Transformations-Taste (Abstand, Stufen, Versatz, Drehung oder Rezept bei einer Fabrik), um diesen Modus zu aktivieren; tippe erneut, um ihn zu deaktivieren; tippe eine andere Taste, um den Modus zu wechseln. Entwickelt für Controller, Steam Deck und Barrierefreiheits-Einstellungen – Steam Input Radial-/Touch-Menüs senden schnelle Tipps und können keine Taste halten. Das Einstecken des Werkzeugs, das Ändern von Gebäuden oder das Öffnen eines Panels hebt den Modus immer auf. **Standardmäßig deaktiviert** – das klassische Halten-zum-Verwenden-Verhalten bleibt unberührt, bis du dies aktivierst, und das Deaktivieren stellt es sofort wieder her. Siehe [Controller & Steam Deck](de-Controller-and-Steam-Deck) für Radial-Menü-Einstellungen. (Hinzugefügt in 34.2.0.)

## Scroll-Schritte

Zu finden unter **Gebäudeverhalten** in den Mod-Einstellungen. Wie stark sich eine Raster-Transformation pro Mausrad-Klick ändert. Diese vier Schritte werden von Raster-Skalierung, Erweitern, Wiederherstellen und Smart Gehen geteilt, daher ändert das Anpassen hier das Gefühl überall dort, wo du zum Bauen scrollst. (Hinzugefügt in 33.5.3.)

- **Abstandsschritt** (m) – Meter an Abstand, die pro Scroll-Klick hinzugefügt werden (auch Erweitern-Abstand und Vorrücken eines Gehen-Segments).
- **Stufenschritt** (m) – Meter an Stufen pro Klick (auch Anstieg eines Gehen-Segments).
- **Versatzschritt** (m) – Meter an Versatz pro Klick (auch Verschiebung eines Gehen-Segments).
- **Drehungsschritt** (Grad) – Grad an Drehung pro Klick (auch Wendung eines Gehen-Segments).

Die Standardwerte sind 0,5 m und 5°. Die Abstandsschritte akzeptieren 0,1–8 m; die Drehung akzeptiert 0,5–90°.

## Smart-Panel

- **Platzierung sofort anwenden** steuert die Raster-/Transformationsgeometrie. Wenn deaktiviert, aktualisiert Anwenden die Vorschau; Schließen verwirft nicht angewendete Platzierungsänderungen.
- **Segmentänderungen sofort anwenden** ist die entsprechende Geometrie-Steuerung für Gehen.
- Verbindungseinstellungen, Rezepte und anwendbare native Gebäudesteuerungen bleiben aktiv und sind separat beschriftet.
- Ein manuell verschobenes Panel merkt sich seine Position über Speicherstände hinweg; verwende die Positions-Zurücksetzung, um es wiederherzustellen.

## Smart-Upgrade

- **Demontage-Gruppen beibehalten** ist standardmäßig aktiviert. Unterstützte Ersetzungen behalten ihre ursprüngliche Gruppe; wenn deaktiviert, wird die Übertragung von Smart übersprungen, ohne die native Zugehörigkeit zu entfernen.

## HUD

- HUD ein- oder ausblenden.
- HUD-Skalierung ändern.
- HUD-Position ändern.
- Ein Theme aus den sechs HUD-Themes auswählen.
- **Layout von HUD nach Fortsetzen bearbeiten** aktivieren, dann verschieben/größenändern, Vorschau anzeigen, speichern oder abbrechen.
- **HUD-Darstellung zurücksetzen** stellt die Standardwerte wieder her. Die Darstellung von HUD und die Positionen der Panels gelten lokal für alle Spielstände; der Kamerabereich ändert diese nicht.

## Smart Camera 2.0-Kamerabereiche

In **Mods → Smart! Camera** erscheinen Ansichten automatisch unter den Namen des liefernden Mods und der Kamera, einschließlich inaktiver Ansichten. Die integrierte FICSIT-Bauwerkzeug-Ansicht verfügt über eine unabhängige Aktivierungskontrolle. Die Position pro Ansicht ist normalisiert auf 0–1, die Auflösung beträgt 64–2048 Pixel pro Achse, die Skalierung 0,1–2, die Aufnahmerate 5–60/sec und die Helligkeit −3 bis +3 EV. Die anwendbaren Gebäudekamera-Abstände betragen 5–50 m. Kameraeinstellungen werden sofort angewendet; Ansichten, die durch Menüs ausgeblendet sind, werden aktualisiert, wenn du fortsetzt. **Alle Spielstände** patcht nur das bearbeitete Feld über globale und vorhandene gespeicherte Profile für diese Kamera hinweg, einschließlich der aktuellen Welt. **Dieser Spielstand** ändert nur das aktuelle native Speicherprofil. Unverwandte Felder und andere Kameras bleiben intakt.

**Mod-Vorschläge verwenden** in Alle Spielstände setzt diese Kamera über Spielstände hinweg zurück. **Globale Einstellungen verwenden** in Dieser Spielstand entfernt nur die aktuelle Überschreibung. Das Zurücksetzen von Rahmen/Abstand ändert nur diese beiden Felder. Layout-Bearbeitungen werden als Vorschau angezeigt, bis das gemeinsame **Fertig / Sperren** aktiviert wird; Abbrechen verwirft ausstehende Layout-/HUD-Änderungen. Siehe [Smart Camera](de-Smart-Camera).

## Pfeile

- Richtungspfeile ein- oder ausblenden.
- Orbit-Animation aktivieren.
- X/Y/Z-Beschriftungen ein- oder ausblenden.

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
