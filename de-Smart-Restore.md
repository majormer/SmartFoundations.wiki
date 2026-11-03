[English](Smart-Restore) · [Deutsch](de-Smart-Restore) · [Español](es-Smart-Restore) · [Français](fr-Smart-Restore) · [Italiano](it-Smart-Restore) · [日本語](ja-Smart-Restore) · [한국어](ko-Smart-Restore) · [Polski](pl-Smart-Restore) · [Português (Brasil)](pt-BR-Smart-Restore) · [Русский](ru-Smart-Restore) · [Türkçe](tr-Smart-Restore) · [简体中文](zh-Hans-Smart-Restore) · [繁體中文](zh-Hant-Smart-Restore) · [Български](bg-Smart-Restore) · [Magyar](hu-Smart-Restore) · [Norsk](no-Smart-Restore) · [Українська](uk-Smart-Restore) · [Tiếng Việt](vi-Smart-Restore) · [العربية](ar-Smart-Restore) · [فارسی](fa-Smart-Restore) · [ไทย](th-Smart-Restore)

> Die gemeinsam verwendeten Screenshots zeigen die englische Benutzeroberfläche.

# Smart Wiederherstellen

Smart Wiederherstellen speichert deine Smart!-Arbeit, damit du sie später wiederverwenden, teilen oder eine ganze Fabrikmodul-Struktur jedes Mal auf dieselbe Weise erneut platzieren kannst. Öffne **K → Wiederherstellen** im gemeinsamen [Smart Panel](de-Smart-Panel-and-HUD). Die beiden Unterregisterkarten sind **Raster-Presets** und **Module**.

Es ist die Antwort auf: „Ich habe ewig an diesem Layout gefeilt – wie bekomme ich es zurück?“

![Wiederherstellen-Aufgabe mit den Unterregisterkarten Raster-Presets und Module](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/restore.png)

## Raster-Presets

Ein Raster-Preset speichert alles, was du im Smart Panel eingerichtet hast, als benanntes Preset, das du mit einem Klick wieder laden kannst:

- Rastergröße (X, Y, Z).
- Abstand, Stufen, Versatz und Drehung.
- Das Gebäude und sein ausgewähltes Produktionsrezept.
- Auto-Connect-Einstellungen.

Nutze das Register Raster-Presets, um:

- **Aus Panel speichern** – benenne deine aktuelle Panel-Einrichtung und speichere sie als Preset.
- **In Panel laden** – lade ein gespeichertes Preset zurück in das Panel, um es vor dem Bauen fein abzustimmen, oder wende es direkt an.
- **Code exportieren / Code importieren** – teile ein Preset als Code oder lade einen Code, den jemand mit dir geteilt hat.

Jedes Preset zeigt eine verständliche Zusammenfassung dessen, was es enthält (Gebäude, Raster, Transformationen, Rezept), damit du sie auf einen Blick unterscheiden kannst.

## Module

Ein Modul erfasst eine gesamte **Erweitern-Verzweigung** – eine verdrahtete Einheit aus Gebäuden mit ihren Förderbändern, Rohren, Förderliften, Verteilern und Stromversorgung –, die du wiederholt platzieren kannst.

- Nachdem Sie eine Smart [Erweiterung](de-Extend) in der Vorschau betrachtet oder gebaut haben, landet sie in der **Erweiterungs-Zwischenablage** oben im Tab. **Als Modul speichern** wandelt dieses erfasste Layout in ein benanntes, wiederverwendbares Modul um.
- **Modul laden** für ein gespeichertes Modul, um dieses Layout neu aufzubauen: Das FICSIT-Bauwerkzeug kann das Quellgebäude automatisch öffnen und eine Live-Vorschau anzeigen, die Sie **stempeln** (feuern zum Platzieren, wiederholt) und **durch Scrollen skalieren** können.
- Da ein wiederhergestelltes Modul nicht wie eine frische skalierte Erweiterung an eine Seite gebunden ist, können Sie die **Laufweite in beide Richtungen** entlang seiner Achse vor dem Platzieren neu skalieren – scrollen Sie in eine Richtung, um sie in diese Richtung zu vergrößern, in die andere Richtung, um sie in die andere Richtung zu vergrößern.
- **Code exportieren / Code importieren** teilen Module auf dieselbe Weise wie Presets.

Jedes Modul zeigt eine Zusammenfassung seiner Teile (wie viele Förderbänder, Rohre, Verteiler usw.), damit du weißt, was es neu aufbaut.

