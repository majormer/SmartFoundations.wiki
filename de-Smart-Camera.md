[English](Smart-Camera) · [Deutsch](de-Smart-Camera) · [Español](es-Smart-Camera) · [Français](fr-Smart-Camera) · [Italiano](it-Smart-Camera) · [日本語](ja-Smart-Camera) · [한국어](ko-Smart-Camera) · [Polski](pl-Smart-Camera) · [Português (Brasil)](pt-BR-Smart-Camera) · [Русский](ru-Smart-Camera) · [Türkçe](tr-Smart-Camera) · [简体中文](zh-Hans-Smart-Camera) · [繁體中文](zh-Hant-Smart-Camera) · [Български](bg-Smart-Camera) · [Magyar](hu-Smart-Camera) · [Norsk](no-Smart-Camera) · [Українська](uk-Smart-Camera) · [Tiếng Việt](vi-Smart-Camera) · [العربية](ar-Smart-Camera) · [فارسی](fa-Smart-Camera) · [ไทย](th-Smart-Camera)

> Die gemeinsam verwendeten Screenshots zeigen die englische Benutzeroberfläche.

# Smart Camera 2.0 Spielerleitfaden

> **Unveröffentlichter Entwurf.** Vorbereitet für die koordinierte Smart! 35.0.0-Veröffentlichung. Dieser Kandidat ist nicht kompatibel mit dem aktuellen Smart!-Paket auf SMR. Smart Camera kann allein funktionieren; die koordinierte Smart!-Version ist 35.0.0.

Smart Camera bietet dir zusätzliche Ansichten während des Bauens. Es folgt einem normalen Hologramm ohne Smart!, akzeptiert die Raster-/Frontansicht von Smart, wenn ein kompatibles Smart! aktiviert ist, und ermöglicht es anderen Mods, unabhängige Kameraansichten bereitzustellen. Es ändert keine Platzierungsberechtigungen, Ressourcenkosten oder die Gebäudedaten deiner Welt.

## Erste Schritte

1. Lade ein Spiel und wähle ein gewöhnliches Bauteil mit dem FICSIT-Bauwerkzeug aus. Die integrierte Ansicht folgt diesem Hologramm; Förderlifte verwenden ihre Endpunktansicht.
2. Mit einem kompatiblen Smart! installiert und aktiviert, liefert Smart seine build-preview-Ansicht. Äquivalente Standard-/Smart-Ansichten erscheinen nicht doppelt.
3. Öffne **Mods → Smart! Camera**, um die integrierte Ansicht und registrierte Kameras zu konfigurieren. Die freundlichen Namen/Kameras anderer Mods erscheinen automatisch, nachdem sie sich in der geladenen Welt registriert haben; keine eingegebenen IDs oder manuellen Profile sind erforderlich.
4. Deaktiviere **Integrierte FICSIT-Bauwerkzeug-Ansicht**, wenn du nur Kameras möchtest, die von anderen Mods bereitgestellt werden. Registrierte Ansichten haben separate Aktivierungskontrollen.

### Integrierte Ansicht bei ausgeschalteter Smart!-Unterstützung

![Die integrierte Ansicht von Smart Camera folgt einem einzelnen Hologramm des Großen Ventilators, während die Bauunterstützung von Smart! ausgeschaltet ist.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-built-in.png)

Die integrierte Ansicht von Smart Camera folgt einem einzelnen Hologramm des Großen Ventilators, während die Bauunterstützung von Smart! ausgeschaltet ist.

In diesem Beispiel ist Smart! installiert, aber die Unterstützung für diese Sitzung ist ausgeschaltet. Die eingeblendete Ansicht stammt von Smart Camera selbst, nicht von der Rasterkamera von Smart!. Wähle das Gebäude nach dem Ausschalten der Unterstützung erneut aus.

## Steuerung

| Standardsteuerung | Aktion |
|---|---|
| `[` | Winkel der aktiven Gebäudekamera durchschalten, einschließlich Aus |
| `]` gedrückt halten + Mausrad | Abstand der Gebäudekamera anpassen; nach oben scrollen bringt die Kamera näher, nach unten weiter weg |
| `F8` | Live-Layout-Bearbeitungsmodus aktivieren |
| Titelleiste eines Viewports ziehen | Diesen registrierten Viewport verschieben |
| Eine L-förmige Ecke ziehen | Diesen registrierten Viewport skalieren |
| **Fertig / Sperren** | Ausstehende Layout-Änderungen speichern und zum Bauen zurückkehren |

Ordne die drei Kamera-Aktionen im nativen Abschnitt **Optionen → Tastenbelegung → Smart! Camera Steuerung** neu zu. Diese Steuerungen erfordern keinen Ziffernblock. Außerhalb des Bearbeitungsmodus fängt der Viewport keine normalen Bau-Klicks ab. Mods, die absolute Kameraposen bereitstellen, verwalten ihre Zielsteuerungen selbst; die Tasten für Bauwinkel/Zoom von Camera ersetzen sie nicht.

