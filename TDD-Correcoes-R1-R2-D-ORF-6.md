# TDD — Correções R1 e R2 dos testes de backup (11/11/2026)

> **Arquivo histórico do D-ORF-6.** Este registro documenta correções de testes realizadas em novembro de 2026. A frente não está ativa; a aprovação daqueles testes não comprova backup operacional, restauração, homologação em AWS ou produção protegida.

## Escopo

Registrei dois problemas de confiabilidade nos testes automatizados do D-ORF-6, o módulo de backup e restauração do SafeWork. Ambos envolviam `assert.rejects()` sem `await`: a verificação assíncrona não era aguardada pelo teste que a iniciou. As correções ocorreram somente nos arquivos de teste; não foi necessário alterar código de produção.

- **R1 — P6-01:** `backend/test/services/backup-fontes-composicao-l2.test.js`, linha 92, uma asserção sem `await`.
- **R2 — IN-02:** `backend/test/repositories/backup-fontes-postgres-inventario.test.js`, linhas 61–64, quatro asserções sem `await`, em teste originalmente síncrono.

A referência inicial dos relatórios é a branch `feature/d-orf-6-c1-dr-cifrado-20261110`, HEAD `d8a60f17b3de9e64430b5a1f39746a89291a5366`. Trata-se do estado registrado nos relatórios, não de uma confirmação do estado atual do worktree.

## RED — Demonstração do defeito

Preparei a reprodução com cópias isoladas dos testes e mutações controladas, sem modificar o repositório. Utilizei Node.js 22.23.3 e 26.10.0, com dados simulados e sem PostgreSQL real.

Nos arquivos originais, os testes R1 e R2 passavam (4/4 em cada arquivo). Para demonstrar o defeito, introduzi mutações de uma linha que tornavam falsas as asserções de rejeição:

- **R1:** duas mutações, uma no validador da rejeição e outra na entrada que deveria rejeitar.
- **R2:** quatro mutações, substituindo a classe esperada `TypeError` por `RangeError`, uma asserção de cada vez.

Em **12 execuções** dos mutantes nas duas versões do Node, o teste-alvo aparecia como `ok`, embora a execução terminasse com código **1**. A falha surgia como `unhandledRejection` e erro no nível do arquivo, fora do teste nomeado. A comparação com `await` fez a falha ser atribuída ao teste correto (`not ok`). Isso evidencia um problema de **atribuição do erro**, não uma falha totalmente silenciosa da CI.

**Evidência registrada:** `R1_R2_RED_COMPROVADO`. O relatório informa 32 execuções de RED/controles, 150 arquivos preservados e manifesto SHA-256 `33744e1fd201a41058160bba7f70bbcc8af3ffb3045651e1b9930f77492bcf33`.

## GREEN — Correção mínima

Corrigi as verificações assíncronas sem mudar os comportamentos exigidos pelos testes:

- **R1:** incluí `await` na chamada a `assert.rejects()` do P6-01.
- **R2:** tornei o IN-02 assíncrono (`async`) e incluí `await` nas quatro chamadas a `assert.rejects()`.

O diff do GREEN ficou limitado a **dois arquivos de teste**, com seis inserções e seis remoções. Os cinco `assert.rejects()` passaram a ser aguardados. Não alterei o serviço de backup nem o repositório PostgreSQL.

Nos Node 22.23.3 e 26.10.0, R1 e R2 passaram com **4/4 testes por arquivo**. Em outros 12 ensaios com mutações intencionalmente inválidas, os testes-alvo passaram a falhar com `not ok` e código 1, sem `unhandledRejection` nem falha no nível do arquivo. A suíte aplicável completa, no Node 22.23.3, registrou **8.272 testes, 8.143 aprovados, zero falhas e 129 TODO**. Os TODO não foram tratados como casos aprovados.

**Evidência registrada:** `R1_R2_GREEN_APROVADO` em testes locais. Manifesto GREEN: 84/84 arquivos íntegros, SHA-256 `2aa03099c6e51d0fbdb5b9f70ad08c65970421fd150ccb1a0e14f4cfe0c58057`.

## REFACTOR — Diagnóstico individual do R2

Depois do GREEN, identifiquei uma limitação adicional no IN-02: as quatro verificações em sequência interrompiam a avaliação quando a primeira falhava. Em uma mutação dupla das entradas 1 e 3, somente a primeira falha aparecia no relatório.

Refatorei **apenas R2**, mantendo as mesmas quatro entradas inválidas, a classe esperada `TypeError` e as verificações de SQL. Organizei as entradas em uma tabela e passei a executar quatro **subtestes nomeados** com `await t.test(...)` e `await assert.rejects(...)`. Os nomes são:

