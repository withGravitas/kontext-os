# 60_daily

Aktueller Stand, kein Tagebuch. Die neueste Tagesnotiz enthält alles, was offen ist, mit seinem Alter. Die Namen der Abschnitte und Spalten stehen unter "Namen, nach denen die Skills suchen" in `00_system/conventions.md`.

## Die Tagesnotiz `JJJJ-MM-TT.md`

```markdown
# JJJJ-MM-TT

## Offene Punkte

| Offen seit | Punkt | Was ihn schließt | Verantwortlich |
|---|---|---|---|

## Was passiert ist

Was heute tatsächlich passiert ist und was dabei herauskam.

## Heute erledigt

Punkte, die die Tabelle verlassen haben, mit einer Zeile dazu, wie sie abgeschlossen wurden.
```

Drei Regeln:

1. **Das Alter bleibt.** Wird eine neue Tagesnotiz angelegt, wird jede offene Zeile aus der vorigen mit ihrem ursprünglichen Datum unter "Offen seit" übernommen. Das Alter erzeugt den Druck.
2. **Jede Zeile nennt, was sie schließt.** "Angebot an Müller verschickt" schließt. "Bei Müller nachhaken" schließt nicht. Kann niemand sagen, was den Punkt schließt, oder liegt der nächste Schritt bei jemand anderem, kommt er nicht in die Tabelle.
3. **Nur das Wochenreview entfernt Zeilen, die nicht erledigt sind.** Andere Skills dürfen Zeilen hinzufügen und erledigte unter "Heute erledigt" verschieben. Kein Skill löscht eine Zeile, die {{OWNER_NAME}} von Hand geschrieben hat. Eine Zeile steht nie gleichzeitig unter "Heute erledigt" und in der Tabelle.

## Die Wochennotiz `JJJJ-Www.md`

Schreibt das Wochenreview (ISO-Woche). Die zweite Zeile ist die Statuszeile: `Status: vollständig, entschieden JJJJ-MM-TT` oder `Status: Entscheidungen offen, N Zeilen fällig, Stand JJJJ-MM-TT`. Ob eine Woche entschieden ist, zeigt diese Zeile, nicht die bloße Existenz der Datei.

Tagesnotizen, die älter als ein Quartal sind, wandern nach `90_archive/`; die Wochennotizen bleiben hier.

Es schreiben: close-the-day, weekly-review, capture, os-setup.
