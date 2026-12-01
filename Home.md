# SafeWork — Gestão de Equipamentos de Proteção Individual

## Referência atual — 01/12/2026

Esta Wiki reúne o histórico publicado até o commit `0f800f8` da própria Wiki e a atualização documental baseada na `main` do repositório, após a integração da [PR #165](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/165) no commit [`67b86b15`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/67b86b15ec0ecc045125957086a8295b2e67e74c). Na análise oficial E4 do commit anterior [`69b73171`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/69b73171ab8c7928b683638323c44f172127679b), confirmei **zero issues** e cobertura geral de **97,2%** no SonarCloud. Após a PR #165, o responsável confirmou no painel **100% de cobertura da pasta `.github`**; registro esse dado com sua fonte e escopo, sem convertê-lo em nova cobertura geral. Veja [Evolução do SonarCloud e do CI](Evolucao-SonarCloud-e-CI-2026).

Para o estado atual, consulte [Arquitetura C4](Arquitetura-C4), [Tecnologias e PostgreSQL](Tecnologias-e-Banco-de-Dados), [Segurança e Observabilidade](Seguranca-e-Observabilidade), [Backup e Recuperação](Backup-e-Recuperacao) e [Pendências técnicas](Pendencias-Tecnicas). Os registros de 10–11/11 permanecem datados nas páginas originais.

## Atualização documental — 30/11/2026

Tomo a `main` no commit [`69b73171`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/69b73171ab8c7928b683638323c44f172127679b) como referência desta atualização. Registrei a evolução de 1.124 issues até zero, o CI e as proteções da `main` em [Evolução do SonarCloud e do CI](Evolucao-SonarCloud-e-CI-2026). Na E4, confirmei cobertura geral de **97,2%**, código novo de **96,0%**, Quality Gate **OK em seis condições**, zero issues e duplicação geral de **3,9%** na análise do mesmo commit. Mantenho a meta final de duplicação geral ≤ 2%. A análise automática anterior tinha Quality Gate OK em cinco condições, sem cobertura importada; preservo também os resultados de 10–11/11 abaixo como histórico das versões identificadas.

## Apresentação

Desenvolvi o SafeWork para apoiar a gestão do ciclo de vida dos Equipamentos de Proteção Individual (EPIs) nas empresas. O projeto reúne processos de segurança do trabalho em uma aplicação web, com foco em rastreabilidade, controle de acesso, documentação das entregas e acompanhamento das solicitações.

O sistema registra a solicitação, a análise pela Segurança do Trabalho, a entrega e o histórico dos EPIs recebidos. O controle de materiais e lotes apoia essas operações.

## Objetivo do projeto

Meu objetivo é oferecer uma plataforma web para centralizar informações dos colaboradores, materiais de proteção, solicitações e entregas, mantendo registros que possam ser consultados conforme as permissões de cada usuário.

## Funcionalidades documentadas no repositório

- Cadastro e consulta de trabalhadores e informações relacionadas aos grupos homogêneos de exposição (GHE).
- Autenticação e controle de acesso baseado em papéis e permissões (RBAC).
- Solicitação de EPI e aprovação pela área de Segurança do Trabalho.
- Entrega de EPI com registro de recebimento e histórico na ficha do trabalhador.
- Controle de movimentações por lote associado às operações de entrega.
- Recursos administrativos de gestão de contas e recuperação de senha.

As funcionalidades acima constam na documentação do repositório. A demonstração prática em homologação e as evidências dos três fluxos de negócio serão registradas em uma página específica da Wiki.

## Arquitetura e tecnologias

Organizei a solução em frontend web e backend com responsabilidades separadas. O backend utiliza Node.js, Express e PostgreSQL. A aplicação possui testes automatizados no backend e no frontend.

A organização dos componentes e as relações entre frontend, API e banco estão descritas na página de arquitetura, com diagramas C4 simplificados.

## Qualidade e critérios acadêmicos — histórico de 10–11/11/2026

Na [CI da `main` de 11/11/2026](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43054244942), vinculada ao commit [`e22e30f7702ced926c50b60ca3f65a20c4275e51`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/e22e30f7702ced926c50b60ca3f65a20c4275e51), o backend alcançou **86,47% de cobertura de linhas**. O pipeline registrou 8.276 testes de backend, 4.248 de frontend e 490 testes dos componentes de homologação, sem falhas. A integração com PostgreSQL 16 efêmero também passou.

Na auditoria instrumentada de 10/11/2026, a cobertura do JavaScript próprio do frontend foi **83,07%**, conforme `SafeWork-Cobertura-Frontend-20261110(1).zip`. É uma medição isolada do commit `fd4b5b7`, com escopo e limitações próprios, não uma cobertura recalculada no commit atual da `main`.

Documentei o ciclo RED → GREEN → REFACTOR de R2 com os relatórios locais de 11/11 e a aprovação posterior da [PR #109](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/109) no CI Linux. Os dois arquivos corrigidos foram incorporados à `main`. Na PR, o SonarCloud aprovou o Quality Gate com zero novos apontamentos; na análise posterior da `main`, o Quality Gate falhou por classificação **C em Security Rating on New Code**, abaixo do mínimo **A**. Não trato essas duas avaliações como equivalentes.

A implantação automática de homologação do commit `e22e30f7702ced926c50b60ca3f65a20c4275e51` foi registrada como concluída pelo [CD #43057796912](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43057796912). A comprovação de funcionamento efetivo no navegador e a apresentação dos três fluxos completos continuam exigindo evidência própria.

Veja [Índice de evidências](Evidencias-e-Auditoria) para os registros e as limitações.

## Páginas da Wiki

1. [Home](Home) — apresento a visão geral do projeto.
2. [Requisitos](Requisitos) — descrevo requisitos funcionais e não funcionais.
3. [Casos de Uso e Fluxos](Casos-de-Uso-e-Fluxos) — descrevo os três fluxos de negócio.
4. [Arquitetura C4](Arquitetura-C4) — apresento contexto, contêineres, componentes e decisões.
5. [Tecnologias e Banco de Dados](Tecnologias-e-Banco-de-Dados) — descrevo stack e persistência.
6. [Testes e Cobertura](Testes-e-Cobertura) — registro testes, TDD e medições datadas.
7. [CI/CD e Implantação](CI-CD-e-Implantacao) — documento pipeline, ambientes e publicação.
8. [Segurança e Observabilidade](Seguranca-e-Observabilidade) — descrevo autenticação, autorizações, auditoria e monitoramento.
9. [Execução e Demonstração](Execucao-e-Demonstracao) — preservo instruções e roteiro acadêmico.
10. [Evidências e Auditoria](Evidencias-e-Auditoria) — reúno referências e limites de comprovação.
11. [Ciclo RED, GREEN, REFACTOR](Ciclo-RED-GREEN-REFACTOR-SafeWork) — preservo o ciclo de TDD.
12. [Auditoria TDD](Auditoria-TDD-SafeWork-2026-11-10) — preservo a auditoria de 10/11.
13. [TDD R1 e R2](TDD-Correcoes-R1-R2-D-ORF-6) — preservo as correções registradas.
14. [TDD Totem PR #106 e #107](TDD-Correcao-Totem-PR106-PR107) — preservo a evolução do Totem.
15. [Evolução do SonarCloud e do CI](Evolucao-SonarCloud-e-CI-2026) — concentro a cronologia e os indicadores de 30/11 e da PR #165.
16. [Backup e Recuperação](Backup-e-Recuperacao) — separo implementação, testes e validação operacional do D-ORF-6.
17. [Pendências técnicas](Pendencias-Tecnicas) — mantenho os limites de comprovação e as dívidas reais.

## Evidência TDD — R1 e R2 (11/11/2026)

Corrigi cinco asserções `assert.rejects()` sem `await`. No R1, registrei RED e GREEN; no R2, demonstrei RED, GREEN e REFACTOR por meio de subtestes nomeados. Mantive logs e manifestos de integridade nos relatórios locais. A [PR #109](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/109) foi incorporada à `main` e passou nos testes Linux e no Quality Gate da PR. A análise geral da `main` manteve ressalva de segurança, conforme [Segurança e Observabilidade](Seguranca-e-Observabilidade).

## Referência do código-fonte

- [Repositório principal do SafeWork](https://github.com/ramirespaes/Gestao_Epi_Fabricas)

**Situação registrada em 11/11/2026:** eu havia revisado e aprovado a documentação daquela versão para publicação na Wiki do GitHub. Consultei a Wiki publicada em 30/11 no commit `0f800f8` e preparei, então, uma atualização documental local.





### Demonstração funcional de 11/11/2026

Registrei três fluxos de negócio em homologação, com imagens selecionadas e referências à auditoria: [solicitação e entrega de EPI, gestão de colaboradores e entrada de estoque](Casos-de-Uso-e-Fluxos). A frase anterior sobre a Wiki não publicada era uma fotografia da preparação de 11/11; em 30/11, consultei a Wiki existente no commit `0f800f8`.
