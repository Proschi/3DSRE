# 3DSRE – 3D-Scan Reverse Engineering

**Vom 3D-Scan zum sauberen, parametrischen CAD-Modell – mit KI-Autopilot.**
*From 3D scan to clean, parametric CAD – with an AI autopilot.* (English below)

3DSRE macht aus Scan-Daten (STL, PLY, OBJ, 3MF, OFF, Punktwolken XYZ/PTS/PTX/CSV) exakte CAD-Körper und exportiert sie als STEP oder als Konstruktionsverlauf für gängige CAD-Programme.

## Download

Die aktuelle Version steht unter **[Releases](../../releases/latest)**:

| System | Datei |
|---|---|
| Windows 10/11 (64 Bit) | `3DSRE-Setup-<Version>-alpha.1.zip` – entpacken, Setup ausführen |
| macOS Apple Silicon | `3DSRE-<Version>-mac-arm64.app.zip` |
| macOS Intel | `3DSRE-<Version>-mac-x64.app.zip` |
| Linux x64 | `3DSRE-<Version>-linux-x64.tar.gz` – entpacken, `./installieren.sh` |
| Claude-Erweiterung | `3DSRE.mcpb` – in Claude Desktop installieren |

Die Testversion ist frei; die Vollversion wird über einen Freischalt-Code aktiviert.

## Funktionen (Auszug)

- **Scan aufbereiten:** Ausrichten (3-2-1, automatisch), Löcher schließen, Glätten, Ausdünnen, mehrere Scans zusammenführen, Scan in Einzelteile trennen
- **Parametrisch nachbauen:** Schnitt-Skizzen mit Bedingungen, Extrusion, Rotation, Bohrungen mit Normgrößen, Gewinde, Muster, Verrundungen
- **Freiform & NURBS:** automatische Freiform mit Zieltoleranz, organische und hybride Teile automatisch (Freiform + exakte Planflächen und Bohrungen), randgetreue NURBS-Flächen, Flächentyp erkennen, Nähte angleichen, Übergang am Scan, Füllfläche, gezielt verfeinern, Zebra- und Krümmungsanalyse
- **KI:** Autopilot baut das Teil selbstständig nach und prüft die Genauigkeit; Offline-KI erkennt Teiletyp (auch organisch und hybrid) und Flächenklassen und lernt aus Korrekturen
- **Spezialwerkzeuge:** Zahnrad, Keilwelle, Feder, Kugellager (DIN 625), Schrauben/Muttern (ISO 4017/4032), Rohteil mit Aufmaß, Trennebene, Wände verstärken, Rohr-Biegetabelle (LRA)
- **Prüfen:** Abweichung Scan ↔ CAD (auch auf der Grafikkarte), Prüfplan, Erstmusterprüfbericht nach VDA 2 / PPAP, Verschleiß, Rund-/Planlauf, Toleranzkette, Kollision
- **Export:** STEP, STL, 3MF, DXF, Zeichnungen (PDF), Konstruktionsverlauf für FreeCAD, SolidWorks, Inventor

Die App meldet neue Versionen von hier automatisch (Hinweis mit Download-Link).

Alle Änderungen: **[CHANGELOG.md](CHANGELOG.md)**

## Fehler melden & Wünsche

Bitte über **[Issues](../../issues/new/choose)** – mit Version, Betriebssystem und (wenn möglich) einer Beschreibung des Scans.

## Lizenz

3DSRE ist **proprietäre Software**. Dieses Repository enthält nur Downloads und Dokumentation, **keinen Quellcode**. Es gelten die [Nutzungsbedingungen](LICENSE.md).

---

## English

3DSRE turns scan data (STL, PLY, OBJ, 3MF, OFF, point clouds XYZ/PTS/PTX/CSV) into exact CAD bodies and exports STEP or a feature history for common CAD systems. Download the latest version from **[Releases](../../releases/latest)** (Windows, macOS Apple Silicon/Intel, Linux, Claude extension). The trial is free; the full version is activated with an unlock code.

3DSRE is **proprietary software**. This repository contains downloads and documentation only, **no source code**. See [LICENSE.md](LICENSE.md). Please report bugs and ideas via [Issues](../../issues/new/choose).
