# Languages

The texts of the web UI live in JSON files, one per language. The file name is the language code (`de.json`, `fr.json`, `pt-BR.json`); `_name` in the file is the name shown in the language selector.

## New language without rebuilding

1. Copy `src/locales/en.json` as a template, e.g. to `/home/pi/sarah/locales/fr.json`.
2. Translate `_name` and the texts. Missing keys are shown in English.
3. Reload the page in the browser. Restarting sarah is not necessary.

```json
{
  "_name": "Français",
  "app": { "tabs": { "scan": "Numériser", "watchers": "Surveillance", "devices": "Appareils" } }
}
```

A file named like a built-in language (e.g. `de.json`) replaces it completely. This way texts can be adjusted without rebuilding.

> **Note:** The titles and descriptions of the scanner options ("Scan mode", "Geometry" …) come from the SANE driver and are not translated.

## Where languages come from

| Source | Location | When read |
| :--- | :--- | :--- |
| Built in | `src/locales/*.json`, embedded in the binary via `go:embed` | at build time |
| Additional | `SARAH_LOCALES_DIR` (default `./locales`, for the service `/home/pi/sarah/locales`) | on every request to `/i18n` |
| Fallback | `en.json` is also bundled into the frontend | always |

```mermaid
%% diagram: language-loading
flowchart TD
    start(["Web UI starts"]) --> list["GET /i18n<br>list of all languages"]
    list --> choice{"Saved language<br>or browser language<br>available?"}
    choice -->|yes| load["GET /i18n/code"]
    choice -->|no| en["English"]
    load --> server{"File in<br>SARAH_LOCALES_DIR?"}
    server -->|yes| dir["File from the directory"]
    server -->|no| emb["Built-in file"]
    dir --> show(["Show texts,<br>missing keys in English"])
    emb --> show
    en --> show
```
[Large diagram](diagrams/language-loading.svg)

Language selection on the first visit: the saved choice (`localStorage`), otherwise the browser languages (`navigator.languages`, also `de-AT` → `de`), otherwise English. Switch with the selector in the top right.

## Rules for language files

- Language code in the file name: `^[A-Za-z]{2,3}(-[A-Za-z0-9]{2,8})*$`, extension `.json`.
- Invalid JSON is skipped; sarah logs `Web UI: ignoring invalid language file …`.
- Placeholders such as `{button}`, `{error}`, `{count}` are filled in by the UI. Placeholders without a value (e.g. `{doc}` in help texts) stay as they are.

Endpoints: [[API-Reference#languages]].
