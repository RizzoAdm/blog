---
title: "Home backup, part 13: I restored the whole backup (and the jobs that died when the PC woke up)"
date: 2026-12-08T08:00:00-06:00
draft: false
translationKey: "home-backup-part-13"
tags:
  - backup
  - restic
  - systemd
  - homelab
summary: "I pulled all 2.7 TiB out of the backup onto another disk and compared every file with the original: 458,423 identical, no differences. I also fixed the jobs that failed when the PC woke up from suspend, set up a small test that runs by itself every month and stored the backup password in a password manager."
comments: true
---

In [part 12](/blog/posts/home-backup-part-12/), I ended with two tasks: the full restore test and storing the restic password outside the PC. I did both. But first, the new warning fired for the first time, and not the way I expected.

## The first real warning (and the jobs that died when the PC woke up)

The PC was not off: it was suspended. I switched the dock on and woke the PC up. Right then, every scheduled job that had missed its time fired at once, in the same second. The backup warning showed up ("did not run"), I closed it, and a few seconds later the disk mounted and the backup ran normally. It was a false alarm.

Looking at the logs, I found two more problems with the same cause. The Google Drive mirror and the cloud copy of my Windows user files failed in 2 seconds, without writing anything to their logs. Both use `systemd-inhibit` (the command that keeps the PC from suspending while the job runs), and the system refused the request because it was still finishing waking up.

The fix:

1. The three jobs wait 60 seconds before starting.
2. The warning waits 3 minutes after the backup's scheduled time before deciding it did not run.

I ran the two missed copies by hand, already with the new version, and they finished without errors.

And a correction to part 12: there I wrote that, with the dock off, you had to run `sudo mount` to mount the disk. You don't. The disk is in fstab (the list of disks Linux mounts), and systemd mounts it on its own when it shows up. Claude also said it did not mount by itself, and what proved otherwise was the journal (the system log). The warning now just says "switch the dock on".

## The full test

In the earlier tests, I had restored 19 random files and then [a whole folder](/blog/posts/home-backup-part-9/). The disaster test was missing: getting everything out of the backup.

The target was a 2.5" 4 TB disk that had no use. It has two catches: it once had problem sectors (zero today) and it is SMR (a type of disk that writes badly when it gets many files at the same time, out of order). So instead of `restic restore` (which writes several files at the same time), I used `restic dump`, which outputs the whole snapshot as **one single .tar file**, written from start to end, in sequence.

The script does three things:

1. Writes the tar and, on the way, computes the MD5 (the fingerprint) of every file inside it.
2. Compares each one with the original on the PC, setting aside what changed after the backup, as in part 9.
3. Reads the whole tar back from the disk and checks that the disk stored exactly what it received.

Before that, I tested it with a fake restic in 8 cases (all good, missing file, different file, restic failing midway, corrupted tar…). The tests caught two mistakes in my own test before the real run.

## Result

![IMAGE: write speed of the full backup](/blog/images/home-backup-part-13/13a-velocidade.png)

- Getting everything out of the backup: **2,773.6 GiB in 9 h 02 min**, 87.3 MiB/s on average. It ranged from 54 to 118 MiB/s, and the SMR disk never choked.
- Comparison and re-reading the tar, in parallel: 6 h 55 min.
- **458,423 identical files. No differences, nothing missing, no errors.**
- 17 files changed after the backup. All of them were Ubuntu's own things (recent files history, desktop session, logs). I took most of them out of the backup. I only kept the GNOME settings and the terminal's command history.
- The tar read back from the disk matched the MD5 computed while writing.

In other words: if the main disk dies, it takes about 9 hours to have all my files back on a disk. That is my RTO (the time to have the data back), measured, not estimated. Then I deleted the tar, and the disk was put away empty for the next test.

## The test that runs by itself

One test like this a year is enough. But I wanted something smaller and frequent, without depending on me remembering. Now, after every backup that finishes well, a script checks when the last test was. If it was more than 30 days ago, it picks 5 random files from each area, compares them with the snapshot and tells me the result. If there is a problem, the warning stays on screen and the test repeats after every backup until I fix it. The first one gave 31 out of 31 identical, in one minute.

Running it after the backup (and not at a fixed time) guarantees the disk is on. So there is no new "did not run because the dock was off" case.

## The password outside the PC

The restic password only existed in a file inside the PC itself (and on paper). If the PC dies, the backup without the password is useless. I created a free Bitwarden account (a password manager), with two-step login, and copied the password there without it ever showing on screen. To check, I compared the MD5 of the password copied from the vault with the MD5 of the file. They matched.

## What this does not do

- It does not extract the 458 thousand files from the tar into folders. In a real disaster, that is one more step (and a few more hours).
- It does not test a restore on a new PC, only on a separate disk.
- It does not test the cloud copy.
- The monthly test is a sample: 31 files do not prove the other 458 thousand are fine. That is what the full test, once a year, is for.

## Next step

Turn off Windows Fast Startup (with it on, the 8 TB disk stays "in use" and Linux may mount it read-only) and check where Windows' Google Drive keeps its copy, so it does not end up in the cloud twice.
