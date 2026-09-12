# Claviso Kanäle, Slots und Zeitumrechnung

## Kanalprofile

### LinkedIn
Publikum: Selbstständige, Coaches, KMU-Inhaber im DACH-Raum. Stand Aufbauphase, rund 700 Follower, Ziel ist Sichtbarkeit und erste Leads.
Textlänge: 150 bis 300 Wörter.
Hashtags: maximal drei bis vier, oder gar keine.
Perspektive: Ich-Form, Markus als Person.
Verboten: Corporate-Sprech, Motivationsfloskeln, "In der heutigen schnelllebigen Welt".

### Facebook
Publikum: Inhaber Kärntner Handwerksbetriebe, 3 bis 15 Mitarbeiter, der Chef schreibt die Angebote selbst. Dazu Poliere, Partnerbetriebe, lokale Selbstständige.
Textlänge: 80 bis 160 Wörter.
Hashtags: keine. Wirken dort nach Werbung.
Regionalbezug: Villach, Klagenfurt, Spittal, Wolfsberg. Nur wo er ehrlich passt.
Sonderfall Regionalgruppen: Verkaufsteil streichen, nur Beobachtung plus Frage.

### Instagram
Publikum: Mitarbeiter, jüngere Selbstständige, Endkunden.
Textlänge: 40 bis 110 Wörter. Die ersten 125 Zeichen sind alles, was vor dem "mehr" steht.
Hashtags: fünf bis acht in einer Zeile.
Bild ist Pflicht. Ohne Medium kein Post.

## Standard-Slots (Wiener Zeit)

| Kanal | Tage | Uhrzeit | Begründung |
|---|---|---|---|
| LinkedIn | Di, Mi, Do | 07:30 | Vor dem ersten Meeting, Pendlerzeit |
| Facebook | Mo, Do | 18:30 | Chefs sind abends am Handy, nicht am Vormittag |
| Instagram | Di, Fr | 12:00 oder 19:00 | Mittagspause oder Feierabend |

Maximal fünf Posts pro Woche über alle Kanäle. Nie am Wochenende. Nie zwei Posts auf denselben Kanal am selben Tag.

Ist der Standard-Slot belegt, gilt diese Reihenfolge für den Ausweichslot: gleicher Kanal, nächster Standardtag. Erst danach eine andere Uhrzeit am selben Tag.

## Zeitumrechnung Wien nach UTC

Postiz erwartet bei `-s` ausschließlich ISO 8601 in UTC mit `Z` am Ende.

| Zeitraum | Wien ist | Rechnung | Beispiel 07:30 Wien |
|---|---|---|---|
| Ende März bis Ende Oktober (CEST) | UTC+2 | Wiener Zeit minus 2 h | `05:30:00Z` |
| Ende Oktober bis Ende März (CET) | UTC+1 | Wiener Zeit minus 1 h | `06:30:00Z` |

Die Umstellung liegt jeweils am letzten Sonntag im März und am letzten Sonntag im Oktober. Ein Redaktionsplan, der über eine dieser Grenzen läuft, braucht zwei verschiedene Offsets. Das ist kein Sonderfall, das passiert bei jeder Monatsplanung im März und Oktober.

Gegenrechnen statt schätzen:

```bash
date -u -d "2026-03-17 07:30 Europe/Vienna" +%Y-%m-%dT%H:%M:%SZ
```

Umgekehrt, um einen bestehenden Post zu prüfen:

```bash
TZ=Europe/Vienna date -d "2026-03-17T05:30:00Z" "+%d.%m.%Y %H:%M"
```

Gegenüber Markus wird immer Wiener Zeit kommuniziert. UTC taucht nur in der CLI auf.

## Fertige Slot-Tabelle als UTC (Sommerzeit)

| Slot | Wien | UTC |
|---|---|---|
| LinkedIn früh | 07:30 | 05:30:00Z |
| Instagram Mittag | 12:00 | 10:00:00Z |
| Facebook Abend | 18:30 | 16:30:00Z |
| Instagram Abend | 19:00 | 17:00:00Z |

## Fertige Slot-Tabelle als UTC (Winterzeit)

| Slot | Wien | UTC |
|---|---|---|
| LinkedIn früh | 07:30 | 06:30:00Z |
| Instagram Mittag | 12:00 | 11:00:00Z |
| Facebook Abend | 18:30 | 17:30:00Z |
| Instagram Abend | 19:00 | 18:00:00Z |
