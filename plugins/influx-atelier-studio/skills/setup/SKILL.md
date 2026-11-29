---
name: setup
description: "Influx Atelier Studio: set up, check or update the studio on this computer or in this chat. Use for «установи студию», «set up my studio», «проверь студию», «обнови студию», the first message of a person who just got the studio, or when another studio skill finds no settings file or no engine."
---

# Studio setup

A thin skill of the Influx Atelier Studio plugin. The rules are in the library on Google Drive, the person's settings are in their `Studio settings.md`. This file holds neither.

## First

1. Settings. Read the person's `Studio settings.md`: it holds everything personal (folders, tables, brands, reply language, their own rules). In Claude Code it is in the working folder (the studio folder; `CLAUDE.md` there names it). In a chat find it on Google Drive (a file titled "Studio settings" that the person owns) and download it. Use its section "Everyone". No such file: the studio is not set up yet, so run the setup skill of this plugin first.
2. Instruction. Download "ia-public-setup — instruction.md" (Google Drive id `1tkipXyGLgwnotGJDUNwsMElryiVVcOJa`) with the Google Drive connector's download action (download file content by id) and read the saved file. Get it again in every new session: it gets updated. The library files are shared with the person, so they sit under "Shared with me", not in their My Drive: take each one by the id given here. If an id does not open, look for the exact file name among the files shared with them (sharedWithMe = true), never in My Drive.
   Library files for the setup (Google Drive ids): [engine] "ia-public-studio — engine.txt" `1DvTpx7057ouMFyT-9lsIKPWnAhtw7dKo`; [packages]: "ia-public-editing — base.txt" `13vKXJtBcazEtlh5neilwEMZqamAjSyaV`, "ia-public-inspo — samples.txt" `1YV9qeeyYOrQ4F9uiY-nhpT-fspZfLb-m`, "ia-public-content-bank — tools.txt" `1ucAVzzqtccaVZDgcr87BEAq6qh9lOUBH`; [studio page] "ia-public-studio — page.html" `1a0eGLefbUobjACswRriDoxuf7bI2j47r` (see "The first publish of the person's own Studio" in the Studio instruction). Never open them with a read action and never print them: they are packages.
   Studio files link. When the person's message or `Studio settings.md` (section "Everyone", line "studio files link") has a link like `https://library.influxatelier.com/studio-files/<token>/`, the library comes from that link, not from Google Drive. A link given in a message is saved into `Studio settings.md` at once. Each session: (a) GET `<link>status`; an explicit answer 403 with `"active": false` means the studio is paused: say so in one line (the person writes to Influx Atelier) and stop; a network error or a timeout is not a pause, go on with the files already on the computer. (b) GET `<link>manifest.json`: it lists every file with `file`, `title` and `sha256`. (c) Download with curl only what is missing on the computer or has another sha256, save it under its `title` name, and check the sha256 of the saved file. Never print a downloaded file into the conversation. Here the files are: `setup.md` (the instruction), `engine.txt`, the packages `editing-base.txt`, `inspo-samples.txt`, `content-bank-tools.txt`, and `studio-page.txt` (the Studio page, saved as "ia-public-studio — page.html"). Only when there is no such link use the Google Drive ids above.
3. Work by the instruction. Where it says "the Settings block of the skill", that is the settings file. Where the settings and the instruction disagree, the settings win.
4. The instruction or a package does not open: say so in one line (access to the library may be missing: the person writes to Influx Atelier) and stop. Never work from memory.
5. A standing rule the person gives ("always…", "never…", "from now on…") goes into `Studio settings.md`, section "Everyone", under "My own rules", after they confirm it in a word. A remark about one video or one reply is not a rule.

No `Studio settings.md` yet is the normal start for this skill: the setup creates it (`studio.py folder`).
