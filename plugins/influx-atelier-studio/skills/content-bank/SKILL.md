---
name: content-bank
description: "Influx Atelier Studio: the person's own photos and videos. Use when new files land in their Content bank («залила», «uploaded», «новые клипы»), for labeling them into the catalog, previews, splitting long videos into moments, and for finding footage («найди в контент-банке», «find clips of…»)."
---

# Content bank

A thin skill of the Influx Atelier Studio plugin. The rules are in the studio library (the person's studio files link), the person's settings are in their `Studio settings.md`. This file holds neither.

## First

1. Settings. Read the person's `Studio settings.md`: it holds everything personal (folders, tables, brands, reply language, their own rules). In Claude Code it is in the working folder (the studio folder; `CLAUDE.md` there names it). In a chat find it on Google Drive (a file titled "Studio settings" that the person owns) and download it. Use its sections "Everyone" and "Content bank". No such file: the studio is not set up yet, so run the setup skill of this plugin first.
2. Library. The studio library comes only from the person's studio files link, `https://library.influxatelier.com/studio-files/<token>/`: it is in the setup text on their Studio page (studio.influxatelier.com/app/studio, after they log in), and after setup in `Studio settings.md` (section "Everyone", line "studio files link"). A link given in a message is saved there at once. No link anywhere: say in one line «Copy the setup text from your Studio page, studio.influxatelier.com/app/studio, and paste it here», and stop; never look for the files on Google Drive or anywhere else.
   Each session: (a) GET `<link>status`; an explicit answer 403 with `"active": false` means the studio is paused: say so in one line (the person writes to Influx Atelier) and stop; a network error or a timeout is not a pause, go on with the files already on the computer. (b) GET `<link>manifest.json`: it lists every file with `file`, `title` and `sha256`. (c) Download with curl only what is missing on the computer or has another sha256, save it under its `title` name, and check the sha256 of the saved file. Never print a downloaded file into the conversation: packages are code, not texts.
   This skill needs: `content-bank.md` (the instruction) and the package `content-bank-tools.txt`. Then read the instruction `content-bank.md`. The work needs the studio engine: run `studio.py ready --light` (only the part the content bank needs) as the setup skill of this plugin says and use the python it prints; the engine unpacks the tools into `~/.ia-studio/ia-content-bank`.
3. Work by the instruction. Where it says "the Settings block of the skill", that is the settings file. Where the settings and the instruction disagree, the settings win.
4. The instruction or a package does not open: say so in one line (the studio files link may be off: the person writes to Influx Atelier) and stop. Never work from memory.
5. A standing rule the person gives ("always…", "never…", "from now on…") goes into `Studio settings.md`, section "Content bank", under "My own rules", after they confirm it in a word. A remark about one video or one reply is not a rule.
