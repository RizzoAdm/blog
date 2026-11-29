---
title: "Home backup, part 11: what is in Drive stays in Drive (and where Claude got it wrong)"
date: 2026-12-04T08:00:00-06:00
draft: false
translationKey: "home-backup-part-11"
tags:
  - backup
  - google-drive
  - restic
  - sqlite
  - python
  - homelab
summary: "I removed 430 GiB of copies of Google Drive files from my archive. The rule was simple, but Claude (Opus 5.5 Medium) kept arguing for keeping duplicates so many times that this became part of the post."
comments: true
---

In [part 10](/blog/posts/home-backup-part-10/), I ended with a map: for each folder, decide whether its home was Drive or the Acervo (my archive). When I sat down to fill it in, I saw I didn't need a map at all.

## First: the backup that didn't run

In the morning I checked the first night of the automatic mirror. The mirror ran at 1 AM and everything was fine. But the 2 AM restic run left no line in the log.

The reason: the dock (the USB enclosure that holds the backup drive) was switched off. Without the drive, systemd never even started the backup ("Dependency failed") and kept retrying every few minutes. I switched the dock on, mounted the drive, and the backup ran by itself: 485,950 files, no errors.

Nothing warned me (the age check only fires after 7 days). I only found out because I went to look. I'll add an immediate warning for this case.

## The rule

The rule is now:

- **What is in Google Drive lives only in Drive.** The local copy is the mirror on the 8 TB drive, and restic backs it up every night to the 4 TB drive.
- **Any copy outside that goes**, whether identical or an outdated version of the same file.
- **The Acervo keeps only what is not in Drive.** Later, calmly, I decide whether anything goes to the cloud.
- If I ever want to take something out of Drive, I put it in the Acervo and delete it from Drive. The next night, the mirror sets the old copy aside.

Before removing the copies, I checked that the mirror really was in the backup. The mirror has 27,833 files and the restic snapshot has 26,357. The difference (1,476) is all `venv` and `node_modules` (programming library folders that can be downloaded again) in old projects. They stay out of the backup on purpose.

## What I did

1. **Shared folder:** the old copy in the Acervo went entirely, 4,445 files (5.94 GiB). 26 files existed only there, because they had been deleted in the cloud on purpose. I reviewed the list and discarded them.
2. **The whole Acervo:** a script compared every Acervo file with the mirror by MD5 (the content's "fingerprint"). Out went **24,634 files, 430.43 GiB**: photos and videos (352.6 GiB), work (68.2 GiB), documents (≈ 7 GiB) and copies of Takeout albums. 2,700 of those contents were repeated more than once inside the Acervo itself.
3. **Outdated versions:** when the same file existed at the same path on both sides but with different content, and the Drive version was the same age or newer, the Acervo one went (4 files).
4. **Empty folders:** 203 deleted.

Nothing was deleted for good. Everything went to quarantine (`_to_delete`), and that morning's restic snapshot holds it all too.

The catalog went from 716,828 to **687,743 files**, and from 4,267.4 to **3,831.1 GiB**.

Before moving each file, the script re-reads both sides to check the MD5 (1 h 42 min of reading). That check stopped 2 files: Google documents that the mirror exports again on every sync. The exported file changes inside but keeps its size and date, so the catalog had kept an old MD5. I recalculated the MD5 of both and they left as outdated.

![IMAGE: what is in Drive stays in Drive](/blog/images/home-backup-part-11/11a-drive.png)

## Where Claude got it wrong (and why you shouldn't let an AI act alone)

I use Claude as an assistant on this project: it writes the scripts, runs them against fake data and gives me the commands. That day, it got things wrong in two ways.

**First, it proposed an unnecessary script.** For the shared folder, it suggested a new script to compare the Acervo with the mirror. I asked why. It went to check and saw that the previous day's report already had that comparison, and that moving the files only needed an improvement to a script that already existed. It admitted it had proposed it out of habit, without looking first.

**Second, and worse: the insistence.** I gave the rule right at the start: what is in Drive stays in Drive, and the duplicate goes. Even so, it came back to the subject again and again, with pros and cons, special cases ("what if you lose access to this folder?", "and this other one is called Temp...") and new questions for me to decide again. On the same day, I had to call it out **5 times, 4 of them about this same insistence**:

1. when I first gave the rule, it answered with the rule's pros and cons;
2. it proposed the unnecessary script and a folder map that no longer made sense;
3. it turned about 85 files that existed only in the Acervo into a file-by-file review, when they only needed to stay where they were;
4. it recommended doing only part of the Acervo and leaving the rest "for a separate decision, folder by folder";
5. it raised special cases again and asked me to choose between options once more. That's when I asked how many times I'd have to repeat the same thing.

This **delayed the project** and made me **doubt its reliability**: if it didn't follow such a simple rule, what else was it getting wrong? It became a loop: the same question coming back, and me going nowhere.

What I take from it:

- **You can't let the AI act alone, or follow every suggestion it makes.** It makes mistakes, and makes them with confidence. I read every command and every suggestion before accepting it.
- To an AI, every extra copy looks like safety. To me, it's more paths to manage and more outdated versions. **A duplicate is not a backup.** The backup is the mirror plus restic.
- Presenting options is useful once. Reopening a decision I've already made is noise.
- Asking "why?" is cheap, and you don't need to know how to code to ask it. That question is what avoided the unnecessary script.
- The project's rules also protect me from its mistakes: dry run first, report, quarantine, review, and only then delete.

(To be fair: the check that stopped the 2 documents, the count that explained the 1,476 files and finding the switched-off dock came out of this same work with it. It's a great fast assistant, but I'm the one who decides and reviews, and when I decide, it has to follow.)

## What this does not do

- It doesn't protect against deletions in the cloud. If someone deletes something in Drive (including in the shared folder), the next night the mirror sets the file aside, and restic keeps the history for as long as the retention policy allows. There is no longer an Acervo copy behind it.
- It doesn't split 3D projects. If a folder has a 3D scene file, nothing inside it leaves, even if duplicated.
- It doesn't delete what exists only in the Acervo. That stays for me to decide.
- The catalog's MD5 can go stale for re-exported Google documents. The check catches it at move time, but the catalog doesn't fix itself.

## Next step

Leave the quarantines for a few days and then delete them. Add the immediate warning for when the night backup can't run.
