---
title: "Backup em casa, parte 14: todas as cópias conferidas (e o que cada teste prova)"
slug: "backup-parte-14-todas-as-copias-conferidas"
date: 2026-12-28T08:00:00-06:00
draft: false
translationKey: "home-backup-part-14"
tags:
  - backup
  - restic
  - rclone
  - google-drive
  - homelab
summary: "Juntei num lugar só os testes de cada cópia do meu backup: o restic, a nuvem e o disco frio. Todas bateram, mas cada teste prova uma coisa diferente. E fechei as duas pendências do Windows."
comments: true
---

Na [parte 13](/blog/pt-br/artigos/backup-parte-13-restauracao-completa/), restaurei o backup inteiro e terminei com duas pendências no Windows. As duas estão resolvidas. Antes de encerrar a série, quis responder uma pergunta: **eu conferi todas as cópias, ou só a principal?**

Os testes estavam espalhados por vários posts, então juntei tudo aqui.

## Cópia por cópia

![IMAGEM: o que foi conferido em cada cópia](/blog/images/home-backup-part-14/14a-copias-conferidas.png)

| Cópia | Como conferi | Resultado |
|---|---|---|
| Restic, no HD de 4 TB | Tirei tudo para outro HD e comparei com o original | 458.423 iguais, 0 diferenças |
| Meus arquivos de usuário do Windows (Documentos, Imagens, Vídeos), no Google Drive | Comparei o MD5 de cada arquivo com o que o Google guarda | 35.494 iguais, 0 diferenças |
| Assets 3D, no disco frio | Li o disco inteiro de volta e comparei com o original | 146.734 arquivos, 0 faltando, 0 diferentes |

(O MD5 é a impressão digital do arquivo: se o conteúdo muda, ele muda.)

Falta uma cópia nessa tabela: o espelho, que baixa o meu Google Drive para o HD de 8 TB todo dia em que o PC está ligado. Ele não teve um teste só dele. O `rclone` (o programa que faz a cópia) confere cada arquivo quando termina de baixar, e o espelho entra no restic, que foi testado inteiro.

## O que cada teste prova

Os três deram zero diferenças, mas não provam a mesma coisa.

1. **O restic é o mais completo.** Os arquivos saíram do backup, foram para outro HD e voltaram iguais. Foram 2.773,6 GiB em 9 h 02 min. É o teste que mais se parece com um desastre.
2. **O disco frio foi lido inteiro.** Ele guarda os arquivos soltos, como num HD comum, então ler e comparar já é o teste. Só que ele é uma foto daquele dia, e não acompanha mudanças.
3. **A nuvem foi conferida sem baixar.** O `rclone check` calculou o MD5 dos arquivos no meu PC e comparou com o MD5 que o Google calcula do lado dele. Isso prova que os 52,6 GiB chegaram inteiros. Não prova quanto tempo eu levaria para trazer tudo de volta.

Foi por isso que escrevi, nas partes 9 e 13, que aqueles testes não cobriam a nuvem. Eles não cobriam mesmo. A nuvem teve a conferência dela, na [parte 7](/blog/pt-br/artigos/backup-parte-7-nuvem/).

## As duas pendências do Windows

**Fast Startup.** É o recurso que faz o Windows "desligar" sem desligar de verdade, para ligar mais rápido. Com ele, o HD de 8 TB fica marcado como em uso, e o Linux pode montar o disco só para leitura. Fui desligar, e a opção nem existia mais: o `powercfg /a` (o comando que lista os modos de energia) mostrou que a hibernação e o Fast Startup não estão disponíveis. O HD monta normalmente, com leitura e escrita.

**Google Drive no Windows.** O app ainda não está instalado, mas eu precisava decidir como ele vai funcionar. A minha primeira ideia foi apontar o app para a pasta do espelho. O Claude foi contra, e desta vez ele tinha razão:

- o espelho do Linux é de mão única: só baixa da nuvem;
- o app do Windows é de mão dupla: o que muda no PC vai para a nuvem;
- o espelho transforma os documentos do Google em `.docx` e `.xlsx`. O app veria esses arquivos como novos e mandaria tudo para o Drive, duplicado;
- pior: o espelho tiraria da pasta os atalhos que o app cria para os documentos do Google, e o app poderia entender isso como uma ordem para apagar os originais.

Então vai ser no modo **streaming**: os arquivos aparecem no Windows, mas só são baixados quando eu abro. Não cria uma segunda cópia no HD, e um programa não briga com o outro. O preço é precisar de internet para abrir o que não estiver salvo no PC.

## Depois dos testes

O teste completo terminou em 2 de dezembro. De lá até 26 de dezembro:

- **Nuvem:** o sync dos arquivos de usuário do Windows rodou 16 vezes, sem nenhum erro. Só 3 vezes tinha algo novo para mandar.
- **Restic:** 2 backups, nos dias 5 e 16.

São poucos backups do restic, e é de propósito. Nem sempre deixo o PC ligado e, com tudo testado, passei a ligar o HD de backup só quando muda alguma coisa importante. Na parte 15 eu conto o que ganho e o que perco com isso.

## O que isso não faz

- A conferência completa da nuvem foi feita uma vez, depois do primeiro envio. No dia a dia, o sync compara tamanho e data, não o MD5.
- Não baixei a pasta inteira da nuvem para um PC novo. Se eu perder os dois HDs de casa, sei que os arquivos estão lá, mas não medi o tempo de volta.
- O teste completo vale para o backup de 1º de dezembro. Os backups seguintes não foram restaurados inteiros.
- O disco frio só vale para a data em que foi conferido. A próxima conferência é em fevereiro.
- Conferir uma cópia não cria outra. Parte dos meus arquivos continua com duas cópias, as duas em casa.

## Próximo passo

Esse último ponto é o assunto da parte 15, que encerra a série: como ficou o meu 3-2-1, o que ele cobre e o que eu decidi deixar de fora.
