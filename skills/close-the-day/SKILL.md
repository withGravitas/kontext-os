---
name: close-the-day
description: Evening routine for the user's context OS. Use when the user says "close the day", "end of day", "feierabend", "tagesabschluss", "schließ den Tag ab", "schlussstrich", or when a scheduled evening run starts. Goes through the day's conversations, writes what is worth keeping into the right files, updates the open loops in the daily note and gives a short stand for tomorrow. Requires an OS set up with os-setup.
---

# Close the day

The evening pass that keeps the OS current without the user having to remember to save things during the day. Follow the steps in order. Talk to the user and write into the OS in the OS language that `AGENTS.md` names. The section, column and status names in this skill are the English defaults: always use the names listed under "Names the skills look for" in `00_system/conventions.md`, which may be translated.

## 0. Find the OS

The OS is the folder that contains an `AGENTS.md` with the line `shared-context-plugin` next to a folder `00_system`. If you cannot reach it, say so in one sentence and stop: this routine writes files and has nothing to work on without them. Read `AGENTS.md` and `00_system/conventions.md` first.

## 1. Collect the day

Go through these sources in this order. The first two work on every platform and in a scheduled run; they are the backbone of this step.

1. **The log.** Read today's lines in `00_system/log.md`. Every session that wrote to the OS today, from any project or assistant, left a line naming the files it wrote. Read the dated additions from today in those files.
2. **Changed files.** List every file in the OS whose modification date is today, including files the user edited by hand. With a shell: `find <os> -type f -name '*.md' -newermt "$(date +%F)"` (on Windows: `Get-ChildItem -Recurse -Filter *.md | Where-Object LastWriteTime -ge (Get-Date).Date`). Without a shell, use whatever file listing with dates your environment offers. In each changed file, read the additions that start with today's date; in a new file, read all of it. A changed file without a dated addition: read it and compare it with what the log says, and treat what you cannot place as a change the user made by hand.
3. **Conversations.** If your environment lets you list or search this user's past conversations, list today's. Say which scope you can see (for example "conversations in this project"), because conversations outside that scope are invisible to you. Read the ones that are not small talk and whose content is not already covered by sources 1 and 2.
   If you cannot list past conversations, say so plainly and ask the user which conversations today mattered and what came out of them. Never reconstruct conversations from a general memory of the user and present that as today's record.
4. **The user.** If the user is present, ask one question: "Anything from today I should know that is not in the OS yet?" Accept "no".

Together these feed "What happened" in the daily note, the items to save in step 2 and the candidates for new open loops in step 3.

## 2. Save what is worth keeping

Apply the same logic as capture: pick the durable parts by "What counts as worth keeping" in `conventions.md`, find the target file by "Where things go", read it, and write. This step runs the same with or without the user present.

- Add to existing files or create new ones; never rewrite or delete what is there. An addition to an existing note starts with today's date, as `conventions.md` describes.
- Write only what the source shows: what the user said or decided, what a document states. Your own conclusions stay out.
- A contradiction with existing text goes to `00_system/tensions.md`; the existing text stays.
- Keep a list of what you wrote where; step 4 reports it, so the user can correct anything in one sentence.

## 3. Update the daily note

Work on today's `60_daily/YYYY-MM-DD.md`. If the newest daily note is older than yesterday (a missed evening), cover the days in between too: read the log and changed files since that note's date in step 1, and write "What happened" for each missed day into its own daily note before today's. If it does not exist, create it with the shape from `conventions.md` and copy every row of the Open loops table from the newest previous daily note, keeping the original open-since dates.

- **What happened:** a few sentences on what actually happened today and what came out of it.
- **Closed today:** move every loop that really ended here, with one line on how. A loop is closed when the thing in "What closes it" exists, not when there was progress. Where you can check (a file, a note, a message), check before you move it.
- **New rows:** add what today left unfinished and would otherwise be forgotten, with today as open-since date. Every new row names the specific thing that closes it. Leave a candidate out when nobody can say what closes it, or when the next move belongs to someone else or is already covered by a calendar entry or task. New rows are candidates until the user confirms them: with the user present, ask in one round (one card per row if your environment has cards: add as row, already done, leave out). In a scheduled run, list them in the daily note under "Candidates" with the proposed "What closes it", and ask at the start of the next conversation.
- Merge, never overwrite. Do not delete a line the user wrote by hand. Do not restate a loop that is already in the table.

Before you finish, check the note against itself: no row may be in Closed today and in the Open loops table at the same time.

## 4. Stand for tomorrow

Tell the user, briefly:

- what you wrote and where, one line per file,
- open tensions they should decide,
- every open loop now older than seven days, by name, because the weekly review will force a decision on it.

## 5. Log

Append one line to `00_system/log.md` in the format from `conventions.md`, actor `close-the-day`.
