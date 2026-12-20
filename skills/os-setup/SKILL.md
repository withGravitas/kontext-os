---
name: os-setup
description: Richtet ein persönliches Kontext-OS ein, ein "Second Brain" aus einfachen Markdown-Dateien, das jeder KI-Assistent lesen kann, damit Claude, ChatGPT und andere Agenten denselben Kontext teilen. Verwenden, wenn die Person sagt "richte mein OS ein", "OS einrichten", "Second Brain einrichten", "shared context einrichten", "set up my OS", "os-setup", oder einen Ort möchte, an dem ihre KI-Assistenten festhalten, was sie über sie wissen. Fragt zuerst nach der Sprache, dann nach Name und Speicherort, legt die Ordnerstruktur an, führt ein kurzes Startinterview, erzeugt die persönlichen Anweisungen und die Projektanweisung für Claude und ChatGPT und plant die Abend- und Wochenläufe. Für die Pflege eines bestehenden OS sind close-the-day und weekly-review zuständig.
---

# OS einrichten

Du richtest für die Person ein Kontext-OS ein: einen Ordner mit Markdown-Dateien, der festhält, wer sie ist, woran sie arbeitet, mit wem sie zu tun hat und was noch offen ist. Jeder KI-Assistent, der den Ordner lesen kann, bekommt denselben Kontext. Die Person soll in etwa fünfzehn Minuten fertig sein, ohne verstehen zu müssen, wie es innen funktioniert.

Wenn du die Person zwischen festen Optionen wählen lässt, nutze Auswahlknöpfe oder Karten, falls deine Umgebung welche hat. Sonst frag in Textform mit nummerierten Optionen.

## Schritt 0: Gibt es schon ein OS?

Such in den Ordnern, die du erreichst, nach einer Datei `AGENTS.md`, die `kontext-os` enthält und neben einem Ordner `00_system` liegt. Findest du eine, richte kein zweites OS ein. Sag der Person, wo es liegt, und biete stattdessen das weekly-review an, das auch die Struktur prüft. Hör hier auf, es sei denn, sie will ausdrücklich ein neues an anderer Stelle.

## Schritt 1: die Sprache

Frag vor allem anderen, in welcher Sprache das Setup und das OS laufen sollen. Stell diese eine Frage in der Sprache der Nachricht der Person und biete an:

1. Deutsch
2. English
3. Eine andere Sprache (die Person nennt sie)

Ab hier gilt die Antwort für alles: jede Frage, jede Notiz, den Text von `AGENTS.md`, `conventions.md` und den beiden Anweisungstexten. Nur Ordner- und Dateinamen bleiben Englisch, damit die Skills und jeder Assistent sie auf jedem System finden.

Die Vorlagen in `assets/` sind auf Deutsch. Bei einer anderen Sprache übersetzt du sie beim Schreiben, siehe Schritt 4.

### Bevor es losgeht: was das OS leistet und was gleich passiert

Erklär der Person, sobald die Sprache feststeht, in wenigen kurzen Absätzen, worauf sie sich einlässt. Halte dich an diesen Inhalt, in deinen Worten und in der gewählten Sprache:

- **Warum:** Jeder KI-Assistent führt heute sein eigenes Gedächtnis. Das OS ist ein Ordner mit Textdateien auf ihrem Computer, den jeder Assistent zuerst liest und aktuell hält: Claude, ChatGPT und andere. Was sie einem Assistenten erzählt, wissen damit alle, und sie muss sich nicht wiederholen.
- **Was gleich passiert,** als kurze nummerierte Liste: Name festlegen, Speicherort wählen und prüfen, Ordner anlegen, fünf kurze Fragen zu ihr und ihrer Arbeit, zwei kurze Texte für Claude und ChatGPT einfügen, die Zeiten für den Abend- und den Wochenlauf festlegen.
- **Dauer und was sie braucht:** etwa fünfzehn Minuten, Zugriff auf den Ordner, in dem das OS liegen soll, und die Einstellungen ihres Assistenten, um zwei Texte einzufügen.
- **Danach:** Im Alltag reichen drei Sätze ("Merk dir das", "Tagesabschluss", "Wochenreview"); alles andere läuft im Hintergrund.

