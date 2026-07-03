# V-SeMo Wiki

[V-SeMo](https://v-semo.com/) ist ein Canvas-Tool (basierend auf fabric.js) zum Lehren geometrischer Eigenschaften der
Allgemeinen Relativitätstheorie mithilfe virtueller Sektormodelle.

Dieses Wiki dokumentiert die interne Struktur des Repos für alle, die neue Applets gestalten wollen.

## Seiten

- **[[Quickstart]]** – Repo lokal zum Laufen bringen
- **[[Parameter-Files]]** – Wie `.py`-Skripte und `.js`-Parameter-Files zusammenhängen, wie man die Daten für ein neues Applet anlegt
- **[[Geometrie-Module]]** – Referenz aller Geometrie-Module (Kugel, Schwarzschild, Torus, …) und wie man ein eigenes schreibt
- **[[Info-Boxen]]** – Aufbau der Übungs-Dateien, alle Felder und Bedingungstypen für geführte Aktivitäten
- **[[URL-Parameter]]** – Referenz aller URL-Parameter (`?showExerciseBox=1&...`)

## Kurzüberblick über den Aufbau

Jedes Applet (z. B. „Kugel", „Torus", „Neutronenstern") besteht aus drei Teilen, die in der
jeweiligen `<name>.html` zusammengeführt werden:

1. **Parameter-File** (`parameter_files/<name>.py` → `<name>.js`) – definiert Geometrie und
   Startzustand des Sektormodells.
2. **Exercise-File** (`exercises/<name>_exercise.js`) – definiert die Inhalte der
   Infobox (optional, nur wenn `showExerciseBox=1`) für geführte Aktivitäten.
3. **HTML-Seite** (`<name>.html`) – bindet beides zusammen mit den Kernskripten
   (`v-semo.js`, `v-semo_interface.js`, `v-semo_exercise_box.js`) ein.
