---
title: "Backup em casa, parte 13: restaurei o backup inteiro (e os jobs que caíam quando o PC acordava)"
slug: "backup-parte-13-restauracao-completa"
date: 2026-12-08T08:00:00-06:00
draft: false
translationKey: "home-backup-part-13"
tags:
  - backup
  - restic
  - systemd
  - homelab
summary: "Tirei os 2,7 TiB do backup para outro HD e comparei cada arquivo com o original: 458.423 iguais, nenhuma diferença. Também consertei os jobs que falhavam quando o PC acordava da suspensão, deixei um teste pequeno rodando sozinho todo mês e guardei a senha do backup num gerenciador de senhas."
comments: true
---

Na [parte 12](/blog/pt-br/artigos/backup-parte-12-aviso-imediato/), terminei com duas tarefas: o teste de restauração completo e guardar a senha do restic fora do PC. Fiz as duas. Mas antes, o aviso novo disparou pela primeira vez, e não do jeito que eu esperava.

## O primeiro aviso real (e os jobs que caíam quando o PC acordava)

O PC não estava desligado: estava suspenso. Liguei a dock e acordei o PC. Na hora, todos os jobs agendados que tinham perdido o horário dispararam juntos, no mesmo segundo. O aviso do backup apareceu ("não rodou"), eu fechei, e segundos depois o HD montou e o backup rodou normalmente. Foi alarme falso.

Olhando os logs, achei mais dois problemas da mesma causa. O espelho do Google Drive e a cópia dos meus arquivos de usuário do Windows para a nuvem falharam em 2 segundos, sem escrever nada no log deles. Os dois usam o `systemd-inhibit` (o comando que impede o PC de suspender enquanto o job roda), e o sistema recusou o pedido porque ainda estava terminando de acordar.

O conserto:

1. Os três jobs esperam 60 segundos antes de começar.
2. O aviso espera 3 minutos depois do horário do backup antes de decidir que ele não rodou.

Rodei as duas cópias perdidas à mão, já com a versão nova, e terminaram sem erro.

E uma correção da parte 12: lá eu escrevi que, com a dock desligada, era preciso rodar `sudo mount` para montar o HD. Não é. O HD está no fstab (a lista de discos que o Linux monta), e o systemd monta sozinho quando ele aparece. O Claude também afirmou que não montava, e quem mostrou o contrário foi o journal (o log do sistema). O aviso agora diz só "ligue a dock".

## O teste completo

Nos testes anteriores, eu tinha restaurado 19 arquivos sorteados e depois [uma pasta inteira](/blog/pt-br/artigos/backup-parte-9-teste-de-restauracao/). Faltava o teste de desastre: tirar tudo do backup.

O destino foi um HD de 2,5" de 4 TB que estava sem uso. Ele tem dois poréns: já teve setores com problema (hoje zerados) e é SMR (um tipo de HD que grava mal quando recebe muitos arquivos ao mesmo tempo, fora de ordem). Por isso, em vez do `restic restore` (que grava vários arquivos ao mesmo tempo), usei o `restic dump`, que tira o snapshot inteiro como **um único arquivo .tar**, gravado do começo ao fim, em sequência.

O script faz três coisas:

1. Grava o tar e, no caminho, calcula o MD5 (a impressão digital) de cada arquivo de dentro dele.
2. Compara cada um com o original no PC, separando o que mudou depois do backup, como na parte 9.
3. Relê o tar inteiro do HD e confere se o disco gravou exatamente o que recebeu.

Antes, testei com um restic falso em 8 casos (tudo certo, arquivo faltando, arquivo diferente, restic falhando no meio, tar corrompido…). Os testes pegaram dois erros no meu próprio teste antes de rodar de verdade.

## Resultado

![IMAGEM: velocidade da gravação do backup completo](/blog/images/home-backup-part-13/13a-velocidade.png)

- Tirar tudo do backup: **2.773,6 GiB em 9 h 02 min**, média de 87,3 MiB/s. Variou entre 54 e 118 MiB/s, e o HD SMR nunca travou.
- Comparação e releitura do tar, em paralelo: 6 h 55 min.
- **458.423 arquivos iguais. Nenhuma diferença, nenhuma falta, nenhum erro.**
- 17 arquivos mudaram depois do backup. Eram todos coisas do próprio Ubuntu (histórico de arquivos recentes, sessão da área de trabalho, logs). Tirei a maioria do backup. Só mantive as configurações do GNOME e o histórico de comandos do terminal.
- O tar relido do HD bateu com o MD5 calculado na gravação.

Ou seja: se o HD principal morrer, leva umas 9 horas para ter todos os meus arquivos de volta num disco. É o meu RTO (o tempo para voltar a ter os dados), medido, não estimado. Depois apaguei o tar, e o HD ficou guardado vazio para o próximo teste.

## O teste que roda sozinho

Um teste desses por ano basta. Mas eu queria algo menor e frequente, sem depender de eu lembrar. Agora, depois de cada backup que termina bem, um script confere quando foi o último teste. Se passou de 30 dias, ele sorteia 5 arquivos de cada área, compara com o snapshot e me avisa o resultado. Se der problema, o aviso fica na tela e o teste repete depois de cada backup até eu resolver. O primeiro deu 31 de 31 iguais, em um minuto.

Rodar depois do backup (e não num horário fixo) garante que o HD está ligado. Assim não aparece mais um caso de "não rodou porque a dock estava desligada".

## A senha fora do PC

A senha do restic só existia num arquivo dentro do próprio PC (e num papel). Se o PC morre, o backup sem a senha não serve para nada. Criei uma conta grátis no Bitwarden (um gerenciador de senhas), com verificação em duas etapas, e copiei a senha para lá sem que ela aparecesse na tela. Para conferir, comparei o MD5 da senha copiada do cofre com o MD5 do arquivo. Bateram.

## O que isso não faz

- Não extrai os 458 mil arquivos do tar para pastas. Num desastre real, isso é um passo a mais (e mais algumas horas).
- Não testa a restauração num PC novo, só num HD separado.
- Não testa a cópia na nuvem.
- O teste mensal é por amostra: 31 arquivos não provam que os outros 458 mil estão bons. Para isso existe o teste completo, uma vez por ano.

## Próximo passo

Desligar o Fast Startup do Windows (com ele ligado, o HD de 8 TB fica "em uso" e o Linux pode montar só para leitura) e conferir onde o Google Drive do Windows guarda a cópia dele, para ela não ir parar na nuvem duas vezes.