![Der Reiter Module zeigt ein erfasstes Konstruktor-Layout und den dazugehörigen gespeicherten Eintrag neben den ursprünglichen Gebäuden.](https://raw.githubusercontent.com/wiki/majormer/SmartFoundations/images/v35/saved-modules-constructor.png)

Der Reiter Module zeigt ein erfasstes Konstruktor-Layout und den dazugehörigen gespeicherten Eintrag neben den ursprünglichen Gebäuden.

## Ebenen und gespeicherte Module

Nutze **Raster Z**, um das gespeicherte Modul auf zusätzlichen Etagen zu wiederholen, und **Z-Abstand**, um den Etagenabstand anzupassen. Jede Ebene baut ihre erfassten Fabriken und Infrastruktur mit normalen Materialkosten neu auf.

Das Speichern nach einem skalierten Erweitern erfasst **ein vollständiges Modul**, sodass es in Wiederherstellen erneut wiederholt werden kann. Wenn ein älteres Modul zusätzliche Masten/Kabel enthält oder seine Kabelendpunkte nicht identifizieren kann, erfasse es aus einem funktionierenden Layout neu. Vorhandene gespeicherte Layouts werden nicht automatisch überschrieben.

Rohrdurchführungen im Boden behalten ihre erfassten oberen und unteren Befestigungen auf der richtigen Etage. Stromkabel bewahren jede Anschlussseite und ihre verfügbaren Slots. Ein Kabel außerhalb der normalen Spielreichweite macht die Wiederherstellen-Vorschau ungültig; reduziere den Abstand oder passe das Layout vor dem Bauen an. Ein geändertes Quell-Layout oder geänderte Materialkosten können auch erfordern, dass die Quelle erneut ausgewählt wird.

Wasserextraktor-Module bleiben horizontal und validieren die Wassertiefe und das Gelände für jede Kopie. Zugehörige Routenstützen behalten ihre erfasste Platzierung. Wiederherstellen ermöglicht kein beliebiges Klonen von Fabrikgebäuden anderer Mods.

**Auf Panel laden** lädt bearbeitbare Platzierungswerte; es konstruiert kein gespeichertes Raster. **Modul laden** aktiviert ein erfasstes Layout für die Platzierung. Lies die Zusammenfassung und die Materialkosten des ausgewählten Eintrags, bevor du baust.

## Panel- und Weltsteuerungen

Nutze **K → Wiederherstellen**, um Layouts zu speichern, auszuwählen, zu laden, zu importieren oder zu exportieren. Nach dem Laden nutze das Skalierungs-Panel oder die Steuerungen über Mausrad/Ziffernblock, um die Platzierung anzupassen; das HUD meldet das resultierende Raster und die aktive Anpassung. Betätige das FICSIT-Bauwerkzeug, um es zu den angezeigten Kosten zu bauen.

Um zuletzt angewendete Wiederherstellungen durchzuschalten, ohne das Panel erneut zu öffnen, halte `U` gedrückt und drücke `Num 9` für das nächste aktuelle Preset oder `Num 3`, um einen Schritt zurückzugehen. Siehe [Steuerungen](de-Controls).

## Teilen ist fortschrittssicher

Geteilte Presets und Module werden vor dem Import oder Anwenden gegen deine aktuellen Freischaltungen geprüft. Wenn eines ein Gebäude, Rezept, Förderband- oder Pipeline-Tier, Förderlift, Splitter, Fusionator, Stromkomponente oder anderes Teil benötigt, das du noch nicht freigeschaltet hast, lehnt Smart! es ab, anstatt dir zu erlauben, etwas zu bauen, das du nicht manuell hättest platzieren können.

Das hält geteilte Setups ehrlich: Der Import eines Presets überspringt niemals den Fortschritt.

## Förderbandinhalte und Abschluss

Gespeicherte Module beschreiben Konstruktion und Einstellungen; sie duplizieren keine lebende Förderbandfracht. Überprüfen Sie das vollständige Materialangebot vor der Platzierung. Wenn ein Vorgang eine unvollständige Abwicklung meldet, prüfen Sie, was platziert wurde, bevor Sie es erneut versuchen; Abbrechen verspricht nicht, die bereits durchgeführte Konstruktion rückgängig zu machen.

## Siehe auch

- [Erweitern](de-Extend) — die Funktion, deren Verteiler das Modul-Tab erfasst.
- [Smart Panel und HUD](de-Smart-Panel-and-HUD) — wo sich das Wiederherstellen-Tab befindet.
- [Raster-Skalierung](de-Grid-Scaling) und [Transformationen](de-Transforms) — was ein Raster-Preset speichert.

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