Frag dann, ob es losgehen kann. Ein kurzes Ja reicht.

## Schritt 2: der Name

Frag, wie das OS heißen soll. Schlag einen Namen aus dem Vornamen vor, zum Beispiel "Anna OS", und übernimm, was die Person schreibt. Der Name steht in `AGENTS.md` und in den Anweisungstexten. Bilde daraus einen Ordnernamen in Kleinbuchstaben mit Bindestrichen, zum Beispiel `anna-os`.

## Schritt 3: der Speicherort

Das OS muss in einem Ordner liegen, dessen Dateien wirklich auf diesem Computer gespeichert sind. Assistenten am Desktop lesen und schreiben die lokale Kopie, die Cloud-Synchronisation sorgt nur dafür, dass das Handy mitlesen kann. Gestreamte Dateien, die nur in der Cloud liegen, funktionieren nicht: Der Assistent sieht einen Platzhalter statt des Textes.

Finde heraus, was da ist, bevor du fragst. Wenn du Ordner auf diesem Computer auflisten kannst, such nach:

| Speicher | Typischer lokaler Pfad auf dem Mac | Typischer lokaler Pfad unter Windows |
|---|---|---|
| Google Drive | `~/Library/CloudStorage/GoogleDrive-<Konto>/My Drive` oder `~/My Drive` | `G:\My Drive` |
| OneDrive | `~/Library/CloudStorage/OneDrive-<Name>` | `%USERPROFILE%\OneDrive` |
| Nur lokal | `~/Documents` | `%USERPROFILE%\Documents` |

Kannst du keine Ordner auflisten, frag die Person, welcher Ordner es sein soll, und bitte sie, dir in ihrem Assistenten Zugriff darauf zu geben (in der Claude-Desktop-App: Ordner zum Gespräch hinzufügen; in ChatGPT: in einem Workspace oder einer Codex-Session öffnen).

Zeig dann, was du gefunden hast, als Optionen, deine Empfehlung zuerst:

1. **Google Drive oder OneDrive, auf diesen Computer gespiegelt** (empfohlen, wenn eines davon da ist). Desktop-Assistenten arbeiten auf der lokalen Kopie, das Handy liest über den Drive- oder OneDrive-Connector.
2. **Nur lokal.** Am einfachsten und am privatesten. Das Handy hat dann keinen Zugriff.
3. **Ein Git-Repository** (nur anbieten, wenn die Person selbst Git oder GitHub erwähnt). Mit Versionsgeschichte, setzt aber Git-Kenntnisse voraus.

### Sicherstellen, dass die Dateien lokal liegen

Bei Google Drive und OneDrive bittest du die Person, genau eine Einstellung zu ändern, und wartest, bis sie es bestätigt:

- **Google Drive für Desktop:** Einstellungen, Google Drive, **Dateien spiegeln** statt Dateien streamen wählen. Das erste Spiegeln kann eine Weile dauern.
- **OneDrive:** Nachdem du in Schritt 4 den OS-Ordner angelegt hast, im Finder oder Explorer mit Rechtsklick **Immer auf diesem Gerät beibehalten** wählen.

Prüf es danach selbst, wenn du eine Shell auf diesem Computer hast. Auf dem Mac: `ls -lO` auf ein paar vorhandene Dateien im Speicherordner; eine Datei mit der Markierung `dataless` liegt nur in der Cloud, die Einstellung greift also noch nicht. Unter Windows: `attrib` auf ein paar Dateien; `O` markiert eine reine Cloud-Datei, `P` eine Datei, die auf dem Gerät bleibt. Beide Prüfungen sind ein starker Hinweis, kein Beweis. Ohne Shell schreibst du eine Testdatei, liest sie zurück und bittest die Person, den Ordner im Finder oder Explorer zu öffnen und zu bestätigen, dass neben den Dateien kein Wolkensymbol steht. Geh erst zu Schritt 4, wenn die Dateien lokal liegen.

