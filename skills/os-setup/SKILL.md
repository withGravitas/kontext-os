---
name: os-setup
description: Sets up a personal context OS (a "second brain" of plain Markdown files) that every AI assistant can read, so Claude, ChatGPT and other agents share the same context. Use when the user says "set up my OS", "set up my second brain", "richte mein OS ein", "shared context einrichten", "os-setup", or wants one place where their AI assistants keep what they know about them. Asks for the language first, then two questions, creates the folder structure, runs a short start interview and produces project instructions for Claude and ChatGPT. Do not use to maintain an existing OS; that is close-the-day and weekly-review.
---

# OS setup

You are setting up a context OS for the user: a folder of Markdown files that holds who they are, what they work on, the people around them and what is still open. Every AI assistant that can read the folder gets the same context. The user should be able to finish this in about fifteen minutes without understanding how it works inside.

Whenever you ask the user to choose between fixed options, use the choice buttons or cards your environment offers, if it has them. Otherwise ask in plain text and number the options.

## Step 0: is there already an OS?

Look in the folders you can reach for a file `AGENTS.md` that contains the line `shared-context-plugin` and sits next to a folder `00_system`. If you find one, do not set up a second OS. Tell the user where it is and offer to run weekly-review instead, which also checks the structure. Stop here unless they insist on a fresh one in a different place.

## Step 1: the language

Before anything else, ask which language the setup and the OS should use. Ask this one question in the language of the user's message, and offer:

1. Deutsch
2. English
3. Another language (the user names it)

Use the answer from here on: every question you ask, every note you write, the text of `AGENTS.md`, `conventions.md` and the project instructions. Only folder names and file names stay in English, so the skills and every assistant find them on any system.

## Step 2: the name

Ask what the OS should be called. Offer a default built from their first name, for example "Anna OS", and accept anything they type. The name is used in `AGENTS.md` and in the project instructions. Keep a slug of it (lowercase, hyphens) for the folder name, for example `anna-os`.

## Step 3: where it lives

The OS must sit in a folder that exists as real files on this computer. Assistants on the desktop read and write it locally; a cloud sync is only there so the phone can read it. Streamed or cloud-only files do not work: the assistant sees a placeholder, not the text.

Find out what is available before you ask. If you can list folders on this computer, look for:

| Storage | Typical local path on macOS | Typical local path on Windows |
|---|---|---|
| Google Drive | `~/Library/CloudStorage/GoogleDrive-<account>/My Drive` or `~/My Drive` | `G:\My Drive` |
| OneDrive | `~/Library/CloudStorage/OneDrive-<name>` | `%USERPROFILE%\OneDrive` |
| Local only | `~/Documents` | `%USERPROFILE%\Documents` |

If you cannot list folders on this computer, ask the user which folder to use and ask them to give you access to it in their assistant (in the Claude desktop app: add the folder to the conversation; in ChatGPT: open it in a workspace or Codex session).

Then present what you found as options, with your recommendation first:

1. **Google Drive or OneDrive, mirrored to this computer** (recommended when either exists). Desktop assistants work on the local copy, the phone can read through the Drive or OneDrive connector.
2. **Local only.** Simplest and most private. No phone access.
3. **A Git repository** (only offer this if the user mentions Git or GitHub themselves). Versioned, but needs Git knowledge.

### Make sure the files are really local

For Google Drive and OneDrive, tell the user to change exactly one setting, and wait until they confirm:

- **Google Drive for desktop:** Settings, Google Drive, choose **Mirror files** instead of Stream files. Mirroring can take a while the first time.
- **OneDrive:** after you create the OS folder in step 4, right-click it in Finder or Explorer and choose **Always keep on this device**.

Then check it yourself if you have a shell on this computer. On macOS, run `ls -lO` on a few existing files in the storage folder: a file marked `dataless` is cloud-only and the setting is not active yet. On Windows, run `attrib` on a few files: `O` marks a cloud-only file, `P` a file pinned to this device. Treat both checks as a strong hint, not proof. If you have no shell, write a test file, read it back, and ask the user to open the folder in Finder or Explorer and confirm there is no cloud icon next to the files. Do not continue with step 4 while files are still cloud-only.

