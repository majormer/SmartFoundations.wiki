[English](Compatibility-and-Multiplayer) · [Deutsch](de-Compatibility-and-Multiplayer) · [Español](es-Compatibility-and-Multiplayer) · [Français](fr-Compatibility-and-Multiplayer) · [Italiano](it-Compatibility-and-Multiplayer) · [日本語](ja-Compatibility-and-Multiplayer) · [한국어](ko-Compatibility-and-Multiplayer) · [Polski](pl-Compatibility-and-Multiplayer) · [Português (Brasil)](pt-BR-Compatibility-and-Multiplayer) · [Русский](ru-Compatibility-and-Multiplayer) · [Türkçe](tr-Compatibility-and-Multiplayer) · [简体中文](zh-Hans-Compatibility-and-Multiplayer) · [繁體中文](zh-Hant-Compatibility-and-Multiplayer) · [Български](bg-Compatibility-and-Multiplayer) · [Magyar](hu-Compatibility-and-Multiplayer) · [Norsk](no-Compatibility-and-Multiplayer) · [Українська](uk-Compatibility-and-Multiplayer) · [Tiếng Việt](vi-Compatibility-and-Multiplayer) · [العربية](ar-Compatibility-and-Multiplayer) · [فارسی](fa-Compatibility-and-Multiplayer) · [ไทย](th-Compatibility-and-Multiplayer)

# Kompatibilität und Mehrspieler

Smart! ist so konzipiert, dass Spielstände kompatibel bleiben. Es platziert normale Satisfactory-Gebäude und berechnet normale Materialkosten.

## Unterstützte Spielversion

Smart! 35.1.0 zielt auf **Satisfactory 1.2.4 / CL 502094 oder neuer** und **SML 3.12.x**. Aktualisieren Sie das Spiel und den Mod-Loader vor der Installation. Ältere Spielversionen werden nicht unterstützt.

Smart Camera 2.0 und Smart! 35.1 müssen als kompatibles Paar aktualisiert werden, wenn beide installiert sind. Camera funktioniert auch allein; die Bauwerkzeuge von Smart erfordern Camera nicht. Camera-Einstellungen und das Aussehen von HUD gehören zu jedem lokalen Spieler, nicht zu allen auf dem Server.

## Speichersicherheit

Wenn du Smart! entfernst, sollten die von ihm platzierten Gebäude normale Satisfactory-Gebäude bleiben. Du verlierst die Komfortwerkzeuge von Smart!, aber die Fabrik sollte weiterhin ladbar sein.

## Andere Mods

Smart! funktioniert am besten mit:

- Bauobjekten des Grundspiels.
- Bauobjekten aus Mods, die sich wie normale Satisfactory-Bauobjekte verhalten.
- Standard-Platzierungs- und Hologramm-Verhalten.

Einige modifizierte oder ungewöhnliche Bauobjekte skalieren möglicherweise nicht korrekt, bis Smart! explizite Unterstützung für sie bietet.

## Mehrspieler

Smart! funktioniert im Mehrspielermodus auf dedizierten Servern. Jede Smart!-Funktion – Skalierung des Rasters, Auto-Verbinden (Förderbänder, Rohre und Strom), Smart-Baupläne, Erweitern, Smart-Upgrade, Smart-Wiederherstellen und Smart-Demontieren – funktioniert, wenn du als Client spielst, mit normalen Baukosten. Alles, was Smart! platziert, ist ein standardmäßiges, vollständig repliziertes Spielgebäude: Andere Spieler sehen es, können es nutzen und es demontieren, so als hättest du es von Hand gebaut.

- **Dedizierte Server:** Sowohl Windows als auch Linux werden unterstützt.
- Die **Sicherheitslimit für Blaupausenplatzierung** unter Gebäudeverhalten ist standardmäßig aktiviert. Für einen entfernten Mehrspieler-Client blockiert sie ein Bauplan-Raster mit einer geschätzten Anzahl von über 2.000 Gebäuden, wobei das Original und alle Kopien gezählt werden. Sie können diese Einstellung live deaktivieren, um eine größere Platzierung zu versuchen, mit erhöhtem Risiko für Einfrieren, Trennung und Fehler. Normale Material-, Platzierungs- und Konstruktionsnutzlastprüfungen gelten weiterhin. Bauen Sie in kleineren Abschnitten, wenn eine Platzierung abgelehnt wird.
- **Für Serveradministratoren:** Installieren Sie dieselbe Smart!-Version auf dem Server und auf jedem Client. Der Mod-Manager hält diese bei Aktualisierungen synchron.
- **Smart Camera** (der Begleit-Mod) funktioniert ebenfalls im Mehrspielermodus.

Der Mehrspielermodus ist neuer als der Einzelspielermodus. Wenn sich also etwas in einer Mehrspielersitzung anders verhält als im Einzelspielermodus, ist das ein Fehler – bitte melde ihn auf GitHub oder Discord und erwähne, was du gebaut hast und ob du Host oder Client warst.

Die Unterstützungseinstellung jeder Spielersitzung betrifft nur deren eigene Bauwerkzeuge. Remote Erweitern/Wiederherstellen hält die Vorschau und Einstellungen des Listen-Server-Hosts getrennt von der Client-Operation.

## Bekannte Berichte, die noch untersucht werden

- Intermittierende Abstürze bei Regen/Demontage ([#514](https://github.com/majormer/SmartFoundations/issues/514)); der Schutz wurde verbessert, aber die zugrunde liegende Ursache ist ungeklärt.
Abstandsprofile für Drittanbieter-Gebäude werden im Allgemeinen nicht gepflegt. Kompatibler manueller Abstand ist eine Problemumgehung, keine Garantie für die Unterstützung des vollständigen Gebäudesatzes einer anderen Mod.

Wenn du diese meldest, gib die Versionen von Spiel/Smart!/SML an, ob du Host oder Client bist, das Layout und die Einstellungen, andere installierte Mods und, falls verfügbar, einen Spielstand oder Bauplan, der das Verhalten reproduziert.

## Bauplan-Designer

Unterstützte Vanilla-Platzierungen behalten die Designer-Eigentümerschaft bei, sodass sie erfasst werden, wenn der Bauplan gespeichert wird. Smart entfernt keine nativen Designer-Einschränkungen: Ein Gebäude, das dort im Vanilla-Spiel ungültig ist, wird durch Smart nicht gültig. Konsultiere [Unterstützte Gebäude](de-Supported-Buildings) für die anwendbaren Workflows.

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
