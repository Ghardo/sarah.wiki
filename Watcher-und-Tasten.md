# Watcher und Tasten

Ein **Watcher** verbindet eine Taste am Scanner mit einem Scan-Auftrag. Er besteht aus Gerät, Taste (`WatchSensor`), Optionen, Dateinamen-Vorlage und `NewDoc` und wird in `watchers.json` gespeichert (siehe [[Konfiguration#watchersjson]]).

## Wie Tasten erkannt werden

SANE meldet die Tasten eines Scanners als Optionen in der Gruppe **`Sensors`**. Bei einem typischen Flachbettscanner sind das z. B. `scan`, `file`, `email`, `copy` und `extra` (Typ `bool`, nur lesbar). sarah fragt diese Optionen in einer einzigen Goroutine (`globalWatcherLoop`) alle 50 ms ab.

```mermaid
%% diagram: watcher-loop
flowchart TD
    tick(["Ticker alle 50 ms"]) --> geraete["Zu prüfende Geräte:<br>Geräte mit Watcher + Geräte vom Start"]
    geraete --> cool{"Gerät im Cooldown?"}
    cool -->|ja| tick
    cool -->|nein| offen{"Watcher-Verbindung<br>offen?"}
    offen -->|nein| oeffnen["openDevice()<br>Sensor-Optionen cachen"]
    oeffnen -->|"Fehler (z. B. device busy)"| tick
    oeffnen --> lesen
    offen -->|ja| lesen["GetOption() je Sensor"]
    lesen --> gedrueckt{"Taste gedrückt?"}
    gedrueckt -->|nein| tick
    gedrueckt -->|ja| event["Ereignis button-pressed"]
    event --> vorhanden{"Watcher für<br>Gerät:Taste?"}
    vorhanden -->|nein| log["Log: No watcher configured<br>1 s Cooldown für diese Taste"]
    log --> tick
    vorhanden -->|ja| scan["Verbindung schließen<br>2 s Cooldown für das Gerät<br>executeWatchedScan()"]
    scan --> tick
```
[Diagramm in groß](diagrams/watcher-loop.svg)

Einzelheiten:

| Verhalten | Wert / Regel |
| :--- | :--- |
| Abfrage-Intervall | 50 ms (`time.NewTicker`) |
| Welche Optionen | Gruppe `Sensors`, `IsDetectable`, Typ `bool` oder `int` (bei `int` gilt ≠ 0 als gedrückt) |
| Geräte | Geräte mit Watcher plus alle Geräte, die beim Start gefunden wurden (Tasten werden auch ohne Watcher erkannt und gemeldet) |
| Taste ohne Watcher | Ereignis `button-pressed` mit `watcher: false`, Meldung im Log, 1 s Pause für diese Taste |
| Taste mit Watcher | Verbindung schließen, Gerät 2 s pausieren, Scan in eigener Goroutine |
| Lesefehler | `invalid argument` wird ignoriert. Mehr als 5 andere Fehler in Folge → Verbindung schließen, im nächsten Takt neu öffnen |

Die Web-UI nutzt das Ereignis `button-pressed`: Ist der Watcher-Editor offen, übernimmt ein Druck auf eine freie Taste diese direkt ins Feld „Taste“ (siehe [[Web-UI]]).

> **Hinweis:** Der Watcher hält die Verbindung zum Scanner dauerhaft offen. Ein Scan über `POST /scan` schließt sie vorher (`doScan`), `/config` nutzt sie mit, statt mit „device busy“ zu scheitern. Details: [[Architektur#sperren]].

## Dateinamen

Die Vorlage steht im Feld `Filename` (`generateFilename()`):

| Platzhalter | Ersetzt durch |
| :--- | :--- |
| `{index}` | laufende Nummer des Scans im aktuellen Dokument |
| `{doc}` | Nummer des Dokuments |
| `{date}` | Datum `JJJJMMTT`, z. B. `20261106` |
| `{time}` | Uhrzeit `HHMMSS`, z. B. `171050` |

Regeln:

- Leere Vorlage → `scan_{index}_{date}_{time}`.
- Nur der Dateiname zählt (`filepath.Base`), Pfadangaben werden entfernt.
- `.png` am Ende wird entfernt und immer neu angehängt.

### Zähler und `NewDoc`

`{doc}` und `{index}` sind **globale Zähler** im Speicher. Alle Watcher und alle Scans über die API teilen sie.

| Ereignis | `{doc}` | `{index}` |
| :--- | :--- | :--- |
| Start von sarah | 0 (beim ersten Scan 1) | 0 |
| Scan mit `NewDoc: true` | +1 | zurück auf 0, dann +1 → 1 |
| Scan ohne `NewDoc` | bleibt | +1 |

Damit lassen sich mehrseitige Dokumente zusammenhalten, z. B.:

| Taste | Watcher | Ergebnis |
| :--- | :--- | :--- |
| `file` | `scan_{doc}_{index}_{date}_{time}`, `NewDoc: true` | `scan_4_1_….png`: erste Seite eines neuen Dokuments |
| `extra` | `scan_{doc}_{index}_{date}_{time}`, ohne `NewDoc` | `scan_4_2_….png`, `scan_4_3_….png`: weitere Seiten |

> **Hinweis:** Die Zähler werden nicht gespeichert. Nach einem Neustart beginnt `{doc}` wieder bei 1, Dateinamen können sich also wiederholen. Mit `{date}` und `{time}` in der Vorlage bleibt der Name trotzdem eindeutig.

## Watcher verwalten

| Weg | Anlegen / Ändern | Löschen |
| :--- | :--- | :--- |
| Web-UI | **Watcher** → **Neuer Watcher** bzw. **Bearbeiten** | **Löschen**, **Alle löschen** |
| REST | `POST /watch` (gleicher Schlüssel überschreibt) | `DELETE /watch`, `DELETE /watch/all` |

Siehe [[API-Referenz#watcher]].
