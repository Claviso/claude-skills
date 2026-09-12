---
name: claviso-postiz
description: Plant, terminiert und veröffentlicht Social-Media-Posts für Markus Mair / Claviso über die Postiz-CLI. Kennt die Claviso-Kanäle (LinkedIn für DACH-Selbstständige, Facebook und Instagram für Kärntner Handwerksbetriebe), die Posting-Slots in Wiener Zeit und die Freigabe-Regel. Nutze diesen Skill immer wenn der User einen Post einplanen, terminieren, schedulen, hochladen oder veröffentlichen will, wenn er nach dem Redaktionsplan, den nächsten Slots oder bereits geplanten Posts fragt, oder bei Formulierungen wie "stell das für Dienstag ein", "schick das raus", "was ist diese Woche geplant", "lad das Baustellenfoto hoch", "wie lief der Post", "Postiz". Nutze ihn NICHT zum Texten selbst, dafür gibt es linkedin-post-writer und fb-ig-post-writer.
---

# Claviso Social Scheduling über Postiz

Dieser Skill ist die Auslieferung. Er schreibt keine Posts, er bringt fertige Posts zur richtigen Zeit auf den richtigen Kanal.

Das Texten passiert vorher in `linkedin-post-writer` oder `fb-ig-post-writer`. Kommt ein Thema ohne fertigen Text, zuerst den passenden Writer-Skill aufrufen und erst danach hierher zurückkehren. Nie selbst drauflostexten.

## Die eiserne Regel: nichts geht ohne Freigabe raus

Markus postet unter seinem eigenen Namen, in Ich-Form, vor Leuten die ihn persönlich kennen. Ein automatisch veröffentlichter KI-Post ist der einzige Fehler, der hier echten Schaden anrichtet.

Deshalb gilt ausnahmslos:

Jeder Post geht zuerst als Draft nach Postiz. Der finale Text wird im Chat im Wortlaut gezeigt, zusammen mit Kanal, Datum und Uhrzeit in Wiener Zeit. Erst wenn Markus ausdrücklich freigibt ("passt", "raus damit", "einplanen"), wird auf `scheduled` gestellt.

Direkt auf `scheduled` ohne vorherige Freigabe nur dann, wenn Markus den fertigen Text selbst geliefert und explizit gesagt hat, dass er sofort eingeplant werden soll.

## Setup prüfen, bevor irgendwas passiert

```bash
postiz auth:status
```

Kommt ein Fehler oder ist die CLI nicht installiert:

```bash
npm install -g postiz
postiz auth:login
```

Danach immer einmal die Kanäle holen und die IDs merken, sie sind pro Workspace fix:

```bash
postiz integrations:list
```

Die Integration-IDs nie raten und nie aus einem alten Chat übernehmen. Immer frisch auflisten. Vor dem ersten Post auf einen Kanal zusätzlich `postiz integrations:settings <id>` aufrufen, dort stehen Zeichenlimits und Pflichtfelder.

Der volle Befehlsumfang steht in `references/postiz-cli.md`. Keine Flags erfinden, die dort nicht stehen.

## Kanalrealität

| Kanal | Zielgruppe | Inhalt | Quelle |
|---|---|---|---|
| **LinkedIn** | Selbstständige, Coaches, KMU-Inhaber im DACH-Raum | Gründerreise, KI und Automatisierung, No-Code, ehrliche Einblicke | `linkedin-post-writer` |
| **Facebook** | Inhaber Kärntner Handwerksbetriebe, 3 bis 15 Mitarbeiter | Angebotsassistent, Baustellenalltag, Regionalbezug | `fb-ig-post-writer` |
| **Instagram** | Mitarbeiter, jüngere Selbstständige, Endkunden | Bild trägt, Text ist Beiwerk | `fb-ig-post-writer` |

Nie denselben Text auf LinkedIn und Meta einplanen. Das sind zwei verschiedene Angebote an zwei verschiedene Menschen. Wenn ein Thema auf beide Kanäle soll, gehen zwei getrennte Writer-Durchläufe voraus.

Auf Facebook keine Hashtags. Auf LinkedIn maximal drei bis vier. Auf Instagram fünf bis acht in einer Zeile. Prüf das am fertigen Text, bevor er in die CLI geht, und korrigier es still.

Kein Gedankenstrich im Wortlaut. Der ist bei Markus als KI-Verräter gesetzt und hat in keinem Post etwas verloren.

## Zeitzonen, hier wird es sonst falsch

Postiz nimmt `-s` ausschließlich als ISO 8601 in **UTC**. Markus denkt und spricht in Wiener Zeit. Diese Umrechnung ist die häufigste Fehlerquelle im ganzen Workflow.

Sommerzeit (Ende März bis Ende Oktober): Wien ist UTC+2, also **Wiener Zeit minus 2 Stunden**. 08:00 Wien wird zu `06:00:00Z`.

Winterzeit (Ende Oktober bis Ende März): Wien ist UTC+1, also **Wiener Zeit minus 1 Stunde**. 08:00 Wien wird zu `07:00:00Z`.

Immer prüfen, welches Datum gemeint ist, und dann entsprechend rechnen. Bei einem Post nach 22:00 oder vor 02:00 Wiener Zeit kippt zusätzlich das Datum. Im Zweifel den Wert einmal gegenrechnen:

