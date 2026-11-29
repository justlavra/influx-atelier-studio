---
name: content-bank
description: "Influx Atelier Studio: the person's own photos and videos. Use when new files land in their Content bank («залила», «uploaded», «новые клипы»), for labeling them into the catalog, previews, splitting long videos into moments, and for finding footage («найди в контент-банке», «find clips of…»)."
---

# Content bank

A thin skill of the Influx Atelier Studio plugin. The rules are in the library on Google Drive, the person's settings are in their `Studio settings.md`. This file holds neither.

## First

1. Settings. Read the person's `Studio settings.md`: it holds everything personal (folders, tables, brands, reply language, their own rules). In Claude Code it is in the working folder (the studio folder; `CLAUDE.md` there names it). In a chat find it on Google Drive (a file titled "Studio settings" that the person owns) and download it. Use its sections "Everyone" and "Content bank". No such file: the studio is not set up yet, so run the setup skill of this plugin first.
2. Instruction. Download "ia-public-content-bank — instruction.md" (Google Drive id `1d18p8VLf27fqNwD7N2qo6ilCbtfsKVPn`) with the Google Drive connector's download action (download file content by id) and read the saved file. Get it again in every new session: it gets updated. The library files are shared with the person, so they sit under "Shared with me", not in their My Drive: take each one by the id given here. If an id does not open, look for the exact file name among the files shared with them (sharedWithMe = true), never in My Drive.
   Tools. The work needs the studio engine: at the start of the session run `studio.py ready` as the setup skill of this plugin says (a second when nothing changed) and use the python it prints. [bank tools] is the package "ia-public-content-bank — tools.txt" (Google Drive id `1ucAVzzqtccaVZDgcr87BEAq6qh9lOUBH`); the engine unpacks it into `~/.ia-studio/ia-content-bank`. Never open a package with a read action and never print it into the conversation: packages are code, not texts.
3. Work by the instruction. Where it says "the Settings block of the skill", that is the settings file. Where the settings and the instruction disagree, the settings win.
4. The instruction or a package does not open: say so in one line (access to the library may be missing: the person writes to Influx Atelier) and stop. Never work from memory.
5. A standing rule the person gives ("always…", "never…", "from now on…") goes into `Studio settings.md`, section "Content bank", under "My own rules", after they confirm it in a word. A remark about one video or one reply is not a rule.
