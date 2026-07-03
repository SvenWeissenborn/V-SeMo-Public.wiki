# Geometrie-Module

Referenz aller Geometrie-Module in `parameter_files/`. Jedes Modul stellt eine Funktion
`buildSectors(...)` bereit, die von einem Python-Skript aufgerufen wird (siehe
**[[Parameter-Files]]**). Rückgabewert ist immer `sectorValues`.

## Wo die Kantenlängen-Berechnung im Skript steht

Jedes Modul hat eine Stelle in `buildSectors()`, an der pro Sektor vier Werte berechnet werden.
Das ist die einzige Stelle, an der sich die Module inhaltlich unterscheiden — alles davor
(Parameter, Kopfzeilen der `.js`-Datei) und danach (Nachbarschaften, Position, Datei schreiben)
ist bei allen Modulen strukturell identisch und kann einfach aus einem bestehenden Modul kopiert
werden.

Die vier Werte, die dort berechnet werden:

| Variable | Bedeutung |
|---|---|
| `sectorTop` | Länge der oberen Kante des Sektors (in Pixel) |
| `sectorBottom` | Länge der unteren Kante des Sektors (in Pixel) |
| `sector_height` | Höhe des Sektor-Trapezes (Abstand zwischen oberer und unterer Kante) |
| `sector_width` | Breite des Sektors = `max(sectorTop, sectorBottom)` |

Zusätzlich immer dieselbe Hilfszeile dazwischen (unabhängig von der Geometrie, **nicht
anpassen**):

```python
offset = (sectorTop - sectorBottom) / 2
sector_height = math.sqrt(radial_länge**2 - offset**2)
```

