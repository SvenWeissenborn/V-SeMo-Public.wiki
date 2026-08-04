# Infoboxen (Übungsboxen)
 
Dokumentiert Aufbau und Verhalten der Dateien in `exercises/`, ausgewertet von
`v-semo_exercise_box.js`.
 
## 1. Grundprinzip
 
Eine Exercise-Datei (z. B. `exercises/sp_map_exercise.js`) definiert `slideContent`: ein
Array von „Folien" (Slides), die der Nutzer nacheinander per Vor-/Zurück-Pfeil durchklickt.
Jede Folie kann:
 
- Text anzeigen (DE/EN),
- Sektoren, Geodäten, Marken oder Texte im Hauptmodell ein-/ausblenden,
- Sektoren zurücksetzen, ringförmig anordnen oder automatisch zusammensetzen,
- Zoom/Pan und Linienfarbe setzen,
- ein Bild in der Box anzeigen,
- Checkbox-Aufgaben stellen (automatisch abgehakt oder als Multiple-Choice),
- Antwortfelder (`answerBoxesWithText`) als Single-Choice-Frage stellen,
- das Weiterblättern an eine Bedingung knüpfen (`slideCondition`).
Eingebunden wird die Datei in der HTML-Seite **vor** `v-semo_exercise_box.js`:
 
```html
<script src="exercises/mein_szenario_exercise.js"></script>
<script src="v-semo_exercise_box.js"></script>
```
 
Die Box erscheint nur, wenn der URL-Parameter `showExerciseBox=1` gesetzt ist. Die erste
Folie wird bei `window.onload` angezeigt.
 
### Bedienelemente der Box
 
| Element | Verhalten |
|---|---|
| Pfeil rechts (`forward`) | eine Folie weiter |
| Pfeil links (`backward`) | eine Folie zurück; auf Folie 0 ausgeblendet; global abschaltbar über `turnBackwardOff` |
| Balken oben rechts (`minimize`) | klappt die Box auf 34 × 15 px zusammen bzw. wieder auf 330 × 200 px auf |
 
Der Vorwärts-Pfeil ist ausgeblendet, wenn eine der folgenden Bedingungen zutrifft:
 
- letzte Folie erreicht,
- die Folie enthält `slideCondition`,
- die Folie enthält `checkBoxesWithText` (erscheint, sobald alle Tracker erfüllt bzw. eine Antwort angeklickt ist),
- die Folie enthält `answerBoxesWithText` (erscheint nach der Antwortwahl).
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
 
`turnBackwardOff` und `slideContent` müssen beide deklariert sein – `turnBackwardOff` wird
bei jedem Folienwechsel abgefragt und führt sonst zu einem `ReferenceError`.
Das Feld `id` wird nicht ausgewertet und dient nur der Lesbarkeit; maßgeblich ist die
Position im Array.
 
> ⚠️ Die erste Folie (`id: 0`) sollte alle Sektoren/Geodäten/Marken/Texte ausblenden, die zu
> Beginn nicht sichtbar sein sollen (`sectorsToHide`, `marksToHide`, `textsToHide`, ggf.
> `geodesicsToHide`) – das Parameter-File selbst erzeugt sie ggf. bereits als „startSichtbar".
 
## 3. Felder pro Folie (Slide)
 
### 3.1 Text
 
| Feld | Wirkung |
|---|---|
| `text_de` / `text_en` | Text im Kopf der Box (fett, 300 px Breite) |
 
Der Text wird nur überschrieben, wenn `text_de` auf der Folie definiert ist – sonst bleibt
der Text der vorherigen Folie stehen. Für eine leere Kopfzeile daher explizit `text_de: ''`
setzen; dann rücken Check- bzw. Answer-Boxen nach oben.
 
### 3.2 Sichtbarkeit steuern
 
Alle Werte sind Listen der jeweiligen **Objekt-Indizes** aus dem Parameter-File
(siehe **[[Parameter-Files]]**, Abschnitt 4 – Reihenfolge = Reihenfolge in den `start*`-Arrays).
 
