---
title: "Meu agente local rodava com --yolo sem eu ter pedido"
date: 2027-01-02T08:00:00-06:00
draft: false
translationKey: "agent-without-yolo"
slug: "agente-sem-yolo"
tags:
  - homelab
  - linux
  - ollama
  - llm
  - agents
summary: "O Paperclip sempre abre o Hermes com --yolo, sem opção para desligar. Tirei o parâmetro, criei regras de aprovação para sete tipos de ação e testei o que acontece quando um comando é recusado."
comments: true
---

O Paperclip, o gerenciador de tarefas do meu stack de agentes, sempre abre o Hermes com `--yolo`. O parâmetro está fixo no adapter, sem opção para desligar, e libera o que o agente decidir rodar com o meu usuário. Só uma lista curta de comandos catastróficos continua proibida. A justificativa está num comentário do código: não há terminal para aprovar nada, então os prompts só travariam a execução.

Faz sentido para um sandbox. O meu agente roda no host.

## O que acontece sem o parâmetro

Eu já tinha um wrapper entre o Paperclip e o Hermes, e ele passou a remover o `--yolo` antes de repassar os argumentos. A dúvida era o que o Hermes 1.1.2 faz com um comando perigoso quando não há ninguém para aprovar. A resposta está no código: em modo `-q`, ele recusa na hora. Não espera timeout e não encaminha o pedido para outro canal.

Um detalhe que passaria despercebido: a permissão fica gravada na sessão. Uma sessão criada com `--yolo` continua com ele quando é retomada, mesmo que o parâmetro não venha mais. Foi preciso zerar as sessões antigas.

## O filtro padrão não basta

O Hermes reconhece como perigosos comandos como `rm -r`, `git push --force`, `chmod 777` e `curl | bash`. Passam direto: `rm` de um arquivo, `git push` comum, `pip install`, `cat .env` e `curl` enviando dados.

Para esses, usei o `approvals.tools`, que aplica uma regra por ferramenta e por argumento:

```yaml
approvals:
  mode: manual
  tools:
    "terminal(command=git push*)": ask
    "terminal(command=rm *)": ask
```

O `ask` se adapta ao contexto. No Telegram e no terminal, pergunta toda vez. No Paperclip, recusa. A alternativa, `approvals.deny`, proíbe em todos os canais, sem opção de aprovar.

![Pedido de aprovação do Hermes no Telegram, disparado pela regra do rm](/blog/images/agent-without-yolo/01-telegram-approval.png)

Também troquei o modo de aprovação. O padrão é `smart`, em que um modelo auxiliar aprova sozinho o que considera de baixo risco. Em `manual`, quem decide sou eu.

Um cuidado: uma única regra malformada faz o Hermes recusar todas as chamadas de ferramenta. Ele falha fechado, o que é o certo, mas convém rodar `hermes approvals test` depois de cada mudança.

## O que apareceu nos testes

![O destino de um comando perigoso no Paperclip, antes e agora, e no Telegram](/blog/images/agent-without-yolo/02-fluxo.png)

**O teste óbvio não provava nada.** As regras `ask` valem até com `--yolo`, então um `rm` recusado não mostraria que o parâmetro saiu. Usei `chmod 777`, que só o filtro nativo barra. Foi recusado, e o arquivo ficou como estava.

**O Paperclip não aceitava o aviso.** O agente tentou marcar a tarefa como bloqueada e recebeu um HTTP 422: um agente só pode bloquear uma tarefa se houver algo pendente para alguém resolver. O script que entrega as respostas agora cria um cartão na própria tarefa. Quando eu respondo, o agente retoma.

**O filtro também lê a resposta.** Pedi uma explicação do `rm -rf`, e a entrega foi recusada, porque o texto da resposta vai dentro do comando. O script passou a reconhecer esse caso e a pedir o envio por arquivo. Na repetição, o modelo resolveu de outro jeito: reescreveu a explicação sem citar o comando.

**Negar encerra a ação, não a conversa.** No Telegram, neguei um `rm`, e o comando não rodou:

![O mesmo pedido negado: o comando não roda, e o modelo pede confirmação por texto](/blog/images/agent-without-yolo/03-telegram-denied.png)

A resposta do modelo merece atenção. Ele diz que não pode apagar arquivos diretamente e pede uma confirmação por texto para rodar o `rm`. Essa confirmação não vale como aprovação. Quem decide é o Hermes, fora do modelo, e uma nova chamada do `rm` passaria pela mesma regra e abriria outro pedido.

O modelo também reage de formas diferentes à recusa, que fica no histórico com a instrução de não insistir. Em outro teste, repeti o pedido na mesma conversa, e ele nem tentou. Para mudar de ideia, o caminho mais seguro é abrir uma sessão nova.

## Resultado

- Nenhuma tarefa do Paperclip roda com `--yolo`.
- Sete tipos de ação exigem a minha aprovação: apagar arquivos, commit, push, remover modelos, instalar pacotes, ler credenciais e enviar dados.
- Um comando recusado vira uma tarefa bloqueada, com o comando e o motivo no comentário.
- A equipe de agentes continua funcionando sem mudanças.

## O que isso não faz

- **Não é um sandbox.** As regras comparam o texto do comando. Um script salvo em arquivo faz qualquer coisa da lista sem que o filtro perceba.
- **Não cobre tudo.** `mv` e sobrescrever um arquivo continuam livres, por escolha minha: bloquear os dois travaria tarefas normais.
- **Não permite aprovar à distância no Paperclip.** O cartão retoma a tarefa, mas não libera o comando. Se eu concordar com ele, eu mesmo rodo.

## Próximo passo

Isolamento. Hoje o agente roda com o meu usuário e alcança tudo o que eu alcanço, e as regras só reduzem o risco. Rodar com um usuário próprio ou num container, com acesso de rede restrito, limita o estrago de um comando que escape do filtro. Enquanto isso não estiver resolvido, o Paperclip continua acessível só em localhost.
