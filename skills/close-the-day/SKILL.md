---
name: close-the-day
description: Evening routine for the user's context OS. Use when the user says "close the day", "end of day", "feierabend", "tagesabschluss", "schlussstrich", or when a scheduled evening run starts. Goes through the day's conversations, writes what is worth keeping into the right files, updates the open loops in the daily note and gives a short stand for tomorrow. Requires an OS set up with os-setup.
---

# Close the day

The evening pass that keeps the OS current without the user having to remember to save things during the day. Follow the steps in order. Talk to the user in their language.

## 0. Find the OS

The OS is the folder that contains an `AGENTS.md` with the line `shared-context-plugin` next to a folder `00_system`. If you cannot reach it, say so in one sentence and stop: this routine writes files and has nothing to work on without them. Read `AGENTS.md` and `00_system/conventions.md` first.

## 1. Collect the day

The day's material is in three places. Go through all three.

1. **Conversations.** If your environment lets you list or search this user's past conversations, list today's. Say which scope you can see (for example "conversations in this project"), because conversations outside that scope are invisible to you. Open the ones that are not small talk and read them. Skip conversations whose content is already in the log (a `capture` line today for the same topic).
   If you cannot list past conversations, say so plainly and ask the user which conversations today mattered and what came out of them. Never reconstruct conversations from a general memory of the user and present that as today's record.
2. **Files.** Files in the OS changed today (check modification dates if you can) and today's lines in `00_system/log.md`.
3. **The user.** Ask one question: "Anything from today I should know that did not happen in a chat?" Accept "no".

## 2. Save what is worth keeping

Apply the same logic as capture: pick the durable parts by "What counts as worth keeping" in `conventions.md`, find the target file by "Where things go", read it, and write. This step runs the same with or without the user present.

- Add to existing files or create new ones; never rewrite or delete what is there.
- Write only what the source shows: what the user said or decided, what a document states. Your own conclusions stay out.
- A contradiction with existing text goes to `00_system/tensions.md`; the existing text stays.
- Keep a list of what you wrote where; step 4 reports it, so the user can correct anything in one sentence.

## 3. Update the daily note

Work on today's `60_daily/YYYY-MM-DD.md`. If it does not exist, create it with the shape from `conventions.md` and copy every row of the Open loops table from the newest previous daily note, keeping the original open-since dates.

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
