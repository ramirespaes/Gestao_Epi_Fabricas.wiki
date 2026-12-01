# Testes, TDD e cobertura

## Complemento após a PR #165 — 01/12/2026

Corrigi a instrumentação dos subprocessos dos testes de seis scripts `.github` na [PR #165](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/165), integrada à `main` no commit [`67b86b15`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/67b86b15ec0ecc045125957086a8295b2e67e74c). Registrei **107 testes locais aprovados** e **100% de cobertura focal local (703/703 linhas)**. Na descrição da PR, a validação oficial permanecia pendente; posteriormente, o responsável confirmou no painel SonarCloud **100% de cobertura da pasta `.github`**. Distingo essa confirmação da cobertura geral de 97,2% da E4, medida no commit anterior. Os históricos de TDD desta página descrevem episódios demonstrados, sem atribuir retrospectivamente o método a todo o projeto.

## Atualização do CI — 30/11/2026

Na `main` `69b73171`, confirmei no [CI 46514668589, tentativa 2](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46514668589) zero falhas nas quatro suítes e a publicação dos quatro artefatos `cobertura-*`. A suíte unitária do backend manteve o gate de 75% de linhas; o frontend publicou LCOV sem gate próprio. Cada artefato contém TAP, LCOV e `SHA256SUMS`; a normalização para o SonarCloud conserva apenas linhas e une backend unitário e integração por arquivo e linha. Na E4, confirmei cobertura SonarCloud geral **97,2%**, backend **98,3%**, frontend **94,9%** e código novo **96,0%**, com Quality Gate OK em seis condições. Registro totais, pulados, TODO, fontes e limites em [Evolução do SonarCloud e do CI](Evolucao-SonarCloud-e-CI-2026); mantenho abaixo as medições datadas de 10–11/11 com seus escopos próprios.

## Validação histórica — `main`, 11/11/2026

Conferi a execução [CI #43054244942](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43054244942), commit [`e22e30f7702ced926c50b60ca3f65a20c4275e51`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/e22e30f7702ced926c50b60ca3f65a20c4275e51), com os seguintes resultados extraídos do log do GitHub Actions:

| Suíte | Total | Aprovados | Falhas | Outros |
|---|---:|---:|---:|---|
| Backend | 8.276 | 8.147 | 0 | 129 TODO |
| Frontend | 4.248 | 4.220 | 0 | 7 ignorados, 21 TODO |
| Scripts e verificações HML | 490 | 489 | 0 | 1 ignorado |

O backend registrou **86,47% de linhas, 92,07% de branches e 82,91% de funções cobertas**; os checksums das migrations e a integração PostgreSQL 16 efêmero passaram. Esses números correspondem ao commit de 11/11, diferente do conjunto histórico descrito abaixo.

O percentual de **83,07% no frontend** provém de auditoria instrumentada separada de 10/11, conferida diretamente em `summary.json` do ZIP fornecido. Não há medição equivalente do frontend publicada pelo CI para o merge da PR #109.

As reproduções RED, GREEN e REFACTOR de R2, seguidas pelo CI aprovado, estão registradas em [TDD — Correções R1/R2](TDD-Correcoes-R1-R2-D-ORF-6). O caso do Totem é uma correção com teste de regressão, mas não foi apresentado como TDD completo.

## Objetivo acadêmico

Eu verifico a qualidade do SafeWork com testes unitários, testes de integração e inspeção de cobertura. A disciplina exige **pelo menos 75% de cobertura no backend e 25% no frontend**. As medições abaixo foram associadas ao commit `fd4b5b72e30c249f129169aede3a09da194f8c77`, em **10/11/2026**. A cobertura do frontend é resultado de auditoria isolada; o CI usado como referência não publica esse percentual como gate.

## Resultados comprovados

| Camada | Meta | Cobertura de linhas | Resultado | Fonte |
|---|---:|---:|---|---|
| Backend | 75% | **86,47%** | Meta atingida | GitHub Actions, execução #42824803852, job “Backend unitário, checksums e frontend” |
| Frontend | 25% | **83,07%** | Meta atingida no escopo auditado | ZIP `SafeWork-Cobertura-Frontend-20261110(1).zip`, relatório `DIAGNOSTICO-FRONTEND.md` e `final-report/coverage-summary.json` |

### Backend — GitHub Actions

- Execução: [CI #42824803852](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/42824803852) — **success**, concluída em 10/11/2026.
- Commit: [`fd4b5b72e30c249f129169aede3a09da194f8c77`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/fd4b5b72e30c249f129169aede3a09da194f8c77).
- Comando executado no CI: `npm run test:ci`, configurado com `--test-coverage-lines=75`.
- Resultado do backend: **8.252 testes**, **8.123 aprovados**, **0 falhas**, **129 TODO** e **0 ignorados**.
- Cobertura informada pelo relatório do Node.js: **linhas 86,47%**, **branches 92,07%** e **funções 82,91%**.
- Os dois jobs do workflow terminaram com sucesso: testes/checksums/frontend e integração com PostgreSQL 16 efêmero.

### Frontend — auditoria instrumentada

Analisei o JavaScript próprio do frontend usando Node 22.23.4 e c8 10.1.3, com fontes inventariadas e arquivos não executados incluídos no denominador.

| Escopo | Linhas cobertas | Total de linhas | Cobertura |
|---|---:|---:|---:|
| 73 arquivos JavaScript próprios | 28.774 | 35.136 | 81,89% |
| 35 blocos JavaScript incorporados a HTML | 5.285 | 5.860 | 90,18% |
| **Total instrumentado** | **34.059** | **40.996** | **83,07%** |
| Cenário conservador com 304 trechos de atributos HTML não instrumentados contados como descobertos | 34.059 | 41.300 | **82,46%** |

- Suíte frontend: **4.243 testes**, **4.215 aprovados**, **0 falhas**, **7 ignorados** e **21 TODO**.
- Fontes próprias incluídas: **108**, com testes, dependências de terceiros, backend e ferramentas de publicação excluídos. A análise incluiu JavaScript em arquivos HTML e arquivos legados do frontend.
- O ZIP fornecido contém `run.log`, `summary.json`, `coverage-own.json`, `manifest.json`, `html-handlers.json`, `final-report/index.html`, `final-report/lcov.info` e auxiliares de auditoria.
- O CI executa os testes do frontend, mas **não há evidência de um gate de cobertura frontend de 25% configurado no workflow**. Portanto, o valor de 83,07% é uma medição isolada documentada, não um gate automático de CI.

## Comandos documentados

| Camada | Comando |
|---|---|
| Backend — testes | `cd backend && npm test` |
| Backend — cobertura | `cd backend && npm run test:cobertura` |
| Backend — CI e limite de 75% | `cd backend && npm run test:ci` |
| Frontend — testes | `cd frontend && npm test` |

## TDD — evidências disponíveis

O histórico da [PR #11](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/11) declara uso de TDD nas implementações de autenticação. A [PR #59](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/59) menciona testes RED/GREEN durante a integração do heartbeat do Totem. O commit [`530128e`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/530128eeace38e5b072678cf82b16b13158d2dba) contém implementação e testes associados. **Essas referências não comprovam toda a sequência histórica RED → GREEN → REFACTOR.** A documentação detalhada e as lacunas estão nos anexos `Auditoria-TDD-SafeWork-2026-11-10.md` e `Ciclo-RED-GREEN-REFACTOR-SafeWork.md`. A correção do Totem é registrada separadamente, com falha de checksum posterior à mudança funcional; não é prova de TDD completo.

## Limites da comprovação

Os percentuais de cobertura demonstram exercício de linhas sob os instrumentos e escopos descritos; **não comprovam, por si só, que foi adotado TDD na ordem teste-primeiro**, nem substituem testes reais de interface, navegação e fluxos completos na HML. As referências históricas PR #11 e #59 não comprovam sozinhas o TDD. Para R2, os relatórios de mutação e correção de 11/11 fornecem uma demonstração controlada do ciclo, agora acompanhada do CI Linux aprovado. A auditoria frontend utiliza auxiliares com caminhos absolutos do ambiente original e exige adaptação para ser reproduzida em outro computador.

**Referência histórica em 10/11/2026:** as metas numéricas de cobertura foram atingidas nas evidências analisadas; a demonstração histórica de TDD e o gate automático de cobertura frontend permanecem itens separados a comprovar.

## Correção do Totem — regressão e evidências de TDD (10/11/2026)

Na correção das imagens da [PR #107](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/107), a primeira execução do [CI #42892277112](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/42892277112) terminou com falha. O relatório técnico identifica divergência entre o SHA-256 esperado no teste de integridade e o `totem.js` já modificado. Atualizei o pino no commit `32b121a` e a validação final da PR foi registrada como aprovada.

O relatório local registra 4.248 testes de frontend aprovados, 490 testes específicos de homologação aprovados e 684 testes do Totem aprovados. Essas contagens vieram do relatório operacional; não tenho anexados aqui os logs individuais completos dessas três suítes. O teste específico do pino SHA-256 registrou cinco aprovações e zero falhas.

**Limite metodológico:** a falha de integridade ocorreu *após* a mudança funcional. Isso comprova uma falha de regressão seguida de ajuste e validação, mas **não** um ciclo TDD completo, iniciado por teste RED antes da implementação. Não há prova independente de uma refatoração posterior. O caso está classificado como **TDD parcialmente evidenciado**.

O relatório técnico da correção e os documentos TDD de apoio acompanham este pacote.

## Resultado da PR #109

A [PR #109](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/109) foi incorporada à `main` em 11/11. O [CI da PR](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43042141669) e o [CI da main](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43054244942) passaram. A aprovação do SonarCloud na PR não significa que a análise de segurança da `main` tenha passado; a distinção está em [Segurança e Observabilidade](Seguranca-e-Observabilidade).


---

[Voltar ao índice](Home) · [Matriz de evidências](Evidencias-e-Auditoria)