| Feld | Wirkung |
|---|---|
| `sectorsToShow` / `sectorsToHide` | Sektor mit dieser ID ein-/ausblenden |
| `geodesicsToShow` / `geodesicsToHide` | Geodäte mit dieser ID ein-/ausblenden (inkl. Drag-Point) |
| `geodesicsToDelete` | Geodäte komplett entfernen (z. B. wenn ein Signal „verschwindet") |
| `geodesicsToComplete` | Geodäte automatisch zu Ende zeichnen |
| `marksToShow` / `marksToHide` | Marke ein-/ausblenden |
| `textsToShow` / `textsToHide` | Text ein-/ausblenden |
| `startToRemoveAllLines: true` | löscht alle gezeichneten Geodäten; leert zusätzlich die History (kein Undo mehr möglich) |
| `deactivateAllDragPoints: true` | blendet die Drag-Points aller Geodäten aus und deaktiviert sie |
 
> **Voraussetzungen:** `geodesicsTo*` wirkt nur bei `buildStartGeodesics=1`, `marksTo*` nur bei
> `buildStartMarks=1`, `textsTo*` nur bei `buildStartTexts=1`. Ohne den passenden URL-Parameter
> werden die Felder kommentarlos ignoriert.
 
### 3.3 Sektoren positionieren und zusammensetzen
 
| Feld | Wirkung |
|---|---|
| `geodesicsToAutoSetAlong: [id, ...]` | Sektoren werden automatisch entlang der genannten Geodäte(n) aneinandergelegt |
| `sectorsToSnapTogether: [[idBeweglich, idZiel], ...]` | der erste Sektor wird an den zweiten angeschnappt (inkl. Neuzeichnen der Snap-Kanten) |
| `sectorsToSetToOrigin: true` | setzt alle Sektoren auf ihre Ausgangsposition zurück (`resetSectors()`) |
| `sectorsSetToRingsOnR: {...}` | ordnet Sektoren ringförmig an, siehe unten |
 
```js
sectorsSetToRingsOnR: {
    ringsToSetStart: 0,        // erster Ring-Index
    ringsToSetEnd: 4,          // letzter Ring-Index (inklusive)
    numberOfSectorsPerRing: 12,
    numberOfRings: 5
}
```
 
Angesprochen wird jeweils der Sektor mit Index `ring + numberOfRings * position`. Der innerste
Ring liegt bei r = 300 px um die Bildschirmmitte; jeder weitere Ring wächst um
`sector_height + 10`. Bestehende Snap-Kanten der betroffenen Sektoren werden entfernt.
 
### 3.4 Ansicht und Darstellung
 
| Feld | Wirkung |
|---|---|
| `setZoomAndPanTo: [a, b, c]` | wird 1:1 an `setZoomPan(a, b, c)` durchgereicht (Zoomfaktor, Pan x, Pan y) |
| `setLineColor: [...]` | überschreibt die globale Farbliste `line_colors` für neu gezeichnete Geodäten |
 
### 3.5 Bild einfügen
 
```js
imageToAdd: ['media/ne_rover_0.png', 0.38, 85]
// [ Pfad zum Bild, Skalierungsfaktor, Position links (px) ]
```
 
Das Bild wird unterhalb des Slide-Texts eingefügt; sind Checkboxen vorhanden, unterhalb der
letzten Checkbox. Pro Folie ist genau ein Bild möglich; beim Folienwechsel wird es entfernt.
 
### 3.6 Checkbox-Aufgaben: `checkBoxesWithText`
 
Checkboxen haben zwei Betriebsarten, die sich gegenseitig ausschließen:
 
**a) Tracker** (`type: 'tracker'` + `condition`) – die Box wird automatisch abgehakt, sobald
die Bedingung erfüllt ist. Der Vorwärts-Pfeil erscheint, wenn **alle** Tracker der Folie
erfüllt sind.
 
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
 
- `result` (optional) wird ausgeführt, sobald die Bedingung erfüllt ist. Aktuell unterstützt:
  `showMarkAndText` → blendet die Marke mit Index `mark` und den Text mit Index `text` ein.
  Wirksam bei den Bedingungen `lineTouchesOneMark`, `lineTouchesTwoMarks` und `lineCrossTwoMarks`.
**b) Multiple Choice** (`answerIs: true|false`) – die Box ist anklickbar und schaltet beim
Klick um. Bei `answerIs: true` erscheint ein grüner Haken, sonst ein rotes Kreuz; ein
zweiter Klick blendet die Rückmeldung wieder aus. Der Vorwärts-Pfeil erscheint nach dem
ersten Klick auf eine beliebige Box – unabhängig davon, ob richtig geantwortet wurde.
Mehrfachauswahl ist möglich.
 
```js
checkBoxesWithText: [
    { text_de: 'Der Umfang ist kleiner als 2πr.', text_en: '...', answerIs: true },
    { text_de: 'Der Umfang ist größer als 2πr.',  text_en: '...', answerIs: false },
]
```
 
