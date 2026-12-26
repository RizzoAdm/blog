---
title: "Home backup, part 14: every copy checked (and what each test proves)"
date: 2026-12-28T08:00:00-06:00
draft: false
translationKey: "home-backup-part-14"
tags:
  - backup
  - restic
  - rclone
  - google-drive
  - homelab
summary: "I put the tests of every copy of my backup in one place: restic, the cloud and the cold disk. They all matched, but each test proves a different thing. And I closed the two pending Windows items."
comments: true
---

In [part 13](/blog/posts/home-backup-part-13/), I restored the whole backup and ended with two pending items on Windows. Both are solved. Before closing the series, I wanted to answer one question: **did I check every copy, or only the main one?**

The tests were spread over several posts, so I put everything together here.

## Copy by copy

![IMAGE: what was checked in each copy](/blog/images/home-backup-part-14/14a-copias-conferidas.png)

| Copy | How I checked it | Result |
|---|---|---|
| Restic, on the 4 TB disk | I pulled everything onto another disk and compared it with the original | 458,423 identical, 0 differences |
| My Windows user files (Documents, Pictures, Videos), on Google Drive | I compared the MD5 of every file with the one Google keeps | 35,494 identical, 0 differences |
| 3D assets, on the cold disk | I read the whole disk back and compared it with the original | 146,734 files, 0 missing, 0 different |

(The MD5 is the file's fingerprint: if the content changes, it changes.)

One copy is missing from this table: the mirror, which downloads my Google Drive to the 8 TB disk every day the PC is on. It did not get a test of its own. `rclone` (the program that makes the copy) checks each file when it finishes downloading, and the mirror goes into restic, which was tested in full.

## What each test proves

All three gave zero differences, but they do not prove the same thing.

1. **Restic is the most complete one.** The files left the backup, went to another disk and came back identical. That was 2,773.6 GiB in 9 h 02 min. It is the test that looks most like a disaster.
2. **The cold disk was read in full.** It keeps loose files, like any ordinary disk, so reading and comparing is the test. But it is a picture of that day, and it does not follow changes.
3. **The cloud was checked without downloading.** `rclone check` computed the MD5 of the files on my PC and compared it with the MD5 Google computes on its side. This proves that the 52.6 GiB arrived intact. It does not prove how long it would take me to bring everything back.

That is why I wrote, in parts 9 and 13, that those tests did not cover the cloud. They really did not. The cloud had its own check, in [part 7](/blog/posts/home-backup-part-7/).

## The two pending Windows items

**Fast Startup.** This is the feature that makes Windows "shut down" without really shutting down, so it starts faster. With it on, the 8 TB disk stays marked as in use, and Linux may mount it read-only. I went to turn it off, and the option was not even there anymore: `powercfg /a` (the command that lists the power modes) showed that hibernation and Fast Startup are not available. The disk mounts normally, for reading and writing.

**Google Drive on Windows.** The app is not installed yet, but I needed to decide how it will work. My first idea was to point the app at the mirror folder. Claude was against it, and this time it was right:

- the Linux mirror is one-way: it only downloads from the cloud;
- the Windows app is two-way: what changes on the PC goes to the cloud;
- the mirror turns Google documents into `.docx` and `.xlsx`. The app would see those files as new and send them all to Drive, duplicated;
- worse: the mirror would remove from the folder the shortcuts the app creates for Google documents, and the app could take that as an order to delete the originals.

So it will be **streaming** mode: the files show up in Windows, but they are only downloaded when I open them. It does not create a second copy on the disk, and the two programs do not fight each other. The price is needing internet to open whatever is not saved on the PC.

## After the tests

The full test finished on December 2. From then until December 26:

- **Cloud:** the sync of the Windows user files ran 16 times, without a single error. Only 3 times there was something new to send.
- **Restic:** 2 backups, on the 5th and the 16th.

That is not many restic backups, and it is on purpose. I do not always leave the PC on and, with everything tested, I started switching the backup disk on only when something important changes. In part 15 I explain what I gain and what I lose with that.

## What this does not do

- The full check of the cloud was done once, after the first upload. Day to day, the sync compares size and date, not the MD5.
- I did not download the whole folder from the cloud to a new PC. If I lose both disks at home, I know the files are there, but I did not measure how long it takes to get them back.
- The full test is valid for the December 1 backup. The later backups were not restored in full.
- The cold disk is only valid for the date it was checked. The next check is in February.
- Checking a copy does not create another one. Some of my files still have two copies, both at home.

## Next step

That last point is the subject of part 15, which closes the series: how my 3-2-1 turned out, what it covers and what I decided to leave out.
