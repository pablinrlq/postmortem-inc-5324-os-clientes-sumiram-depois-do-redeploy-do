<div align="center">

# 🧯 INC-5324 · Os clientes sumiram depois do redeploy do cadastro

<sub>Post mortem sem culpados · Descomplicando o Docker · Day 4</sub>

![Descomplicando o Docker](https://img.shields.io/badge/Descomplicando_o_Docker-Day_4-2496ED?style=flat-square&logo=docker&logoColor=white) ![revisão](https://img.shields.io/badge/revis%C3%A3o-aprovado-2ea44f?style=flat-square) ![MTTR](https://img.shields.io/badge/MTTR-4_min_58_s-0969da?style=flat-square) ![formato](https://img.shields.io/badge/formato-sem_culpados-8250df?style=flat-square)

</div>

> [!NOTE]
> Exercício de **Day 4** do treinamento *Descomplicando o Docker* (LINUXtips / plataforma MESA).
> **Cenário fictício de treinamento**: nenhum sistema, empresa ou cliente real foi afetado.

| 🧾 Ficha | |
|---|---|
| **Resultado da revisão** | ✅ Aprovado na revisão da plataforma |
| **MTTR (medido pela plataforma)** | ⏱️ 4 min 58 s |
| **Formato** | post mortem sem culpados, 8 seções |

## 📌 Resumo

Em 06/10 às 06:02 UTC o cadastro-svc foi reimplantado pelo script novo da CHG-2291 e às 06:03 o total de clientes caiu de 1284 para 0; clientes passaram a receber "cadastro não encontrado". O script reescrito não montava mais o volume nomeado cadastro-dados em `/data`, então o container novo subiu com um volume anônimo vazio. Corrigido montando de novo o cadastro-dados no script e refazendo o deploy, com os 1284 clientes recuperados e nenhum dado perdido.

## 💥 Impacto

De 06:03 UTC até a correção, todos os clientes que tentaram entrar receberam "cadastro não encontrado": a base aparente tinha 0 de 1284 clientes. Novos cadastros foram suspensos às 06:14 por feature flag para evitar escrita na base vazia. Nenhum dado foi perdido: os 1284 registros, até o CLI-01284, continuavam intactos no volume cadastro-dados.

## 🔎 Detecção

Detectado pelo alerta de negócio às 06:03 UTC (total de clientes caiu de 1284 para 0) e confirmado pelo suporte às 06:09 com reclamações de login. O healthcheck continuou verde, porque só verificava se o processo respondia, não se havia dados. O ticket foi escalado ao plantão às 06:31.

## ⏱️ Linha do tempo

### 🧑‍🚒 Atendimento

- **15:26:49** · 🚨 Assumi o incidente
- **15:31:43** · Li o script de redeploy e os logs: queda para 0 clientes às 06:03 logo após o redeploy, restart sem efeito. O `docker ps` mostrou o container com um volume anônimo (hash) e o `docker volume ls` mostrou o cadastro-dados ainda existente.

  <details>
  <summary>💻 comandos</summary>

  ```bash
  $ cat /srv/deploy/redeploy-cadastro.sh
  $ tail -n 8 /var/log/incidente/*.log
  $ docker ps -a --format '{{.Names}} {{.Image}} {{.Status}} | {{.Mounts}}'
  $ docker volume ls
  ```

  </details>

- **15:31:52** · Li o script reescrito, que não tem nenhum `-v`, e contei os registros de cada volume: cadastro-dados tinha 1284 (o total esperado), homolog 1012 e teste 40. Provou que os dados estavam intactos no volume nomeado.

  <details>
  <summary>💻 comandos</summary>

  ```bash
  $ cat /srv/deploy/redeploy-cadastro.sh
  $ for v in cadastro-dados cadastro-dados-homolog cadastro-dados-teste
  $ do echo "== $v"
  $ docker run --rm -v $v:/d cadastro-svc:1.8.0 sh -c 'ls -la /d; wc -l /d/* 2>/dev/null | tail -3'
  $ done
  ```

  </details>

- **15:32:03** · Adicionei `-v cadastro-dados:/data` ao `docker run` do script e refiz o deploy: `/clientes/resumo` retornou `total=1284` `ultimo=CLI-01284` e o `docker inspect` mostrou o volume cadastro-dados montado em `/data`.

  <details>
  <summary>💻 comandos</summary>

  ```bash
  $ sed -i 's|-p 8081:8081 "\$IMAGEM"|-p 8081:8081 -v cadastro-dados:/data "$IMAGEM"|' /srv/deploy/redeploy-cadastro.sh && grep -n 'docker run' /srv/deploy/redeploy-cadastro.sh && bash /srv/deploy/redeploy-cadastro.sh && sleep 4 && curl -s localhost:8081/clientes/resumo
  $ echo
  $ docker inspect -f '…
  ```

  </details>

- **15:32:17** · ✅ **Conserto confirmado pelo servidor**

## 🧬 Causa raiz

A CHG-2291 reescreveu o `redeploy-cadastro.sh` para o runner novo de deploy ("simplificado: só o essencial") e a opção `-v cadastro-dados:/data` foi removida do `docker run`. A imagem declara `/data` como volume, então sem a montagem explícita o Docker criou um volume anônimo novo e vazio a cada redeploy. Os dados nunca foram apagados: continuaram no volume nomeado cadastro-dados, mas o container passou a ler outro volume. O restart feito no plantão anterior reaproveitou o mesmo volume anônimo, por isso não mudou nada.

## 🛠️ Resolução

Confirmei que o volume nomeado cadastro-dados tinha os 1284 registros (homolog e teste tinham 1012 e 40, descartados). Corrigi `/srv/deploy/redeploy-cadastro.sh` para incluir `-v cadastro-dados:/data` no `docker run` e refiz o deploy pelo script, para a correção valer nos próximos deploys. Validei: `docker inspect` mostrou volume cadastro-dados -> `/data` e `/clientes/resumo` retornou `total=1284` `ultimo=CLI-01284`. Não foi preciso restaurar o backup de 28/09, que teria perdido os cadastros da última semana. O servidor confirmou o conserto.

## ⚖️ O que ajudou e o que atrapalhou

> [!TIP]
> **O que ajudou**
>
> O `docker ps` mostrando um volume com nome de hash, o `docker volume ls` listando o cadastro-dados ainda existente, a contagem de linhas em cada volume e o diff mental entre o script antigo e o reescrito. A feature flag desligada às 06:14 garantiu que não havia escrita nova a reconciliar.

> [!WARNING]
> **O que atrapalhou**
>
> O healthcheck verde, o restart que parecia razoável mas não mudava o volume, e a tentação de restaurar o backup de 28/09, que perderia uma semana de cadastros.

## ✅ Ações para não repetir

| # | Ação |
|:-:|---|
| 1 | Revisar mudanças em scripts de deploy com diff obrigatório das opções de `docker run` (volumes, portas, rede). |
| 2 | Fazer o healthcheck verificar dados, por exemplo total de clientes maior que zero. |
| 3 | Adicionar teste pós-deploy que compara a contagem de clientes antes e depois. |
| 4 | Migrar o deploy para Docker Compose com volume nomeado declarado e versionado. |
| 5 | Alertar sobre volumes anônimos em serviços com estado. |

---

<div align="center">

<sub>📚 Exercício do treinamento <i>Descomplicando o Docker</i> (LINUXtips / plataforma MESA) · cenário fictício · formato sem culpados</sub>

</div>