### 3.7 Antwortfelder: `answerBoxesWithText`
 
Single-Choice-Frage: gerahmte Antwortfelder (275 px breit) unterhalb des Slide-Texts. Beim
Überfahren wird das Feld gelb hinterlegt; mit dem ersten Klick werden **alle** Felder
gesperrt.
 
```js
answerBoxesWithText: [
    { text_de: 'Die Zeit vergeht langsamer.', text_en: 'Time passes more slowly.', answerIs: true },
    { text_de: 'Die Zeit vergeht schneller.', text_en: 'Time passes more quickly.', answerIs: false },
    { text_de: 'Die Zeit vergeht gleich schnell.', text_en: 'Time passes at the same rate.', answerIs: false },
]
```
 
| Feld | Wirkung |
|---|---|
| `text_de` / `text_en` | Antworttext |
| `answerIs: true` | markiert die richtige Antwort |
 
Rückmeldung nach dem Klick:
 
- richtige Antwort gewählt → grüner Haken, Text grün;
- falsche Antwort gewählt → rotes Kreuz, Text rot; zusätzlich wird die richtige Antwort mit
  grünem Haken und grünem Text markiert.
Anschließend erscheint der Vorwärts-Pfeil. `condition`, `type` und `result` werden bei
Answer-Boxes **nicht** ausgewertet.
 
> Check- und Answer-Boxes werden unabhängig voneinander positioniert und überlagern sich,
> wenn beide auf derselben Folie stehen. Pro Folie also nur eine der beiden Varianten
> verwenden.
 
### 3.8 Weiterblättern sperren: `slideCondition`
 
```js
slideCondition: [['snappedSectors', [2, 5]]]
```
 
Enthält eine Folie `slideCondition`, wird der Vorwärts-Pfeil ausgeblendet. Die Prüfung
erfolgt nicht beim Klick, sondern über `checkSlideCondition()`, das aus dem Hauptmodell
heraus nach Nutzeraktionen (Snappen, Zeichnen, Buttonklick) aufgerufen wird. Ist die
Bedingung erfüllt, **blättert die Box selbstständig weiter**.
 
> `textIfSlideConditionIsNotFulfilled` ist im aktuellen Stand wirkungslos: der zugehörige,
> restriktivere Zweig im `forward`-Handler ist auskommentiert. Das Feld bleibt für eine
> spätere Reaktivierung erhalten.
 
## 4. Bedingungstypen
 
### 4.1 Für `slideCondition`
 
| Condition | Aufbau | Prüft ob... |
|---|---|---|
| `'snappedSectors'` | `['snappedSectors', [sektorIdA, sektorIdB]]` | Sektor A an Sektor B angeschnappt ist |
| `'buttonPressed'` | `['buttonPressed', buttonName]` | der zuletzt gedrückte Button (`lastPressedButton`) diesem Namen entspricht |
| `'linesTouchMarks'` | `['linesTouchMarks', [lineID, markID], [lineID, markID], ...]` | die Endpunkte der genannten Geodäten die jeweilige Marke berühren (Toleranz 15 px, gleicher Trägersektor). Setzt voraus, dass eine Geodäte ausgewählt ist |
| `'AnyLineTouchsTwoMarks'` | `['AnyLineTouchsTwoMarks', {mark1: idA, mark2: idB}]` | **irgendeine** gezeichnete Geodäte durch beide Marken verläuft (Abstand Punkt–Gerade < `epsilon`) |
 
Beachte die abweichende Struktur von `'linesTouchMarks'`: die Paare stehen als weitere
Einträge **desselben** Arrays, nicht verschachtelt in einem zweiten Element.
 
**Verknüpfung mehrerer Bedingungen.** Die Auswertung ist derzeit eingeschränkt:
 
- Ein einzelner Eintrag funktioniert mit `snappedSectors`, `buttonPressed` und `linesTouchMarks`.
- Mehrere Einträge werden nur dann als UND ausgewertet, wenn **alle** Einträge vom Typ
  `AnyLineTouchsTwoMarks` sind – nur dieser Typ setzt das intern geprüfte Flag
  `conditionIsFullfilled`.
- `AnyLineTouchsTwoMarks` als einziger Eintrag löst deshalb **kein** Weiterblättern aus;
  dieser Typ braucht mindestens zwei Einträge.
- Typen zu mischen funktioniert nicht.
### 4.2 Für `checkBoxesWithText[].condition`
 
