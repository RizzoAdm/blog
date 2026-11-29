---
title: "Backup em casa, parte 11: o que está no Drive fica no Drive (e onde o Claude errou)"
slug: "backup-parte-11-o-que-esta-no-drive-fica-no-drive"
date: 2026-12-04T08:00:00-06:00
draft: false
translationKey: "home-backup-part-11"
tags:
  - backup
  - google-drive
  - restic
  - sqlite
  - python
  - homelab
summary: "Tirei do Acervo 430 GiB de cópias do que já estava no Google Drive. A regra era simples, mas o Claude (Opus 5.5 Medium) insistiu tantas vezes em guardar duplicatas que essa insistência virou parte do post."
comments: true
---

Na [parte 10](/blog/pt-br/artigos/backup-parte-10-uma-casa-por-pasta/), terminei com um mapa: para cada pasta, decidir se a casa dela era o Drive ou o Acervo. Quando fui preencher, vi que não precisava de mapa nenhum.

## Antes de tudo: o backup que não rodou

De manhã, fui conferir a primeira noite do espelho automático. O espelho rodou à 1h e estava tudo certo. Mas o restic das 2h não deixou nenhuma linha no log.

O motivo: a dock (o suporte USB onde fica o HD de backup) estava desligada. Sem o HD, o systemd nem chegou a rodar o backup ("Dependency failed") e ficou tentando de novo a cada poucos minutos. Liguei a dock, montei o HD, e o backup rodou sozinho: 485.950 arquivos, sem erros.

Ninguém me avisou disso (o aviso de idade só dispara depois de 7 dias). Eu só descobri porque fui olhar. Vou criar um aviso imediato para esse caso.

## A regra

A regra ficou assim:

- **O que está no Google Drive fica só no Drive.** A cópia local é o espelho no HD de 8 TB, e o restic faz o backup dele toda noite para o HD de 4 TB.
- **Qualquer cópia fora disso sai**, seja idêntica ou uma versão desatualizada do mesmo arquivo.
- **O Acervo fica só com o que não está no Drive.** Depois eu decido, com calma, se alguma coisa vai para a nuvem.
- Se um dia eu quiser tirar algo do Drive, eu coloco no Acervo e apago do Drive. Na noite seguinte, o espelho põe a cópia antiga de lado.

Antes de apagar as cópias, conferi se o espelho estava mesmo no backup. O espelho tem 27.833 arquivos e o snapshot do restic tem 26.357. A diferença (1.476) é toda de `venv` e `node_modules` (pastas de bibliotecas de programação, que dá para baixar de novo) em projetos antigos. Elas ficam fora do backup de propósito.

## O que eu fiz

1. **Pasta compartilhada:** a cópia antiga no Acervo saiu inteira, 4.445 arquivos (5,94 GiB). 26 arquivos só existiam nela, porque tinham sido apagados de propósito na nuvem. Revisei a lista e descartei.
2. **Acervo inteiro:** um script comparou cada arquivo do Acervo com o espelho pelo MD5 (a "impressão digital" do conteúdo). Saíram **24.634 arquivos, 430,43 GiB**: fotos e vídeos (352,6 GiB), trabalho (68,2 GiB), documentos (≈ 7 GiB) e cópias de álbuns do Takeout. 2.700 desses conteúdos estavam repetidos mais de uma vez dentro do próprio Acervo.
3. **Versões desatualizadas:** quando o mesmo arquivo existia no mesmo caminho nos dois lados, mas com conteúdo diferente, e a versão do Drive era igual ou mais nova, a do Acervo saiu (4 arquivos).
4. **Pastas vazias:** 203 apagadas.

Nada foi apagado de vez. Tudo foi para a quarentena (`_to_delete`), e o snapshot do restic daquela manhã também guarda tudo.

O catálogo passou de 716.828 para **687.743 arquivos**, e de 4.267,4 para **3.831,1 GiB**.

Antes de mover cada arquivo, o script relê os dois lados para conferir o MD5 (foi 1h42 de leitura). Essa conferência travou 2 arquivos: eram documentos do Google que o espelho exporta de novo a cada sync. O arquivo exportado muda por dentro, mas mantém o tamanho e a data, e por isso o catálogo tinha guardado um MD5 antigo. Recalculei o MD5 dos dois e eles saíram como desatualizados.

