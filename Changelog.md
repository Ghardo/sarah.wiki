# Changelog

Rekonstruiert aus der Entwicklungshistorie. Die Änderungen ab 2026 sind in einem separaten Repository entstanden und hier gesammelt übernommen worden.

| Datum | Änderung |
| :--- | :--- |
| 2026-11-06 | Beeper entfernt (Rückmeldung kommt jetzt über die Web-UI) |
| 2026-11-06 | Web-UI (Vue 3) unter `/ui/`, Server-Sent Events `/events`, Vorschau `/preview/last`, Sprachen zur Laufzeit (`/i18n`, `SARAH_LOCALES_DIR`), mise-Tasks, `build-pi.sh` |
| 2026-11-06 | Sperren zwischen Watcher und Scans korrigiert: feste Lock-Reihenfolge, keine geschlossenen Verbindungen mehr, `/config` ohne „device busy“ |
| 2026-11-06 | Go 1.27, `github.com/Ghardo/sane` statt `tjgq/sane`, gin 1.12 und cors 1.7 (Sicherheitslücken GO-2021-0052, GO-2023-1737, GO-2024-2955), `go fix` |
| 2026-11-06 | Beeper über GPIO 18, Geräte nur einmal beim Start ermitteln, Sensor-Optionen zwischenspeichern |
| 2026-03-06 | Fehlerbehebungen |
| 2026-03-06 | Sensoren (Gruppe `Sensors`) statt Namens-Heuristik für Tasten |
| 2026-03-06 | Builder-Image (Docker/Podman) für den Pi 4 |
| 2026-03-06 | Dokumentzähler `{doc}` und `NewDoc` |
| 2026-03-06 | Anpassungen für paperless, neue Struktur (`src/`, `systemd/`) |
| 2020-08-28 | Go-Module |
| 2020-04 | Ursprüngliche REST-API für SANE (Scan, Geräteliste, Konfiguration, JSON-Antworten) |

```mermaid
%% diagram: changelog-verlauf
flowchart TD
    z["2020: REST-API für SANE"] --> a
    a["2026-03: Watcher,<br>paperless-Anbindung, Pi-Builder"] --> b["2026-11: Go 1.27,<br>sane-Fork, neue Abhängigkeiten"]
    b --> c["Sperren korrigiert"]
    c --> d["Web-UI, SSE, Sprachen"]
    d --> e["Beeper entfernt"]
```
[Diagramm in groß](diagrams/changelog-verlauf.svg)
