---
name: close-the-day
description: Abendroutine für das Kontext-OS der Person. Verwenden, wenn die Person sagt "Tagesabschluss", "Feierabend", "schließ den Tag ab", "Schlussstrich", "close the day", "end of day", oder wenn ein geplanter Abendlauf startet. Liest, was sich heute im OS geändert hat, und die Gespräche des Tages, schreibt das Wichtige in die richtigen Dateien, aktualisiert die offenen Punkte in der Tagesnotiz und gibt einen kurzen Ausblick auf morgen. Setzt ein mit os-setup eingerichtetes OS voraus.
---

# Tagesabschluss

Der Abendlauf, der das OS aktuell hält, ohne dass die Person tagsüber ans Speichern denken muss. Geh die Schritte der Reihe nach durch. Sprich mit der Person und schreib ins OS in der Sprache, die `AGENTS.md` nennt. Die Abschnitts-, Spalten- und Statusnamen in diesem Skill sind die deutschen Standardnamen; verwende immer die Namen aus "Namen, nach denen die Skills suchen" in `00_system/conventions.md`, sie können übersetzt sein.

## 0. Das OS finden

Das OS ist der Ordner mit einer `AGENTS.md`, die `kontext-os` enthält (in älteren Installationen `shared-context-plugin`), neben einem Ordner `00_system`. Erreichst du es nicht, sag das in einem Satz und hör auf: Dieser Ablauf schreibt Dateien und hat ohne sie nichts zu tun. Lies zuerst `AGENTS.md` und `00_system/conventions.md`.

## 1. Den Tag zusammentragen

Geh diese Quellen in dieser Reihenfolge durch. Die ersten beiden funktionieren auf jeder Plattform und in einem geplanten Lauf; sie tragen diesen Schritt.

1. **Das Log.** Lies die heutigen Zeilen in `00_system/log.md`. Jede Session, die heute ins OS geschrieben hat, aus jedem Projekt und jedem Assistenten, hat eine Zeile mit den geschriebenen Dateien hinterlassen. Lies in diesen Dateien die Nachträge mit dem heutigen Datum.
2. **Geänderte Dateien.** Liste jede Datei im OS mit heutigem Änderungsdatum auf, auch die, die die Person von Hand bearbeitet hat. Mit Shell: `find <os> -type f -name '*.md' -newermt "$(date +%F)"` (unter Windows: `Get-ChildItem -Recurse -Filter *.md | Where-Object LastWriteTime -ge (Get-Date).Date`). Ohne Shell nimmst du die Dateiliste mit Datum, die deine Umgebung bietet. Lies in jeder geänderten Datei die Nachträge mit heutigem Datum, in einer neuen Datei alles. Eine geänderte Datei ohne datierten Nachtrag liest du und gleichst sie mit dem Log ab; was du nicht zuordnen kannst, behandelst du als Änderung, die die Person von Hand gemacht hat.
3. **Gespräche.** Kann deine Umgebung die früheren Gespräche der Person auflisten oder durchsuchen, liste die heutigen auf. Sag, welchen Ausschnitt du siehst (zum Beispiel "Gespräche in diesem Projekt"), denn Gespräche außerhalb davon sind für dich unsichtbar. Lies die, die über Smalltalk hinausgehen und deren Inhalt die Quellen 1 und 2 noch nicht abdecken.
   Kannst du frühere Gespräche nicht auflisten, sag das klar und frag die Person, welche Gespräche heute wichtig waren und was dabei herauskam. Rekonstruier nie Gespräche aus einem allgemeinen Gedächtnis über die Person und gib das als Stand des Tages aus.
4. **Die Person.** Ist die Person da, stell eine Frage: "Gibt es von heute noch etwas, das noch nicht im OS steht?" Ein Nein reicht.

Daraus speisen sich "Was passiert ist" in der Tagesnotiz, das, was in Schritt 2 gespeichert wird, und die Kandidaten für neue offene Punkte in Schritt 3.

## 2. Festhalten, was wichtig ist

