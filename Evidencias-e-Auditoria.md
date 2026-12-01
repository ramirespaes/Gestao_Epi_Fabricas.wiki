# Evidências e auditoria acadêmica — 11/11/2026

## Complemento da PR #165 — 01/12/2026

Conferi a integração da [PR #165](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/165) à `main` no commit [`67b86b15`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/67b86b15ec0ecc045125957086a8295b2e67e74c). A descrição da PR registra **107 testes locais aprovados** e **703/703 linhas (100%) de cobertura focal local** em seis scripts da pasta `.github`; naquele registro, o resultado oficial ainda estava pendente. Posteriormente, o responsável confirmou no [painel SonarCloud da `main`](https://sonarcloud.io/dashboard?id=ramirespaes_Gestao_Epi_Fabricas&branch=main) **100% de cobertura da pasta `.github`**. A confirmação é posterior à PR e tem escopo da pasta; não a uso como medição geral do novo commit. Para a análise oficial E4, mantenho o commit, o identificador de análise e os percentuais já discriminados na [cronologia de qualidade](Evolucao-SonarCloud-e-CI-2026).

## Complemento datado — 30/11/2026

Preservo nesta página as evidências da versão de 11/11. Para a `main` `69b73171`, conferi o [CI 46514668589, tentativa 2](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46514668589), seus quatro artefatos LCOV e a análise automática anterior `bfc6b26f-c770-4ab9-a609-2c63e85ee0fa`, com Quality Gate OK em cinco condições sem cobertura. Na E4, consultei o [workflow SonarCloud 46536743146](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46536743146), a análise `fdd43f1d-e07d-4969-b283-772bcca0a680`, os JSON de aceite, logs e manifestos SHA-256 preservados em `SONAR-COBERTURA-E4-ATIVACAO-20261130T230405Z`. Confirmei cobertura geral 97,2%, código novo 96,0%, Quality Gate OK em seis condições e zero issues. Também conferi a recusa `PUBLICACAO_DUPLICADA` do [Deploy HML 46536743187](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46536743187), sem publicação na AWS. Centralizei a cronologia, os indicadores e as limitações na [página de evolução](Evolucao-SonarCloud-e-CI-2026).

## Referência da versão

Tomei como referência o commit [`e22e30f7702ced926c50b60ca3f65a20c4275e51`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/e22e30f7702ced926c50b60ca3f65a20c4275e51) da branch `main`, correspondente ao merge da [PR #109](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/109). Os resultados abaixo foram consultados diretamente no GitHub, exceto quando a fonte indicada é um relatório local ou o arquivo de cobertura fornecido.

## Testes e cobertura

| Evidência | Resultado verificado | Fonte |
|---|---|---|
| CI Linux da PR #109 | Todos os jobs aprovados | [43042141669](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43042141669) |
| CI Linux da `main` | Todos os jobs aprovados | [43054244942](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43054244942) |
| Backend na `main` | 8.276 testes; 8.147 aprovados; 129 TODO; 0 falhas; 86,47% de linhas cobertas | [Log do CI](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43054244942/job/130639318241) |
| Frontend na `main` | 4.248 testes; 4.220 aprovados; 7 ignorados; 21 TODO; 0 falhas | [Log do CI](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43054244942/job/130639318241) |
| Verificações HML | 490 testes; 489 aprovados; 1 ignorado; 0 falhas | [Log do CI](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43054244942/job/130639318241) |
| PostgreSQL 16 | Integração com instância efêmera aprovada | [CI](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43054244942) |
| Cobertura frontend instrumentada (10/11) | 34.059/40.996 linhas = 83,07%; escopo de 108 fontes próprias, incluindo JavaScript em HTML | `SafeWork-Cobertura-Frontend-20261110(1).zip`, `summary.json` |

A cobertura do frontend pertence ao commit `fd4b5b7` e **não** é uma medição nova do commit `e22e30f7`. Não há confirmação de gate automático de 25% para essa medição. No backend, o CI aplica o limite mínimo de 75%.

## Desenvolvimento orientado a testes (TDD)

A documentação de [R1/R2](TDD-Correcoes-R1-R2-D-ORF-6) registra a reprodução RED com mutantes, o GREEN que aguarda corretamente as rejeições e o REFACTOR de R2 em quatro subtestes nomeados. Nos relatórios locais, o RED incluiu 32 execuções, o GREEN incluiu 17 e o REFACTOR incluiu 25, com logs e manifestos SHA-256. A execução final local teve 8.276 testes, 8.147 aprovados, 129 TODO e zero falhas. A aprovação posterior do CI Linux foi conferida no GitHub.

Os manifestos locais estão registrados como:

- RED: `33744e1fd201a41058160bba7f70bbcc8af3ffb3045651e1b9930f77492bcf33` (150/150 arquivos segundo o relatório);
- GREEN: `2aa03099c6e51d0fbdb5b9f70ad08c65970421fd150ccb1a0e14f4cfe0c58057` (84/84);
- REFACTOR: `36027745de9e54c340449a43bca70bcd61a174ecfad3a1a916801c3247595c75` (125/125).

Essas verificações dos manifestos foram **reportadas pelo executor no Mac**; não recalculei os hashes a partir dos arquivos da pasta local. Os três relatórios originais integram o pacote documental.

## SonarCloud: duas avaliações diferentes

A [PR #109](https://sonarcloud.io/dashboard?id=ramirespaes_Gestao_Epi_Fabricas&pullRequest=109) recebeu `Quality Gate passed`, com zero novos problemas e zero novos hotspots. Já a [análise da `main`](https://sonarcloud.io/dashboard?id=ramirespaes_Gestao_Epi_Fabricas&branch=main) apresentou `Quality Gate failed` devido a **Security Rating on New Code = C**, inferior ao requisito A.

A comprovação individual de encerramento das cinco issues `S8780` não foi obtida nesta revisão. Não informo o total de bugs ou vulnerabilidades do projeto como se tivesse sido medido nesta execução.

## Publicação automática

O [CD HML #43057796912](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43057796912) terminou com sucesso para o commit `e22e30f7702ced926c50b60ca3f65a20c4275e51`. Foram aprovados a validação inicial, a geração dos pacotes de Portal/Painel e a publicação do frontend. Não afirmei que esta execução alterou o backend, aplicou migrations ou validou todos os fluxos do sistema.

## Demonstrações e pendências

Anexei a evidência [OBS-01 — Grafana HML](imagens/OBS-01-grafana-hml-metricas.png), com gráficos de CPU, RAM, disco e `up = 1` nas últimas seis horas exibidas. Essa captura comprova métricas visíveis na HML, mas não alertas ou coleta de logs. Registrei uma sequência de capturas selecionadas para demonstrar **três fluxos de negócio distintos** em homologação, com a ressalva de que a revisão final de privacidade das imagens completas continua pendente. As páginas da Wiki apresentam roteiro de demonstração e especificação dos fluxos, sem substituir a validação funcional. A documentação C4 e as instruções de deploy precisam ser confrontadas com a versão efetivamente apresentada antes da entrega acadêmica final.

Em 11/11, preparei páginas Markdown e evidências para publicação na Wiki. Esta frase registra aquela etapa histórica; a versão final posterior da Wiki possui revisão própria.


---

[Voltar ao índice](Home) · [Matriz de evidências](Evidencias-e-Auditoria)

## Evidências operacionais adicionadas nesta revisão

Em 11/11/2026, registrei três jornadas na HML: (1) Pedido nº 8, aprovado às 16h01 e entregue às 16h32 com Ficha nº 4; (2) colaborador fictício nº 33, cadastrado às 16h17, afastado às 16h22 e reativado às 16h25; (3) entrada de 10 pares de sapato de segurança tamanho 35, lote nº 157 às 16h30, com reflexo na disponibilidade do Pedido nº 8. As capturas e legendas estão em [Casos de uso e fluxos](Casos-de-Uso-e-Fluxos).

A trilha de auditoria apresentada identifica os eventos `ESTOQUE_ENTRADA`, `FUNCIONARIO_CRIADO`, `FUNCIONARIO_SITUACAO_ALTERADA`, `SOLICITACAO_EPI_CRIADA`, `SOLICITACAO_EPI_DECIDIDA`, `SOLICITACAO_EPI_ENTREGUE` e `ENTREGA_REGISTRADA`. Não associei essas capturas à execução de novos testes automatizados.