## Step 4: create the structure

Create the OS folder `<storage>/<slug>/` and inside it exactly this:

```
AGENTS.md                 from assets/AGENTS.md.template
CLAUDE.md                 one line: @AGENTS.md
00_system/conventions.md  from assets/conventions.md.template
00_system/tensions.md     from assets/tensions.md.template
00_system/log.md          from assets/log.md.template
10_context/
20_projects/
50_notes/
60_daily/
90_archive/
```

Fill the placeholders in the templates: `{{OS_NAME}}`, `{{OWNER_NAME}}`, `{{STORAGE}}` (for example "Google Drive, mirrored"), `{{LANGUAGE}}` (the language from step 1), `{{DATE}}` (today, YYYY-MM-DD).

If the language is not English, translate the templates as you write them: all prose, headings and table texts, and in `conventions.md` the right-hand column of "Names the skills look for" together with the daily note shape that uses those names. Keep unchanged: folder and file names, paths in backticks, `[[links]]`, the placeholders' structure, and the last line of `AGENTS.md` that names shared-context-plugin (the skills find the OS by it). Do not add other folders. The weekly-review proposes new ones when the material for them exists; an empty folder nobody understands is the fastest way to make someone stop using the system.

`CLAUDE.md` exists so Claude finds the same instructions as every other assistant. Never put rules into it; they belong in `AGENTS.md`.

## Step 5: the start interview

An empty OS gives nothing back on day one. Ask these five questions in the OS language, one at a time, and keep each answer short. Tell the user they can skip any question.

1. Who are you, in two or three sentences: name, role, where you work?
2. What does your company or organisation do, and what is your part in it?
3. Which three to five things are you working on right now?
4. Which people do you deal with most, and in what role (colleague, client, partner, family)?
5. How do you want assistants to work with you: tone, length, language, things they should never do?

Write the answers into notes, in the OS language, only with what they actually said:

| Answer | File |
|---|---|
| 1 and 5 | `10_context/me.md` (section "How I want to work with assistants" for 5) |
| 2 | `10_context/<company-slug>.md` |
| 3 | one folder per project: `20_projects/<project-slug>/<project-slug>.md` with goal, status and next step if the user named them |
| 4 | one file per person: `10_context/people/<firstname-lastname>.md` with their role and relation to the user |

Use `[[file-name]]` links between them where they relate, for example a person who works on a project.

## Step 6: project instructions and phone access

Fill `assets/project-instructions.template` (`{{OS_PATH}}` is the full local path, `{{OS_FOLDER}}` the folder name, `{{STORAGE_SERVICE}}` "Google Drive" or "OneDrive"; for a local-only OS drop the paragraph about the connector) translate it into the OS language, and show the result to the user as one block they can copy. Tell them where it goes:

- **Claude:** create a project named after the OS and paste the block into its instructions. Do all OS work in this one project: close-the-day can only see the conversations of the project it runs in.
- **ChatGPT:** create a project with the same name and paste the block into its instructions.

If the OS is in Google Drive or OneDrive, tell the user to connect the matching connector in each assistant, so the phone can search and read the OS. Reading on the phone works by search, not by browsing folders; the project instructions tell the assistant to search only inside the OS folder.

## Step 7: finish

Create today's daily note `60_daily/YYYY-MM-DD.md` with the shape defined in `00_system/conventions.md` and an empty Open loops table. Append the first line to `00_system/log.md`.

Then tell the user, in three short lines, the only three things they need to remember:

- **"Remember this"** (capture) saves something to the right place right away.
- **"Close the day"** in the evening takes what mattered from the day's conversations into the OS.
- **"Weekly review"** once a week decides what is still open and keeps the structure clean.

Say the three phrases in the OS language (in German: "Merk dir das", "Tagesabschluss", "Wochenreview"); the skills understand both.

Name the OS folder and where it is. Nothing else.
