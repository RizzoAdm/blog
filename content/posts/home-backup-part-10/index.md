---
title: "Home backup, part 10: one home for every folder (and the Drive mirror on autopilot)"
date: 2026-12-03T08:00:00-06:00
draft: false
translationKey: "home-backup-part-10"
tags:
  - backup
  - rclone
  - google-drive
  - systemd
  - sqlite
  - homelab
summary: "I compared the archive with the cloud folder by folder, and almost everything was in both places. I decided every folder gets one home, and for that the Google Drive mirror had to become a daily job, with a guard against a mass deletion."
comments: true
---

In [part 9](/blog/posts/home-backup-part-9/), I ended by saying I wanted to look, folder by folder, at what is duplicated between the Acervo (my archive folder) and the cloud. I did it, and the result changed the plan.

## First, bring everything up to date

A comparison is only worth something if both sides are current. So:

1. **I updated the Google Drive mirror** (the one-way copy of the cloud on the 8 TB drive). First a dry run (a rehearsal that only shows what it would do): 57 new files and 14 that changed or left the cloud, almost all in the folder another account shares with me. Then the real run, with no errors. The mirror never deletes: whatever leaves the cloud goes to an "off the cloud" folder named after the day.
2. **I rebuilt the catalog** (the SQLite database with the path, size and MD5 of every file on the drive): 716,819 files, 4,267.4 GiB, 0 errors. (On the first attempt I forgot to exclude the folder where I keep copies of the catalog itself, and the drive "grew" 15 GiB. A script that compares two scans showed it right away, and I redid the scan with the right command.)

## The report

With Claude, I wrote a script that only reads the catalog and compares by MD5. Empty files and system helper files (`desktop.ini`, `Thumbs.db`) are left out. For each cloud folder, it shows how much of it has a copy in the archive.

- The 38 cloud folders I am allowed to change (370.7 GiB) are **100% or more than 95% in the archive**.
- In the whole cloud, only 64 files (0.52 GiB) have no copy in the archive, and 55 of them are new files in the shared folder.
- In the Ubuntu trash on the 8 TB drive I found 47 documents that ended up there while I was reorganizing folders by hand. 44 had a copy in the archive. **One had no copy anywhere.** (Good thing I had not emptied the trash.)

## The real problem

The report showed nothing was missing. The problem was the opposite: everything existed in three versions. The shared folder is the best example:

1. the original, in the other account's Drive, where its owner organizes and deletes things on purpose;
2. the mirror on my drive;
3. a copy inside the archive, which I made in November and which gets a little more outdated every week.

The third one protects nothing: the mirror and restic already keep the folder. It only confuses.

## The new rule: one home per folder

I decided every folder has **one home only**:

- **Live folder** (I or someone else still edits it, it is shared, I use it day to day): the home is **Google Drive**. The local copy is the mirror, which restic backs up every night. The archive copy goes. Whatever exists only there was deleted in the cloud on purpose and does not come back.
- **Archive**: the home is the **Acervo**. The folder leaves Drive and joins the cloud backup, like my Windows profile folder. That way it still has a copy outside the house.

![IMAGE: one home per folder, Drive or archive](/blog/images/home-backup-part-10/10a-casas.png)

I have not deleted anything yet. First I need to fill in the map, folder by folder.

## The prerequisite: the mirror on autopilot

Until now I ran the mirror sync by hand, every now and then. With the new rule, the mirror becomes the only local copy of the live folders, so it cannot sit still. Now:

1. A systemd timer runs the sync **every day at 1 AM, one hour before restic**, so the nightly backup gets the current mirror.
2. It uses the same lock as restic and the cloud sync: two jobs never read the drive at the same time.
3. **Mass-deletion guard:** before the sync, a dry run counts how many files would go to the "off the cloud" folder. If there are more than 200, it syncs nothing and leaves a warning on screen until I close it. If the other account deletes the whole shared folder, the mirror does not go empty overnight. (200 is a number to start measuring with.)
4. If the mirror goes 3 days without a successful sync, I get a warning.

Before installing it, I tested the script with a fake `rclone` in 12 scenarios: the normal run, the guard, the cloud answering empty, the drive unmounted and others.

Even so, the first real run showed a flaw. I ran the sync twice on the same day, and a file in the shared folder changed between the two. The second run put the old version at the same path in that day's folder and **overwrote** the one that had gone there in the morning. Nothing was lost, because that version was in the restic snapshot from the night before, but the design was wrong. I fixed it: if the day's folder already exists, the run gets a folder with the date and time. Nothing set aside is ever overwritten.

## What this does not do

- It does not delete anything. The report and the sync only read, copy or set aside.
- The comparison is by MD5. A Google document exported again can have different bytes and show up as "no copy" even with the same text.
- The guard counts files, not size. A single large file deleted in the cloud passes with no warning (and goes to the "off the cloud" folder; it does not disappear).
- The mirror follows the cloud: if the other account deletes something, it leaves the mirror the next night too. It stays in the "off the cloud" folder and in the restic snapshots, but not in the mirror.

## Next step

Fill in the home map and start with the shared folder: remove the outdated copy from the archive, with a report, quarantine and review before deleting.
