---
title: "Home backup, part 12: the missing warning (and the check that caught one more mistake)"
date: 2026-12-07T08:00:00-06:00
draft: false
translationKey: "home-backup-part-12"
tags:
  - backup
  - restic
  - systemd
  - sqlite
  - homelab
summary: "I added a warning that shows up right away when the nightly backup cannot run, deleted the quarantines from part 11 and checked the first night after the big clean-up. Along the way, an MD5 check caught a mistake that the AI's tool said did not exist."
comments: true
---

In [part 11](/blog/posts/home-backup-part-11/), I ended with two tasks: delete the quarantines after a few days and add an immediate warning for when the nightly backup could not run. I did both and, along the way, checked the first night after the big clean-up.

## The missing warning

The problem: when the dock is off, systemd does not even start the 2 AM backup, because the disk it depends on is not there. The backup script warns me when it fails, but in this case it never runs, so it warns nothing. And the age check only complains after 7 days without a backup.

My first idea was systemd's `OnFailure=` (a line that runs something else when a service fails). It does not work. When what fails is the dependency (the disk), the backup service stays "inactive", not "failed", and `OnFailure=` never fires. That is exactly the case I wanted to catch.

So I extended the age check I already had, instead of writing a new one:

1. Besides the 7-day rule, it compares the time of the last scheduled run with the time of the last backup that finished well. If the scheduled run is newer and the backup is not running, it did not run.
2. It got a new time slot, 2:10 AM (10 minutes after the backup), on top of 20 minutes after boot and noon.
3. The warning stays on screen until I close it and already says how to fix it. If the disk is not mounted: turn on the dock and run `sudo mount /mnt/backup4tb` (mounting starts the backup right away). If the disk is mounted and the backup failed: the command to see why in the log.

If I do not fix it, the warning comes back at the next boot and at noon. Once the backup runs, it stops on its own.

I tested it with fake programs in place of systemd, in 7 cases (dock off, failed backup, backup still running, backup ok…). Then I tested it on the machine, including whether the notification really stays on screen. On the first night, at 2:10 AM, it saw the 2 AM backup and said nothing. The real dock-off case has not happened yet (and I hope it takes a while).

![IMAGE: the warning when the backup does not run](/blog/images/home-backup-part-12/12a-aviso.png)

## The first night after the clean-up

In part 11, I removed 29 thousand files from the archive. The shrink guard (from [part 8](/blog/posts/home-backup-part-8/)) stops everything if a new backup has fewer than 90% of the files of the previous one. The math said it would get close to that limit without crossing it.

It came out at 458,415 files, 94% of the 485,950 before. The guard did not trigger, the clean-up of old snapshots ran normally, and this became the reference number for the next nights. The Drive mirror (1 AM) and the copy of my Windows user files to the cloud (3:30 AM) also ran without errors. The first monthly clean-up of the versions in the cloud found nothing to delete, because there is no version yet.

## Deleting the quarantines (and the count that showed it was not done)

I deleted the three quarantines from part 11. Before removing their rows from the catalog, I checked the disk: one of the folders was still there, with 5,139 files and 75 GiB. The deletion had stopped half-way, with no message at all. I finished deleting it, checked that the quarantine was empty and only then removed the 29,079 rows from the catalog. The 8 TB disk now has 3.6 TB free.

I also took the chance to:

- re-read the MD5 of every Google document that the mirror exports (1,083 files). In part 11, I found out that the catalog could keep a stale MD5 for these files. Only 2 were different;
- delete the 19 files the mirror had set aside: 17 from the shared folder (the current version lives in the owner's account) and 2 spreadsheets with an identical copy in the archive, checked again first.

## One more AI mistake, caught by the check

In part 11, I wrote that you cannot follow everything the AI says. This time the mistake was not an opinion, it was a tool.

Claude updates the project's documentation and writes the files to my computer through a bridge in the app (it does not touch my disk directly). For every file it writes, it gives me the expected MD5, and I check it with `md5sum` before the commit.

For one of these files, the bridge answered "written". I ran `md5sum` and the number did not match: it was the MD5 of the previous version. Git said there was nothing to commit. Claude had reused the path of an earlier write, and the bridge delivered the old copy. It wrote again through a new path, checked the size on my computer, and then it matched.

Without the check, that day's record would not exist, and I would not have noticed. The tool said "success" and it was wrong. What proved it right was the number checked on my computer, not the tool's answer. (Now Claude also checks the destination right after writing.)

## What this does not do

- The warning only shows up with my Ubuntu session open. If the PC is off, there is no warning, but there is no lost backup either: the backup runs when I turn it on.
- It does not warn me on my phone, only on the PC screen.
- It does not know whether a backup that ran is good. That is the job of the shrink guard and of restic's `check`.
- The "did not run" path was only tested with fake programs. The first real warning is still to come.

## Next step

Restore test level 3, and storing the restic password in Bitwarden (today it only exists in a file on the PC itself).
