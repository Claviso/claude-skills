# Postiz CLI Referenz

Stand der Recherche: September 2026. Quelle: https://github.com/gitroomhq/postiz-agent und https://docs.postiz.com

Keine Flags verwenden, die hier nicht stehen. Im Zweifel `postiz <befehl> --help` aufrufen und danach handeln.

## Installation

```bash
npm install -g postiz
postiz --help
```

## Authentifizierung

```bash
postiz auth:status          # prüft, ob eine gültige Session besteht
postiz auth:login           # OAuth2 Device Flow, Code im Terminal, Browser bestätigt
```

Credentials landen in `~/.postiz/credentials.json`.

Alternative über Umgebungsvariablen:

```bash
export POSTIZ_API_KEY=...
export POSTIZ_API_URL=...   # nur bei selbst gehosteter Instanz nötig
```

Für Claviso ist `auth:login` der Normalfall. Der API-Key ist der Notnagel.

## Kanäle

```bash
postiz integrations:list                              # alle verbundenen Accounts mit IDs
postiz integrations:settings <integration-id>         # Zeichenlimits, Pflichtfelder, Schema
postiz integrations:trigger <id> <methode> -d '<json>' # dynamische Daten, z.B. Reddit-Flairs
```

`integrations:settings` vor dem ersten Post auf einen neuen Kanal immer aufrufen. Die Schemas unterscheiden sich pro Plattform und ändern sich.

## Posts anlegen

```bash
postiz posts:create -c "Inhalt" -s "2026-03-17T05:30:00Z" -i "<integration-id>"
```

| Flag | Bedeutung |
|---|---|
| `-c` | Inhalt des Posts |
| `-s` | Veröffentlichungszeitpunkt, ISO 8601 in UTC |
| `-i` | Integration-ID des Zielkanals |
| `-m` | Medien-URL, muss vorher über `postiz upload` erzeugt worden sein |
| `--status` | `draft` oder `scheduled` |
| `--json` | Pfad zu einer JSON-Datei für komplexe oder mehrere Posts auf einmal |

Für Claviso gilt: erster Aufruf immer mit `--status draft`.

## Posts verwalten

```bash
postiz posts:list                                     # geplante Posts und Drafts
postiz posts:status <post-id> --status scheduled      # Draft freigeben
postiz posts:status <post-id> --status draft          # Veröffentlichung stoppen
postiz posts:delete <post-id>
postiz posts:settings <post-id> --settings '{"key":"value"}'
```

## Medien

```bash
RESULT=$(postiz upload /pfad/zur/datei.jpg)
URL=$(echo "$RESULT" | jq -r '.path')
```

Unterstützt PNG, JPG, GIF. Lokale Dateinamen und fremde URLs werden von Instagram, Facebook, TikTok und YouTube abgelehnt. Der Upload ist keine Option, sondern Pflicht.

## Analytics

```bash
postiz analytics:platform <integration-id>
postiz analytics:post <post-id> -d 30                 # -d ist der Zeitraum in Tagen
```

Wenn die Antwort `{"missing": true}` enthält, fehlt die Verknüpfung zur Plattform-Release:

```bash
postiz posts:missing <post-id>
postiz posts:connect <post-id> --release-id "<id>"
```

## Ausgabeformat

Alle Befehle geben JSON aus. Mit `jq` weiterverarbeiten, nie mit `grep` auf die Rohausgabe.

## Plattform-Eigenheiten

TikTok braucht `"content_posting_method": "DIRECT_POST"`. Der Wert `"UPLOAD"` legt den Inhalt nur in den Entwürfen der App ab und veröffentlicht nicht. Für Claviso aktuell nicht relevant, aber wenn TikTok dazukommt, ist das die erste Stolperstelle.

Reddit verlangt einen Flair, abrufbar über `integrations:trigger <id> getFlairs -d '{"subreddit":"..."}'`.

YouTube verlangt Titel und Playlist-Zuordnung, ebenfalls über `integrations:trigger` abrufbar.