![IMAGEM: o que está no Drive fica no Drive](/blog/images/home-backup-part-11/11a-drive.png)

## Onde o Claude errou (e por que você não deve deixar uma IA agir sozinha)

Uso o Claude como assistente neste projeto: ele escreve os scripts, testa com dados falsos e me passa os comandos. Neste dia, ele errou de dois jeitos.

**Primeiro, propôs um script desnecessário.** Para a pasta compartilhada, sugeriu criar um script novo para comparar o Acervo com o espelho. Eu perguntei por quê. Ele foi conferir e viu que o relatório do dia anterior já tinha essa comparação, e que para mover bastava melhorar um script que já existia. Ele mesmo admitiu que propôs por hábito, sem olhar antes.

**Segundo, e mais grave: a insistência.** Eu dei a regra logo no começo: o que está no Drive fica no Drive, e a duplicata sai. Mesmo assim, ele voltou ao assunto várias vezes, com prós e contras, casos especiais ("e se você perder o acesso a esta pasta?", "e esta outra se chama Temp...") e novas perguntas para eu decidir de novo. No mesmo dia, precisei chamar a atenção dele **5 vezes, 4 delas sobre essa mesma insistência**:

1. quando dei a regra pela primeira vez, ele respondeu com prós e contras dela;
2. propôs o script desnecessário e um mapa de pastas que já não fazia sentido;
3. transformou uns 85 arquivos que só existiam no Acervo numa revisão arquivo por arquivo, quando bastava deixá-los onde estavam;
4. recomendou fazer só uma parte do Acervo e deixar o resto "para uma decisão separada, pasta por pasta";
5. levantou de novo casos especiais e pediu para eu escolher outra vez entre opções. Aí eu perguntei quantas vezes ia precisar repetir a mesma coisa.

Isso **atrasou o projeto** e me fez **duvidar da confiabilidade** dele: se ele não seguia uma regra tão simples, o que mais estaria entendendo errado? Virou um rodeio: a mesma pergunta voltando, e eu sem sair do lugar.

O que eu tiro disso:

- **Não dá para deixar a IA agir sozinha, nem seguir todas as sugestões dela.** Ela erra, e erra com confiança. Eu leio cada comando e cada sugestão antes de aceitar.
- Para uma IA, cada cópia extra parece segurança. Para mim, é mais caminho para gerenciar e mais versão desatualizada. **Duplicata não é backup.** O backup é o espelho mais o restic.
- Apresentar opções é útil uma vez. Reabrir uma decisão que eu já tomei é ruído.
- Perguntar "por quê?" é barato, e não precisa saber programar para fazer essa pergunta. Foi ela que evitou o script desnecessário.
- As regras do projeto me protegem também dos erros dela: dry-run antes, relatório, quarentena, revisão e só então apagar.

(Para ser justo: a conferência que travou os 2 documentos, a contagem que explicou os 1.476 arquivos e a descoberta da dock desligada saíram desse mesmo trabalho junto com ele. Ele é um ótimo assistente rápido, mas quem decide e revisa sou eu, e quando eu decido, ele tem de seguir.)

## O que isso não faz

- Não protege contra exclusões na nuvem. Se alguém apagar algo no Drive (inclusive na pasta compartilhada), na noite seguinte o espelho põe o arquivo de lado, e o restic guarda o histórico pelo tempo da política de retenção. Não existe mais uma cópia no Acervo por trás.
- Não mexe em projetos 3D pela metade. Se uma pasta tem um arquivo de cena 3D, nada dentro dela sai, mesmo duplicado.
- Não apaga o que só existe no Acervo. Isso fica para eu decidir.
- O MD5 do catálogo pode ficar velho em documentos do Google exportados de novo. A trava pega isso na hora de mover, mas o catálogo não corrige sozinho.

## Próximo passo

Deixar as quarentenas uns dias e depois apagar. Criar o aviso imediato para quando o backup da noite não conseguir rodar.
