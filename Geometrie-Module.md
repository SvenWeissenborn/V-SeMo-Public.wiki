# Geometrie-Module

Referenz aller Geometrie-Module in `parameter_files/`. Jedes Modul stellt eine Funktion
`buildSectors(...)` bereit, die von einem Python-Skript aufgerufen wird (siehe
**[[Parameter-Files]]**). Rückgabewert ist immer `sectorValues`.

## `kugelmetrik.py` — Kugel/Sphäre (genutzt von `sp*.py`)

```python
buildSectors(filename, lorentzTransform,
             nSectorRowsFromSphere, nSectorColumnsFromSphere,   # Einteilung der Kugeloberfläche in Zeilen/Spalten
             radius,                                            # Radius der Kugel
             nRowsInModel, nColumnsInModel,                     # wie viele Zeilen/Spalten davon tatsächlich als Sektoren angezeigt werden
             sectorDistance_x, sectorDistance_y,
             startZoom, startViewportTransform_4, startViewportTransform_5,
             fontSize, lineColors, lineStrokeWidthWhenNotSelected,
             lineStrokeWidthWhenSelected, markColors, vectorColors)
```

## `sattelflaeche.py` — Sattelfläche/hyperbolische Fläche (genutzt von `sa*.py`)

```python
buildSectors(filename, lorentzTransform,
             radius,
             nRowsInModel, nColumnsInModel,
             sectorDistance_x, sectorDistance_y,
             startZoom, startViewportTransform_4, startViewportTransform_5,
             fontSize, lineColors, lineStrokeWidthWhenNotSelected,
             lineStrokeWidthWhenSelected, markColors, vectorColors)
```

`dtheta`/`dphi` sind hier fest im Modul auf `π/9` gesetzt (nicht von außen parametrisierbar).

## `euklid.py` — Euklidischer (flacher) Ring (genutzt von `eu.py`)

```python
buildSectors(filename, lorentzTransform,
             nSektorzeilenVonRing, nSektorspaltenVonRing,
             dr,                                                # radiale Schrittweite
             startZoom, startViewportTransform_4, startViewportTransform_5,
             fontSize, lineColors, lineStrokeWidthWhenNotSelected,
             lineStrokeWidthWhenSelected, markColors, vectorColors)
```

## `torus.py` / `torus4.py` — Torus (genutzt von `to.py`, `to4.html`)

```python
buildSectors(filename, lorentzTransform,
             radiusQuerschnittsKreis,          # Radius des kleinen (Querschnitts-)Kreises
             radiusMittellinienKreis,          # Radius des großen (Mittellinien-)Kreises
             deltaWinkelQuerschnittsKreis,      # Winkelschritt entlang des Querschnittskreises
             deltaWinkelMittellinienKreis,      # Winkelschritt entlang des Mittellinienkreises
             maxWinkelQuerschnittsKreis,        # max. Winkel → bestimmt nRowsInModel = max/delta
             maxWinkelMittellinienKreis,        # max. Winkel → bestimmt nColumnsInModel = max/delta
             scaleFactor,
             sectorDistance_x, sectorDistance_y,
             startZoom, startViewportTransform_4, startViewportTransform_5,
             fontSize, lineColors, lineStrokeWidthWhenNotSelected,
             lineStrokeWidthWhenSelected, markColors, vectorColors)
```

## `schwarzschildmetrik.py` — Schwarzschild-Ring (genutzt von `bl*.py`, `bl_big.py`)

```python
buildSectors(filename, lorentzTransform,
             nSektorzeilenVonRing, nSektorspaltenVonRing,       # Einteilung des Rings in Zeilen/Spalten
             nSektorzeilenVonRingSchwarzschild,                 # davon: Zeilen im Schwarzschild-Bereich (nahe am Objekt)
             nSektorzeilenVonRingEuklid,                        # davon: Zeilen im euklidischen Außenbereich
             schwarzschildradius,                               # Schwarzschildradius (Skalengröße des Objekts)
             dr,                                                # radiale Schrittweite als Vielfaches des Schwarzschildradius
             startZoom, startViewportTransform_4, startViewportTransform_5,
             fontSize, lineColors, lineStrokeWidthWhenNotSelected,
             lineStrokeWidthWhenSelected, markColors, vectorColors)
```

