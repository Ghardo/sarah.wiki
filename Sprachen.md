# Sprachen

Die Texte der Web-UI liegen in JSON-Dateien, eine pro Sprache. Der Dateiname ist der Sprachcode (`de.json`, `fr.json`, `pt-BR.json`), `_name` in der Datei der Name in der Sprachauswahl.

## Neue Sprache ohne Neubau

1. `src/locales/en.json` als Vorlage kopieren, z. B. nach `/home/pi/sarah/locales/fr.json`.
2. `_name` und die Texte übersetzen. Fehlende Schlüssel zeigt die UI auf Englisch.
3. Seite im Browser neu laden. Ein Neustart von sarah ist nicht nötig.

```json
{
  "_name": "Français",
  "app": { "tabs": { "scan": "Numériser", "watchers": "Surveillance", "devices": "Appareils" } }
}
```

Eine Datei mit dem Namen einer eingebauten Sprache (z. B. `de.json`) ersetzt diese vollständig. So lassen sich Texte anpassen, ohne neu zu bauen.

> **Hinweis:** Die Titel und Beschreibungen der Scanner-Optionen („Scan mode“, „Geometry“ …) kommen vom SANE-Treiber und werden nicht übersetzt.

## Woher die Sprachen kommen

| Quelle | Ort | Wann gelesen |
| :--- | :--- | :--- |
| Eingebaut | `src/locales/*.json`, per `go:embed` im Binary | beim Bauen |
| Zusätzlich | `SARAH_LOCALES_DIR` (Standard `./locales`, beim Dienst `/home/pi/sarah/locales`) | bei jedem Aufruf von `/i18n` |
| Fallback | `en.json` ist zusätzlich fest im Frontend gebündelt | immer |

```mermaid
%% diagram: sprachen-laden
flowchart TD
    start(["Web-UI startet"]) --> liste["GET /i18n<br>Liste aller Sprachen"]
    liste --> wahl{"Gespeicherte Sprache<br>oder Browsersprache<br>vorhanden?"}
    wahl -->|ja| laden["GET /i18n/code"]
    wahl -->|nein| en["Englisch"]
    laden --> server{"Datei in<br>SARAH_LOCALES_DIR?"}
    server -->|ja| dir["Datei aus dem Verzeichnis"]
    server -->|nein| emb["Eingebaute Datei"]
    dir --> anzeigen(["Texte anzeigen,<br>fehlende Schlüssel auf Englisch"])
    emb --> anzeigen
    en --> anzeigen
```
[Diagramm in groß](diagrams/sprachen-laden.svg)

Auswahl der Sprache beim ersten Aufruf: gespeicherte Wahl (`localStorage`), sonst die Sprachen des Browsers (`navigator.languages`, auch `de-AT` → `de`), sonst Englisch. Umschalten über die Auswahl oben rechts.

## Regeln für Sprachdateien

- Sprachcode im Dateinamen: `^[A-Za-z]{2,3}(-[A-Za-z0-9]{2,8})*$`, Endung `.json`.
- Ungültiges JSON wird übersprungen, sarah loggt `Web UI: ignoring invalid language file …`.
- Platzhalter wie `{button}`, `{error}`, `{count}` setzt die UI ein. Platzhalter ohne Wert (z. B. `{doc}` in Hilfetexten) bleiben stehen.

Endpunkte: [[API-Referenz#sprachen]].
