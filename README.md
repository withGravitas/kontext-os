# Kontext-OS

Für Geschäftsführende und Führungskräfte, die mit mehreren KI-Assistenten arbeiten.

Jeder KI-Assistent führt sein eigenes Gedächtnis. Claude kennt einen Teil Ihrer Arbeit, ChatGPT einen anderen, und jedes neue Tool beginnt bei null. Kontext-OS gibt allen denselben Kontext: einen Ordner mit einfachen Textdateien auf Ihrem Computer, den jeder Assistent zuerst liest und aktuell hält.

Wir haben es bei [Gravitas](https://withgravitas.de) aus dem System gebaut, mit dem wir unser eigenes Unternehmen führen, reduziert auf fünf Skills und einen Ordner.

## Was Sie bekommen

| Skill | Sie sagen | Was passiert |
|---|---|---|
| `os-setup` | "Richte mein OS ein" | Erklärt zuerst, was das OS leistet und was in den nächsten fünfzehn Minuten passiert. Dann drei Fragen (Sprache, Name, Speicherort), die Ordnerstruktur, ein Startinterview mit fünf Fragen, aus dem die ersten Notizen entstehen, die Anweisungstexte für Claude und ChatGPT und die geplanten Abend- und Wochenläufe. Zum Schluss eine Übersicht aller Funktionen und, wo es passt, der Vorschlag für ein eigenes Projekt. |
| `capture` | "Merk dir das" | Legt etwas sofort in der richtigen Datei ab und sagt, wo. |
| `close-the-day` | "Tagesabschluss" | Liest, was sich heute im OS geändert hat (Log und Änderungsdaten), und die Gespräche des Tages, hält das Wichtige fest und aktualisiert die offenen Punkte. |
| `new-project` | "Neues Projekt" | Legt ein Thema im OS an und schreibt die kurze Anweisung für ein eigenes Claude- oder ChatGPT-Projekt dazu, als Zeiger ins OS. |
| `weekly-review` | "Wochenreview" | Holt zu jedem offenen Punkt, der älter als sieben Tage ist, eine Entscheidung ein (erledigt, datiert, delegiert, fallengelassen) und prüft die Struktur. |

## So funktioniert es

`os-setup` legt diesen Ordner an:

```
AGENTS.md          der Einstieg, den jeder Assistent zuerst liest
CLAUDE.md          verweist Claude auf AGENTS.md
00_system/         Konventionen, Log, offene Widersprüche
10_context/        Sie, Ihr Unternehmen, die Menschen in Ihrem Umfeld
20_projects/       Arbeit mit Ziel und Ende
50_notes/          Meetings, Entscheidungen, Recherchen
60_daily/          die offenen Punkte von heute und die Wochennotizen
90_archive/        Abgeschlossenes
```

Jeder Ordner hat einen kurzen `_guide.md`, der sagt, was hineingehört. Assistenten lesen ihn, bevor sie dort arbeiten.

`AGENTS.md` ist ein offener Standard, den Claude, ChatGPT/Codex, Cursor und andere Agenten lesen. Die Regeln darin gelten für jeden Assistenten: Der Ordner ist die maßgebliche Quelle, Assistenten ergänzen und sagen, was sie geschrieben haben, Widersprüche landen auf einer Liste in `00_system/` und Sie entscheiden, jede Änderung hinterlässt eine Zeile im Log.

Das OS enthält nur Text. PDFs, Office-Dateien und Bilder liegen in einem Dateiordner daneben, und eine wichtige Datei bekommt eine kurze Notiz mit ihren Fakten. Die Ordner- und Dateinamen sind Englisch, damit jeder Assistent sie auf jedem System findet; alle Inhalte stehen in Ihrer Sprache. Das Wochenreview schlägt einen neuen Ordner vor (für Kunden, Verantwortungsbereiche oder Vorlagen), sobald es das Material dafür gibt.

## Voraussetzungen

- Ein Assistent, der mit Dateien auf Ihrem Computer arbeiten kann: die Claude-Desktop-App mit einem Ordner im Gespräch, oder die ChatGPT-Desktop-App mit Codex.
- Ein Ordner, dessen Dateien auf diesem Computer gespeichert sind. Google Drive (Einstellung "Dateien spiegeln") und OneDrive (Ordner auf "Immer auf diesem Gerät beibehalten") funktionieren beide, und über den Drive- oder OneDrive-Connector lesen Sie das OS auch auf dem Handy. Ein rein lokaler Ordner funktioniert ebenfalls; das OS ist dann nur auf diesem Computer verfügbar.

## Installation

**Claude-Desktop-App**

[Plugin-Datei herunterladen](https://github.com/withGravitas/kontext-os/releases/latest/download/kontext-os.plugin) (immer die neueste Version) und in den Plugin-Einstellungen der App hochladen.

**Claude Code**

```
/plugin marketplace add withGravitas/kontext-os
/plugin install kontext-os@withgravitas
```

**ChatGPT / Codex**

```
codex plugin marketplace add withGravitas/kontext-os
```

Danach "Kontext-OS" im Plugin-Verzeichnis der ChatGPT-Desktop-App installieren.

In beiden Assistenten starten Sie mit "Richte mein OS ein".

## Grenzen

- Gesprächsverlauf: `close-the-day` liest die Gespräche des Tages, wo der Assistent sie auflisten kann. Die wichtigste Quelle sind aber die Änderungen im OS selbst, denn Assistenten schreiben Entscheidungen und offene Punkte schon vor Gesprächsende ins OS.
- Handy: Auf dem Handy finden Assistenten OS-Dateien über die Suche im Drive- oder OneDrive-Connector und lesen sie. Geschrieben wird am Computer.

## English

The plugin works in any language: the setup asks for it first and writes the whole OS in it. Skill instructions and templates are in German; assistants translate them during setup. Download and install as described above, then say "Set up my OS".

## Lizenz

MIT. Von [Gravitas](https://withgravitas.de), Hamburg.
