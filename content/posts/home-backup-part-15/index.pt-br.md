---
title: "Backup em casa, parte 15: o fim da série (e como ficou o meu 3-2-1)"
slug: "backup-parte-15-fim-da-serie"
date: 2026-12-29T08:00:00-06:00
draft: false
translationKey: "home-backup-part-15"
tags:
  - backup
  - restic
  - rclone
  - google-drive
  - homelab
summary: "De cinco HDs antigos e cópias espalhadas para uma rotina simples e testada. Como ficou, o que tem três cópias, o que só tem duas, e o que aprendi no caminho."
comments: true
---

Na [parte 1](/blog/pt-br/artigos/backup-parte-1-juntando-hds-antigos/), eu tinha cinco HDs antigos, dois deles com defeito, muita coisa na nuvem e nenhuma rotina. O objetivo era ter um backup confiável e chegar no 3-2-1 (3 cópias, 2 mídias diferentes, 1 fora de casa) para os arquivos principais.

Este é o último post da série. Aqui está como ficou, inclusive a parte que não chegou no 3-2-1.

## Antes e depois

![IMAGEM: onde está cada cópia](/blog/images/home-backup-part-15/15a-como-ficou.png)

**Antes:** os mesmos arquivos repetidos em vários HDs, projetos divididos entre o PC e a nuvem, e nenhum backup automático.

**Depois:**

- um HD de 8 TB com tudo organizado por assunto: 687.743 arquivos, 3.831,1 GiB;
- um catálogo com o caminho, o tamanho e o MD5 (a impressão digital) de cada arquivo;
- duas tarefas que rodam sozinhas todo dia em que o PC está ligado: o espelho do Google Drive e o envio dos meus arquivos de usuário do Windows (Documentos, Imagens, Vídeos) para a nuvem;
- o restic, que começa sozinho quando eu ligo o HD de backup;
- um aviso na tela quando o backup não roda, e outro se ele encolher demais.

No caminho, resgatei 22.805 arquivos que só existiam nos dois HDs com defeito. Também tirei 456,6 GiB de duplicados na [parte 2](/blog/pt-br/artigos/backup-parte-2-apagar-so-com-prova/) e mais 430 GiB de cópias do que já estava no Drive, na [parte 11](/blog/pt-br/artigos/backup-parte-11-o-que-esta-no-drive-fica-no-drive/).

Três dos HDs antigos ganharam trabalho novo: um recebe o restic, outro virou o disco frio, e o terceiro fica guardado vazio para o teste de restauração. (Os dois últimos são os que tinham defeito. Por isso nenhum deles guarda a única cópia de nada.)

## Cheguei no 3-2-1?

Para uma parte dos arquivos, sim.

| O quê | Cópias | Onde | Fora de casa? |
|---|:---:|---|:---:|
| O que está no Google Drive | 3 | Drive, espelho no 8 TB, restic | Sim |
| Arquivos de usuário do Windows | 3 | 8 TB, restic, Drive | Sim |
| Acervo e o resto do 8 TB | 2 | 8 TB, restic | Não |
| Minha pasta do Linux | 2 | SSD, restic | Não |
| Assets 3D | 2 | 8 TB, disco frio | Não |
| Jogos | 1 | 8 TB (reinstalo se precisar; alguns saves vão para o restic) | Não |

(Ficam de fora os itens da lista de exceções: Downloads, cache e outras coisas que dá para baixar de novo.)

O que só existe no Acervo não está no 3-2-1. Se a casa pegar fogo, ou se alguém levar o PC e os HDs, eu perco essa parte. Pensei em um terceiro disco em casa e em deixar um HD fora de casa, e desisti dos dois. Decidi que, para esses arquivos, duas cópias bastam por enquanto. Se algum deles ficar mais importante, eu mudo para o Drive: ele entra no espelho na próxima vez que o PC ligar, e no restic no backup seguinte.

É um risco que eu conheço e aceitei, o que é bem diferente de não saber que ele existe.

