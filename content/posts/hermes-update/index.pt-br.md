---
title: "Atualizei o meu agente de IA local, e a atualização quebrou uma parte"
slug: "atualizei-o-agente-de-ia-local"
date: 2027-01-01T09:30:00-06:00
draft: false
translationKey: "hermes-update"
tags:
  - homelab
  - linux
  - python
  - ollama
  - agents
summary: "O Hermes, o meu agente principal, pulou da versão 0.21.5 para a 1.1.2. O chat e o Telegram continuaram funcionando, o gerenciador de tarefas não. Aqui está o que mudou, o que eu desliguei e como ficou."
comments: true
---

No [post anterior](/blog/pt-br/artigos/backup-da-ia-local/), eu terminei o backup da minha IA local. Um dos motivos era poder fazer isto aqui: atualizar o Hermes (o agente que recebe os meus pedidos e usa as ferramentas). Ele estava algumas versões atrás, e no caminho tinha a 1.0, que costuma ser onde as coisas mudam de verdade.

## Antes de atualizar

Além do backup diário, guardei uma cópia inteira da pasta do Hermes, de 931 MB. E tem um detalhe que o Claude achou lendo o código: depois que a versão nova grava no banco de dados, a antiga não consegue mais usar esse banco. Ou seja, voltar atrás não é só reinstalar a versão antiga. Eu preciso do programa antigo **e** dos dados antigos.

Também troquei o canal de atualização. Antes, cada atualização trazia até o que os desenvolvedores tinham acabado de mudar. Agora recebo só as versões estáveis.

## O que eu desliguei

A atualização em si foi um comando. Depois dela, apareceram quatro plugins (extensões) novos, já ligados, que eu não pedi. Aproveitei e pedi para o Claude fazer uma varredura em todos. Desligamos **51**: geração de imagem na nuvem, outros mensageiros, outros buscadores e por aí vai.

O que mais me chamou a atenção foi a busca na web. Eu uso o DuckDuckGo. Mas, se ele falhar, o padrão do Hermes é mandar a pergunta para outro serviço na nuvem, sem me perguntar. Desliguei isso também. Se o DuckDuckGo falhar, eu prefiro ver um erro.

Anotei tudo o que foi desligado e como religar, porque um dia eu vou precisar de algum deles (e não vou lembrar).

## O que quebrou

![IMAGEM: o caminho de uma tarefa, antes e depois da atualização](/blog/images/hermes-update/01-caminho.png)

Chat, memória, leitura de imagens e Telegram passaram nos testes. O Paperclip (o quadro onde eu crio tarefas para o agente) não. O Hermes até fazia a tarefa, mas não conseguia entregar a resposta.

O motivo: na versão nova, tudo roda dentro de um serviço só, que fica ligado o tempo todo. O Paperclip entregava os dados da tarefa (o número dela e a chave de acesso) para o comando do Hermes, e esses dados não chegavam mais até o lugar onde o trabalho acontece.

A solução foi um script pequeno, que o Claude escreveu, entre os dois. Ele guarda esses dados num arquivo temporário, só na memória do computador, e apaga quando a tarefa termina.

## E depois a IA errou sozinha

Com isso consertado, a conta de teste voltou certa: 399. Na segunda tarefa, eu pedi para usar a minha equipe de agentes (uma pesquisa, um escreve e um revisa). A resposta que apareceu foi esta:

```
$(cat /tmp/answer.txt)
```

Isso é um comando, não uma resposta. O pedido tinha chegado inteiro, mas o modelo se perdeu no meio do caminho, concluiu que eu não tinha falado em equipe nenhuma e fez tudo sozinho. Mal feito.

Já tinha acontecido parecido antes da atualização, e na época eu resolvi melhorando as instruções. Desta vez, colocamos uma trava no script que entrega a resposta. Se eu pedi a equipe, ele só aceita o texto que veio da equipe. Se não veio, ele recusa e diz o que fazer.

Repeti a tarefa e funcionou.

## Resultado

- Hermes na versão 1.1.2, funcionando no terminal, no Telegram e no Paperclip.
- 51 plugins desligados.
- Um script novo e uma trava.
- O backup automático do dia seguinte terminou sem erro, com **1,64 GB** e 62 segundos de serviços parados.

## O que isso não faz

- A trava não impede o modelo de errar. Ela impede que alguns erros cheguem até mim como se fossem resposta.
- Ela não confere se o texto está certo. No teste que funcionou, a equipe escreveu que o Google Calendar não tem tarefas (tem).
- O Hermes pesquisa na web, mas ainda não consegue abrir as páginas que encontra. O DuckDuckGo só faz a busca.

## Próximo passo

Voltar ao backup: abrir os bancos restaurados em containers separados, para provar que os programas funcionam com eles, e não só que os arquivos voltaram.
