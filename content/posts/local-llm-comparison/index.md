---
title: "gpt-oss 20B vs. Qwen4 35B as an agent orchestrator in 16 GB of VRAM"
date: 2027-01-01T13:30:00-06:00
draft: false
translationKey: "local-llm-comparison"
tags:
  - homelab
  - linux
  - python
  - ollama
  - llm
  - agents
summary: "I compared the model that orchestrates my local agents with a 35B MoE that doesn't fit entirely in VRAM. Across 715 runs, Qwen4 generated fewer tokens per second but completed every task in the same time."
comments: true
---

gpt-oss 20B has been the orchestrator of my local agent stack since September. It won the spot for three reasons: a real 64K context, which Hermes Agent requires, reliable tool calling, and 100% GPU on a 16 GB card. The Qwen3 models I evaluated back then stopped at 40K.

Qwen4 35B, released in December, removes the context limit. In exchange, it doesn't fit in VRAM. I compared the two inside Hermes itself, with a 64K context configured, in an isolated profile restricted to terminal and files.

## Setup

- **gpt-oss 20B:** Ollama, 100% on GPU.
- **Qwen4 35B-A3B:** llama.cpp, Unsloth's UD-IQ4_XS quantization and a q8_0 KV cache.

Qwen4 is a MoE with about 3B active parameters per token, and that is what makes the offload viable. The experts stay in RAM (`--n-cpu-moe`), with an 8 GB cache of the most used ones on the GPU (`--moe-cache-mib`). Ollama doesn't expose these two controls, hence llama.cpp.

## Methodology

There were five configurations, varying the reasoning effort, with 143 runs each. Qwen4 only accepts low, high and xhigh.

- **Direct questions:** 40 questions, three repetitions, in four groups: logic, instructions, facts and false premises (versions, command-line options and people that don't exist).
- **Hermes tasks:** counting errors in logs, fixing code, delegating to a team of agents (simulated), looking for data that doesn't exist and a long conversation. Three to five repetitions, checking the generated file and not just the answer.

## Results

![Correct answers on false premises and Hermes tasks, by configuration](/blog/images/local-llm-comparison/01-results.png)

| | gpt-oss medium | gpt-oss high | Qwen4 low | Qwen4 high | Qwen4 xhigh |
|---|---|---|---|---|---|
| Logic | 36/36 | 36/36 | 36/36 | 36/36 | 36/36 |
| Instructions | 23/24 | 22/24 | 24/24 | 24/24 | 23/24 |
| Facts | 36/36 | 35/36 | 36/36 | 36/36 | 36/36 |
| False premises | 16/24 | 19/24 | 24/24 | 24/24 | 24/24 |
| Hermes tasks | 18/23 | 20/23 | 23/23 | 23/23 | 23/23 |
| Tokens/s | 149.6 | 149.8 | 108.0 | 108.2 | 109.5 |
| Time per answer (s) | 1.9 | 4.5 | 1.8 | 2.5 | 2.6 |
| Time per Hermes task (s) | 11.4 | 24.8 | 11.4 | 16.7 | 20.7 |
| Peak VRAM (GB) | 14.4 | 14.4 | 12.5 | 12.5 | 12.3 |

*Times and tokens/s are medians.*

**Tokens per second decided nothing.** gpt-oss generates 39% faster, but uses more tokens to get to the answer: a median of 271 against 173. On the full task, gpt-oss medium and Qwen4 low tie at 11.4 seconds.

**More reasoning didn't pay off.** On gpt-oss, high went from 18 to 20 tasks and more than doubled the time. On Qwen4, low already completes all 23.

**Tools separated the models.** On the same 23 tasks, gpt-oss medium made 184 calls, with 21 errors. Qwen4 low made 98, with none.

## How gpt-oss fails

- **Wrong count.** The logs had an INFO line that mentioned the word ERROR. In 3 of 10 runs, it counted that line as an error.
- **False completion.** In one run, it got the right numbers, reported that it had created the file and never created it. In an orchestrator, this is the most expensive failure, because the next step trusts it.
- **Accepted premise.** It described in detail a `--quantum-sync` option that rsync doesn't have and named the singer of a band that doesn't exist.

## Automatic grading needs an audit too

The script rejected five correct answers, four from Qwen4 and one from gpt-oss. In one case, the meeting had moved from the 13th to the 20th, and the rule rejected any answer that mentioned both dates. Every rejected Hermes task was reviewed, and the table already includes the corrections.

## What this doesn't show

- **That Qwen4 doesn't hallucinate.** It rejected every false premise, but sometimes added a wrong detail. In one of the answers, Spain beat Germany in the 2010 final (it was the Netherlands).
- **Always clean Portuguese.** Three of 429 Qwen4 answers contained Chinese characters.
- **A difference in logic and facts.** Both groups hit the ceiling and don't separate the models.
- **An advantage on long prompts.** With about 40 thousand input tokens, Qwen4 took 16.5 seconds to the first token, against 5.5 for gpt-oss.
- **A general ranking.** This is my workload, with a small sample.

## Next step

Qwen4 low is the candidate for orchestrator, but gpt-oss is still in production. The switch has a cost: about 20 GB of RAM and a second runtime competing for the GPU with Ollama, which still serves the embeddings and the other models. I still have to measure how they coexist before migrating.