## Schritt 4: die Struktur anlegen

Leg den OS-Ordner `<Speicher>/<ordnername>/` an und darin genau das:

```
AGENTS.md                 aus assets/AGENTS.md.template
CLAUDE.md                 eine Zeile: @AGENTS.md
00_system/_guide.md       aus assets/guides/00_system.md
00_system/conventions.md  aus assets/conventions.md.template
00_system/tensions.md     aus assets/tensions.md.template
00_system/log.md          aus assets/log.md.template
10_context/_guide.md      aus assets/guides/10_context.md
20_projects/_guide.md     aus assets/guides/20_projects.md
50_notes/_guide.md        aus assets/guides/50_notes.md
60_daily/_guide.md        aus assets/guides/60_daily.md
90_archive/_guide.md      aus assets/guides/90_archive.md
```

Jeder Ordner auf oberster Ebene hat von Anfang an seinen `_guide.md`. Ein Assistent, der in einem Ordner arbeitet, liest dort in wenigen Zeilen, was hineingehört, auch auf dem Handy über die Suche, und ein Ordner mit Guide erklärt sich selbst, auch wenn noch keine Notiz darin liegt. Der Dateiordner `<Speicher>/{{OS_FOLDER}}-files/` neben dem OS entsteht erst mit der ersten Datei, wie `conventions.md` es beschreibt.

Füll die Platzhalter in den Vorlagen: `{{OS_NAME}}`, `{{OWNER_NAME}}`, `{{STORAGE}}` (zum Beispiel "Google Drive, gespiegelt"), `{{LANGUAGE}}` (die Sprache aus Schritt 1), `{{DATE}}` (heute, JJJJ-MM-TT), `{{OS_FOLDER}}` (der Ordnername, zum Beispiel `anna-os`).

Ist die Sprache nicht Deutsch, übersetzt du die Vorlagen beim Schreiben, die Guides eingeschlossen: allen Fließtext, alle Überschriften und Tabellentexte, und in `conventions.md` die rechte Spalte von "Namen, nach denen die Skills suchen" zusammen mit dem Aufbau der Tagesnotiz in `60_daily/_guide.md`, der diese Namen verwendet. Unverändert bleiben: Ordner- und Dateinamen, Pfade in Backticks, `[[Links]]` und die letzte Zeile von `AGENTS.md`, die kontext-os nennt (an ihr finden die Skills das OS). Leg keine weiteren Ordner an. Das weekly-review schlägt neue vor, sobald es Material dafür gibt; ein leerer Ordner, den niemand versteht, ist der schnellste Weg, dass jemand das System nicht mehr benutzt.

`CLAUDE.md` gibt es, damit Claude dieselben Anweisungen findet wie jeder andere Assistent. Schreib nie Regeln hinein; die gehören in `AGENTS.md`.

## Schritt 5: das Startinterview

Ein leeres OS bringt am ersten Tag nichts. Stell diese fünf Fragen in der Sprache des OS, eine nach der anderen, und halte jede Antwort kurz. Sag der Person, dass sie jede Frage überspringen kann.

1. Wer sind Sie, in zwei oder drei Sätzen: Name, Rolle, wo Sie arbeiten?
2. Was macht Ihr Unternehmen oder Ihre Organisation, und welchen Teil davon verantworten Sie?
3. An welchen drei bis fünf Themen arbeiten Sie gerade?
4. Mit welchen Menschen haben Sie am meisten zu tun, und in welcher Rolle (Team, Kundschaft, Partner, Familie)?
5. Wie sollen Assistenten mit Ihnen arbeiten: Ton, Länge, Sprache, und was sie nie tun sollen?

Übernimm die Anrede, die die Person verwendet (du oder Sie). Schreib die Antworten als Notizen in der Sprache des OS, nur mit dem, was die Person tatsächlich gesagt hat:

