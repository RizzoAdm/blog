---
title: "I updated my local AI agent, and the update broke a part of it"
date: 2027-01-01T09:30:00-06:00
draft: false
translationKey: "hermes-update"
tags:
  - homelab
  - linux
  - python
  - ollama
  - agents
summary: "Hermes, my main agent, jumped from version 0.21.5 to 1.1.2. The chat and Telegram kept working, the task manager didn't. Here is what changed, what I turned off and how it ended up."
comments: true
---

In the [previous post](/blog/posts/local-ai-backup/), I finished the backup of my local AI. One of the reasons was to be able to do this: update Hermes (the agent that takes my requests and uses the tools). It was a few versions behind, and on the way there was 1.0, which is usually where things really change.

## Before updating

Besides the daily backup, I kept a full copy of the Hermes folder, 931 MB. And there is a detail that Claude found by reading the code: once the new version writes to the database, the old one can no longer use that database. In other words, going back is not just reinstalling the old version. I need the old program **and** the old data.

I also switched the update channel. Before, each update brought even what the developers had just changed. Now I only get the stable versions.

## What I turned off

The update itself was one command. After it, four new plugins (extensions) showed up, already turned on, that I hadn't asked for. I took the opportunity and asked Claude to go through all of them. We turned off **51**: image generation in the cloud, other messengers, other search engines and so on.

What caught my attention the most was the web search. I use DuckDuckGo. But if it fails, the Hermes default is to send the question to another cloud service, without asking me. I turned that off too. If DuckDuckGo fails, I would rather see an error.

I wrote down everything that was turned off and how to turn it back on, because one day I will need one of them (and I won't remember).

## What broke

![IMAGE: the path of a task, before and after the update](/blog/images/hermes-update/01-path.png)

Chat, memory, image reading and Telegram passed the tests. Paperclip (the board where I create tasks for the agent) didn't. Hermes even did the task, but it couldn't deliver the answer.

The reason: in the new version, everything runs inside a single service, which stays on all the time. Paperclip handed the task data (its number and the access key) to the Hermes command, and that data no longer reached the place where the work happens.

The solution was a small script, written by Claude, between the two. It keeps that data in a temporary file, only in the computer's memory, and deletes it when the task ends.

## And then the AI got it wrong by itself

With that fixed, the test calculation came back right: 399. In the second task, I asked it to use my team of agents (one researches, one writes and one reviews). The answer that showed up was this:

```
$(cat /tmp/answer.txt)
```

That is a command, not an answer. The request had arrived complete, but the model got lost halfway, concluded that I hadn't mentioned any team and did everything by itself. Badly.

Something similar had happened before the update, and back then I solved it by improving the instructions. This time, we put a lock in the script that delivers the answer. If I asked for the team, it only accepts the text that came from the team. If it didn't, it refuses and says what to do.

I repeated the task and it worked.

## Result

- Hermes on version 1.1.2, working in the terminal, on Telegram and in Paperclip.
- 51 plugins turned off.
- One new script and one lock.
- The next day's automatic backup finished without errors, with **1.64 GB** and 62 seconds of services down.

## What this does not do

- The lock does not stop the model from making mistakes. It stops some mistakes from reaching me as if they were an answer.
- It does not check whether the text is right. In the test that worked, the team wrote that Google Calendar has no tasks (it does).
- Hermes searches the web, but it still can't open the pages it finds. DuckDuckGo only does the search.

## Next step

Back to the backup: open the restored databases in separate containers, to prove that the programs work with them, and not just that the files came back.
