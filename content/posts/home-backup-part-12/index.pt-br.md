---
title: "Backup em casa, parte 12: o aviso que faltava (e a conferência que pegou mais um erro)"
slug: "backup-parte-12-aviso-imediato"
date: 2026-12-07T08:00:00-06:00
draft: false
translationKey: "home-backup-part-12"
tags:
  - backup
  - restic
  - systemd
  - sqlite
  - homelab
summary: "Criei um aviso que aparece na hora quando o backup da noite não consegue rodar, apaguei as quarentenas da parte 11 e conferi a primeira noite depois da limpeza. No caminho, uma conferência de MD5 pegou um erro que a ferramenta da IA dizia não existir."
comments: true
---

Na [parte 11](/blog/pt-br/artigos/backup-parte-11-o-que-esta-no-drive-fica-no-drive/), terminei com duas tarefas: apagar as quarentenas depois de uns dias e criar um aviso imediato para quando o backup da noite não conseguisse rodar. Fiz as duas e, de quebra, conferi a primeira noite depois da limpeza grande.

## O aviso que faltava

O problema: quando a dock está desligada, o systemd nem começa o backup das 2h, porque o HD de que ele depende não está lá. O script do backup avisa quando ele falha, mas nesse caso ele nunca roda, então não avisa nada. E o verificador de idade só reclama depois de 7 dias sem backup.

A primeira ideia foi o `OnFailure=` do systemd (uma linha que manda rodar outra coisa quando um serviço falha). Não serve. Quando quem falha é a dependência (o HD), o serviço do backup fica "inativo", não "com falha", e o `OnFailure=` nunca dispara. É justamente o caso que eu queria pegar.

Então ampliei o verificador de idade que já existia, em vez de criar outro:

1. Além da regra dos 7 dias, ele compara a hora da última execução agendada com a hora do último backup que terminou bem. Se a agendada for mais nova e o backup não estiver rodando, é porque ele não rodou.
2. Ele ganhou um horário novo, 2h10 (10 minutos depois do backup), além de 20 minutos depois de ligar o PC e do meio-dia.
3. O aviso fica na tela até eu fechar e já diz como resolver. Se o HD não está montado: ligar a dock e rodar `sudo mount /mnt/backup4tb` (montar já começa o backup). Se o HD está montado e o backup falhou: o comando para ver o motivo no log.

Se eu não resolver, o aviso volta no próximo boot e ao meio-dia. Quando o backup roda, ele para sozinho.

Testei com programas falsos no lugar do systemd, em 7 casos (dock desligada, backup com falha, backup ainda rodando, backup ok…). Depois testei na máquina, inclusive para ver se a notificação fica mesmo na tela. Na primeira noite, às 2h10, ele viu o backup das 2h e não avisou nada. O caso real de dock desligada ainda não aconteceu (e espero que demore).

![IMAGEM: o aviso quando o backup não roda](/blog/images/home-backup-part-12/12a-aviso.png)

## A primeira noite depois da limpeza

Na parte 11, tirei 29 mil arquivos do Acervo. A trava de encolhimento (da [parte 8](/blog/pt-br/artigos/backup-parte-8-excecoes-e-trava/)) para tudo se um backup novo tiver menos de 90% dos arquivos do anterior. A conta era chegar perto desse limite sem passar.

Deu 458.415 arquivos, 94% dos 485.950 de antes. A trava não disparou, a limpeza dos snapshots antigos rodou normalmente, e esse virou o número de referência para as próximas noites. O espelho do Drive (1h) e a cópia dos meus arquivos de usuário do Windows para a nuvem (3h30) também rodaram sem erro. A primeira limpeza mensal das versões na nuvem não achou nada para apagar, porque ainda não existe nenhuma versão.

## Apagar as quarentenas (e a contagem que mostrou que não tinha acabado)

Apaguei as três quarentenas da parte 11. Antes de tirar as linhas delas do catálogo, conferi o disco: uma das pastas ainda estava lá, com 5.139 arquivos e 75 GiB. O apagamento tinha parado no meio, sem nenhuma mensagem. Terminei de apagar, conferi que a quarentena estava vazia e só então tirei as 29.079 linhas do catálogo. O HD de 8 TB ficou com 3,6 TB livres.

Também aproveitei para:

- reler o MD5 de todos os documentos do Google que o espelho exporta (1.083 arquivos). Na parte 11, descobri que o catálogo podia guardar um MD5 velho desses arquivos. Só 2 estavam diferentes;
- apagar os 19 arquivos que o espelho tinha posto de lado: 17 da pasta compartilhada (a versão atual está na conta da dona) e 2 planilhas com cópia idêntica no Acervo, conferida de novo antes.

## Mais um erro da IA, pego pela conferência

Na parte 11, escrevi que não dá para seguir tudo o que a IA diz. Desta vez o erro não foi de opinião, foi de ferramenta.

O Claude atualiza a documentação do projeto e grava os arquivos no meu computador por uma ponte do app (ele não mexe direto no meu disco). Para cada arquivo que ele grava, ele me passa o MD5 esperado, e eu confiro com `md5sum` antes do commit.

Num desses arquivos, a ponte respondeu "gravado". Rodei o `md5sum` e o número não bateu: era o MD5 da versão anterior. O git disse que não tinha nada para commitar. O Claude tinha reaproveitado o caminho de uma gravação anterior, e a ponte entregou a cópia velha. Ele gravou de novo por um caminho novo, conferiu o tamanho no meu computador, e aí bateu.

Sem a conferência, o registro daquele dia não ia existir, e eu não ia perceber. A ferramenta disse "sucesso" e estava errada. Quem provou que estava certo foi o número conferido no meu computador, não a resposta dela. (Agora ele também confere o destino logo depois de gravar.)

## O que isso não faz

- O aviso só aparece com a minha sessão do Ubuntu aberta. Se o PC estiver desligado, não tem aviso, mas também não tem backup perdido: o backup roda quando eu ligar.
- Não avisa no celular, só na tela do PC.
- Não sabe se o backup que rodou está bom. Isso é trabalho da trava de encolhimento e do `check` do restic.
- O caminho "não rodou" só foi testado com programas falsos. O primeiro aviso real ainda vai acontecer.

## Próximo passo

O nível 3 do teste de restauração e guardar a senha do restic no Bitwarden (hoje ela só existe num arquivo no próprio PC).
