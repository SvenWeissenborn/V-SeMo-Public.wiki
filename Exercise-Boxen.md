# Exercise-Boxen (Übungsboxen)

Dokumentiert Aufbau und Verhalten der Dateien in `exercises/`, ausgewertet von
`v-semo_exercise_box.js`.

## 1. Grundprinzip

Eine Exercise-Datei (z. B. `exercises/sp_map_exercise.js`) definiert `slideContent`: ein
Array von „Folien" (Slides), die der Nutzer nacheinander per Vor-/Zurück-Pfeil durchklickt.
Jede Folie kann:

- Text anzeigen (DE/EN),
- Sektoren, Geodäten, Marken oder Texte im Hauptmodell ein-/ausblenden,
- ein Bild in der Box anzeigen,
- eine oder mehrere Checkbox-Aufgaben stellen, die erst nach Erfüllung einer Bedingung
  abgehakt werden können,
- das Weiterblättern an eine Bedingung knüpfen (`slideCondition`).

Eingebunden wird die Datei in der HTML-Seite **vor** `v-semo_exercise_box.js`:

```html
<script src="exercises/mein_szenario_exercise.js"></script>
<script src="v-semo_exercise_box.js"></script>
```

## 2. Grundgerüst

```js
let turnBackwardOff = true;   // true = "Zurück"-Button ist deaktiviert (nur vorwärts blättern)

let slideContent = [
    {
        id: 0,
        text_de: '...',
        text_en: '...',
        // optionale Felder, siehe unten
    },
    { id: 1, ... },
    ...
];
```

> ⚠️ Die erste Folie (`id: 0`) sollte alle Sektoren/Geodäten/Marken/Texte ausblenden, die zu
> Beginn nicht sichtbar sein sollen (`sectorsToHide`, `marksToHide`, `textsToHide`, ggf.
> `geodesicsToHide`) – das Parameter-File selbst erzeugt sie ggf. bereits als "startSichtbar".

## 3. Felder pro Folie (Slide)

### Sichtbarkeit steuern

Alle Werte sind Listen der jeweiligen **Objekt-Indizes** aus dem Parameter-File
(siehe **[[Parameter-Files]]**, Abschnitt 4 – Reihenfolge = Reihenfolge in den `start*`-Arrays).

| Feld | Wirkung |
|---|---|
| `sectorsToShow` / `sectorsToHide` | Sektor mit dieser ID ein-/ausblenden |
| `geodesicsToShow` / `geodesicsToHide` | Geodäte mit dieser ID ein-/ausblenden |
| `geodesicsToDelete` | Geodäte komplett entfernen (z. B. wenn ein Signal "verschwindet") |
| `geodesicsToComplete` | Geodäte als abgeschlossen/fertig gezeichnet markieren |
| `marksToShow` / `marksToHide` | Marke ein-/ausblenden |
| `textsToShow` / `textsToHide` | Text ein-/ausblenden |
| `startToRemoveAllLines: true` | löscht alle vom Nutzer gezeichneten Geodäten; leert zusätzlich die History (kein Undo mehr möglich) |

### Sektoren zusammensetzen

| Feld | Wirkung |
|---|---|
| `geodesicsToAutoSetAlong: [id, ...]` | Sektoren werden automatisch entlang der genannten Geodäte(n) aneinandergelegt |
| `sectorsToSnapTogether: [[idBeweglich, idZiel], ...]` | Definiert erlaubte Snap-Partner: der erste Sektor "schnappt" an den zweiten an |

### Bild einfügen

```js
imageToAdd: ['media/ne_rover_0.png', 0.38, 85]
// [ Pfad zum Bild, Skalierungsfaktor, Position links (px) ]
```
Das Bild wird unterhalb des Slide-Texts (bzw. unterhalb der letzten Checkbox, falls
vorhanden) in die Exercise-Box eingefügt.

### Weiterblättern sperren: `slideCondition`

