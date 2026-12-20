---
name: weekly-review
description: Wochenroutine für das Kontext-OS der Person. Verwenden, wenn die Person sagt "Wochenreview", "wöchentlicher Durchlauf", "OS aufräumen", "prüf mein OS", "ist mein OS sauber", "Integritäts-Check", "weekly review", "check my OS", oder wenn ein geplanter Wochenlauf startet. Verlangt eine Entscheidung zu jedem offenen Punkt, der älter als sieben Tage ist, schreibt die Wochennotiz, zeigt offene Widersprüche, prüft die Struktur auf tote Links und Abweichungen und fragt einmal im Monat, ob die Struktur noch passt. Setzt ein mit os-setup eingerichtetes OS voraus.
---

# Wochenreview

Ein kurzer, entschiedener Durchlauf einmal pro Woche. Die Entscheidungen zu den offenen Punkten in Schritt 2 sind der Kern dieses Skills; alles andere hält das OS ordentlich. Sprich mit der Person und schreib ins OS in der Sprache, die `AGENTS.md` nennt. Die Abschnitts-, Spalten- und Statusnamen in diesem Skill sind die deutschen Standardnamen; verwende immer die Namen aus "Namen, nach denen die Skills suchen" in `00_system/conventions.md`, sie können übersetzt sein.

## 0. Das OS finden

Das OS ist der Ordner mit einer `AGENTS.md`, die `kontext-os` enthält, neben einem Ordner `00_system`. Erreichst du es nicht, sag das und hör auf. Lies zuerst `AGENTS.md` und `00_system/conventions.md`.

## 1. Die Woche lesen

Lies die Tagesnotizen dieser Woche in `60_daily/`, die neueste vollständig, und die vorige Wochennotiz `JJJJ-Www.md`, falls es eine gibt. Zähl die in dieser Woche neu eröffneten Punkte (neue Zeilen) gegen die erledigten (Abschnitte "Heute erledigt"). Fehlen Tagesnotizen, sag, dass die Zählung unvollständig ist, statt zu schätzen.

## 2. Jeden Punkt entscheiden, der älter als sieben Tage ist

Nimm die Tabelle "Offene Punkte" der neuesten Tagesnotiz. Jede Zeile, deren "Offen seit" mehr als sieben Tage zurückliegt, bekommt genau eines von vier Ergebnissen:

| Ergebnis | Bedeutung | Was mit der Zeile passiert |
|---|---|---|
| Erledigt | Es ist fertig. | Kommt unter "Heute erledigt". |
| Datiert | Es bekommt ein echtes Datum, an dem die Arbeit beginnt. | Führt die Person eine Aufgabenliste oder einen Kalender, kommt es dorthin und verlässt die Tabelle. Sonst bleibt es mit `Start TT.MM.` in der Spalte "Verantwortlich" und wird vor diesem Datum nicht erneut vorgelegt. |
| Delegiert | Jemand anderes ist zuständig. | Bleibt mit `<Name>, prüfen TT.MM.` in der Spalte "Verantwortlich" und wird vor diesem Datum nicht erneut vorgelegt. |
| Fallengelassen | Es wird bewusst losgelassen. | Kommt unter "Heute erledigt", mit einer Zeile, warum. Fallenlassen ist ein gesundes Ergebnis. |

"Noch offen" ist kein Ergebnis. Wenn du das gerade schreiben willst, ist dieser Schritt noch nicht fertig.

**Erst nachsehen, dann fragen.** Nennt "Was ihn schließt" etwas, das du nachsehen kannst (eine Datei, eine Notiz, einen Eintrag), sieh nach. Existiert es, trag die Zeile als erledigt ein, vermerk, dass sie veraltet war, und frag nicht. Existiert ein Teil davon, sag, welcher Teil fehlt, und schlag eine engere Zeile vor.

**Ein Punkt nach dem anderen, der älteste zuerst.** Hat deine Umgebung Auswahlknöpfe oder Karten, nimm eine Karte pro Zeile mit den vier Ergebnissen immer in derselben Reihenfolge: Erledigt, Datiert, Delegiert, Fallengelassen. Wo ein Wert nötig ist, steht ein Vorschlag direkt in der Option ("Datiert: Start Mo 21.12.", "Delegiert: Anna, prüfen 18.12."), damit ein Klick den Punkt erledigt. Markier deine Empfehlung und begründe sie in einer kurzen Zeile. Ohne Knöpfe fragst du in Textform mit den vier nummerierten Optionen.

