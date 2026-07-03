# Quickstart

## Repo lokal einrichten

```bash
git clone https://github.com/SvenWeissenborn/V-SeMo-Public.git
cd V-SeMo-Public
```

V-SeMo muss über einen Webserver ausgeliefert werden (nicht per `file://` öffnen). Für lokale
Tests reicht der einfache Python-Webserver:

```bash
python3 -m http.server 8080
```

Dann im Browser öffnen:

```
http://localhost:8080/sp_map.html?showExerciseBox=1&buildStartMarks=1
```

Es gibt viele weitere `*.html`-Dateien im Repo zum Ausprobieren – jede referenziert ein
eigenes Parameter-File aus `parameter_files/` und optional ein Exercise-File aus `exercises/`.

## Wichtige URL-Parameter

Definiert in `url_variables.js`. Die gebräuchlichsten:

| Parameter | Wirkung |
|---|---|
| `showExerciseBox=1` | Infobox einblenden |
| `buildStartGeodesics=1` | Start-Geodäten (siehe Parameter-File) beim Laden anzeigen |
| `buildStartMarks=1` | Start-Marken (siehe Parameter-File) beim Laden anzeigen |
| `lang=de` / `lang=en` | Sprache des Applets |

Eine vollständige Referenz aller URL-Parameter steht auf der Seite **[[URL-Parameter]]**.

## Weiterführend

- **[[Parameter-Files]]** – eigenes Szenario anlegen
- **[[Infoboxen]]** – eigene geführte Aktivitäten anlegen
