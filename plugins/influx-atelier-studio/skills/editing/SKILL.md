---
name: editing
description: "Influx Atelier Studio: making a video. Use for a reel from a sample or from a reference, a slideshow cut to music, a talking head: «смонтируй», «сделай ролик», «make a video», «go» on a video in the Studio, notes on a draft. Never starts with the video: options first, the video after the person's go."
---

# Editing

A thin skill of the Influx Atelier Studio plugin. The rules are in the library on Google Drive, the person's settings are in their `Studio settings.md`. This file holds neither.

## First

1. Settings. Read the person's `Studio settings.md`: it holds everything personal (folders, brands, reply language, their own rules). In Claude Code it is in the working folder (the studio folder; `CLAUDE.md` there names it). In a chat find it on Google Drive (a file titled "Studio settings" that the person owns) and download it. Use its sections "Everyone" and "Editing". No such file: the studio is not set up yet, so run the setup skill of this plugin first.
2. Library. The editing library is one package on Google Drive: "ia-public-editing — base.txt" `13vKXJtBcazEtlh5neilwEMZqamAjSyaV`. At the start of the session run the studio engine, `studio.py ready`, as the setup skill of this plugin says (a second when nothing changed): it unpacks it into `~/.ia-studio/ia-editing` and prints the python to use for every command. Never open a package with a read action and never print it into the conversation. The library files are shared with the person, so they sit under "Shared with me", not in their My Drive: take each one by the id given here. If an id does not open, look for the exact file name among the files shared with them (sharedWithMe = true), never in My Drive.
   Studio files link. When the person's message or `Studio settings.md` (section "Everyone", line "studio files link") has a link like `https://library.influxatelier.com/studio-files/<token>/`, the library comes from that link, not from Google Drive. A link given in a message is saved into `Studio settings.md` at once. Each session: (a) GET `<link>status`; an explicit answer 403 with `"active": false` means the studio is paused: say so in one line (the person writes to Influx Atelier) and stop; a network error or a timeout is not a pause, go on with the files already on the computer. (b) GET `<link>manifest.json`: it lists every file with `file`, `title` and `sha256`. (c) Download with curl only what is missing on the computer or has another sha256, save it under its `title` name, and check the sha256 of the saved file. Never print a downloaded file into the conversation. Here the files are: the package `editing-base.txt`. Only when there is no such link use the Google Drive ids above.
3. Read `~/.ia-studio/ia-editing/README.md` and work by it. Where it says "the Settings block of the skill", that is the settings file. Where the settings and the README disagree, the settings win.
4. The order of work is fixed: never the video first. Options and choices in the Studio, then the video, each step after the person's go.
5. A package does not download or unpack: say so in one line (access to the library may be missing: the person writes to Influx Atelier) and stop. Never work from memory.
6. A standing rule the person gives ("always…", "never…", "from now on…") goes into `Studio settings.md`, section "Editing", under "My own rules", after they confirm it in a word. A note on one video is not a rule.
7. A reel from a sample is editing; making the sample itself is the inspo skill of this plugin.