Zeilen, die jünger als sieben Tage sind, stehen in der Wochennotiz, werden aber nicht vorgelegt.

## 3. Widersprüche (Tensions)

Liste jeden offenen Eintrag in `00_system/tensions.md`. Für jeden, den die Person jetzt klären will, frag, was gilt: der bestehende Text, die neue Information, beides (sie beantworten verschiedene Fragen), oder später an einem genannten Datum entscheiden. Schreib die Entscheidung in die Datei, auf die die Tension zeigt, und verschieb den Eintrag dann mit Entscheidung und Datum unter "Gelöst".

## 4. Strukturcheck

Prüf und melde, mit einem Lösungsvorschlag pro Befund. Ändere nichts ohne das Okay der Person. Erst messen, dann urteilen: Jeder Befund nennt die Zahl oder die Dateien dahinter.

**Jede Woche:**

1. **Abweichung von der Übersicht:** die Ordner in der Übersicht von `AGENTS.md` gegen die echten Ordner auf oberster Ebene. Dazu jeder Ordner auf oberster Ebene ohne `_guide.md`, und jeder Guide, der etwas anderes sagt als die Übersicht oder die Tabelle "Wo etwas hingehört" in `conventions.md`.
2. **Tote Links:** `[[Links]]`, die auf keine vorhandene Datei zeigen, mit der Datei, in der sie stehen.
3. **Leere Ordner und verwaiste Notizen:** leere Ordner und Notizen ohne Link hinein oder hinaus. Ein Ordner auf oberster Ebene, in dem nur sein `_guide.md` liegt, ist kein Befund.
4. **Namen:** Dateien und Ordner, die gegen die Namensregeln in `conventions.md` verstoßen.
5. **Wochennotizen vollständig:** Jede abgeschlossene Woche seit dem Setup hat eine `60_daily/JJJJ-Www.md`, und deren zweite Zeile lautet `Status: vollständig`. Eine Wochennotiz, die nach dem folgenden Dienstag noch auf `Status: Entscheidungen offen` steht, ist ein Befund: Schlag vor, ihre Entscheidungen jetzt nachzuholen statt ein neues Review zu starten. Eine fehlende Wochennotiz ist ebenfalls ein Befund.
6. **Dateien im OS:** jede Datei im OS, die nicht `.md` oder `.csv` ist, außer einem Bild, das eine Notiz erklärt. Schlag vor, sie in den Dateiordner neben dem OS zu verschieben (`conventions.md`, "Text im OS, Dateien daneben"), und bei einer Datei, die eine Wissensquelle ist, eine Notiz mit ihren Fakten und dem Link.
7. **Ungefragte Struktur:** Ordner, Dateien oder Tag-Systeme, die angelegt wurden, ohne in der Übersicht von `AGENTS.md` oder in `conventions.md` zu stehen. Schlag vor, sie in beide aufzunehmen oder ihren Inhalt in die bestehenden Ordner zu verschieben.

**Im ersten Wochenreview jedes Monats zusätzlich die Frage, ob die Struktur noch passt:**

8. **Zu voll:** ein Ordner mit mehr als etwa 30 Dateien auf einer Ebene, oder eine Gruppe von Dateien mit gemeinsamem Namensteil (dieselbe Firma, Person oder dasselbe Thema). Schlag einen Unterordner oder einen neuen Ordner auf oberster Ebene vor. Typische Kandidaten: `15_clients/` (ein Ordner pro Kunde), `30_areas/` (laufende Verantwortungsbereiche ohne Enddatum), `40_resources/` (wiederverwendbare Vorlagen und Nachschlagewerke).
9. **Zu lang:** eine Notiz mit mehr als etwa 400 Zeilen oder mit datierten Nachträgen über viele Monate. Schlag vor, sie aufzuteilen (nach Jahr oder Teilthema), mit Links zwischen den Teilen.
10. **Falsch abgelegt:** dieselbe Art Notiz landet immer wieder dort, wo `conventions.md` sie nicht vorsieht (zum Beispiel Kundenmeetings in `50_notes/`). Schlag eine neue Zeile in "Wo etwas hingehört" vor, oder einen neuen Ordner, wenn Punkt 8 auch zutrifft.
11. **Verwaist:** ein Projekt oder Ordner, den 90 Tage niemand angefasst hat. Schlag vor, ihn nach `90_archive/` zu verschieben. Tagesnotizen, die älter als ein Quartal sind, kommen ebenfalls dorthin; die Wochennotizen bleiben.

