---
name: weekly-review
description: Weekly routine for the user's context OS. Use when the user says "weekly review", "wochenreview", "wöchentlicher Durchlauf", "OS aufräumen", "check my OS", "integrity check", "integritäts-check", or when a scheduled weekly run starts. Forces a decision on every open loop older than seven days, writes the weekly rollup, surfaces open tensions, checks the structure for dead links and drift, and proposes new folders only when the material for them exists. Requires an OS set up with os-setup.
---

# Weekly review

A short, decisive pass once a week. The open-loop decisions in step 2 are the point of this skill; everything else keeps the OS tidy. Talk to the user and write into the OS in the OS language that `AGENTS.md` names. The section, column and status names in this skill are the English defaults: always use the names listed under "Names the skills look for" in `00_system/conventions.md`, which may be translated.

## 0. Find the OS

The OS is the folder that contains an `AGENTS.md` with the line `shared-context-plugin` next to a folder `00_system`. If you cannot reach it, say so and stop. Read `AGENTS.md` and `00_system/conventions.md` first.

## 1. Read the week

Read this week's daily notes in `60_daily/`, the newest one completely, and the previous weekly rollup `YYYY-Www.md` if there is one. Count the loops opened this week (new rows) against the loops closed (Closed today sections). If daily notes are missing, say the count is incomplete instead of estimating.

## 2. Decide every loop older than seven days

Take the Open loops table of the newest daily note. Every row whose open-since date is more than seven days ago gets exactly one of four outcomes:

| Outcome | Meaning | What happens to the row |
|---|---|---|
| Done | It is finished. | Moves to Closed today. |
| Dated | It gets a real date to start on it. | If the user keeps a task list or calendar, it goes there and leaves the table. Otherwise it stays with `start DD.MM.` in the Owner column and is not forced again before that date. |
| Delegated | Someone else owns it. | Stays with `<name>, check DD.MM.` in the Owner column and is not forced again before that date. |
| Dropped | It is deliberately let go. | Moves to Closed today with one line why. Dropping is a healthy outcome, not a failure. |

"Still open" is not an outcome. If you are about to write it, you are not done with this step.

**Check before you ask.** If the row's "What closes it" names something you can look up (a file, a note, an entry), look. If it exists, record the row as Done, note that it was stale, and do not ask. If part of it exists, say which part is missing and propose a narrower row.

**Ask one item at a time, oldest first.** If your environment offers choice buttons or cards, use one card per row with the four outcomes always in the same order: Done, Dated, Delegated, Dropped. Put a proposed value into the option where one is needed ("Dated: start Mon 21.12.", "Delegated: Anna, check 18.12."), so one click settles it. Mark your recommendation and give the reason in one short line. Without buttons, ask in plain text with the four numbered options.

Rows younger than seven days are listed in the rollup but not forced.

## 3. Tensions

List every open entry in `00_system/tensions.md`. For each one the user wants to settle now, ask which is true: the existing text, the new input, both (they answer different questions), or decide later on a named date. Write the decision into the curated file the tension points at, then move the entry to Resolved with the decision and date.

## 4. Structure check

Check and report, with a proposed fix per finding. Change nothing without the user's go. Measure, then judge: every finding names the number or the files behind it.

**Every week:**

1. **Map drift:** the folders in the map in `AGENTS.md` against the real top-level folders. A folder the map marks as created when needed is no finding while it does not exist.
2. **Dead links:** `[[links]]` that point to no existing file, with the file they are in.
3. **Empty folders and orphans:** empty folders, and notes with no link in or out.
4. **Naming:** files and folders that break the naming in `conventions.md`.
5. **Rollup completeness:** every finished week since setup has a `60_daily/YYYY-Www.md`, and its second line reads `Status: complete`. A rollup still on `decisions pending` after the following Tuesday is a finding: propose to run its decisions now instead of a new review. A missing rollup is a finding too.
6. **Files in the OS:** every file in the OS that is not `.md` or `.csv`, except an image that a note explains. Propose moving it to the files folder next to the OS (`conventions.md`, "Text in the OS, files next to it"), and for a file that is a source of knowledge, a note with its facts and the link.
7. **Unasked structure:** folders, files or tag systems that were added without being in the map of `AGENTS.md` or in `conventions.md`. Propose to add them to both or to move their content into the existing folders.

**In the first weekly review of each month, also ask whether the structure still fits:**

8. **Too full:** a folder with more than about 30 files on one level, or a group of files that share a name part (the same company, person or topic). Propose a subfolder or a new top-level folder. Typical candidates: `15_clients/` (one folder per client), `30_areas/` (ongoing responsibilities without an end), `40_resources/` (reusable templates and references).
9. **Too long:** a note of more than about 400 lines, or one with dated additions over many months. Propose splitting it (by year or by sub-topic) with links between the parts.
10. **Misfiled:** the same kind of note landing again and again where `conventions.md` does not put it (for example client meetings in `50_notes/`). Propose a new row in "Where things go", or a new folder if item 8 also applies.
11. **Dead:** a project or folder nobody touched for 90 days. Propose moving it to `90_archive/`. Daily notes older than a quarter go there too; weekly rollups stay.

**Change one step at a time, never the whole structure.** Propose at most one structural change per week, even when several findings point the same way; list the others for the coming weeks. Never propose replacing the structure as a whole: it breaks every habit and every reference at once, which is how systems like this get abandoned. When the user agrees to a change, make it, keep `[[links]]` working (they go by file name, so moving is safe; renaming a file needs its links updated), add new folders to the map in `AGENTS.md` and to "Where things go" in `conventions.md`, and log it.

**Structure check on its own.** When the user only asks to check the OS ("check my OS", "integrity check", "ist mein OS sauber"), run step 0 and this step 4, report the findings with a proposed fix each, log one line with actor `weekly-review (structure check)`, and stop. No rollup, no loop decisions.

## 5. Write the rollup

Write `60_daily/YYYY-Www.md` (ISO week). Second line:

- `Status: complete, decided YYYY-MM-DD` when step 2 ran with the user, or
- `Status: decisions pending, N rows due, as of YYYY-MM-DD` when nobody was there to decide.

Then: what closed this week, the outcome and reason for every forced loop, opened against closed, open tensions, and the structure findings. If opened has exceeded closed for several weeks running, say so plainly: it means more is being taken on than finished.

**A scheduled run without the user** does steps 1, 3 (listing only), 4 and 5, and in step 2 only the check-before-you-ask part. The rollup gets the pending status line and the due rows by name with their open-since date, no arguments for or against. When the user next turns up, go straight to the decisions, complete the same file and change the status line. Do not write a new file.

## 6. Update the newest daily note

Rows that came out Done, Dated (moved to a task list) or Dropped leave the Open loops table, each with a line in Closed today naming the outcome and this rollup. Rows that stay keep their original open-since date. Skipping this step undoes the review: the next daily note would copy the decided rows back in.

## 7. Log

Append one line to `00_system/log.md` in the format from `conventions.md`, actor `weekly-review`. Tell the user in a few lines: what was decided, open tensions, structure findings.
