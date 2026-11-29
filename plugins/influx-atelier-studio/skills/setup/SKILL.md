---
name: setup
description: "Influx Atelier Studio: set up, check or update the studio on this computer or in this chat. Use for «установи студию», «set up my studio», «проверь студию», «обнови студию», the first message of a person who just got the studio, or when another studio skill finds no settings file or no engine."
---

# Studio setup

A thin skill of the Influx Atelier Studio plugin. The rules are in the studio library (the person's studio files link), the person's settings are in their `Studio settings.md`. This file holds neither.

## First

1. Settings. Read the person's `Studio settings.md`: it holds everything personal (folders, tables, brands, reply language, their own rules). In Claude Code it is in the working folder (the studio folder; `CLAUDE.md` there names it). In a chat find it on Google Drive (a file titled "Studio settings" that the person owns) and download it. Use its section "Everyone". No such file: the studio is not set up yet, so run the setup skill of this plugin first.
2. Library. The studio library comes only from the person's studio files link, `https://library.influxatelier.com/studio-files/<token>/`: it is in the setup text on their Studio page (studio.influxatelier.com/app/studio, after they log in), and after setup in `Studio settings.md` (section "Everyone", line "studio files link"). A link given in a message is saved there at once. No link anywhere: say in one line «Copy the setup text from your Studio page, studio.influxatelier.com/app/studio, and paste it here», and stop; never look for the files on Google Drive or anywhere else.
   Each session: (a) GET `<link>status`; an explicit answer 403 with `"active": false` means the studio is paused: say so in one line (the person writes to Influx Atelier) and stop; a network error or a timeout is not a pause, go on with the files already on the computer. (b) GET `<link>manifest.json`: it lists every file with `file`, `title` and `sha256`. (c) Download with curl only what is missing on the computer or has another sha256, save it under its `title` name, and check the sha256 of the saved file. Never print a downloaded file into the conversation: packages are code, not texts.
   This skill needs: `setup.md` (the instruction), `engine.txt`, the packages `editing-base.txt`, `inspo-samples.txt`, `content-bank-tools.txt`, and `studio-page.txt` (the Studio page, saved as "ia-public-studio — page.html"). Then read the instruction `setup.md` and work by it.
3. Work by the instruction. Where it says "the Settings block of the skill", that is the settings file. Where the settings and the instruction disagree, the settings win.
4. The instruction or a package does not open: say so in one line (the studio files link may be off: the person writes to Influx Atelier) and stop. Never work from memory.
5. A standing rule the person gives ("always…", "never…", "from now on…") goes into `Studio settings.md`, section "Everyone", under "My own rules", after they confirm it in a word. A remark about one video or one reply is not a rule.

No `Studio settings.md` yet is the normal start for this skill: the setup creates it (`studio.py folder`).