## O backup não roda toda noite

Montei tudo para o restic rodar às 2h, todo dia. Na prática, não é assim que eu uso. Nem sempre deixo o PC ligado e, depois que tudo foi testado, passei a ligar o HD de backup só quando muda alguma coisa importante. Em dezembro, depois do teste completo, foram dois backups: dias 5 e 16.

**O que eu ganho:** o HD de backup passa quase todo o tempo desligado. Um vírus, ou um comando errado meu, não alcança um disco desligado.

**O que eu perco:** o que eu criar ou mudar entre um backup e outro só existe no HD de 8 TB. Se ele morrer nesse intervalo, isso se perde. (O que está no Drive e os arquivos de usuário do Windows correm menos risco, porque a cópia na nuvem não depende do HD de backup.)

Para mim funciona, porque a maior parte do que está só em casa é arquivo antigo, que não muda. Se eu voltar a trabalhar todo dia com arquivos que só existem no Acervo, ligo o HD todo dia também.

## O que eu aprendi

1. **Nome de arquivo não prova nada.** De 12.945 arquivos com nome de cópia, tipo `foto(1).jpg`, só 1.226 eram mesmo cópias. Se eu tivesse apagado pelo nome, teria perdido milhares de fotos.
2. **Lista só do que fica de fora.** O meu backup rodava sem erro toda noite, e uma pasta importante não estava nele, porque eu tinha esquecido de colocar na lista. Agora entra tudo, menos as exceções.
3. **"Rodou sem erro" não é "está tudo certo".** O backup que não rodou porque a dock estava desligada também não deu erro nenhum. Eu só descobri olhando.
4. **Backup sem teste é esperança.** Hoje eu sei que tudo volta e que leva umas 9 horas, porque medi.
5. **A IA ajuda muito, mas quem decide sou eu.** O Claude escreveu os scripts e testou com dados falsos. Também insistiu em ideias que eu já tinha recusado e disse que tinha gravado um arquivo que não gravou. Conferir pegou os dois casos.

## Daqui para frente

A rotina de manutenção ficou pequena:

| Quando | O quê | Quem faz |
|---|---|---|
| Todo dia em que o PC liga | Espelho e nuvem | Sozinho |
| Quando muda algo importante | Ligar o HD de backup (o restic começa sozinho) | Eu |
| No primeiro backup depois de 30 dias | Teste com arquivos sorteados | Sozinho |
| Uma vez por mês | Apagar versões da nuvem com mais de 6 meses | Sozinho |
| A cada 6 meses | Restaurar uma pasta inteira | Eu |
| Uma vez por ano | Restaurar o backup inteiro | Eu |
| Fevereiro | Conferir o disco frio | Eu |

E ainda tem coisa para fazer, sem pressa:

- reconstruir os 659 arquivos auxiliares do Google Fotos que apaguei por engano na parte 2 (nenhuma foto se perdeu), usando uma exportação nova;
- olhar outros HDs externos que ainda não passaram pelo catálogo;
- decidir se alguma coisa do Acervo vai para o Drive.

## O que isso não faz

- Não protege o que só está em casa contra incêndio ou roubo.
- Não criptografa a cópia da nuvem. Quem entrar na minha conta Google lê os arquivos. (O restic, em casa, é criptografado.)
- Não guarda o histórico para sempre. O restic mantém 7 cópias diárias, 4 semanais e 6 mensais, contando só os dias em que houve backup.
- Não funciona com o PC desligado. O espelho e a nuvem recuperam o atraso quando eu ligo o PC. O restic espera eu ligar o HD de backup.

## Fim

O projeto levou cerca de um mês, e a maior parte do tempo não foi fazer backup. Foi descobrir o que eu tinha, o que era repetido e o que importava. O backup em si foi a parte fácil.

Se você quer começar, eu começaria pelo mesmo lugar: uma lista do que você tem e de onde está. Depois faça uma cópia, e tente restaurar uma pasta dela antes de confiar.

Obrigado por acompanhar até aqui!
