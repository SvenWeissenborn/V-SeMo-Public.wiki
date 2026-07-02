# URL-Parameter

Alle Parameter werden als `?key=value&key2=value2` an die jeweilige `.html`-Datei angehängt
und von `url_variables.js` eingelesen. Ausgewertet wird jeder `key`, der irgendwo im
Query-String der URL vorkommt (Groß-/Kleinschreibung beachten).

## Defaultwerte in der HTML-Seite setzen

Statt die Parameter jedes Mal in die URL zu schreiben, können pro Szenario Default-Werte im
`<script>`-Block **vor** `url_variables.js` gesetzt werden (siehe z. B. `sp_map.html`):

```html
<script>
    defaultParams = {
        textured: "1",
        lang: "de",
        buildStartGeodesics: "1",
        buildStartTexts: "1",
        buildStartMarks: "1",
        showExerciseBox: "1",
    };
</script>
<script src="url_variables.js"></script>
```

Ein per URL übergebener Wert überschreibt den jeweiligen Default.

## Sprache

| Parameter | Werte | Wirkung |
|---|---|---|
| `lang` | `de`, `en` | Sprache der Exercise-Box-Texte. Default: `de`. |
| `language` | `english` | Alte/abwärtskompatible Schreibweise für `lang=en`. Neue Szenarien sollten `lang` verwenden. |

## Übungsbox

| Parameter | Werte | Wirkung |
|---|---|---|
| `showExerciseBox` | `1` | Übungsbox einblenden (siehe [[Exercise-Boxen]]) |

## Start-Objekte beim Laden aufbauen

| Parameter | Werte | Wirkung |
|---|---|---|
| `buildStartGeodesics` | `1` | Start-Geodäten aus dem Parameter-File beim Laden zeichnen |
| `buildStartVectors` | `1` | Start-Vektoren aus dem Parameter-File beim Laden zeichnen |
| `buildStartMarks` | `1` | Start-Marken aus dem Parameter-File beim Laden anzeigen |
| `buildStartTexts` | `1` | Start-Texte aus dem Parameter-File beim Laden anzeigen |
| `buildTicks` | `1` | Ticks (Maßstabsmarkierungen) beim Laden einschalten |
| `buildLightCone` | `1` | Lichtkegel beim Laden einschalten |
| `buildGeodesicTicks` | `1` | Ticks entlang der Geodäten aktivieren (ohne weiteren Code-Kommentar dokumentiert) |
| `setPositionAndAngleRandomly` | `1` | Startposition und -winkel der Sektoren zufällig verwürfeln, statt der Vorgabe aus dem Parameter-File |

## Darstellung / Textur

| Parameter | Werte | Wirkung |
|---|---|---|
| `textured` | `1` | Erdkarten-Textur einschalten (**nur** bei der Kugel-Geometrie sinnvoll) |
| `textureColored` | `1` | Erdkarten-Textur farbig darstellen (Hinweis im Code: dann ist es Nordafrika) |
| `goThroughStar` | `1` | Aktiviert einen Spezialmodus, um "durch den Stern hindurchzugehen" (Lorentz-Transformation-nahes Feature, im Code nicht weiter kommentiert) |
| `geodesicsLightLike` | `1` | Geodäten als lichtartig (im Sinne der Raumzeit-Modelle) behandeln |

## Buttons/Werkzeuge ein-/ausblenden

| Parameter | Werte | Wirkung |
|---|---|---|
| `sectorIDText` | `programID` oder `off` | Button für die Anzeige der Sektorfläche/-ID einblenden bzw. ausblenden |
| `showResetSectors` | `1` | Button zum Zurücksetzen aller Sektoren aktivieren |
| `showSetSectorsToRing` | `1` | Button zum automatischen Zusammensetzen der euklidischen Sektoren zu einem Ring |
| `showAddCurvedLine` | `1` | Button für krumme (gekrümmte) Linien anzeigen |
| `showAddVector` | `1` | Button zum Zeichnen von Vektoren anzeigen |
| `showAreaSector` | `globe` oder `earth` | Button für die Sektorfläche anzeigen |
| `showVerticesOn` | `1` | Button für die Anzeige der Sektor-Eckpunkte (Vertices) anzeigen |
| `showAutoSet` | `1` | Button für automatisches Zusammensetzen entlang einer Geodäte einschalten |
| `showAutoComplete` | `1` | Button zur automatischen Vervollständigung anzeigen |
| `showChangeDirection` | `1` | Button zur Änderung der Startrichtung anzeigen |
| `showChangeStartPoint` | `1` | Joystick zur Änderung der Startposition anzeigen |
| `showSaveOption` | `1` | Speicher-/Download-Option anzeigen (im Code nicht weiter kommentiert) |

## Verhalten beim Zeichnen

| Parameter | Werte | Wirkung |
|---|---|---|
| `turnOverlapControllOn` | `1` | Überlapp-Kontrolle beim Verschieben von Sektoren ein-/ausschalten |
| `defineLaufContinueGeodesicMax` | Zahl (`XX`) | Begrenzt, wie oft eine Geodäte automatisch fortgesetzt werden kann |
| `autoSetOnDraw` | `1` | Sektoren beim Zeichnen einer Linie automatisch zusammensetzen. **Laut Code-Kommentar „noch zu entwickeln"** – Funktion ggf. noch nicht vollständig fertig. |
| `animatedMovingOn` | `1` | Bewegungen animiert darstellen (im Code nicht weiter kommentiert) |
| `animatedLineDrawingOn` | `1` | Linienzeichnen animiert darstellen (im Code nicht weiter kommentiert) |
| `lineEndsAtUnsnappedBorder` | `1` | Linie endet automatisch an einem nicht angeschnappten Sektorrand (im Code nicht weiter kommentiert) |
| `autoCompleteOnMouseUp` | `1` | Automatische Vervollständigung löst beim Loslassen der Maustaste aus (im Code nicht weiter kommentiert) |
| `lockAllSectors` | `1` | Alle Sektoren sperren (nicht mehr verschiebbar/drehbar) |

## Sonstiges

| Parameter | Werte | Wirkung |
|---|---|---|
| `userName` | beliebiger Text | Wird u. a. an den Dateinamen des Ergebnisbildes angehängt (`result_map_<userName>`, siehe `sp_map.html`) |

## Beispiel

```
http://localhost:8080/sp_map.html?showExerciseBox=1&buildStartMarks=1&lang=de
```

## Hinweis

Diese Liste ist 1:1 aus den Kommentaren in `url_variables.js` sowie den zugehörigen
Variablennamen abgeleitet. Bei Parametern ohne Code-Kommentar (`buildGeodesicTicks`,
`goThroughStar`, `geodesicsLightLike`, `showSaveOption`, `animatedMovingOn`,
`animatedLineDrawingOn`, `lineEndsAtUnsnappedBorder`, `autoCompleteOnMouseUp`) ist die Wirkung
aus dem Variablennamen plausibel abgeleitet, aber nicht durch einen Kommentar im Code bestätigt
– bei Unsicherheit lohnt ein Blick auf die Verwendung der jeweiligen Variable in
`v-semo.js` / `v-semo_interface.js`.
