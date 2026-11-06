# Web-UI

Die Web-UI liegt unter `http://<host>:7575/ui/`. Ein Browser, der `/` aufruft, wird dorthin umgeleitet. API-Clients bekommen unter `/` weiter den Text „Hi, i am sarah. Version: …“ (Unterscheidung über den `Accept`-Header).

Die UI ist mit Vue 3, Vite und TypeScript gebaut (`web/`), ohne UI-Bibliothek, und wird per `go:embed` ins Binary eingebettet (etwa 40 KB gzip). Sie folgt dem Hell-/Dunkel-Modus des Systems und funktioniert auch auf dem Handy.

## Bereiche

| Bereich | Inhalt |
| :--- | :--- |
| **Scannen** | Formular aus den Optionen des Geräts (`/config`), Format-Schnellwahl A4/A5/A6/Letter/Maximal, Dateinamen-Vorlage, `NewDoc`. Nach dem Scan Vorschau, Größe, Auslöser und Download |
| **Watcher** | Liste mit Status (aktiv, scannt gerade, neues Dokument), Optionen als Chips. Editor zum Anlegen und Bearbeiten |
| **Geräte** | Gefundene Scanner und alle Optionen als Tabelle (Gruppe, Typ, Werte, Hinweise wie „nur lesbar“, „erweitert“) |

Der Bereich steht im URL-Hash (`#scan`, `#watchers`, `#devices`), Lesezeichen und Neuladen funktionieren also.

## Scan-Formular

- Angezeigt werden aktive, setzbare Optionen mit einem Wert (keine Arrays wie Gamma-Tabellen, keine Sensoren, keine Aktions-Buttons). Erweiterte Optionen lassen sich einblenden.
- **Leeres Feld = Gerätestandard.** Geschickt werden nur gesetzte Optionen. Der Grund: `/config` liefert nur die Beschreibung der Optionen, nicht ihre aktuellen Werte.
- Vorbelegung für einen neuen Scan oder Watcher: `mode=Color`, `resolution=300`, Bereich A4, soweit das Gerät es kann.
- Die Einstellungen merkt sich der Browser je Gerät (`localStorage`).
- Die Format-Schnellwahl setzt `tl-x`, `tl-y`, `br-x`, `br-y` (in mm) und begrenzt auf den Maximalbereich des Geräts.

## Live-Anzeige

Die UI hält eine Verbindung zu `/events` (Server-Sent Events, siehe [[API-Referenz#ereignisse-sse]]). Oben rechts zeigt ein Punkt „live“ bzw. „offline“.

| Ereignis | Anzeige |
| :--- | :--- |
| Taste ohne Watcher gedrückt | Hinweis „… kein Watcher eingerichtet“. Im offenen Watcher-Editor wird die Taste ausgewählt |
| Taste mit Watcher gedrückt | Hinweis „Scan startet …“, Scan-Button zeigt „Scan über Taste … läuft“, Watcher-Eintrag „scannt“ |
| Scan fertig | Vorschau auf der Scan-Seite, auch bei Scans über die Tasten |
| Scan fehlgeschlagen | Fehlermeldung |
| Watcher geändert (z. B. in einem anderen Tab) | Liste lädt neu |

Die Vorschau kommt aus `/preview/last`, weil das Post-Scan-Skript die PNG meist sofort löscht (siehe [[Paperless-Integration]]).

## Abschalten

```ini
Environment="SARAH_UI_ENABLED=false"
```

Dann gibt es weder `/ui/` noch `/i18n`, und `/` liefert immer den Text. Die REST-API und `/events` bleiben unverändert.

## Sprachen

Englisch ist Standard, Deutsch ist eingebaut, weitere Sprachen lassen sich ohne Neubau ergänzen: [[Sprachen]].

## Aufbau der Quellen

| Datei | Inhalt |
| :--- | :--- |
| `web/src/App.vue` | Kopfzeile, Bereiche, Geräte und Optionen laden, Hinweise |
| `web/src/components/ScanView.vue` | Scan-Formular, Ergebnis |
| `web/src/components/WatchersView.vue` | Watcher-Liste und Editor |
| `web/src/components/DevicesView.vue` | Geräte, Optionstabelle |
| `web/src/components/OptionsForm.vue`, `OptionField.vue` | Formular aus SANE-Optionen |
| `web/src/api.ts` | REST-Aufrufe, Options-Cache |
| `web/src/events.ts` | SSE-Client, Live-Zustand |
| `web/src/i18n.ts` | Sprachen laden, `t()` |
| `web/src/options.ts` | Filter, Einheiten, Papierformate, Vorbelegung |
