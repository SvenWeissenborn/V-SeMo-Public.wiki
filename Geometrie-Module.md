# Geometrie-Module

Referenz der Geometrie-Module in `parameter_files/`. Jedes Modul stellt eine Funktion
`buildSectors(...)` bereit, die von einem Python-Skript aufgerufen wird (siehe
**[[Parameter-Files]]**). Rückgabewert ist immer `sectorValues`.

## Wo die Kantenlängen-Berechnung im Skript steht

Jedes Modul hat eine Stelle in `buildSectors()`, an der pro Sektor vier Werte berechnet werden.
Das ist die einzige Stelle, an der sich die Module inhaltlich unterscheiden — alles davor
(Parameter, Kopfzeilen der `.js`-Datei) und danach (Nachbarschaften, Position [Zeilen + Spalten oder Ringform], Datei schreiben)
ist bei allen Modulen strukturell identisch und kann einfach aus einem bestehenden Modul kopiert
werden.

Die vier Werte, die dort berechnet werden:

| Variable | Bedeutung |
|---|---|
| `sectorTop` | Länge der oberen Kante des Sektors (in Pixel) |
| `sectorBottom` | Länge der unteren Kante des Sektors (in Pixel) |
| `sector_height` | Höhe des Sektor-Trapezes (Abstand zwischen oberer und unterer Kante) |
| `sector_width` | Breite des Sektors = `max(sectorTop, sectorBottom)` |

Zusätzlich dazwischen eine ähnliche Hilfszeile dazwischen:

```python
offset = (sectorTop - sectorBottom) / 2
sector_height = math.sqrt(radial_length**2 - offset**2)
```

`radial_length` ist dabei die Länge der Seitenkante des Sektors (also die Kante „von oben nach
unten").

### Was für eine neue Geometrie einzutragen ist

Zwei Formeln müssen für die vom jeweils behandelten Objekt (Kugel, Sattelfläche, Stern, …)
vorgegebene Geometrie bekannt sein:

1. **Formel für `sectorTop` / `sectorBottom`** — wie lang ist die obere bzw. untere Kante eines
   Sektors bei der aktuellen Zeile/Winkelposition?
2. **Formel für `radial_length`** — wie lang ist die Seitenkante eines Sektors?

Diese Formeln sind objektspezifisch (Kugel ≠ Sattelfläche ≠ Schwarzschild).

### So sieht das in der Praxis aus (drei bestehende Beispiele)

**`kugelmetrik.py`** (Zeilen ~140–148):
```python
sectorTop = radius * math.sin(zeile * dtheta) * dphi
sectorBottom = radius * math.sin((zeile + 1) * dtheta) * dphi
offset = (sectorTop - sectorBottom) / 2
sector_width = max(sectorTop, sectorBottom)
sector_height = math.sqrt(math.pow(radius, 2) * math.pow(dtheta, 2) - math.pow(offset, 2))
```
(hier ist `radial_length = radius * dtheta`, direkt in die `sector_height`-Zeile eingesetzt)

**`sattelflaeche.py`** (Zeilen ~123–131):
```python
sectorTop = radius * math.cosh(-math.pi/6 + zeile * dtheta) * dphi
sectorBottom = radius * math.cosh(-math.pi/6 + (zeile + 1) * dtheta) * dphi
offset = (sectorTop - sectorBottom) / 2
sector_width = max(sectorTop, sectorBottom)
sector_height = math.sqrt(math.pow(radius, 2) * math.pow(dtheta, 2) - math.pow(offset, 2))
```
(hier ist `radial_length = radius * dtheta`, genau wie bei der Kugel direkt in die
`sector_height`-Zeile eingesetzt — nur die Formel für `sectorTop`/`sectorBottom` unterscheidet
sich, weil die Sattelfläche eine andere Krümmung hat als die Kugel)

**`schwarzschildmetrik.py`** (Zeilen ~142–177) — hier wurde eine exaktere Berechnung für die Seitenkante
gewählt (kein einfacher Ausdruck wie bei Kugel/Sattelfläche), deshalb wird sie in einer eigenen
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