# SafeWork — Evidência do ciclo TDD: RED → GREEN → REFACTOR

> **Registro histórico.** O ciclo R2 citado nesta página pertence aos testes do D-ORF-6 em 11/11/2026. Sua documentação permanece acessível, mas a frente não está ativa.

**Projeto:** SafeWork — Gestão de Equipamentos de Proteção Individual  
**Repositório:** [ramirespaes/Gestao_Epi_Fabricas](https://github.com/ramirespaes/Gestao_Epi_Fabricas)  
**Data da auditoria documental:** 10/11/2026  
**Estado:** documentação técnica com evidências parciais; **não constitui prova histórica integral do ciclo TDD**.

## 1. Objetivo

Apresento a metodologia de desenvolvimento orientado por testes (TDD) e registro evidências verificáveis de sua utilização no SafeWork. O ciclo TDD compreende três estágios: **RED** (escrever e executar um teste que falha pelo comportamento ainda inexistente), **GREEN** (implementar o mínimo necessário para o teste passar) e **REFACTOR** (melhorar a implementação preservando os testes aprovados).

Não confundo cobertura de testes com comprovação da ordem em que testes e funcionalidades foram criados: são evidências distintas.

## 2. Caso real selecionado: heartbeat do tablet/Totem

**Funcionalidade:** comunicação periódica de presença do tablet com o backend pelo endpoint `POST /api/atendimento-token/tablet/heartbeat`.

**Evidências públicas:**

- [PR #59 — Etapa K, Ciclo 2: heartbeat backend e Totem (K3–K4)](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/59). O texto da PR declara explicitamente a realização de **testes RED/GREEN**, correções de concorrência e validações locais.
- [Commit de integração do heartbeat — `530128e`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/530128eeace38e5b072678cf82b16b13158d2dba). O commit inclui alterações no backend (`backend/src/app.js`, `backend/src/routes/token-heartbeat.routes.js`) e frontend (`frontend/totem/totem.js`), juntamente com testes específicos de backend (`backend/test/middleware/token-heartbeat-app-real.test.js`) e frontend (`frontend/test/totem-k4-heartbeat.test.js`).
- [Commit de documentação K3–K4 — `e21d1c1`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/e21d1c11fad452d4495cfe422b850849809c0719).

### 2.1 RED — primeiro teste, falha esperada

**Comportamento esperado para TDD:** criar testes que exijam a rota do heartbeat integrada à aplicação real e o envio da presença pelo Totem, antes da implementação correspondente. Executá-los e registrar a falha esperada.

**O que verifiquei:** o repositório contém testes específicos para backend e frontend e a PR #59 afirma que houve uma etapa RED/GREEN. **Não encontrei, nas evidências consultadas, um registro independente de execução RED (com data, comando, teste e mensagem de falha)** que permita afirmar que o teste foi executado e falhou antes da implementação.

**Status:** RED **declarado**, mas **execução histórica ainda não comprovada**.

### 2.2 GREEN — código mínimo para passar

**Comportamento esperado para TDD:** integrar o endpoint e o mecanismo de heartbeat, executar novamente os mesmos testes e observar aprovação.

**O que verifiquei:** o commit `530128e` contém implementação e testes correspondentes; a descrição da PR #59 indica testes locais aprovados. Isso é evidência de implementação **com testes**, mas o commit isolado não permite determinar se eles foram escritos antes do código nem qual foi o resultado exato da passagem RED para GREEN.

**Status:** implementação e testes presentes, aprovação local **declarada** na PR; sequência histórica RED → GREEN **não comprovada integralmente**.

### 2.3 REFACTOR — melhoria mantendo os testes verdes

**Comportamento esperado para TDD:** melhorar a estrutura, legibilidade, duplicações ou tratamento de concorrência sem alterar o comportamento externo; executar a mesma suíte e demonstrar que permanece aprovada.

**O que verifiquei:** a PR #59 cita correções de concorrência, mas isso **não demonstra por si só uma fase de refatoração**. Não identifiquei ainda um par específico de versões ou logs que prove refatoração posterior ao GREEN, acompanhada de nova aprovação.

**Status:** **pendente de comprovação específica**.

## 3. Outras evidências históricas

- [PR #11 — Evolução do backend, autenticação e testes](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/11): declara ampliação de testes utilizando TDD; reúne 26 commits e registra, na descrição da entrega, 310 testes de backend, 45 testes de integração e 99,60% de cobertura à época. Essas informações são **declarações do documento histórico da PR**, não medição atual.
- [CI #42824803852 — 10/11/2026](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/42824803852): execução concluída com sucesso. O backend registrou **86,47% de cobertura de linhas**, 8.252 testes contabilizados (8.123 aprovados, 129 TODO, zero falhas). O CI comprova a saúde dos testes no commit avaliado, **não a cronologia TDD**.

## 4. Matriz de comprovação

| Evidência exigida para demonstrar o ciclo | Situação | Documento/registro necessário |
|---|---|---|
| Teste específico escrito | **Comprovado** | Arquivos de teste no commit `530128e` |
| Teste executado e falhando antes da implementação (RED) | **Não comprovado** | Log ou execução CI anterior datada e vinculada ao teste |
| Implementação do comportamento (GREEN) | **Comprovada** | Código e testes no commit `530128e` |
| Mesmos testes aprovados após implementação | **Parcial** | A PR declara aprovação local; falta log específico da etapa |
| Refatoração posterior à implementação | **Não comprovada** | Diff específico de refatoração |
| Mesmos testes aprovados após a refatoração | **Não comprovado** | Log de nova execução com identificação do commit |

## 5. Procedimento para uma demonstração TDD adicional, caso a disciplina exija prova integral

A documentação histórica não deve ser completada com execuções fictícias. Para gerar prova verificável, escolherei **uma melhoria futura pequena e real**, em ambiente local isolado, mediante aprovação do responsável:

1. **RED:** criar apenas o teste novo, executá-lo e preservar log, comando, data, identificador da versão e motivo da falha.
2. **GREEN:** implementar a menor alteração necessária, executar o mesmo teste e preservar o resultado aprovado.
3. **REFACTOR:** melhorar internamente o trecho implementado, sem alterar os resultados funcionais, e executar novamente a suíte, preservando as evidências.
4. **Rastreabilidade:** guardar os três diffs, resultados de execução e referências de versão. A inclusão em GitHub dependerá de minha autorização separada; realizarei pessoalmente as operações Git de escrita.

Não alterarei produção, homologação ou banco persistente para produzir essa demonstração. A validação do caso escolhido deverá ocorrer em área de trabalho e banco de testes apropriados.

## 6. Conclusão para apresentação acadêmica

> Na evolução do SafeWork, registrei o uso declarado de TDD em pull requests do projeto e incorporei testes automatizados ao desenvolvimento. A PR #59 documenta explicitamente testes RED/GREEN no módulo de heartbeat do Totem, e o repositório preserva os arquivos de teste e a implementação correspondente. A auditoria documental ainda não localizou registros independentes que comprovem toda a sequência histórica RED → GREEN → REFACTOR. Por isso, apresento os elementos encontrados com suas limitações e apresento o ciclo posterior R2 documentado e validado na PR #109.

**Situação da investigação histórica em 11/11:** PRs anteriores não demonstravam sozinhas a sequência completa. O ciclo posterior de R2 tinha relatório RED, GREEN e REFACTOR e CI Linux aprovado na PR #109. A menção original ao envio pendente correspondia à preparação daquele período; a Wiki foi publicada depois.

## Caso executado em 11/11/2026

O ciclo controlado de R2 foi registrado e validado no GitHub pela PR #109. A descrição anterior desta página pode tratar de planejamento ou exemplos históricos; a evidência realizada está em [TDD — Correções R1/R2](TDD-Correcoes-R1-R2-D-ORF-6).


---

[Voltar ao índice](Home) · [Matriz de evidências](Evidencias-e-Auditoria)