`radial_länge` ist dabei die Länge der Seitenkante des Sektors (also die Kante „von oben nach
unten"). Diese Zeile sorgt nur dafür, dass das Trapez sauber gezeichnet wird — hier muss nichts
geändert werden, wenn eine neue Geometrie eingebaut wird.

### Was für eine neue Geometrie einzutragen ist

Zwei Formeln müssen für die vom jeweils behandelten Objekt (Kugel, Sattelfläche, Stern, …)
vorgegebene Geometrie bekannt sein bzw. nachgeschlagen werden, um zu wissen, wie lang eine
Kante in der jeweiligen Richtung tatsächlich ist:

1. **Formel für `sectorTop` / `sectorBottom`** — wie lang ist die obere bzw. untere Kante eines
   Sektors bei der aktuellen Zeile/Winkelposition?
2. **Formel für `radial_länge`** — wie lang ist die Seitenkante eines Sektors?

Diese beiden Formeln sind objektspezifisch (Kugel ≠ Sattelfläche ≠ Schwarzschild-Ring) und müssen von
außen (z. B. aus der Physik-/Mathematik-Literatur zum jeweiligen Objekt oder von einer
Kollegin/einem Kollegen mit entsprechendem Hintergrund) beschafft werden — das ist der Teil, der
**nicht** aus dem bestehenden Code ableitbar ist. Sobald die beiden Formeln feststehen, werden
sie exakt an dieser einen Stelle im Skript eingetragen, der Rest bleibt unverändert.

### So sieht das in der Praxis aus (drei bestehende Beispiele)

**`kugelmetrik.py`** (Zeilen ~140–148):
```python
sectorTop = radius * math.sin(zeile * dtheta) * dphi
sectorBottom = radius * math.sin((zeile + 1) * dtheta) * dphi
offset = (sectorTop - sectorBottom) / 2
sector_width = max(sectorTop, sectorBottom)
sector_height = math.sqrt(math.pow(radius, 2) * math.pow(dtheta, 2) - math.pow(offset, 2))
```
(hier ist `radial_länge = radius * dtheta`, direkt in die `sector_height`-Zeile eingesetzt)

**`sattelflaeche.py`** (Zeilen ~123–131):
```python
sectorTop = radius * math.cosh(-math.pi/6 + zeile * dtheta) * dphi
sectorBottom = radius * math.cosh(-math.pi/6 + (zeile + 1) * dtheta) * dphi
offset = (sectorTop - sectorBottom) / 2
sector_width = max(sectorTop, sectorBottom)
sector_height = math.sqrt(math.pow(radius, 2) * math.pow(dtheta, 2) - math.pow(offset, 2))
```
(hier ist `radial_länge = radius * dtheta`, genau wie bei der Kugel direkt in die
`sector_height`-Zeile eingesetzt — nur die Formel für `sectorTop`/`sectorBottom` unterscheidet
sich, weil die Sattelfläche eine andere Krümmung hat als die Kugel)

**`schwarzschildmetrik.py`** (Zeilen ~142–177) — hier ist die Formel für die Seitenkante
komplizierter (kein einfacher Ausdruck wie bei Kugel/Sattelfläche), deshalb wird sie in einer eigenen
Zeile vorberechnet und dann erst in die `sector_height`-Zeile eingesetzt:
```python
lengthSchwarzschildBottom = rad1 * dphi
lengthSchwarzschildTop = rad2 * dphi
# ... (Zwischenrechnung, siehe Datei)

radialSchwarzschild = (
    math.sqrt(rad2 * (rad2 - schwarzschildradius))
    + schwarzschildradius * math.log(math.sqrt(rad2 - schwarzschildradius) + math.sqrt(rad2))
) - (
    math.sqrt(rad1 * (rad1 - schwarzschildradius))
    + schwarzschildradius * math.log(math.sqrt(rad1 - schwarzschildradius) + math.sqrt(rad1))
)

offset = abs(lengthTopMid - lengthBottomMid) / 2
sector_height = math.sqrt(math.pow(radialSchwarzschild, 2) - math.pow(offset, 2))
```

### Wenn es für die neue Geometrie keine fertige Formel gibt

Manchmal lässt sich die Kantenlänge nicht in einer Zeile hinschreiben (so wie bei Schwarzschild
oben). Dann kann sie stattdessen **numerisch** berechnet werden — dafür reicht folgender
Hilfsbaustein, den man oben ins Skript einfügt und dann anstelle einer direkten Formel aufruft:

```python
def integrate_simpson(f, a, b, n=100):
    """Berechnet die Kantenlänge numerisch, wenn keine geschlossene Formel existiert.
       f: Funktion, die an jeder Stelle die 'lokale Kantenlänge' zurückgibt
       a, b: Start- und Endwert der Koordinate, über die integriert wird"""
    if n % 2 == 1:
        n += 1
    h = (b - a) / n
    s = f(a) + f(b)
    for i in range(1, n):
        s += f(a + i * h) * (4 if i % 2 else 2)
    return s * h / 3
```

Aufruf z. B. so: `radial_länge = integrate_simpson(meine_formel_funktion, u, u + du)`. Die
Funktion `meine_formel_funktion` muss dabei ebenfalls von der Person geliefert werden, die die
Geometrie des Objekts kennt — sie beschreibt, wie sich die Kantenlänge lokal (an einer einzelnen
Stelle, nicht über eine ganze Kante hinweg) verhält.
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

## Gemeinsame Konventionen aller Module

Alle Module folgen demselben Muster: Signatur beginnt immer mit `(filename, lorentzTransform, ...)`
und endet immer mit `(..., fontSize, lineColors, lineStrokeWidthWhenNotSelected,
lineStrokeWidthWhenSelected, markColors, vectorColors)` (Ausnahme:
`neutronstar_schwarzschild_mix.py` hat zwei Schriftgrößen statt `fontSize` und lässt `fontSize`
dafür ganz weg). Dazwischen kommen die geometriespezifischen Parameter. Rückgabewert ist immer
`sectorValues` — eine Liste von Listen, indiziert über `sectorDict`, mit einem Eintrag pro
Sektor-Attribut und darin einem Eintrag pro Sektor (siehe **[[Parameter-Files]]**, Abschnitt 5).
