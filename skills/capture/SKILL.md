---
name: capture
description: Saves something the user said or decided into their context OS, in the right file, right away. Use when the user says "remember this", "save this", "merk dir das", "speicher das", "ins OS", "capture", or says yes when you offered to save something at the end of a conversation. Writes to the file the conventions name, reports what went where, and logs contradictions as tensions. Requires an OS set up with os-setup.
---

# Capture

Save what is worth keeping into the user's OS, now, in the right place. This is the same logic close-the-day runs in the evening, triggered by hand.

## 1. Find the OS

The OS is the folder that contains an `AGENTS.md` with the line `shared-context-plugin` next to a folder `00_system`. Look in the folders you can reach. If you find none, say that you cannot reach the OS from here and give the user the entry as a short Markdown block, with the file it belongs in, so they can save it later from a session that has the folder. Stop there.

If you find it, read `AGENTS.md` and `00_system/conventions.md` before anything else. The conventions decide where things go, not this skill. Talk to the user and write into the OS in the OS language that `AGENTS.md` names. The section, column and status names in this skill are the English defaults: always use the names listed under "Names the skills look for" in `00_system/conventions.md`, which may be translated.

## 2. Decide what to save

Take what the user asked you to keep. If they said only "remember this" after a longer conversation, pick the durable parts: decisions and their reasons, facts about people and projects, preferences, commitments. Apply "What counts as worth keeping" from `conventions.md`. Leave out your own suggestions unless the user adopted them, and then record their decision, not your reasoning.

## 3. Write

The user asked you to save it, so write without a second confirmation. Read each target file first if it exists. Only ask when the destination is genuinely unclear (two files fit equally well), and then with the two options.

- Add to existing files; never rewrite or reorder what is there. Keep the file's structure and language. An addition to an existing note starts with today's date, as `conventions.md` describes.
- A new file follows the naming in `conventions.md`. Link it to related notes with `[[file-name]]`, and add a link back from the most related existing note.
- A contradiction goes to `00_system/tensions.md` in the format given there. The existing text stays.
- Something unfinished with a clear closing criterion goes into the Open loops table of today's daily note, with today as open-since date. If today's note does not exist yet, create it and copy the open rows from the newest previous note with their original dates.

## 4. Close

Append one line to `00_system/log.md` in the format from `conventions.md`, actor `capture`. Tell the user in one line per file what you wrote where, and name any tension you logged. They correct anything in one sentence.