12. **Thema ohne eigenes Projekt:** ein Projektordner mit vielen datierten Nachträgen im letzten Monat (etwa zehn oder mehr), dessen Notiz keinen Abschnitt "Anweisung für das Projekt im Assistenten" hat. Schlag vor, mit new-project ("Neues Projekt") ein eigenes Projekt im Assistenten dafür anzulegen, besonders wenn Ergebnisse nach außen gehen oder das Thema vertraulich ist.

**Ein Schritt nach dem anderen, nie die ganze Struktur.** Schlag höchstens eine Strukturänderung pro Woche vor, auch wenn mehrere Befunde in dieselbe Richtung zeigen; liste die anderen für die kommenden Wochen. Schlag nie vor, die Struktur als Ganzes zu ersetzen: Das bricht alle Gewohnheiten und Verweise auf einmal, und genau daran scheitern solche Systeme. Stimmt die Person einer Änderung zu, setz sie um, leg für einen neuen Ordner auf oberster Ebene einen `_guide.md` nach dem Muster der anderen an, halte die `[[Links]]` funktionsfähig (sie laufen über Dateinamen, Verschieben ist also sicher; beim Umbenennen einer Datei müssen ihre Links angepasst werden), nimm neue Ordner in die Übersicht von `AGENTS.md` und in "Wo etwas hingehört" in `conventions.md` auf, und schreib es ins Log.

**Nur der Strukturcheck.** Will die Person nur das OS prüfen lassen ("prüf mein OS", "Integritäts-Check", "ist mein OS sauber"), führst du Schritt 0 und diesen Schritt 4 aus, meldest die Befunde mit je einem Lösungsvorschlag, schreibst eine Log-Zeile mit dem Akteur `weekly-review (Strukturcheck)` und hörst auf. Keine Wochennotiz, keine Entscheidungen zu offenen Punkten.

## 5. Die Wochennotiz schreiben

Schreib `60_daily/JJJJ-Www.md` (ISO-Woche). Zweite Zeile:

- `Status: vollständig, entschieden JJJJ-MM-TT`, wenn Schritt 2 mit der Person lief, oder
- `Status: Entscheidungen offen, N Zeilen fällig, Stand JJJJ-MM-TT`, wenn niemand zum Entscheiden da war.

Dann: was diese Woche erledigt wurde, Ergebnis und Grund für jeden vorgelegten Punkt, neu eröffnete gegen erledigte Punkte, offene Tensions und die Befunde des Strukturchecks. Übersteigt die Zahl der neuen Punkte mehrere Wochen in Folge die der erledigten, sag das deutlich: Dann wird mehr angefangen als abgeschlossen.

**Ein geplanter Lauf ohne die Person** erledigt die Schritte 1, 3 (nur auflisten), 4 und 5, und von Schritt 2 nur das Nachsehen vor dem Fragen. Die Wochennotiz bekommt die Statuszeile "Entscheidungen offen" und die fälligen Zeilen mit Namen und "Offen seit", ohne Argumente dafür oder dagegen. Meldet sich die Person das nächste Mal, geh direkt zu den Entscheidungen, vervollständige dieselbe Datei und ändere die Statuszeile. Schreib keine neue Datei.

## 6. Die neueste Tagesnotiz aktualisieren

Zeilen mit dem Ergebnis Erledigt, Datiert (in eine Aufgabenliste übertragen) oder Fallengelassen verlassen die Tabelle "Offene Punkte", jede mit einer Zeile unter "Heute erledigt", die das Ergebnis und diese Wochennotiz nennt. Zeilen, die bleiben, behalten ihr ursprüngliches Datum unter "Offen seit". Ohne diesen Schritt ist das Review wirkungslos: Die nächste Tagesnotiz würde die entschiedenen Zeilen wieder übernehmen.

## 7. Log

Schreib eine Zeile in `00_system/log.md` im Format aus `conventions.md`, als Akteur `weekly-review`. Sag der Person in wenigen Zeilen, was entschieden wurde, welche Tensions offen sind und was der Strukturcheck ergeben hat.