| Antwort | Datei |
|---|---|
| 1 und 5 | `10_context/me.md` (Abschnitt "So arbeite ich mit Assistenten" für 5) |
| 2 | `10_context/<firmenname>.md` |
| 3 | ein Ordner pro Projekt: `20_projects/<projektname>/<projektname>.md` mit Ziel, Stand und nächstem Schritt, soweit genannt |
| 4 | eine Datei pro Person: `10_context/people/<vorname-nachname>.md` mit Rolle und Beziehung zur Person |

Verlinke zusammengehörige Notizen mit `[[dateiname]]`, zum Beispiel eine Person, die an einem Projekt arbeitet.

## Schritt 6: Anweisungen für die Assistenten

`AGENTS.md` wirkt nur dort, wo ein Assistent den OS-Ordner geöffnet hat. Chats in anderen Projekten, Chats ohne Ordner und das Handy sehen es nie. Zwei kurze Texte schließen diese Lücke. Füll beide Vorlagen, übersetze sie bei einer anderen Sprache als Deutsch, und zeig jeden als einen Block zum Kopieren, mit genauer Angabe, wohin er gehört. Übernimm die Texte vollständig: jede Zeile und jede Regel bleibt, nichts wird gekürzt, zusammengefasst oder umformuliert. Die Zeile, Entscheidungen und offene Punkte vor Gesprächsende ins OS zu bringen, ist im Alltag die wichtigste. Platzhalter: `{{OS_PATH}}` ist der vollständige lokale Pfad, `{{OS_FOLDER}}` der Ordnername, `{{STORAGE_SERVICE}}` "Google Drive" oder "OneDrive"; bei einem rein lokalen OS entfallen die Zeilen zum Connector.

**1. Persönliche Anweisungen** aus `assets/personal-instructions.template`. Sie gelten in jedem Gespräch, damit jeder Chat weiß, dass es das OS gibt und wo seine Regeln stehen. Sie verweisen auf `AGENTS.md` und wiederholen keine Regel daraus, damit die Regeln nur an einer Stelle stehen.

- **Claude:** Einstellungen, das Feld mit den Anweisungen an Claude (persönliche Präferenzen). Den Block an den vorhandenen Text anhängen, den bestehenden Text der Person nicht ersetzen.
- **ChatGPT:** Einstellungen, Personalisierung, Benutzerdefinierte Hinweise. Derselbe Block. Reicht der Platz nicht, kürzt du anderen Text der Person nur mit ihrer Zustimmung.

**2. Projektanweisung** aus `assets/project-instructions.template`.

- **Claude:** ein Projekt mit dem Namen des OS anlegen und den Block in seine Anweisungen einfügen. Es ist das Zuhause des OS: Hier läuft close-the-day.
- **ChatGPT:** ein Projekt mit demselben Namen anlegen und den Block in seine Anweisungen einfügen.

Kannst du diese Einstellungen in deiner Umgebung selbst setzen, biete es an; sonst fügt die Person die Texte selbst ein. Warte, bis die Person bestätigt, dass beides eingetragen ist.

Liegt das OS in Google Drive oder OneDrive, bitte die Person, in jedem Assistenten den passenden Connector zu verbinden, damit das Handy das OS durchsuchen und lesen kann. Auf dem Handy wird gesucht, nicht durch Ordner geblättert; beide Texte weisen den Assistenten an, nur im OS-Ordner zu suchen.

## Schritt 7: geplante Läufe

Die beiden Rituale wirken am besten, wenn sie von selbst laufen. Stell eine Frage mit diesen Vorschlägen und übernimm andere Zeiten:

| Ritual | Vorschlag |
|---|---|
| close-the-day | Montag bis Freitag, 18:30 |
| weekly-review | Freitag, 15:00 |

Leg dann beide als geplante Aufgaben an, wenn deine Umgebung geplante Aufgaben kann. Frag nicht ein zweites Mal, ob du das sollst; die Antwort auf die Zeitfrage ist die Freigabe. Für jede Aufgabe gilt:

