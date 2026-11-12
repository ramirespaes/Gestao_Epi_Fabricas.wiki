# SafeWork — Gestão de Equipamentos de Proteção Individual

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

## Qualidade e critérios acadêmicos

Na [CI da `main` de 11/11/2026](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43054244942), vinculada ao commit [`e22e30f7702ced926c50b60ca3f65a20c4275e51`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/e22e30f7702ced926c50b60ca3f65a20c4275e51), o backend alcançou **86,47% de cobertura de linhas**. O pipeline registrou 8.276 testes de backend, 4.248 de frontend e 490 testes dos componentes de homologação, sem falhas. A integração com PostgreSQL 16 efêmero também passou.

Na auditoria instrumentada de 10/11/2026, a cobertura do JavaScript próprio do frontend foi **83,07%**, conforme `SafeWork-Cobertura-Frontend-20261110(1).zip`. É uma medição isolada do commit `fd4b5b7`, com escopo e limitações próprios, não uma cobertura recalculada no commit atual da `main`.

Documentei o ciclo RED → GREEN → REFACTOR de R2 com os relatórios locais de 11/11 e a aprovação posterior da [PR #109](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/109) no CI Linux. Os dois arquivos corrigidos foram incorporados à `main`. Na PR, o SonarCloud aprovou o Quality Gate com zero novos apontamentos; na análise posterior da `main`, o Quality Gate falhou por classificação **C em Security Rating on New Code**, abaixo do mínimo **A**. Não trato essas duas avaliações como equivalentes.

A implantação automática de homologação do commit `e22e30f7702ced926c50b60ca3f65a20c4275e51` foi registrada como concluída pelo [CD #43057796912](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43057796912). A comprovação de funcionamento efetivo no navegador e a apresentação dos três fluxos completos continuam exigindo evidência própria.

Veja [Índice de evidências](Evidencias-e-Auditoria) para os registros e as limitações.

## Páginas da Wiki

1. **Home** — apresentação e visão geral do projeto.
2. **Requisitos** — requisitos funcionais e não funcionais.
3. **Casos-de-Uso-e-Fluxos** — casos de uso e três fluxos completos de negócio.
4. **Arquitetura-C4** — contexto, contêineres, componentes e decisões arquiteturais.
5. **Tecnologias-e-Banco-de-Dados** — stack, persistência e organização modular.
6. **Testes-e-Cobertura** — estratégia de testes, TDD e relatórios de cobertura.
7. **CI-CD-e-Implantacao** — pipeline, ambientes e procedimentos de publicação.
8. **Seguranca-e-Observabilidade** — autenticação, autorizações, auditoria e monitoramento.
9. **Execucao-e-Demonstracao** — instruções de acesso, execução e roteiro da apresentação acadêmica.
10. **Evidencias-e-Auditoria** — referências de testes, TDD, SonarCloud e CD, com limites de comprovação.
11. **Controle-de-Publicacao** — critérios de aceite, evidências ausentes e decisões pendentes.

## Evidência TDD — R1 e R2 (11/11/2026)

Corrigi cinco asserções `assert.rejects()` sem `await`. No R1, registrei RED e GREEN; no R2, demonstrei RED, GREEN e REFACTOR por meio de subtestes nomeados. Mantive logs e manifestos de integridade nos relatórios locais. A [PR #109](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/109) foi incorporada à `main` e passou nos testes Linux e no Quality Gate da PR. A análise geral da `main` manteve ressalva de segurança, conforme [Segurança e Observabilidade](Seguranca-e-Observabilidade).

## Referência do código-fonte

- [Repositório principal do SafeWork](https://github.com/ramirespaes/Gestao_Epi_Fabricas)

**Situação:** documentação revisada para publicação futura. Esta cópia ainda não foi publicada na Wiki do GitHub.


[Controle de publicação e pendências](Controle-de-Publicacao)


### Demonstração funcional de 11/11/2026

Registrei três fluxos de negócio em homologação, com imagens selecionadas e referências à auditoria: [solicitação e entrega de EPI, gestão de colaboradores e entrada de estoque](Casos-de-Uso-e-Fluxos). A Wiki ainda não está publicada.
