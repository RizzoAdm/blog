---
title: "Home backup, part 15: the end of the series (and how my 3-2-1 turned out)"
date: 2026-12-29T08:00:00-06:00
draft: false
translationKey: "home-backup-part-15"
tags:
  - backup
  - restic
  - rclone
  - google-drive
  - homelab
summary: "From five old disks and copies scattered around to a simple, tested routine. How it turned out, what has three copies, what only has two, and what I learned along the way."
comments: true
---

In [part 1](/blog/posts/home-backup-part-1/), I had five old disks, two of them failing, a lot of things in the cloud and no routine. The goal was to have a reliable backup and reach 3-2-1 (3 copies, 2 different media, 1 outside the house) for the main files.

This is the last post of the series. Here is how it turned out, including the part that did not reach 3-2-1.

## Before and after

![IMAGE: where each copy is](/blog/images/home-backup-part-15/15a-como-ficou.png)

**Before:** the same files repeated on several disks, projects split between the PC and the cloud, and no automatic backup.

**After:**

- one 8 TB disk with everything organized by subject: 687,743 files, 3,831.1 GiB;
- a catalog with the path, the size and the MD5 (the fingerprint) of every file;
- two jobs that run by themselves every day the PC is on: the Google Drive mirror and the upload of my Windows user files (Documents, Pictures, Videos) to the cloud;
- restic, which starts by itself when I switch the backup disk on;
- a warning on screen when the backup does not run, and another one if it shrinks too much.

Along the way, I rescued 22,805 files that only existed on the two failing disks. I also removed 456.6 GiB of duplicates in [part 2](/blog/posts/home-backup-part-2/) and another 430 GiB of copies of what was already on Drive, in [part 11](/blog/posts/home-backup-part-11/).

Three of the old disks got a new job: one receives restic, another became the cold disk, and the third one is stored empty for the restore test. (The last two are the ones that were failing. That is why neither of them holds the only copy of anything.)

## Did I reach 3-2-1?

For some of the files, yes.

| What | Copies | Where | Outside the house? |
|---|:---:|---|:---:|
| What is on Google Drive | 3 | Drive, mirror on the 8 TB, restic | Yes |
| Windows user files | 3 | 8 TB, restic, Drive | Yes |
| Acervo (my archive) and the rest of the 8 TB | 2 | 8 TB, restic | No |
| My Linux folder | 2 | SSD, restic | No |
| 3D assets | 2 | 8 TB, cold disk | No |
| Games | 1 | 8 TB (I reinstall them if needed; some saves go to restic) | No |

(The items on the exceptions list are left out: Downloads, cache and other things that can be downloaded again.)

What only exists in the Acervo is not in the 3-2-1. If the house burns down, or if someone takes the PC and the disks, I lose that part. I thought about a third disk at home and about keeping a disk outside the house, and gave up on both. I decided that, for these files, two copies are enough for now. If any of them becomes more important, I move it to Drive: it enters the mirror the next time the PC is on, and restic on the next backup.

It is a risk I know and accepted, which is very different from not knowing it exists.

## The backup does not run every night

I set everything up for restic to run at 2 am, every day. In practice, that is not how I use it. I do not always leave the PC on and, after everything was tested, I started switching the backup disk on only when something important changes. In December, after the full test, there were two backups: on the 5th and the 16th.

**What I gain:** the backup disk spends almost all of its time switched off. A virus, or a wrong command of mine, cannot reach a disk that is off.

**What I lose:** whatever I create or change between one backup and the next only exists on the 8 TB disk. If it dies in that interval, it is lost. (What is on Drive and the Windows user files are at less risk, because the cloud copy does not depend on the backup disk.)

It works for me, because most of what is only at home is old files that do not change. If I go back to working every day with files that only exist in the Acervo, I will switch the disk on every day too.

## What I learned

1. **A file name proves nothing.** Out of 12,945 files with a copy-like name, such as `foto(1).jpg`, only 1,226 really were copies. If I had deleted by name, I would have lost thousands of photos.
2. **Only list what stays out.** My backup ran without errors every night, and an important folder was not in it, because I had forgotten to add it to the list. Now everything goes in, except the exceptions.
3. **"It ran without errors" is not "everything is fine".** The backup that did not run because the dock was off did not give any error either. I only found out by looking.
4. **A backup without a test is hope.** Today I know that everything comes back and that it takes about 9 hours, because I measured it.
5. **AI helps a lot, but I am the one who decides.** Claude wrote the scripts and tested them with fake data. It also insisted on ideas I had already rejected and said it had written a file that it had not. Checking caught both cases.

## From now on

The maintenance routine ended up small:

| When | What | Who does it |
|---|---|---|
| Every day the PC is on | Mirror and cloud | By itself |
| When something important changes | Switch the backup disk on (restic starts by itself) | Me |
| On the first backup after 30 days | Test with random files | By itself |
| Once a month | Delete cloud versions older than 6 months | By itself |
| Every 6 months | Restore a whole folder | Me |
| Once a year | Restore the whole backup | Me |
| February | Check the cold disk | Me |

And there are still things to do, without any rush:

- rebuild the 659 Google Photos sidecar files I deleted by mistake in part 2 (no photo was lost), using a new export;
- look at other external disks that have not gone through the catalog yet;
- decide whether anything from the Acervo goes to Drive.

## What this does not do

- It does not protect what is only at home against fire or theft.
- It does not encrypt the cloud copy. Whoever gets into my Google account can read the files. (Restic, at home, is encrypted.)
- It does not keep history forever. Restic keeps 7 daily, 4 weekly and 6 monthly copies, counting only the days when there was a backup.
- It does not work with the PC off. The mirror and the cloud catch up when I turn the PC on. Restic waits for me to switch the backup disk on.

## The end

The project took about a month, and most of that time was not spent making backups. It was spent finding out what I had, what was repeated and what mattered. The backup itself was the easy part.

If you want to start, I would start in the same place: a list of what you have and where it is. Then make one copy, and try to restore a folder from it before you trust it.

Thank you for following along this far!
