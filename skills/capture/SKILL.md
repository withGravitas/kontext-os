---
name: capture
description: Legt etwas, das die Person gesagt oder entschieden hat, sofort an der richtigen Stelle in ihrem Kontext-OS ab. Verwenden, wenn die Person sagt "merk dir das", "speicher das", "ins OS", "halte das fest", "remember this", "save this", "capture", oder Ja sagt, nachdem du am Ende eines Gesprächs angeboten hast, etwas zu speichern. Schreibt in die Datei, die die Konventionen nennen, meldet, was wohin ging, und hält Widersprüche als Tension fest. Setzt ein mit os-setup eingerichtetes OS voraus.
---

# Merk dir das

Leg ab, was festgehalten werden soll, jetzt und an der richtigen Stelle. Das ist dieselbe Logik, die close-the-day abends ausführt, nur von Hand ausgelöst.

## 1. Das OS finden

Das OS ist der Ordner mit einer `AGENTS.md`, die `kontext-os` enthält, neben einem Ordner `00_system`. Such in den Ordnern, die du erreichst. Findest du keinen, sag, dass du das OS von hier nicht erreichst, und gib den Eintrag als kurzen Markdown-Block aus, mit der Datei, in die er gehört, damit die Person ihn später aus einer Session mit dem Ordner speichern kann. Dann hörst du auf.

Findest du es, liest du zuerst `AGENTS.md` und `00_system/conventions.md`. Die Konventionen und der `_guide.md` des Zielordners entscheiden, wohin etwas gehört, nicht dieser Skill; lies den Guide, bevor du in einem Ordner schreibst. Sprich mit der Person und schreib ins OS in der Sprache, die `AGENTS.md` nennt. Die Abschnitts-, Spalten- und Statusnamen in diesem Skill sind die deutschen Standardnamen; verwende immer die Namen aus "Namen, nach denen die Skills suchen" in `00_system/conventions.md`, sie können übersetzt sein.

## 2. Entscheiden, was gespeichert wird

Nimm, was die Person festhalten wollte. Hat sie nach einem längeren Gespräch nur "merk dir das" gesagt, nimm die dauerhaften Teile: Entscheidungen und ihre Gründe, Fakten über Menschen und Projekte, Vorlieben, Zusagen. Es gilt "Was festgehalten wird" aus `conventions.md`. Deine eigenen Vorschläge bleiben draußen, es sei denn, die Person hat sie übernommen; dann hältst du ihre Entscheidung fest, nicht deine Begründung.

## 3. Schreiben

Die Person hat dich gebeten, es zu speichern, also schreibst du ohne zweite Rückfrage. Lies jede Zieldatei vorher, wenn es sie gibt. Frag nur, wenn das Ziel wirklich unklar ist (zwei Dateien passen gleich gut), und dann mit diesen beiden Optionen.

- Ergänze bestehende Dateien; schreib nichts um und stell nichts um. Behalte Aufbau und Sprache der Datei. Ein Nachtrag in einer bestehenden Notiz beginnt mit dem heutigen Datum, wie `conventions.md` es beschreibt.
- Eine neue Datei folgt den Namensregeln aus `conventions.md`. Verlinke sie mit `[[dateiname]]` mit verwandten Notizen und setz in der passendsten bestehenden Notiz einen Link zurück.
- Ein Widerspruch kommt nach `00_system/tensions.md`, im dort beschriebenen Format. Der bestehende Text bleibt.
- Etwas Unerledigtes mit klarem Abschlusskriterium kommt in die Tabelle "Offene Punkte" der heutigen Tagesnotiz, mit heute als "Offen seit". Gibt es die heutige Notiz noch nicht, leg sie an und übernimm die offenen Zeilen aus der neuesten Notiz mit ihren ursprünglichen Daten.

## 4. Abschließen

Schreib eine Zeile in `00_system/log.md` im Format aus `conventions.md`, als Akteur `capture`. Sag der Person in einer Zeile pro Datei, was du wohin geschrieben hast, und nenn eine Tension, falls du eine angelegt hast. Korrigieren kann sie alles in einem Satz.