## Winkel und Förderlifte

Gebäudemodi sind **Links45, Vorne45, Rechts45, Hinten45, Draufsicht, Waagerecht nach vorn** und nur für Förderlifte **Periskop**; **Aus** blendet die Gebäudeansicht aus. Periskop blickt vom ausgewählten Endpunkt des Förderlifts nach außen, was dir hilft, Richtung und Ausrichtung beim Einstellen der Höhe zu prüfen. Er wird beim Durchschalten einer normalen Nicht-Lift-Vorschau übersprungen. Der einstellbare Abstand der Gebäudekamera beträgt 5–50 m.

Eine explizite Winkelüberschreibung kann die automatische Lift-Framing-Einstellung ersetzen. Um das automatische Verhalten wiederherzustellen, ohne dein Layout zu verlieren, wähle **Mod-Framing und -Abstand verwenden** im Winkelmenü für alle Speicherstände, oder **Globales Framing und Abstand verwenden** für diesen Speicherstand. Eine Änderung des Layouts allein behält das geerbte Framing und den Abstand bei.

## Ansichten verschieben und skalieren

Drücke **F8**, während eine Ansicht sichtbar ist. Jeder aktive Viewport erhält seinen Mod-/Kameratitel und vier Eckgriffe. Ziehe, um ihn dort zu platzieren, wo er dir beim Bauen hilft; lasse los, um die Vorschau-Geste abzuschließen. Die Kameraposition in der Welt und die native Platzierung des Hologramms sind unabhängig vom Bildschirmrechteck des Overlays.