## `neutronstar_schwarzschild_mix.py` — Neutronenstern-Modell (genutzt von `ne.py`, `nech*.py`)

```python
buildSectors(filename, lorentzTransform,
             nSektorzeilenVonRing, nSektorspaltenVonRing,
             schwarzschildradius,                               # Radius des Sterns
             dradius,                                           # radiale Schrittweite, i. d. R. als Anteil von schwarzschildradius (z. B. 0.4 * schwarzschildradius)
             fontSizeStern,                                     # Schriftgröße innerhalb des Sterns
             fontSizeAussenraum,                                # Schriftgröße im Außenraum
             startZoom, startViewportTransform_4, startViewportTransform_5,
             lineColors, lineStrokeWidthWhenNotSelected,
             lineStrokeWidthWhenSelected, markColors, vectorColors)
```

Kombiniert Innenraum des Sterns (Neutronenstern-Metrik) und umgebenden Außenraum
(Schwarzschild-Metrik) in einem Modell — daher die zwei getrennten Schriftgrößen und kein
separater `radius`/`fontSize`-Parameter wie bei den anderen Modulen.

## `schwarzschildmetrik_rz.py` — Schwarzschild in (r,t)-Darstellung (genutzt von `blst*.py`)

```python
buildSectors(filename, lorentzTransform,
             nRowsInModel, nColumnsInModel,
             radius,                                            # Schwarzschildradius
             delta_r,                                           # radiale Schrittweite
             delta_t,                                           # Zeit-Schrittweite (Raumzeit-Modell)
             sectorDistance_x, sectorDistance_y,
             start_x, start_y,                                  # Start-Offset des Sektorgitters (r,t)
             startZoom, startViewportTransform_4, startViewportTransform_5,
             fontSize, lineColors, lineStrokeWidthWhenNotSelected,
             lineStrokeWidthWhenSelected, markColors, vectorColors)
```

## `geodesicsTextsMarksVectors.py` — Start-Objekte schreiben

Wird von **jedem** Python-Skript nach `buildSectors()` aufgerufen und hängt die Start-Geodäten,
-Marken, -Texte und -Vektoren an dieselbe `.js`-Datei an:

```python
gtmv.startprocess(filename, lorentzTransform, sectorValues,
                   startGeodesicsSectors, startGeodesicsAngle, startGeodesicsLength,
                   startGeodesicsOffset_x, startGeodesicsOffset_y, startGeodesicsOperational,
                   startMarksSectors, startMarksOffset_x, startMarksOffset_y, startMarksRadius,
                   startTextsSectors, startTextsOffset_x, startTextsOffset_y, startTextContent,
                   vectorStartSectors, vectorStartAngle, vectorStartLength,
                   vectorStartOffset_x, vectorStartOffset_y)
```

`startprocess` braucht das von `buildSectors()` zurückgegebene `sectorValues`, um z. B.
Winkel/Breite/Höhe des jeweiligen Trägersektors zu kennen (Positionierung von Geodäten/Marken/
Texten relativ zum Sektor, inkl. Rotation via `rotationAroundPoint()`). Die Reihenfolge in den
`start*`-Arrays bestimmt die Objekt-ID, die später in den Exercise-Files referenziert wird
(siehe **[[Infoboxen]]**).

## Neues Geometrie-Modul schreiben

Alle Module folgen demselben Muster: Signatur beginnt immer mit `(filename, lorentzTransform, ...)`
und endet immer mit `(..., fontSize, lineColors, lineStrokeWidthWhenNotSelected,
lineStrokeWidthWhenSelected, markColors, vectorColors)` (Ausnahme:
`neutronstar_schwarzschild_mix.py` hat zwei Schriftgrößen statt `fontSize` und lässt `fontSize`
dafür ganz weg). Dazwischen kommen die geometriespezifischen Parameter. Rückgabewert ist immer
`sectorValues` — eine Liste von Listen, indiziert über `sectorDict`, mit einem Eintrag pro
Sektor-Attribut und darin einem Eintrag pro Sektor (siehe **[[Parameter-Files]]**, Abschnitt 5).
