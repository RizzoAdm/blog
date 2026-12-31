---
title: "Backing up my local AI: what I can download again and what I can't"
date: 2026-12-31T15:00:00-06:00
draft: false
translationKey: "local-ai-backup"
tags:
  - backup
  - restic
  - sqlite
  - python
  - homelab
  - ollama
summary: "My local AI was not in any backup. Now it has one copy a day, on two disks, with less than a minute of services down. And I have already restored that copy to check it."
comments: true
---

When I finished the [home backup series](/blog/posts/home-backup-part-15/), one part was left out on purpose: my local AI. It was on the exceptions list, waiting for a backup of its own. In other words, until now it was not in any backup.

Why not copy the folders along with everything else? Because it has several databases open all the time. Copying a database while it is being written to can produce a corrupted copy, and I would only find out on the day I needed it.

## What I can't download again

The models (the big files that make the AI work) are easy: one command and they are back. What doesn't come back is the rest:

- the memories the agents saved;
- the conversations in Open WebUI (the chat screen I use in the browser);
- the settings, the passwords and the tokens;
- the task history and the agents' results.

That is why I decided not to copy any model, only the list of them.

## How it works

![IMAGE: the three steps of the backup](/blog/images/local-ai-backup/01-etapas.png)

1. **It waits its turn.** If another backup is running, or if an agent is working, it waits.
2. **It stops whatever writes data.** The Telegram bot, the chat, the memory and the task manager go down.
3. **It exports the databases and copies the folders.** The folders go in whole. The only list that exists is the one of what stays out (I learned that in [part 8](/blog/posts/home-backup-part-8/)).
4. **It starts everything again,** even if something goes wrong in the middle.
5. **It checks.** With the services already back, it tests the databases and calculates the fingerprint of every file.
6. **It writes a single file** to the internal disk and reads it back from the disk. Only then does it replace the previous day's file.

When I switch the external disk on, restic (the program behind my file backup) takes this file along, encrypted.

If it fails, I get a message on Telegram. If it works, just one summary a week.

## What almost got left out

Claude wrote the script, and I asked it to check everything again before running it. Two things came up:

- **The Open WebUI secret key.** It is not stored with the data, but inside the container (the "package" the program runs in). A backup of the data folder alone does not get the key. Without it, the conversations come back, but the logins and some connections may have to be set up again.
- **Four small folders** that two tools create by themselves, outside the project. They were not in my documentation.

Claude also told me that one of my folders was going to the cloud every day. I thought that upload was manual, looked on Drive and didn't find it. We checked the log, and there it was, inside another folder. It helped confirm a decision: the AI backup contains passwords, so it **does not go to the cloud**.

## Result

- **53 seconds** with the services down. Of those, 30 were just one of them taking its time to shut down.
- One **1.21 GB** file, with no warnings.
- 11 SQLite databases (a kind of database that is a single file) checked, none with problems.
- I restored the copy on the external disk by typing the password I keep outside the PC. Everything came back identical, file by file.

That last item was the one I most wanted to see. I had the password stored, but I had never used that copy of it to restore anything.

## What this does not do

- It does not prove that I can rebuild everything on a new PC. I proved that the files come back identical, not that the programs open with them.
- It does not keep old versions on the internal disk, only the latest one. The older ones are on the external disk, which is switched off most of the time.
- It does not encrypt the file on the internal disk. Only the copy on the external disk is encrypted.
- It does not protect against fire or theft: both copies are at home.
- It does not copy the models. On a reinstall, I download everything again.

## Next step

Open the restored databases in separate containers, without touching the ones in use. And, with the backup ready, finally update Hermes (my main agent), which is a few versions behind. I had decided to do that only once I had a way back.