- Der Auftrag steht für sich, weil jeder Lauf frisch startet: "Führe close-the-day für mein OS unter `{{OS_PATH}}` aus." und "Führe das weekly-review für mein OS unter `{{OS_PATH}}` aus."
- Die Aufgabe braucht diesen Computer, weil sie den lokalen OS-Ordner liest und schreibt. Fragt die Umgebung, ob die Aufgabe diesen Computer braucht oder welche Ordner sie nutzt, wähl diesen Computer und den OS-Ordner. Ein Lauf findet dann nur statt, wenn der Computer an und die Desktop-App des Assistenten offen ist; einen verpassten Abend holt der nächste Lauf nach, weil close-the-day die Änderungen jedes Tages auch ohne Tagesnotiz liest.
- Sag der Person in einer Zeile pro Aufgabe, wann sie läuft und ob ihre Läufe für jede Aktion eine Freigabe brauchen, so wie die Umgebung es meldet.

Geplante Läufe schreiben, was festgehalten werden soll, und bereiten Kandidaten für offene Punkte und die Wochenentscheidungen vor; die Person bestätigt diese bei ihrer nächsten Nachricht. Sag ihr das in einem Satz.

Kann deine Umgebung keine geplanten Aufgaben anlegen, sag das und biete stattdessen zwei wiederkehrende Kalendererinnerungen zu denselben Zeiten an, mit dem Satz, den die Person dann sagt ("Tagesabschluss", "Wochenreview").

## Schritt 8: Abschluss

Leg die heutige Tagesnotiz `60_daily/JJJJ-MM-TT.md` mit dem Aufbau aus `60_daily/_guide.md` und einer leeren Tabelle der offenen Punkte an. Schreib die erste Zeile in `00_system/log.md`.

Fass dann für die Person zusammen, was sie jetzt hat, kurz und als Tabelle oder Liste:

1. **Wo das OS liegt** (Ordner und Speicher) und was eingerichtet ist: persönliche Anweisungen, Projekt, Connector, geplante Läufe.
2. **Was sie sagen kann**, jeweils mit einem Satz, was passiert:

| Sie sagen | Was passiert |
|---|---|
| "Merk dir das" | capture: legt etwas sofort an der richtigen Stelle ab |
| "Tagesabschluss" | close-the-day: holt das Wichtige des Tages ins OS und pflegt die offenen Punkte |
| "Wochenreview" | weekly-review: holt zu jedem Punkt, der älter als sieben Tage ist, eine Entscheidung ein und hält die Struktur sauber |
| "Neues Projekt" | new-project: legt ein Thema an und schreibt die Anweisung für ein eigenes Projekt im Assistenten |

3. **Was von selbst läuft:** die beiden geplanten Läufe mit Tag und Uhrzeit, und dass Assistenten Entscheidungen und offene Punkte schon vor Gesprächsende ins OS schreiben.

Bei einer anderen Sprache als Deutsch nennst du die Sätze in dieser Sprache ("Remember this", "Close the day", "Weekly review", "New project"); die Skills verstehen beide.

### Vorschlag: ein eigenes Projekt

Schau zum Schluss auf die Projekte aus dem Startinterview. Ein eigenes Projekt im Assistenten lohnt sich, wenn mindestens eines davon zutrifft:

- Ergebnisse gehen nach außen (an Kundschaft, Aufsichtsrat, Partner), sodass Anrede und "was nie rausgeht" bei jedem Prompt gelten müssen.
- Das Thema ist vertraulich (Personal, Verhandlung, Zahlen).
- Das Thema läuft über Wochen mit vielen Gesprächen.

Nenn höchstens zwei solche Projekte, jedes mit einem Satz, warum. Frag dann: "Soll ich für eines davon jetzt die Projektanweisung schreiben?" Bei Ja führst du new-project für dieses eine Projekt aus; die Projektnotiz aus dem Interview gibt es schon, die Rückfragen fallen also kurz aus. Die übrigen nennst du in einer Zeile für später ("jederzeit mit 'Neues Projekt'"). Trifft auf kein Projekt etwas davon zu, lässt du diesen Vorschlag weg.