Wende dieselbe Logik an wie capture: Wähl die dauerhaften Teile nach "Was festgehalten wird" in `conventions.md`, finde die Zieldatei über "Wo etwas hingehört", lies sie und schreib. Dieser Schritt läuft mit und ohne die Person gleich.

- Ergänze bestehende Dateien oder leg neue an; schreib nichts um und lösch nichts. Ein Nachtrag in einer bestehenden Notiz beginnt mit dem heutigen Datum, wie `conventions.md` es beschreibt.
- Schreib nur, was die Quelle zeigt: was die Person gesagt oder entschieden hat, was in einem Dokument steht. Deine eigenen Schlüsse bleiben draußen.
- Ein Widerspruch zu bestehendem Text kommt nach `00_system/tensions.md`; der bestehende Text bleibt.
- Führ eine Liste, was du wohin geschrieben hast; Schritt 4 meldet sie, damit die Person alles in einem Satz korrigieren kann.

## 3. Die Tagesnotiz aktualisieren

Arbeite in der heutigen `60_daily/JJJJ-MM-TT.md`. Ist die neueste Tagesnotiz älter als gestern (ein verpasster Abend), deck die Tage dazwischen mit ab: Lies in Schritt 1 Log und geänderte Dateien seit dem Datum dieser Notiz, und schreib "Was passiert ist" für jeden verpassten Tag in seine eigene Tagesnotiz, vor der heutigen. Gibt es die heutige Notiz noch nicht, leg sie mit dem Aufbau aus `conventions.md` an und übernimm jede Zeile der Tabelle "Offene Punkte" aus der neuesten Tagesnotiz, mit ihrem ursprünglichen Datum unter "Offen seit".

- **Was passiert ist:** ein paar Sätze dazu, was heute tatsächlich passiert ist und was dabei herauskam.
- **Heute erledigt:** Verschieb jeden Punkt hierher, der wirklich abgeschlossen ist, mit einer Zeile dazu, wie. Ein Punkt ist erledigt, wenn das existiert, was in "Was ihn schließt" steht, nicht schon bei Fortschritt. Wo du nachsehen kannst (eine Datei, eine Notiz, eine Nachricht), siehst du nach, bevor du ihn verschiebst.
- **Neue Zeilen:** Trag ein, was heute unerledigt geblieben ist und sonst vergessen würde, mit heute als "Offen seit". Jede neue Zeile nennt konkret, was sie schließt. Lass einen Kandidaten weg, wenn niemand sagen kann, was ihn schließt, oder wenn der nächste Schritt bei jemand anderem liegt oder schon durch einen Kalendereintrag oder eine Aufgabe abgedeckt ist. Neue Zeilen sind Kandidaten, bis die Person sie bestätigt: Ist sie da, frag in einer Runde (eine Karte pro Zeile, falls deine Umgebung Karten hat: als Zeile aufnehmen, schon erledigt, weglassen). In einem geplanten Lauf listest du sie in der Tagesnotiz unter "Kandidaten" mit dem vorgeschlagenen "Was ihn schließt" und fragst zu Beginn des nächsten Gesprächs.
- Zusammenführen, nie überschreiben. Lösch keine Zeile, die die Person von Hand geschrieben hat. Trag keinen Punkt neu ein, der schon in der Tabelle steht.

Prüf die Notiz vor dem Abschluss gegen sich selbst: Keine Zeile darf gleichzeitig unter "Heute erledigt" und in der Tabelle "Offene Punkte" stehen.

## 4. Ausblick auf morgen

Sag der Person kurz:

- was du wohin geschrieben hast, eine Zeile pro Datei,
- offene Tensions, die sie entscheiden sollte,
- jeden offenen Punkt, der jetzt älter als sieben Tage ist, mit Namen, denn das weekly-review verlangt dafür eine Entscheidung.

## 5. Log

Schreib eine Zeile in `00_system/log.md` im Format aus `conventions.md`, als Akteur `close-the-day`.
