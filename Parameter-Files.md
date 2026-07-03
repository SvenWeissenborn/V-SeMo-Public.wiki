# Parameter-Files erstellen

Beschreibt, wie die Dateien in `parameter_files/` zusammenhängen und wie man einen neuen Datensatz
für ein Applet anlegt. Die einzelnen Geometrie-Module (Kugel, Schwarzschild, Torus, …)
sind auf der Seite **[[Geometrie-Module]]** dokumentiert.

## 1. Zwei Dateitypen pro Szenario

Jedes Szenario besteht aus einem Paar:

| Datei | Rolle |
|---|---|
| `parameter_files/<name>.py` | **Python-Skript.** Wird einmalig lokal mit Python ausgeführt. Setzt alle Parameter und ruft ein Geometrie-Modul auf. |
| `parameter_files/<name>.js` | **Generiertes Output-File.** Wird von diesem Skript geschrieben und anschließend von der `<name>.html` per `<script src="parameter_files/<name>.js">` eingebunden. |

Die `.js`-Datei wird **nicht von Hand bearbeitet** – sie wird bei jeder Änderung der Parameter
neu aus dem `.py`-Skript generiert.

## 2. Workflow: neuen Datensatz anlegen

1. Bestehendes Runner-Skript als Vorlage kopieren, z. B. `parameter_files/sp.py` →
   `parameter_files/mein_szenario.py` (Kugel-Geometrie; Sektoranordnung in Zeilen und Spalten) oder `parameter_files/bl.py`
   (ringförmige Sektoranordnung).
2. `filename = "mein_szenario.js"` anpassen.
3. Parameter setzen (allgemeine Parameter siehe Abschnitt 3 unten, geometriespezifische siehe
   **[[Geometrie-Module]]**).
4. Skript lokal ausführen:
   ```bash
   cd parameter_files
   python3 mein_szenario.py
   ```
   → erzeugt `mein_szenario.js`.
5. Neue oder kopierte `mein_szenario.html` anlegen und dort einbinden (siehe Abschnitt 5).

## 3. Aufbau eines Python-Skripts

Beispiel `sp.py` (Kugel-Modell):

```python
import kugelmetrik as km
import geodesicsTextsMarksVectors as gtmv

filename = "sp.js"

# modeltype:
# spatial: turnLorentzTransformOn = 0
# spacetime: turnLorentzTransformOn = 1
lorentzTransform = 0

# Einteilung der Kugeloberfläche
nSectorRowsFromSphere = 9
nSectorColumnsFromSphere = 18

# Eigenschaften des Ausgangsobjekts
radius = 500

# Eigenschaften des Sektormodells (wie viele Sektoren werden tatsächlich angezeigt)
nRowsInModel = 3
nColumnsInModel = 3

# Abstände der Sektoren zueinander (beim Auseinanderziehen)
sectorDistance_x = 30
sectorDistance_y = 30

# Kameraeinstellungen (Start-Zoom/-Verschiebung)
startZoom = 1.0
startViewportTransform_4 = 0
startViewportTransform_5 = 0

fontSize = 15

lineColors = [...]
markColors = [...]
vectorColors = [...]

# Start-Geodäten, -Marken, -Texte, -Vektoren (siehe Abschnitt 4)
startGeodesicsSectors = []
...

sectorValues = km.buildSectors(filename, lorentzTransform, nSectorRowsFromSphere,
                                nSectorColumnsFromSphere, radius, nRowsInModel,
                                nColumnsInModel, sectorDistance_x, sectorDistance_y,
                                startZoom, startViewportTransform_4, startViewportTransform_5,
                                fontSize, lineColors, lineStrokeWidthWhenNotSelected,
                                lineStrokeWidthWhenSelected, markColors, vectorColors)

gtmv.startprocess(filename, lorentzTransform, sectorValues, startGeodesicsSectors, ...)

print('done')
```

### Gemeinsame Parameter (in praktisch allen Python-Skripten)

| Variable | Bedeutung |
|---|---|
| `lorentzTransform` | `0` = räumliches Modell, `1` = Raumzeit-Modell (Lorentz-Transformation aktiv) |
| `sectorDistance_x` / `_y` | Abstand zwischen den Sektoren in Pixel, wenn sie auseinandergezogen dargestellt werden |
| `startZoom` | Start-Zoomstufe der Arbeitsfläche |
| `startViewportTransform_4` / `_5` | Start-Verschiebung (Pan) der Arbeitsfläche in x/y |
| `fontSize` | Schriftgröße der Sektor-Beschriftungen |
| `lineColors` / `markColors` / `vectorColors` | Farbpaletten, aus denen beim Zeichnen der Reihe nach ausgewählt wird |
| `lineStrokeWidthWhenNotSelected` / `WhenSelected` | Linienstärke von Geodäten je nach Auswahlzustand |

