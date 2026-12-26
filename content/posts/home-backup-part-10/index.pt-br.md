---
title: "Backup em casa, parte 10: uma casa para cada pasta (e o espelho do Drive no automático)"
slug: "backup-parte-10-uma-casa-por-pasta"
date: 2026-12-03T08:00:00-06:00
draft: false
translationKey: "home-backup-part-10"
tags:
  - backup
  - rclone
  - google-drive
  - systemd
  - sqlite
  - homelab
summary: "Comparei o Acervo com a nuvem pasta por pasta e quase tudo estava nos dois lugares. Decidi que cada pasta tem uma casa só, e para isso o espelho do Google Drive precisou virar uma tarefa diária, com uma trava contra apagão."
comments: true
---

Na [parte 9](/blog/pt-br/artigos/backup-parte-9-teste-de-restauracao/), terminei dizendo que queria olhar, pasta por pasta, o que está duplicado entre o Acervo e a nuvem. Fiz isso, e o resultado mudou o plano.

## Primeiro, atualizar tudo

Uma comparação só vale se os dois lados estão atuais. Então:

1. **Atualizei o espelho do Google Drive** (a cópia de mão única da nuvem no HD de 8 TB). Primeiro rodei um dry-run (ensaio que só mostra o que faria): 57 arquivos novos e 14 que mudaram ou saíram da nuvem, quase todos na pasta que outra conta compartilha comigo. Depois rodei de verdade, sem erros. O espelho nunca apaga: o que sai da nuvem vai para uma pasta de "fora da nuvem" com a data do dia.
2. **Refiz o catálogo** (o banco SQLite com o caminho, o tamanho e o MD5 de cada arquivo do HD): 716.819 arquivos, 4.267,4 GiB, 0 erros. (Na primeira tentativa, esqueci de excluir a pasta onde guardo as cópias do próprio catálogo, e o HD "cresceu" 15 GiB. Um script de comparação entre scans mostrou isso na hora, e refiz o scan com o comando certo.)

## O relatório

Com o Claude, escrevi um script que só lê o catálogo e compara pelo MD5. Arquivos vazios e auxiliares do sistema (`desktop.ini`, `Thumbs.db`) ficam de fora. Para cada pasta da nuvem, ele mostra quanto tem cópia no Acervo.

- As 38 pastas da nuvem que posso mexer (370,7 GiB) estão **100 % ou mais de 95 % no Acervo**.
- Na nuvem inteira, só 64 arquivos (0,52 GiB) não têm cópia no Acervo, e 55 deles são arquivos novos da pasta compartilhada.
- Na lixeira do Ubuntu no HD de 8 TB, achei 47 documentos que foram parar lá quando eu organizei pastas à mão. 44 tinham cópia no Acervo. **Um não tinha cópia em lugar nenhum.** (Ainda bem que eu não esvaziei a lixeira.)

## O problema de verdade

O relatório mostrou que não faltava nada. O problema era o contrário: tudo existia em três versões. A pasta compartilhada é o melhor exemplo:

1. a original, no Drive da outra conta, onde a dona organiza e apaga coisas de propósito;
2. o espelho no meu HD;
3. uma cópia dentro do Acervo, que eu fiz em novembro e que fica um pouco mais desatualizada a cada semana.

A terceira não protege nada: o espelho e o restic já guardam a pasta. Ela só confunde.

## A regra nova: uma casa por pasta

Decidi que cada pasta tem **uma casa só**:

- **Pasta viva** (eu ou outra pessoa ainda edita, compartilhada, uso no dia a dia): a casa é o **Google Drive**. A cópia local é o espelho, que o restic guarda toda noite. A cópia no Acervo sai. O que só existe nela foi apagado de propósito na nuvem e não volta.
- **Arquivo morto**: a casa é o **Acervo**. A pasta sai do Drive e entra no backup da nuvem, como os meus arquivos de usuário do Windows. Assim ela continua tendo uma cópia fora de casa.

![IMAGEM: uma casa por pasta, Drive ou Acervo](/blog/images/home-backup-part-10/10a-casas.png)

Ainda não apaguei nada. Primeiro preciso preencher o mapa, pasta por pasta.

## O pré-requisito: o espelho no automático

Até agora eu rodava o sync do espelho à mão, de vez em quando. Com a regra nova, para as pastas vivas o espelho passa a ser a única cópia local, então ele não pode ficar parado. Agora:

1. Um timer do systemd roda o sync **todo dia à 1h, uma hora antes do restic**, para que o backup da noite pegue o espelho atualizado.
2. Ele usa a mesma trava do restic e do sync da nuvem: dois jobs nunca leem o disco ao mesmo tempo.
3. **Trava contra apagão:** antes do sync, um dry-run conta quantos arquivos iriam para a pasta de "fora da nuvem". Se forem mais de 200, ele não sincroniza nada e deixa um aviso na tela até eu fechar. Se a outra conta apagar a pasta compartilhada inteira, o espelho não fica vazio de madrugada. (200 é um número para começar a medir.)
4. Se o espelho passar 3 dias sem um sync bem-sucedido, recebo um aviso.

Antes de instalar, testei o script com um `rclone` falso em 12 cenários: o normal, a trava, nuvem respondendo vazia, HD desmontado e outros.

Mesmo assim, a primeira execução de verdade mostrou uma falha. Eu rodei o sync duas vezes no mesmo dia, e um arquivo da pasta compartilhada mudou entre as duas. A segunda execução pôs a versão antiga no mesmo caminho da pasta do dia e **sobrescreveu** a que tinha ido para lá de manhã. Nada se perdeu, porque aquela versão estava no snapshot do restic da madrugada, mas o desenho estava errado. Corrigi: se a pasta do dia já existe, a execução ganha uma pasta com a data e a hora. Nada posto de lado é sobrescrito.

## O que isso não faz

- Não apaga nada. O relatório e o sync só leem, copiam ou põem de lado.
- A comparação é por MD5. Um documento do Google exportado de novo pode ter bytes diferentes e aparecer como "sem cópia" mesmo sendo o mesmo texto.
- A trava conta arquivos, não tamanho. Um único arquivo grande apagado na nuvem passa sem aviso (e vai para a pasta de "fora da nuvem", não some).
- O espelho segue a nuvem: se a outra conta apagar algo, na noite seguinte isso sai do espelho também. Fica guardado na pasta de "fora da nuvem" e nos snapshots do restic, mas não no espelho.

## Próximo passo

Preencher o mapa das casas e começar pela pasta compartilhada: tirar a cópia desatualizada do Acervo, com relatório, quarentena e revisão antes de apagar.
