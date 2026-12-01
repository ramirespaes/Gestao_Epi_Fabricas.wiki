# Testes, TDD e cobertura

## Referência oficial mais recente — `main` de 01/12/2026

Conferi o [CI `46666083296`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46666083296) e o [workflow SonarCloud `46670561252`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46670561252) do commit [`67b86b15ec0ecc045125957086a8295b2e67e74c`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/67b86b15ec0ecc045125957086a8295b2e67e74c). A [análise oficial `fd233580-30b3-450c-8d1a-0550e8a7b1dd`](https://sonarcloud.io/api/project_analyses/search?project=ramirespaes_Gestao_Epi_Fabricas&branch=main&ps=2), executada em **01/12/2026 às 11h43min33s (Brasília; 14h43min33s UTC)**, identifica esse mesmo SHA. O [Quality Gate](https://sonarcloud.io/api/qualitygates/project_status?analysisId=fd233580-30b3-450c-8d1a-0550e8a7b1dd) passou nas seis condições; a [consulta de issues não resolvidas](https://sonarcloud.io/api/issues/search?componentKeys=ramirespaes_Gestao_Epi_Fabricas&branch=main&resolved=false&ps=1) retornou **zero issues totais**. Registro as métricas oficiais de cobertura e duplicação abaixo, distinguindo-as dos resultados do CI e da E4 histórica.

### Cobertura consolidada, com fonte e escopo

| Escopo solicitado | Resultado oficial mais recente que consegui conferir | Fonte, data e commit | Limite |
|---|---:|---|---|
| Projeto inteiro | **97,4% de linhas**; 123.316 linhas a cobrir, 3.210 descobertas | [Medidas oficiais](https://sonarcloud.io/api/measures/component?component=ramirespaes_Gestao_Epi_Fabricas&metricKeys=coverage,line_coverage,lines_to_cover,uncovered_lines,new_coverage,new_line_coverage,new_lines_to_cover,new_uncovered_lines,duplicated_lines_density,new_duplicated_lines_density,bugs,vulnerabilities,code_smells,security_hotspots,alert_status), 01/12, `67b86b15` | Cobertura geral da análise atual; 97,2% pertence à E4 anterior. |
| Backend | **98,3% de linhas**; 85.471 a cobrir, 1.443 descobertas | [Medidas por pasta](https://sonarcloud.io/api/measures/component_tree?component=ramirespaes_Gestao_Epi_Fabricas&metricKeys=coverage,line_coverage,lines_to_cover,uncovered_lines&qualifiers=DIR&strategy=children&ps=100), 01/12, `67b86b15` | O CI unitário mede 86,82% com denominador diferente. |
| Frontend | **95,3% de linhas**; 30.815 a cobrir, 1.463 descobertas | Medidas por pasta, 01/12, `67b86b15` | O CI frontend mede 92,68% com outro escopo. |
| `deploy/hml` | **95,2% de linhas**; 6.327 a cobrir, 304 descobertas | Medidas por pasta, 01/12, `67b86b15` | O CI da suíte HML mede 95,68% de linhas, 91,71% de branches e 94,71% de funções; são denominadores distintos. |
| Pasta `.github` | **100,0% de linhas**; 703 a cobrir, zero descobertas | Medidas por pasta e [PR #165](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/165), 01/12, `67b86b15` | Os 703/703 locais da PR eram evidência focal anterior; a medição por pasta agora também é oficial. |
| Código novo | **97,6% de linhas**; 5.559 a cobrir, 132 descobertas | Medidas oficiais e [Quality Gate](https://sonarcloud.io/api/qualitygates/project_status?analysisId=fd233580-30b3-450c-8d1a-0550e8a7b1dd), 01/12, `67b86b15` | É `new_coverage`, não a cobertura geral. |

O pipeline importa quatro artefatos LCOV e normaliza **linhas** para o SonarCloud; não consolida branches nem funções entre suítes. Por isso, mantenho as métricas de branches e funções somente nas saídas próprias do GitHub Actions. Os percentuais “all files” do Node.js e os percentuais do SonarCloud têm escopos e denominadores distintos e não formam uma série comparável por subtração direta.

### Testes automatizados e cobertura do CI atual

No [CI `46666083296`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46666083296), os dois jobs terminaram com sucesso e os quatro artefatos `cobertura-*` foram publicados. Li nos logs oficiais das suítes **19.539 testes contabilizados**, **19.376 aprovados**, **zero falhas**, **9 ignorados** e **154 TODO**:

| Suíte do commit `67b86b15` | Total | Aprovados | Ignorados | TODO | Linhas | Branches | Funções |
|---|---:|---:|---:|---:|---:|---:|---:|
| Backend unitário | 8.521 | 8.392 | 0 | 129 | 86,82% | 92,10% | 83,09% |
| Frontend | 4.451 | 4.423 | 7 | 21 | 92,68% | 85,11% | 85,79% |
| Scripts de HML com cobertura | 1.336 | 1.335 | 1 | 0 | 95,68% | 91,71% | 94,71% |
| Integração PostgreSQL 16 efêmero | 5.231 | 5.226 | 1 | 4 | 85,45% | 80,60% | 82,39% |

Os resultados são das saídas `all files` de cada suíte e não do painel SonarCloud. O gate de **75% de linhas** incide sobre o backend unitário; o frontend publica cobertura no CI sem gate próprio de 25%.

### Evolução histórica da cobertura e da qualidade

| Data e commit | Cobertura comprovada naquele marco | Issues e Quality Gate | Duplicação |
|---|---|---|---|
| 10–11/11, [`fd4b5b7`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/fd4b5b72e30c249f129169aede3a09da194f8c77) e [`e22e30f7`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/e22e30f7702ced926c50b60ca3f65a20c4275e51) | Backend **86,47% de linhas** no CI; frontend **83,07%** em auditoria isolada de 10/11 | PR #109 aprovada; análise da `main` de 11/11 reprovada por Security Rating C no código novo | Não comparável nesta página |
| 26/11, [`1a4192b`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/1a4192b45fb38313d519b3c355046992ddc8a95c) | Cobertura ainda não importada à análise referida | **1.124 issues** | **4,1% geral** |
| 26–27/11, [`3fd43d9`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/3fd43d9) | Cobertura não comprovada nesse marco | **804 issues**; Quality Gate `ERROR` por duas vulnerabilidades no código novo | Não informada nesse marco |
| 30/11, [`cbd079a`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/cbd079a) | Cobertura ainda não importada | **Zero issues totais**; Quality Gate OK em cinco condições | **3,9% geral** |
| 30/11, E4 [`69b73171`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/69b73171ab8c7928b683638323c44f172127679b) | **97,2% geral**, **98,3% backend**, **94,9% frontend** e **96,0% código novo** no SonarCloud | **Zero issues totais**, zero hotspots; Quality Gate OK em seis condições | **3,9% geral**, **0,0% no código novo** |
| 01/12, [`67b86b15`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/67b86b15ec0ecc045125957086a8295b2e67e74c) | **97,4% geral**, **98,3% backend**, **95,3% frontend**, **95,2% `deploy/hml`**, **100% `.github`**, **97,6% código novo** | **Zero issues totais**, zero hotspots; Quality Gate OK em seis condições | **3,9% geral**, **0,0% no código novo** |

Os números de 1.124 e 804 issues são fotografias de análises diferentes; não atribuo toda a redução a uma PR isolada. A meta de duplicação geral **≤ 2%** permanece distinta do resultado oficial atual de **3,9%**. A [cronologia detalhada](Evolucao-SonarCloud-e-CI-2026) preserva PRs, condições e limites.

### Evidência visual real

A captura real fornecida do [CI `46666083296`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46666083296) foi feita em 01/12/2026 às 13h53 (horário indicado no nome do arquivo). A imagem mostra a `main` no commit abreviado `67b86b1`, a execução **Success**, os dois jobs aprovados e o contador de **quatro artefatos**. Apenas três nomes de artefatos aparecem no enquadramento; a lista completa foi conferida no registro do workflow. Na versão pública, um recorte removeu os **76 pixels superiores** que continham favoritos pessoais do navegador; todos os pixels técnicos remanescentes são idênticos aos da conversão do HEIC original, preservado como evidência. SHA-256 do HEIC original: `96a8c346f3757e61c20505e2d4e6fee5f6120c047f2c0a8e8e24422cd8b8c4aa`.

![Captura real do GitHub Actions: CI da PR 165 na main, dois jobs aprovados e quatro artefatos indicados](imagens/CI-2026-12-01-PR165-67b86b15.png)

As três imagens seguintes são capturas reais do SonarCloud fornecidas em HEIC em 01/12/2026. A primeira mostra Quality Gate aprovado, **97,4% de cobertura geral**, **3,9% de duplicação geral** e **zero issues totais**; a segunda mostra as avaliações A e os totais zero de confiabilidade e manutenibilidade; a terceira mostra a branch `main` e a cobertura geral, por pasta e do código novo. A API oficial vincula esses resultados à análise e ao SHA indicados acima. Nas versões públicas, somente a faixa superior de 76 pixels que continha favoritos pessoais foi recortada; os pixels técnicos remanescentes são idênticos aos originais.

![SonarCloud da main: Quality Gate aprovado, cobertura geral 97,4%, duplicação geral 3,9% e zero issues](imagens/SONAR-2026-12-01-67b86b15-visao-geral.png)

![SonarCloud da main: avaliações de qualidade e zero issues de confiabilidade e manutenibilidade](imagens/SONAR-2026-12-01-67b86b15-qualidade.png)

![SonarCloud da main: cobertura geral, backend, frontend, deploy/hml, .github e código novo](imagens/SONAR-2026-12-01-67b86b15-cobertura-por-pasta.png)

A captura detalhada das **seis condições individuais** do Quality Gate e a tela completa dos quatro artefatos do CI permanecem pendentes como evidências visuais complementares. Os valores e o estado do gate foram conferidos nas [respostas oficiais da API](Evidencias-e-Auditoria); não uso imagem simulada.

## Complemento após a PR #165 — 01/12/2026

Corrigi a instrumentação dos subprocessos dos testes de seis scripts `.github` na [PR #165](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/165), integrada à `main` no commit [`67b86b15`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/67b86b15ec0ecc045125957086a8295b2e67e74c). Registrei **107 testes locais aprovados** e **100% de cobertura focal local (703/703 linhas)**. Na descrição da PR, a validação oficial permanecia pendente; a análise oficial posterior confirmou **100% de cobertura de linhas da pasta `.github` (703/703)**. Distingo esse resultado da cobertura geral atual de 97,4% e da E4 anterior de 97,2%. Os históricos de TDD desta página descrevem episódios demonstrados, sem atribuir retrospectivamente o método a todo o projeto.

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

As reproduções RED, GREEN e REFACTOR de R2, seguidas pelo CI aprovado, estão preservadas no [arquivo histórico de TDD do D-ORF-6](TDD-Correcoes-R1-R2-D-ORF-6); não descrevem uma frente ativa. O caso do Totem é uma correção com teste de regressão, mas não foi apresentado como TDD completo.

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
