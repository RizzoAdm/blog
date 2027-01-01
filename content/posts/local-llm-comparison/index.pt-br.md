---
title: "gpt-oss 20B contra Qwen4 35B como orquestrador de agentes em 16 GB de VRAM"
slug: "gpt-oss-contra-qwen4-orquestrador-local"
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
summary: "Comparei o modelo que orquestra os meus agentes locais com um MoE de 35B que não cabe inteiro na VRAM. Em 715 execuções, o Qwen4 gerou menos tokens por segundo, mas completou todas as tarefas no mesmo tempo."
comments: true
---

O gpt-oss 20B é o orquestrador do meu stack de agentes locais desde setembro. Ele ganhou a vaga por três motivos: 64K de contexto real, exigidos pelo Hermes Agent, tool calling confiável e 100% em GPU numa placa de 16 GB. Os modelos da família Qwen3 que avaliei na época paravam em 40K.

O Qwen4 35B, lançado em dezembro, elimina o limite de contexto. Em troca, não cabe na VRAM. Comparei os dois dentro do próprio Hermes, com 64K de contexto configurado, num perfil isolado e restrito a terminal e arquivos.

## Configuração

- **gpt-oss 20B:** Ollama, 100% em GPU.
- **Qwen4 35B-A3B:** llama.cpp, quantização UD-IQ4_XS da Unsloth e KV cache em q8_0.

O Qwen4 é um MoE com cerca de 3B de parâmetros ativos por token, e é isso que viabiliza o offload. Os experts ficam na RAM (`--n-cpu-moe`), com um cache de 8 GB dos mais usados na GPU (`--moe-cache-mib`). O Ollama não expõe esses dois controles, por isso o llama.cpp.

## Metodologia

Foram cinco configurações, variando o reasoning effort, com 143 execuções cada. O Qwen4 só aceita low, high e xhigh.

- **Perguntas diretas:** 40 perguntas, três repetições, em quatro grupos: lógica, instruções, fatos e premissas falsas (versões, opções de linha de comando e pessoas que não existem).
- **Tarefas no Hermes:** contagem de erros em logs, correção de código, delegação para uma equipe de agentes (simulada), busca de um dado inexistente e conversa longa. De três a cinco repetições, com verificação do arquivo gerado e não só da resposta.

## Resultado

![Acertos em premissas falsas e nas tarefas do Hermes, por configuração](/blog/images/local-llm-comparison/01-resultado.png)

| | gpt-oss medium | gpt-oss high | Qwen4 low | Qwen4 high | Qwen4 xhigh |
|---|---|---|---|---|---|
| Lógica | 36/36 | 36/36 | 36/36 | 36/36 | 36/36 |
| Instruções | 23/24 | 22/24 | 24/24 | 24/24 | 23/24 |
| Fatos | 36/36 | 35/36 | 36/36 | 36/36 | 36/36 |
| Premissas falsas | 16/24 | 19/24 | 24/24 | 24/24 | 24/24 |
| Tarefas no Hermes | 18/23 | 20/23 | 23/23 | 23/23 | 23/23 |
| Tokens/s | 149,6 | 149,8 | 108,0 | 108,2 | 109,5 |
| Tempo por resposta (s) | 1,9 | 4,5 | 1,8 | 2,5 | 2,6 |
| Tempo por tarefa no Hermes (s) | 11,4 | 24,8 | 11,4 | 16,7 | 20,7 |
| Pico de VRAM (GB) | 14,4 | 14,4 | 12,5 | 12,5 | 12,3 |

*Tempos e tokens/s são medianas.*

**Tokens por segundo não decidiu nada.** O gpt-oss gera 39% mais rápido, mas usa mais tokens até a resposta: 271 contra 173 na mediana. Na tarefa completa, o gpt-oss medium e o Qwen4 low empatam em 11,4 segundos.

**Mais raciocínio não compensou.** No gpt-oss, o high subiu de 18 para 20 tarefas e mais que dobrou o tempo. No Qwen4, o low já completa as 23.

**As ferramentas separaram os modelos.** Nas mesmas 23 tarefas, o gpt-oss medium fez 184 chamadas, com 21 erros. O Qwen4 low fez 98, sem nenhum.

## Como o gpt-oss falha

- **Contagem errada.** Os logs tinham uma linha INFO que citava a palavra ERROR. Em 3 de 10 execuções, ele contou essa linha como erro.
- **Conclusão falsa.** Em uma execução, obteve os números certos, informou que tinha criado o arquivo e não criou. Num orquestrador, essa é a falha mais cara, porque a etapa seguinte confia nela.
- **Premissa aceita.** Descreveu em detalhe uma opção `--quantum-sync` que o rsync não tem e deu nome ao vocalista de uma banda inexistente.

## A correção automática também precisa de auditoria

Cinco respostas certas foram reprovadas pelo script, quatro do Qwen4 e uma do gpt-oss. Num dos casos, a reunião tinha mudado do dia 13 para o dia 20, e a regra reprovava quem citava as duas datas. Todas as tarefas reprovadas no Hermes foram revisadas, e a tabela já traz a correção.

## O que isso não mostra

- **Que o Qwen4 não alucina.** Ele rejeitou todas as premissas falsas, mas às vezes acrescentou um detalhe errado. Numa das respostas, a Espanha venceu a Alemanha na final de 2010 (foi a Holanda).
- **Português sempre limpo.** Três de 429 respostas do Qwen4 trouxeram caracteres chineses.
- **Diferença em lógica e fatos.** Os dois grupos ficaram no teto e não separam os modelos.
- **Vantagem em prompts longos.** Com cerca de 40 mil tokens de entrada, o Qwen4 levou 16,5 segundos até o primeiro token, contra 5,5 do gpt-oss.
- **Um ranking geral.** É a minha carga de trabalho, com amostra pequena.

## Próximo passo

O Qwen4 low é o candidato a orquestrador, mas o gpt-oss continua em produção. A troca tem um custo: cerca de 20 GB de RAM e um segundo runtime disputando a GPU com o Ollama, que ainda serve os embeddings e os outros modelos. Falta medir essa convivência antes de migrar.