| Condition | Parameter | Prüft ob... |
|---|---|---|
| `'snappedSectors'` | `[sektorIdA, sektorIdB]` | Sektor A an Sektor B angeschnappt ist |
| `'choseGeodesic'` | – (`condition: ['choseGeodesic']`) | der Nutzer überhaupt eine Geodäte ausgewählt hat |
| `'lineTouchesOneMark'` | `['chosenLineGlobalID', markID]` bzw. `[lineID, markID]` | der Endpunkt der Geodäte die Marke berührt (feste Toleranz 5 px) |
| `'lineTouchesTwoMarks'` | `['chosenLineGlobalID', markID1, markID2, toleranz]` bzw. `[lineID, ...]` | die Geodäte beide Marken berührt; **`toleranz` ist Pflicht** (Abstand Punkt–Gerade) |
| `'lineCrossTwoMarks'` | `['chosenLineGlobalID', markID1, markID2]` bzw. `[lineID, ...]` | die Geodäte durch beide Marken hindurch verläuft (Start-/Endpunkt-Test mit globalem `epsilon`, strenger als „touches") |
 
`'chosenLineGlobalID'` als erster Eintrag bedeutet: es wird die aktuell vom Nutzer
ausgewählte Geodäte geprüft (nicht eine fest vorgegebene). Alternativ kann dort eine
konkrete Geodäten-ID stehen.
 
Alle linienbasierten Bedingungen verlangen zusätzlich, dass die Marke und das Liniensegment
im **selben Trägersektor** liegen.
 
## 5. Zwei-Sprachigkeit
 
Jeder Text existiert als Paar `text_de` / `text_en` (analog `checkBoxesWithText[]` und
`answerBoxesWithText[]`). Welche Sprache angezeigt wird, steuert der URL-Parameter `lang`
(`de`/`en`) aus `url_variables.js`.
 
> Der Slide-Text wird auch im englischen Modus über das Vorhandensein von `text_de`
> gesteuert. Fehlt `text_de`, bleibt der englische Text aus; fehlt `text_en`, erscheint
> `undefined`. Beide Felder daher immer gemeinsam pflegen.
 
## 6. Ablaufreihenfolge beim Folienwechsel
 
`showNextSlide()` arbeitet die Felder in fester Reihenfolge ab:
 
1. Text setzen
2. Checkboxen, Answer-Boxes, Bild aufbauen
3. Sektoren ein-/ausblenden
4. Geodäten ein-/ausblenden
5. Marken ein-/ausblenden
6. Sektoren zurücksetzen (`sectorsToSetToOrigin`), Ringe setzen (`sectorsSetToRingsOnR`)
7. Texte ein-/ausblenden
8. Geodäten löschen, vervollständigen, Sektoren entlang Geodäten legen
9. Sektoren snappen
10. `startToRemoveAllLines`
11. Zoom/Pan, Linienfarbe, Drag-Points deaktivieren
Daraus folgt u. a.: `startToRemoveAllLines` wirkt **nach** `geodesicsToComplete` und
`geodesicsToAutoSetAlong` – beides auf derselben Folie zu kombinieren, löscht das gerade
Erzeugte wieder.
 
## 7. Stolperfallen
 
- **Kein Scrollen.** Die Box ist 330 × 200 px groß; darüber hinausgehender Inhalt wird
  abgeschnitten. Text kurz halten und lieber auf mehrere Folien verteilen.
- **`type` bei Tracker-Checkboxen.** Sobald eine Checkbox der Folie kein `type: 'tracker'`
  hat, bricht die Prüfung für die **gesamte** Folie ab. Tracker- und Multiple-Choice-Boxen
  nicht auf derselben Folie mischen.
- **Linienbasierte Tracker** benötigen eine ausgewählte Geodäte; ohne Auswahl bricht die
  Prüfung ab.
- **Werkzeugwechsel.** Bei `buildStartGeodesics=1` wird bei jedem Folienwechsel auf das
  Werkzeug `grab` umgeschaltet.
- **Nicht existierende IDs** erzeugen keine Fehler, sondern nur Konsolenmeldungen der Form
  `Sector 7 does not exist`. Bei ausbleibender Wirkung zuerst die Konsole prüfen.
- **Rückwärtsblättern** stellt den Modellzustand nicht wieder her: Sichtbarkeiten und
  Sektorpositionen werden nur durch die Felder der jeweiligen Folie gesetzt. Bei aktivem
  Zurück-Button jede Folie so schreiben, dass sie ihren Zustand vollständig herstellt –
  andernfalls `turnBackwardOff = true` setzen.
## 8. Neue Exercise-Datei anlegen – Kurzanleitung
 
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