```js
slideCondition: [['snappedSectors', [2, 5]]],
textIfSlideConditionIsNotFulfilled: 'Du hast Sektor 5 noch nicht richtig angelegt!'
```
Der Nutzer kann erst zur nächsten Folie, wenn Sektor 2 korrekt an Sektor 5 angeschnappt ist.
Ist das nicht der Fall, erscheint der Text aus `textIfSlideConditionIsNotFulfilled`.

### Checkbox-Aufgaben: `checkBoxesWithText`

```js
checkBoxesWithText: [
    {
        text_de: 'Zeichne eine Route von Kopenhagen nach Monaco.',
        text_en: 'Draw a route from Copenhagen to Monaco.',
        type: 'tracker',
        condition: ['lineCrossTwoMarks', ['chosenLineGlobalID', 5, 4]],
        result: {                      // optional
            type: 'showMarkAndText',
            mark: 4,
            text: 5
        }
    },
]
```

- `type: 'tracker'` ist aktuell der einzig unterstützte Typ – die Checkbox wird automatisch
  abgehakt, sobald `condition` erfüllt ist (keine manuelle Bestätigung durch den Nutzer).
- `result` (optional): wird ausgeführt, sobald die Bedingung erfüllt ist. Aktuell unterstützt:
  `showMarkAndText` → blendet die Marke mit Index `mark` und den Text mit Index `text` ein.

#### Verfügbare `condition`-Typen

| Condition | Parameter | Prüft ob... |
|---|---|---|
| `'snappedSectors'` | `[sektorIdA, sektorIdB]` | Sektor A korrekt an Sektor B angeschnappt ist |
| `'choseGeodesic'` | – | der Nutzer überhaupt eine Geodäte ausgewählt hat |
| `'lineTouchesOneMark'` | `['chosenLineGlobalID', markID]` bzw. `[lineID, markID]` | die (ausgewählte) Geodäte die genannte Marke berührt |
| `'lineTouchesTwoMarks'` | `['chosenLineGlobalID', markID1, markID2]` bzw. `[lineID, markID1, markID2, toleranz]` | die Geodäte beide Marken berührt (mit optionaler Toleranz) |
| `'lineCrossTwoMarks'` | `['chosenLineGlobalID', markID1, markID2]` bzw. `[lineID, markID1, markID2]` | die Geodäte durch beide Marken hindurch verläuft (Kreuzungstest, strenger als "touches") |

`'chosenLineGlobalID'` als erster Eintrag bedeutet: es wird die aktuell vom Nutzer
ausgewählte Geodäte geprüft (nicht eine fest vorgegebene). Alternativ kann dort eine
konkrete Geodäten-ID stehen.

## 4. Zwei-Sprachigkeit

Jeder Text existiert als Paar `text_de` / `text_en` (analog `checkBoxesWithText[].text_de` /
`text_en`). Welche Sprache angezeigt wird, steuert der URL-Parameter `lang` (`de`/`en`) aus
`url_variables.js`.

## 5. Neue Exercise-Datei anlegen – Kurzanleitung

1. Bestehende Datei kopieren, z. B. `exercises/sp_map_exercise.js` → `exercises/mein_szenario_exercise.js`.
2. Kopfkommentar (Feldreferenz) als Spickzettel drin lassen.
3. `slideContent`-Array an das eigene Szenario anpassen. Dabei die Objekt-Indizes
   (Sektoren/Geodäten/Marken/Texte) aus dem zugehörigen Parameter-File verwenden
   (siehe **[[Parameter-Files]]**).
4. In der HTML-Seite einbinden:
   ```html
   <script src="exercises/mein_szenario_exercise.js"></script>
   <script src="v-semo_exercise_box.js"></script>
   ```
5. Mit `python3 -m http.server 8080` lokal testen, URL z. B.:
   `http://localhost:8080/mein_szenario.html?showExerciseBox=1&buildStartMarks=1`