Die geometriespezifischen Parameter (z. B. `radius`, `schwarzschildradius`,
`radiusQuerschnittsKreis`, …) unterscheiden sich je Modul – vollständige Referenz auf der Seite
**[[Geometrie-Module]]**.

## 4. Start-Objekte (Geodäten, Marken, Texte, Vektoren)

Diese Arrays definieren, was beim Laden des Modells bereits eingezeichnet ist. Jeder Index `i`
über alle Arrays einer Kategorie beschreibt **ein** Objekt:

```python
startGeodesicsSectors   = []  # in welchem Sektor die Geodäte beginnt (Sektor-ID)
startGeodesicsAngle     = []  # Startwinkel in Grad
startGeodesicsOffset_x  = []  # Versatz vom linken Sektorrand, anteilig der Sektorbreite (0–1)
startGeodesicsOffset_y  = []  # Versatz vom unteren Sektorrand, anteilig der Sektorhöhe (0–1)
startGeodesicsLength    = []  # Länge der Geodäte in Pixel
startGeodesicsOperational = []  # true = wird wie eine "echte" (interaktive) Geodäte behandelt

startMarksSectors  = []  # Sektor-ID der Marke
startMarksRadius   = []
startMarksOffset_x = []
startMarksOffset_y = []

startTextsSectors   = []  # Sektor-ID des Texts
startTextContent    = []  # Textinhalt
startTextsOffset_x  = []
startTextsOffset_y  = []

vectorStartSectors  = []
vectorStartAngle    = []
vectorStartOffset_x = []
vectorStartOffset_y = []
vectorStartLength   = []
vectorStartType     = []
```

Diese Indizes (0, 1, 2, …) sind später in den **Exercise-Files** relevant: dort wird z. B.
`marksToShow: [4, 5]` verwendet, um genau die Marke mit Index 4 bzw. 5 sichtbar zu machen
(siehe **[[Exercise-Boxen]]**).

## 5. Aufbau der generierten `.js`-Datei

Der von `buildSectors()` geschriebene Teil legt pro Sektor u. a. folgende Arrays an (Reihenfolge
= Sektor-ID):

```js
sec_name              // Anzeigename/-nummer des Sektors
sec_fill              // Füllfarbe (i. d. R. 'white')
sec_ID                // eindeutige Sektor-ID (0-basiert)
sec_type              // optionale Zusatzmarkierung
sec_fontSize
sec_height / sec_width
sec_coords            // Eckpunkte des Sektor-Polygons (Trapez), 8 Werte: x1,y1,x2,y2,x3,y3,x4,y4
sec_neighbour_top/right/bottom/left  // ID des Nachbarsektors in diese Richtung, -1 = kein Nachbar
sec_posx / sec_posy    // Position im auseinandergezogenen Layout
sec_angle
```

Der von `gtmv.startprocess()` angehängte Teil enthält die tatsächlichen Start-Objekte (z. B.
`startSectors`, `x_Start`, `y_Start`, `markStart_x`, `markStart_y`, `textStartContent`,
`vectorStart_x`, …) – jeweils ein Eintrag pro Objekt, Reihenfolge = Erstellungsreihenfolge in
den `start*`-Arrays aus dem Runner-Skript.

## 6. Einbindung in HTML

Reihenfolge der Script-Tags ist wichtig (Beispiel aus `sp_map.html`):

```html
<script src="url_variables.js"></script>
<script src="fabric.js"></script>
<script src="hammer.js"></script>
<script src="v-semo_interface.js"></script>
<script src="exercises/mein_szenario_exercise.js"></script>
<script src="v-semo_exercise_box.js"></script>

<script src="parameter_files/mein_szenario.js"></script>
<script src="v-semo.js"></script>
```

Das Parameter-File muss **vor** `v-semo.js` geladen werden, da `v-semo.js` die dort definierten
Variablen (`sec_*`, `startSectors`, …) direkt verwendet.

## Weiterführend

- **[[Geometrie-Module]]** – alle Module im Detail, eigenes Modul schreiben
- **[[Infoboxen]]** – Infobox für eine neue geführte Aktivität anlegen