1. `esquema das migrations com injeção`;
2. `opção desconhecida`;
3. `executor sem query`;
4. `executor nulo`.

Nos dois Node, o arquivo passou a apresentar **8/8 testes aprovados**, contando os quatro subtestes. Mutações individuais reprovaram apenas o subteste correspondente; a mutação dupla reprovou exatamente dois subtestes; a troca global de `TypeError` por `RangeError` reprovou os quatro. Não houve `unhandledRejection`.

A suíte completa aplicável registrou **8.276 testes, 8.147 aprovados, zero falhas e 129 TODO**, com código de saída 0. Os quatro testes adicionais na contagem correspondem aos subtestes nomeados. **R1 não recebeu refatoração**, porque não foi identificada uma melhoria de estrutura necessária além da correção mínima.

**Evidência registrada:** `R2_REFACTOR_APROVADO` em testes locais. Manifesto REFACTOR: 125/125 arquivos íntegros, SHA-256 `36027745de9e54c340449a43bca70bcd61a174ecfad3a1a916801c3247595c75`.

## Integração e validações externas — 11/11/2026

A correção foi integrada pela [PR #109](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/109), merge commit [`e22e30f7702ced926c50b60ca3f65a20c4275e51`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/e22e30f7702ced926c50b60ca3f65a20c4275e51). Conferi no diff do merge que somente dois arquivos de teste foram modificados:

- `backend/test/services/backup-fontes-composicao-l2.test.js`;
- `backend/test/repositories/backup-fontes-postgres-inventario.test.js`.

O [CI da PR #43042141669](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43042141669) passou no Linux, incluindo testes de backend, frontend, checksums, verificações de homologação e integração PostgreSQL 16. O [CI da `main` #43054244942](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43054244942) também foi aprovado para o commit de merge, com:

| Conjunto | Total | Aprovados | Falhas | Outras situações |
|---|---:|---:|---:|---|
| Backend | 8.276 | 8.147 | 0 | 129 TODO |
| Frontend | 4.248 | 4.220 | 0 | 7 ignorados e 21 TODO |
| Testes de homologação | 490 | 489 | 0 | 1 ignorado |

A cobertura do backend nessa execução foi de 86,47% de linhas, 92,07% de branches e 82,91% de funções.

O check **SonarCloud Code Analysis** da PR #109 passou com zero novos apontamentos e zero hotspots novos. O check do mesmo serviço na `main` retornou **Quality Gate failed**: `Security Rating on New Code = C`, abaixo de `A`. Isso não invalida a aprovação da PR nem comprova, por si só, o encerramento individual de todas as cinco ocorrências `S8780`. O encerramento individual dessas ocorrências continua sem confirmação direta nesta documentação.

O [CD de HML #43057796912](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43057796912) concluiu com sucesso o workflow de preparação e publicação do Portal e do Painel para o mesmo commit. O resultado do workflow não equivale a uma validação funcional de todos os fluxos, nem demonstra implantação de backend nessa execução específica.

## Integridade das evidências e limites

Os relatórios locais registram manifestos SHA-256 preservados para RED, GREEN e REFACTOR e execução sem PostgreSQL real. Não recalculei os hashes dos artefatos que permanecem no Mac. Conferi, de forma independente, o código integrado, o estado da PR, o CI Linux e os checks de SonarCloud no GitHub.

A execução RED foi uma reprodução controlada com mutantes sobre cópias isoladas: não significa que a suíte original falhasse antes da correção. A falha original era de **atribuição do erro a cada teste**; os mutantes sem `await` terminavam com código de saída 1, embora o teste-alvo aparecesse como aprovado. O GREEN corrigiu esse comportamento e a refatoração de R2 melhorou a separação dos diagnósticos. R1 não teve uma etapa de REFACTOR artificial.

## Fontes deste registro

- `D-ORF-6-R1-R2-RED-RELATORIO-20261111.md` — `R1_R2_RED_COMPROVADO`.
- `D-ORF-6-R1-R2-GREEN-RELATORIO-20261111.md` — `R1_R2_GREEN_APROVADO`.
- `D-ORF-6-R2-REFACTOR-RELATORIO-20261111.md` — `R2_REFACTOR_APROVADO`.

**Situação documental em 11/11/2026:** ciclo local registrado, PR integrada e CI Linux aprovado; SonarCloud da PR aprovado, Quality Gate da `main` reprovado por classificação de segurança do código novo.


---

[Voltar ao índice](Home) · [Matriz de evidências](Evidencias-e-Auditoria)