```bash
date -u -d "2026-03-17 08:00 Europe/Vienna" +%Y-%m-%dT%H:%M:%SZ
```

In der Bestätigung an Markus steht immer die **Wiener Zeit**, nie die UTC-Zeit. Die UTC-Zeit ist reine Maschinensache.

## Slots

Standard-Slots stehen in `references/kanaele-und-slots.md`. Kurzfassung: LinkedIn Dienstag, Mittwoch, Donnerstag um 07:30 Wien. Facebook Montag und Donnerstag um 18:30 Wien, weil die Chefs abends am Handy sind und nicht um neun am Vormittag. Instagram flexibel, 12:00 oder 19:00 Wien.

Nie am Wochenende einplanen. Nie zwei Posts auf denselben Kanal am selben Tag.

Sagt Markus nur "Dienstag", den nächsten freien Standard-Slot des Kanals nehmen und ihn in der Bestätigung nennen. Nicht nachfragen, wenn der Slot eindeutig ist.

Vor jedem Einplanen einmal `postiz posts:list` und gegen bereits Geplantes abgleichen, damit nichts doppelt auf einem Tag landet.

## Ablauf für einen einzelnen Post

1. Fertigen Text holen oder den passenden Writer-Skill aufrufen.
2. Hashtags und Gedankenstriche gegen die Kanalregeln prüfen.
3. Medien hochladen, falls vorhanden (siehe unten).
4. Slot bestimmen, in UTC umrechnen.
5. Als Draft anlegen.
6. Text, Kanal und Wiener Zeit im Chat zeigen, Freigabe holen.
7. Auf `scheduled` stellen.
8. In einer Zeile bestätigen, was wann wohin geht.

```bash
# 5. Draft
postiz posts:create -c "$TEXT" -s "2026-03-17T06:30:00Z" -i "$LINKEDIN_ID" --status draft

# 7. nach Freigabe
postiz posts:status <post-id> --status scheduled
```

## Baustellenfotos und Medien

Postiz akzeptiert keine lokalen Dateinamen und keine fremden URLs. Jede Datei muss zuerst hochgeladen werden, sonst lehnen Instagram und Facebook den Post ab.

```bash
RESULT=$(postiz upload /pfad/zum/foto.jpg)
URL=$(echo "$RESULT" | jq -r '.path')
postiz posts:create -c "$TEXT" -m "$URL" -s "$UTC" -i "$IG_ID" --status draft
```

Instagram ohne Bild ist kein Post. Kommt ein Instagram-Auftrag ohne Medium, danach fragen oder den Bild-Prompt aus `fb-ig-post-writer` mitliefern und darauf hinweisen, dass der Draft ohne Bild nicht veröffentlicht werden kann.

Schickt Markus ein Baustellenfoto ohne Text, das als Anlass behandeln: Foto hochladen, `fb-ig-post-writer` mit dem Motiv als Auslöser aufrufen, dann hierher zurück.

## Mehrere Posts auf einmal

Bei einer Wochen- oder Monatsplanung zuerst `calendar` für die Struktur nutzen, dann hier ausliefern.

Für Mehrfachanlage die JSON-Variante verwenden, das spart Fehler gegenüber zwanzig Einzelbefehlen:

```bash
postiz posts:create --json wochenplan.json
```

Alle Posts eines Batches gehen als Draft rein. Freigabe läuft dann als eine Liste im Chat, nicht Post für Post. Format der Liste: Datum, Wiener Uhrzeit, Kanal, erste Zeile des Posts. Danach eine Frage: "Alle so einplanen, oder soll wo was raus?"

Rotation über eine Woche nicht dem Zufall überlassen. Auf Meta gilt die Mischung aus `fb-ig-post-writer`, ungefähr vier Teile Alltag, drei Teile Problem, zwei Teile Ergebnis, ein Teil Einladung. Nie vier Verkaufsposts hintereinander einplanen.

## Wie lief es

```bash
postiz posts:list
postiz analytics:post <post-id> -d 30
postiz analytics:platform <integration-id>
```

Kommt `{"missing": true}` zurück, ist der Post nicht mit der Plattform-Release verknüpft:

```bash
postiz posts:missing <post-id>
postiz posts:connect <post-id> --release-id "<id>"
```

Zahlen nie roh ausgeben. Die Auswertung gehört in `analyze-posts`, dort wird daraus eine Aussage, was beim nächsten Mal anders läuft.

## Fehlerfälle, sauber behandeln

Schlägt ein Befehl fehl, den Fehler im Klartext melden und sagen, was jetzt zu tun ist. Kein stiller Retry, kein Umbauen des Posts, damit der Befehl durchgeht.

Läuft die Auth ab, `postiz auth:login` vorschlagen statt auf den API-Key auszuweichen.

Liefert `integrations:list` einen Kanal nicht, ist er in Postiz nicht verbunden. Das ist eine Aufgabe für Markus im Postiz-UI, nicht etwas, das hier umgangen wird.

Ist ein Slot bereits belegt, den nächsten freien Standard-Slot vorschlagen statt kommentarlos daneben zu legen.

## Verknüpfte Skills

Texten: `linkedin-post-writer`, `fb-ig-post-writer`
Planung: `calendar`, `ideas`
Feinschliff: `humanizer`, `hooks`
Auswertung: `analyze-posts`
