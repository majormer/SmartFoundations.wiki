[English](Troubleshooting) · [Deutsch](de-Troubleshooting) · [Español](es-Troubleshooting) · [Français](fr-Troubleshooting) · [Italiano](it-Troubleshooting) · [日本語](ja-Troubleshooting) · [한국어](ko-Troubleshooting) · [Polski](pl-Troubleshooting) · [Português (Brasil)](pt-BR-Troubleshooting) · [Русский](ru-Troubleshooting) · [Türkçe](tr-Troubleshooting) · [简体中文](zh-Hans-Troubleshooting) · [繁體中文](zh-Hant-Troubleshooting) · [Български](bg-Troubleshooting) · [Magyar](hu-Troubleshooting) · [Norsk](no-Troubleshooting) · [Українська](uk-Troubleshooting) · [Tiếng Việt](vi-Troubleshooting) · [العربية](ar-Troubleshooting) · [فارسی](fa-Troubleshooting) · [ไทย](th-Troubleshooting)

# Fehlerbehebung

Für breitere häufig gestellte Fragen aus Discord und Versionsverlauf siehe die [FAQ](de-FAQ).

## Smart!-Steuerungen tun nichts

Prüfe:

- Du hältst das FICSIT-Bauwerkzeug.
- Du hast ein aktives Bauobjekt-Hologramm.
- Smart!-Steuerungen sind weiterhin unter Optionen > Tastenbelegungen > "Smart! Mod-Steuerungen" gebunden.
- Du tippst nicht in ein Suchfeld oder eine andere UI.
- Der Smart!-Mod ist aktiviert.

Standard-Panel-Taste: `K`.

## Mausrad dreht, statt zu skalieren

Das ist erwartet, wenn kein Smart-Modus aktiv ist. Smart! überlässt das Mausrad der nativen Rotation, es sei denn, du hältst eine Smart-Modifikator- oder Modustaste gedrückt.

Um mit dem Mausrad zu skalieren:

- Halte `X` für X.
- Halte `Z` für Y.
- Halte `X + Z` für Z.

Um Transformationen mit dem Mausrad anzupassen:

- Halte `;` für Abstand.
- Halte `I` für Stufen.
- Halte `Y` für Versatz.
- Halte `,` für Drehung.

## Auto-Verbindung hat etwas übersprungen

Auto-Verbindung überspringt Verbindungen, wenn sie diese nicht sicher herstellen kann.

Wenn dies passiert, zeigt das Smart! HUD eine kurze Zusammenfassung an, während du zielst – zum Beispiel *"2 Förderbandverbindung(en) übersprungen: zu steil"* –, damit du sehen kannst, dass etwas nicht verbunden wurde und warum. Einige Auto-Verbindungspfade lassen die ungültige Verbindung weg; Workflows, die eine vollständige validierte Route erfordern, können die gesamte Platzierung blockieren. Lies die aktuelle Vorschau-Nachricht und die Materialkosten.

Förderbänder und Rohre verbinden sich überall dort, wo das Spiel selbst es dir erlauben würde, sie manuell zu platzieren, daher erscheint "zu steil" oder "ungültige Form" jetzt nur noch, wenn das Förderband oder Rohr tatsächlich nicht verlegt werden kann – nicht nur, weil die Anschlüsse in einem ungünstigen Winkel liegen. Wenn eine Verbindung übersprungen wird, bedeutet das normalerweise, dass dasselbe manuelle Förderband oder Rohr auch nicht gebaut werden könnte.

Häufige Gründe:

- Auto-Verbindung ist deaktiviert.
- Die Stufeneinstellung ist nicht korrekt.
- Der Anschluss ist **zu weit** entfernt.
- Das Förderband ist **zu steil** zum Bauen (das Spiel selbst würde das Förderband ablehnen).
- Die Form des Förderbands ist **ungültig** (die geroutete Kurve kann nicht gebaut werden).
- Die Anschlussrichtung ist inkompatibel.
- Eine **Spur** zwischen Verteilern konnte nicht abgeschlossen werden.
- Der Strommast hat keine freien Verbindungsplätze.

Wenn eine Verbindung als zu steil oder zu weit übersprungen wird, bringt das Verschieben des Rasters etwas weiter vom Gebäude entfernt oder das Reduzieren des Höhenversatzes zwischen Ebenen es normalerweise in Reichweite. Versuche, ein kleineres Testlayout zu platzieren, um zu sehen, welcher Teil die Vorschau verwirrt.

## Erweitern startet nicht

Prüfe:

- Erweitern ist aktiviert.
- Du zielst auf ein vorhandenes Quellengebäude.
- Du hältst ein passendes Bauobjekt.
- Es gibt Platz in die Richtung, in die Smart! erweitern möchte.
- Du hast `Num 0` nicht doppelt gedrückt, um Smart Auto-Verbindung und Erweitern für die Sitzung zu deaktivieren.

## Smart-Upgrade fühlt sich blockiert oder riskant an

Warte bei großen Förderband- und Förderlift-Upgrades einen Moment, nachdem das Upgrade abgeschlossen ist. Förderbandnetzwerke können Zeit brauchen, um sich zu stabilisieren.

Wenn die Diagnose nach einem sehr großen Upgrade immer noch schlecht aussieht, speichere und lade neu, bevor du weitere Reparaturaktionen versuchst.

## Gehen ist nicht verfügbar, während ein Rohr oder Förderband gehalten wird

Schließe das Panel, rüste die passende **stapelbare Stütze** aus, ziele auf einen offenen vorhandenen Endpunkt und öffne dann **K → Gehen** erneut. Prüfe die Fortsetzungszusammenfassung. Platziere nicht zuerst eine neue Startstütze. Wand-/Bodenbefestigungen und mehrdeutige oder belegte Endpunkte können keinen fortgesetzten Bus starten. Siehe [Smart Gehen](de-Smart-Walking).

## Kamera aktiviert oder Layout scheint unverändert

Native Menüs verbergen Kamerabilder. Setze das Spiel nach einer Änderung von Aktiviert fort. In Camera 2.0 umfasst eine explizite Bearbeitung von **Alle Spielstände** gespeicherte Überschreibungen für die aktuelle Welt; wähle **Dieser Spielstand** für eine lokale Ausnahme. Menüeinstellungen werden sofort gespeichert, während Änderungen am Layout/HUD per Drag & Drop **Fertig / Sperren** erfordern. Die gemeinsame Abbrechen-Aktion verwirft ausstehende Layout-Änderungen. Für diese Einstellungen ist kein Neuladen der Welt erforderlich.

## Probleme melden

Wenn du ein Problem meldest, gib Folgendes an:

- Was du bauen wolltest.
- Der Name des Bauteils.
- Die Rastergröße.
- Welche Smart-Funktion aktiv war.
- Ob Auto-Connect oder Extend beteiligt war.
- Einzelspieler oder Mehrspieler.
- Host oder Client, falls Mehrspieler.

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