![Titelleiste des Live-Layouts und Skalierungsgriffe](https://raw.githubusercontent.com/majormer/SmartCamera/master/docs/images/2.0/edit-mode.png)

Der Editor verwendet den zuletzt ausgewählten Bereich **Alle Speicherstände / Dieser Speicherstand**, standardmäßig Alle Speicherstände. Wähle **Alle Speicherstände / Dieser Speicherstand** im Editor, oder wähle den Bereich in den Kamera-Einstellungen vor **Viewport-Layout nach Fortsetzen bearbeiten**. Eine Änderung des Editor-Bereichs behält deine aktuellen Vorschauen bei. Eine explizite Bearbeitung für Alle Speicherstände umfasst diesen Speicherstand und alle anderen vorhandenen gespeicherten Profile für diese Kamera. Verschieben oder Skalieren mit ausgewähltem Bereich Alle Speicherstände aktualisiert Position und Größe über diese Profile hinweg. Andere Einstellungen, wie Helligkeit oder Aktiviert, behalten ihre eigenen Werte. Wähle Dieser Speicherstand, um das Layout nur für diese Welt zu ändern. Drücke **Fertig / Sperren**, um alle ausstehenden Bearbeitungen zu speichern, oder **Abbrechen** / Escape, um sie zu verwerfen. Wenn Smart! installiert ist, schließen dieselben Aktionen Fertig/Sperren und Abbrechen auch die HUD-Darstellungsvorschau ab; die HUD-Einstellungen gelten weiterhin speicherstandsübergreifend. Erneutes Drücken von F8 speichert und beendet. Inaktive Ansichten bleiben in den Einstellungen, benötigen aber ein aktives Subjekt, um im Live-Layout-Editor zu erscheinen.

## Einstellungen und Persistenz

Registrierte Kameras zeigen **Aktiviert**, **Aktiv/Inaktiv**, Bildschirm X/Y, Breite/Höhe, Skalierung, Aktualisierungsrate und Helligkeit. Anwendbare Gebäudeansichten zeigen auch Winkel und Abstand. Werte werden live angewendet und sofort gespeichert; ein Neuladen der Welt ist nicht erforderlich.

| Einstellung | Bedeutung und Bereich |
|---|---|
| Position X / Y | Normalisierte Bildschirmposition 0–1 von der oberen linken Ecke |
| Breite / Höhe | Render-Target-Abmessungen 64–2048 Pixel pro Achse |
| Skalierung | Anzeigeskalierung 0,1–2; effektive Bildschirmgröße ist Abmessungen × Skalierung |
| Aktualisierungsrate | 5–60 Aufnahmen/Sek.; 20 ist der Standardvorschlag |
| Helligkeit | -3 bis +3 EV; positive Werte hellen das Bild auf. Verringere den Wert, wenn das Bild ausgewaschen wirkt. |
| Gebäudeansichts-Abstand | 500–5000 cm (5–50 m), wenn der Verbraucher Gebäudewinkel nutzt |

Beginne mit den Vorschlägen der bereitstellenden Mod und passe nur das an, was du brauchst. Höhere Auflösungen, Aktualisierungsraten und mehr aktive Ansichten können die Renderkosten erhöhen.

**Alle Speicherstände** wendet das bearbeitete Feld global und auf die vorhandenen gespeicherten Überschreibungen dieser Kamera an. Zum Beispiel deaktiviert das Deaktivieren einer Kamera unter Alle Speicherstände sie auch in der aktuellen Welt, selbst wenn du dort zuvor ein Layout gespeichert hast. Eine Änderung der Helligkeit überschreibt keine gespeicherten Fensterpositionen, und eine Änderung der Position aktiviert keine deaktivierte Kamera erneut. **Dieser Speicherstand** bearbeitet nur das Profil des geladenen nativen Speicherstands; andere Speicherstände und globale Werte bleiben unberührt. Spätere Bearbeitungen verwenden den Bereich, den du explizit wählst. Einstellungen sind lokal für deine Installation/deinen Spieler; sie sind keine replizierten Einstellungen für alle auf dem Server. Ein Speicherstandsname ist nicht der Identitätsschlüssel, benenne also keine Dateien um, um Camera-Profile zu verwalten.

**Mod-Vorschläge verwenden** unter Alle Speicherstände setzt das vollständige Profil dieser Kamera über alle Speicherstände hinweg zurück, einschließlich ihrer gespeicherten Überschreibungen. **Globale Einstellungen verwenden** unter Dieser Speicherstand entfernt nur die Überschreibung dieses Speicherstands. Andere Kameras bleiben unverändert. Die Option zur Vererbung von Framing/Abstand setzt nur diese beiden Steuerungen zurück und behält das Layout bei. Legacy-numerische Profile behalten ihre expliziten Einstellungen, bis sie angepasst oder zurückgesetzt werden.

## Mehrere Mods

Jede Mod kann mehrere Kameras mit stabilen, namensraumgeschützten String-IDs registrieren. Anzeigbare Namen für Mods und Kameras sind sichtbar, auch wenn die Ansicht inaktiv ist. Ein fehlendes Subjekt, eine deaktivierte Ansicht oder ein geöffnetes natives Menü kann die Ansicht inaktiv machen, ohne ihren Eintrag in den Einstellungen zu entfernen.

Die enthaltene Referenz **Weltraumlift-Kamera** verwendet `SpaceElevatorCamera:player-look`. Ihr Ursprung bleibt über dem nativen Weltraumlift; das Drehen des Spielers rotiert die Ansicht um 360°, und das Nach-oben-/Nach-unten-Schauen ändert die Neigung. Die Bewegung des Spielers verschiebt sie nicht. Kein Lift bedeutet keine gerenderte Referenzansicht. Dies ist ein separater Beispiel-Verbraucher, kein integriertes Kamera-Verhalten und keine Abhängigkeit von Smart!.

![Der Layout-Editor zeigt zwei unabhängige Ansichten: die Bauvorschau von Smart! und Space Elevator Camera. Titelleisten und Eckgriffe kennzeichnen die gerade bearbeiteten Ansichten.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/camera-multiple-views.png)

Der Layout-Editor zeigt zwei unabhängige Ansichten: die Bauvorschau von Smart! und Space Elevator Camera. Titelleisten und Eckgriffe kennzeichnen die gerade bearbeiteten Ansichten.

Die kleine Bauansicht hält die beiden Ventilatorvorschauen im Bild, während die unabhängige Weltraumliftansicht einen anderen Teil der Welt zeigt. Verschiebe und skaliere jedes Fenster einzeln im Bearbeitungsmodus; **Fertig / Sperren** speichert das gewählte Layout.

## Menüs, Mehrspieler und Fehlerbehebung

Native Pause-/Interaktionsmenüs verbergen die Bilder und unterbrechen die Aufnahmen. Fortsetzen stellt berechtigte Ansichten wieder her. Der Bearbeitungsmodus ist die bewusste Ausnahme, damit du die Ansichtsrahmen bei laufender Kamera anpassen kannst.

Das Rendern erfolgt auf jedem lokalen Client, einschließlich Standalone- und Mehrspieler-Clients; ein dedizierter Server rendert diese Ansichten nicht. Verwende passende veröffentlichte Pakete, wie vom Mod-Manager erforderlich. Normale Speicherstände bleiben ohne Kamera oder Smart! nutzbar.

Wenn keine Ansicht erscheint, prüfe die Registrierungsliste der geladenen Welt, den Aktivierungsstatus, den integrierten Schalter, das aktive Subjekt und den Winkel (Aus blendet eine Gebäudeansicht aus). Wenn die Ausrichtung des Förderlifts von den Erwartungen abweicht, stelle die Vererbung von Ausrichtung/Abstand wieder her. Wenn die Kamera eines Verbrauchers verschwindet, hat diese Mod möglicherweise kein gültiges Subjekt mehr. Hardware-spezifische Probleme beim schwarzen Start und ältere Berichte zum zuletzt gebauten Gebäude werden separat verfolgt; dieser Leitfaden verspricht nicht, dass jedes gemeldete Grafik-/Netzwerkproblem gelöst ist.

Entwickler: Siehe den [Verbraucher-API-Leitfaden](de-Smart-Camera-Integration) und das [vollständige Referenz-Plugin](https://github.com/majormer/SmartCamera/tree/master/docs/examples/SpaceElevatorCamera).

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
