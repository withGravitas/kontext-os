# shared-context-plugin

Your AI assistants each keep their own memory. Claude knows one part of your work, ChatGPT another, and every new tool starts from zero. This plugin gives them one shared context instead: a folder of plain Markdown files on your computer that every assistant reads first and keeps current.

We built it at [Gravitas](https://withgravitas.de) from the system we run our own company on, reduced to four skills and one folder.

## What you get

| Skill | Say | What happens |
|---|---|---|
| `os-setup` | "Set up my OS" | Three questions (language, name, storage), the folder structure, a five-question start interview that writes your first notes, the personal and project instructions for Claude and ChatGPT, and the scheduled evening and weekly runs. |
| `capture` | "Remember this" | Saves something to the right file right away, after you confirm. |
| `close-the-day` | "Close the day" | Reads what changed in the OS today (the log and file dates) and today's conversations, saves what is worth keeping, updates your open loops. |
| `weekly-review` | "Weekly review" | Gets a decision on every open loop older than seven days (done, dated, delegated, dropped) and checks the structure. |

## How it works

`os-setup` creates this folder:

```
AGENTS.md          the entry point every assistant reads first
CLAUDE.md          points Claude to AGENTS.md
00_system/         conventions, log, open contradictions
10_context/        you, your company, the people around you
20_projects/       work with a goal and an end
50_notes/          meetings, decisions, research (created when needed)
60_daily/          today's open loops and the weekly rollups
90_archive/        finished work (created when needed)
```

`AGENTS.md` is an open convention that Claude, ChatGPT/Codex, Cursor and other agents read. The rules in it apply to every assistant: the folder is the single source of truth, assistants add and report what they wrote, contradictions go to an open list in `00_system/` for you to decide, every change leaves a line in the log.

The OS holds text only; PDFs, Office files and images go into a files folder next to it, and a file that matters gets a short note with its facts. The weekly review proposes a new folder (for clients, areas or resources) once there is material for it.

## Requirements

- An assistant that can work with files on your computer: the Claude desktop app with a folder added to the conversation, or the ChatGPT desktop app with Codex.
- A folder whose files are stored on this computer. Google Drive (set to "Mirror files") and OneDrive (folder set to "Always keep on this device") both work and let you read the OS on your phone through the Drive or OneDrive connector. A local folder works too; the OS is then available on this computer only.

## Install

**Claude desktop app**

[Download the plugin file](https://github.com/withGravitas/shared-context-plugin/releases/latest/download/shared-context-plugin.plugin) (always the newest version) and upload it in the app's plugin settings.

**Claude Code**

```
/plugin marketplace add withGravitas/shared-context-plugin
/plugin install shared-context-plugin@withgravitas
```

**ChatGPT / Codex**

```
codex plugin marketplace add withGravitas/shared-context-plugin
```

Install "Shared context" from the plugin directory in the ChatGPT desktop app.

In either assistant, start with "Set up my OS".

## Known limits

- Conversation history: `close-the-day` reads the day's conversations where the assistant can list them. In Claude that is the conversations of the project it runs in, so keep your OS work in one project. Elsewhere, `close-the-day` asks you which conversations mattered.
- Phone: On the phone, assistants find OS files by search through the Drive or OneDrive connector and read them. Assistants write to the OS from the computer.

## License

MIT. Made by [Gravitas](https://withgravitas.de), Hamburg.
