---
title: "Backup da minha IA local: o que dá para baixar de novo e o que não dá"
slug: "backup-da-ia-local"
date: 2026-12-31T15:00:00-06:00
draft: false
translationKey: "local-ai-backup"
tags:
  - backup
  - restic
  - sqlite
  - python
  - homelab
  - ollama
summary: "A minha IA local não estava em nenhum backup. Agora ela tem uma cópia por dia, em dois discos, com menos de um minuto de serviços parados. E eu já restaurei essa cópia para conferir."
comments: true
---

Quando terminei a [série sobre o backup de casa](/blog/pt-br/artigos/backup-parte-15-fim-da-serie/), ficou uma parte de fora, de propósito: a minha IA local. Ela estava na lista de exceções, esperando um backup só dela. Ou seja, até agora ela não estava em backup nenhum.

Por que não copiar as pastas junto com o resto? Porque ela tem vários bancos de dados abertos o tempo todo. Copiar um banco enquanto ele está gravando pode gerar uma cópia corrompida, e eu só descobriria no dia em que precisasse dela.

## O que eu não consigo baixar de novo

Os modelos (os arquivos grandes, que fazem a IA funcionar) são fáceis: um comando e eles voltam. O que não volta é o resto:

- as memórias que os agentes guardaram;
- as conversas do Open WebUI (a tela de chat que uso no navegador);
- as configurações, as senhas e os tokens;
- o histórico de tarefas e os resultados dos agentes.

Por isso decidi não copiar nenhum modelo, só a lista deles.

## Como funciona

![IMAGEM: as três etapas do backup](/blog/images/local-ai-backup/01-etapas.png)

1. **Espera a vez.** Se outro backup estiver rodando, ou se um agente estiver trabalhando, ele aguarda.
2. **Para quem grava dados.** O bot do Telegram, o chat, a memória e o gerenciador de tarefas saem do ar.
3. **Exporta os bancos e copia as pastas.** As pastas vão inteiras. A única lista que existe é a do que fica de fora (aprendi isso na [parte 8](/blog/pt-br/artigos/backup-parte-8-excecoes-e-trava/)).
4. **Religa tudo,** mesmo se alguma coisa der errado no meio.
5. **Confere.** Com os serviços já no ar, ele testa os bancos e calcula a impressão digital de cada arquivo.
6. **Grava um arquivo só** no HD interno e lê de volta do disco. Só depois disso troca o arquivo do dia anterior.

Quando eu ligo o HD externo, o restic (o programa do meu backup de arquivos) leva esse arquivo junto, criptografado.

Se falhar, recebo uma mensagem no Telegram. Se der certo, só um resumo por semana.

## O que quase ficou de fora

O Claude escreveu o script, e eu pedi para ele conferir tudo de novo antes de rodar. Apareceram duas coisas:

- **A chave secreta do Open WebUI.** Ela não fica junto com os dados, e sim dentro do container (o "pacote" onde o programa roda). Um backup só da pasta de dados não pega a chave. Sem ela, as conversas voltam, mas os logins e algumas conexões podem precisar ser refeitos.
- **Quatro pastas pequenas** que duas ferramentas criam sozinhas, fora do projeto. Não estavam na minha documentação.

O Claude também me disse que uma pasta minha ia para a nuvem todo dia. Eu achava que esse envio era manual, olhei no Drive e não encontrei. Fomos ver o registro, e ela estava lá, dentro de outra pasta. Serviu para confirmar uma decisão: o backup da IA tem senhas, então ele **não vai para a nuvem**.

## Resultado

- **53 segundos** com os serviços parados. Desses, 30 foram só um deles demorando para desligar.
- Um arquivo de **1,21 GB**, sem nenhum aviso.
- 11 bancos SQLite (um tipo de banco que é um arquivo só) conferidos, nenhum com problema.
- Restaurei a cópia do HD externo digitando a senha que guardo fora do PC. Voltou tudo igual, arquivo por arquivo.

Esse último item era o que eu mais queria ver. Eu tinha a senha guardada, mas nunca tinha usado essa cópia dela para restaurar alguma coisa.

## O que isso não faz

- Não prova que eu consigo remontar tudo num PC novo. Provei que os arquivos voltam iguais, não que os programas abrem com eles.
- Não guarda versões antigas no HD interno, só a última. As antigas ficam no HD externo, que passa a maior parte do tempo desligado.
- Não criptografa o arquivo do HD interno. Só a cópia do HD externo é criptografada.
- Não protege contra incêndio ou roubo: as duas cópias estão em casa.
- Não copia os modelos. Numa reinstalação, eu baixo tudo de novo.

## Próximo passo

Abrir os bancos restaurados em containers separados, sem mexer nos que estão em uso. E, com o backup pronto, finalmente atualizar o Hermes (o meu agente principal), que está algumas versões atrás. Eu tinha decidido só fazer isso depois de ter como voltar atrás.
