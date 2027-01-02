---
title: "My local agent was running with --yolo and I never asked for it"
date: 2027-01-02T08:00:00-06:00
draft: false
translationKey: "agent-without-yolo"
tags:
  - homelab
  - linux
  - ollama
  - llm
  - agents
summary: "Paperclip always starts Hermes with --yolo, with no option to turn it off. I removed the flag, added approval rules for seven types of action, and tested what happens when a command is refused."
comments: true
---

Paperclip, the task manager in my agent stack, always starts Hermes with `--yolo`. The flag is hardcoded in the adapter, with no option to turn it off, and it allows whatever the agent decides to run as my user. Only a short list of catastrophic commands stays blocked. The reason is in a code comment: there is no terminal to approve anything, so prompts would only hang the run.

That makes sense in a sandbox. My agent runs on the host.

## What happens without the flag

I already had a wrapper between Paperclip and Hermes, and it now removes `--yolo` before passing the arguments along. The question was what Hermes 1.1.2 does with a dangerous command when nobody is there to approve it. The answer is in the code: in `-q` mode, it refuses right away. It doesn't wait for a timeout and doesn't forward the request to another channel.

One detail would have gone unnoticed: the permission is stored in the session. A session created with `--yolo` keeps it when resumed, even if the flag is no longer passed. I had to reset the old sessions.

## The default guard is not enough

Hermes flags commands such as `rm -r`, `git push --force`, `chmod 777` and `curl | bash` as dangerous. These go straight through: `rm` on a single file, a regular `git push`, `pip install`, `cat .env` and `curl` sending data.

For those, I used `approvals.tools`, which applies a rule per tool and per argument:

```yaml
approvals:
  mode: manual
  tools:
    "terminal(command=git push*)": ask
    "terminal(command=rm *)": ask
```

`ask` adapts to the context. On Telegram and in the terminal, it asks every time. In Paperclip, it refuses. The alternative, `approvals.deny`, blocks on every channel, with no option to approve.

![Hermes approval request on Telegram, triggered by the rm rule](/blog/images/agent-without-yolo/01-telegram-approval.png)

I also changed the approval mode. The default is `smart`, where an auxiliary model approves whatever it considers low risk on its own. In `manual`, I make the decision.

One caution: a single malformed rule makes Hermes refuse every tool call. It fails closed, which is the right behavior, but it is worth running `hermes approvals test` after each change.

## What the tests showed

![Where a dangerous command ends up in Paperclip, before and now, and on Telegram](/blog/images/agent-without-yolo/02-flow.png)

**The obvious test proved nothing.** The `ask` rules apply even with `--yolo`, so a refused `rm` would not show that the flag was gone. I used `chmod 777`, which only the built-in guard stops. It was refused, and the file stayed as it was.

**Paperclip rejected the notice.** The agent tried to mark the task as blocked and got an HTTP 422: an agent can only block a task if there is something pending for someone to resolve. The script that delivers the answers now creates a card on the task itself. When I respond, the agent resumes.

**The guard also reads the answer.** I asked for an explanation of `rm -rf`, and the delivery was refused, because the answer text goes inside the command. The script now recognizes this case and asks for the answer to be sent as a file. On the retry, the model solved it another way: it rewrote the explanation without quoting the command.

**Denying ends the action, not the conversation.** On Telegram, I denied an `rm`, and the command did not run:

![The same request denied: the command does not run, and the model asks for confirmation in text](/blog/images/agent-without-yolo/03-telegram-denied.png)

The model's reply deserves attention. It says it can't delete files directly and asks for a text confirmation to run `rm`. That confirmation does not count as approval. The decision belongs to Hermes, outside the model, and a new `rm` call would go through the same rule and open another request.

The model also reacts to a denial in different ways, since it stays in the history with an instruction not to retry. In another test, I repeated the request in the same conversation, and it didn't even try. To change my mind, the safest path is to start a new session.

## Result

- No Paperclip task runs with `--yolo`.
- Seven types of action require my approval: deleting files, commit, push, removing models, installing packages, reading credentials and sending data.
- A refused command becomes a blocked task, with the command and the reason in the comment.
- The agent crew keeps working with no changes.

## What this does not do

- **It is not a sandbox.** The rules match the command text. A script saved to a file can do anything on the list without the guard noticing.
- **It does not cover everything.** `mv` and overwriting a file remain allowed, by my choice: blocking them would stall normal tasks.
- **It does not allow remote approval in Paperclip.** The card resumes the task, but it does not release the command. If I agree with it, I run it myself.

## Next step

Isolation. Today the agent runs as my user and reaches everything I can reach, and the rules only reduce the risk. Running it as its own user or in a container, with restricted network access, limits the damage of a command that escapes the guard. Until that is solved, Paperclip stays reachable only on localhost.
