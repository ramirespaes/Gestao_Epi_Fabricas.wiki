# Evidências e auditoria acadêmica — registros de 11/11 a 01/12/2026

## Evidências visuais atuais — referência `67b86b15`

Conferi por dados do GitHub as execuções do [CI `46666083296`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46666083296), da [análise SonarCloud `46670561252`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46670561252) e do [workflow HML `46670561293`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46670561293), todos ligados ao merge da [PR #165](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/165). O CI teve dois jobs aprovados e publicou os quatro artefatos `cobertura-unitario`, `cobertura-integracao`, `cobertura-frontend` e `cobertura-hml`. A análise SonarCloud teve job aprovado. O workflow HML terminou com sucesso nos jobs de validação, pacotes e preparo do backend, mas o job **“Publicar frontend aprovado e aguardar verificações” ficou `skipped`**. Não inferi publicação dessa execução.

Uma captura real do CI e três capturas reais do SonarCloud foram fornecidas em 01/12/2026. Nenhuma imagem simulada ou reconstruída integra esta preparação. A [análise oficial `fd233580-30b3-450c-8d1a-0550e8a7b1dd`](https://sonarcloud.io/api/project_analyses/search?project=ramirespaes_Gestao_Epi_Fabricas&branch=main&ps=2), de 11h43min33s (Brasília), identifica o SHA completo `67b86b15ec0ecc045125957086a8295b2e67e74c`:

| ID | Captura | Situação e conteúdo visível | Limite |
|---|---|---|---|
| Q-01 | SonarCloud, visão geral da `main` após a PR #165 | **Recebida:** [visão geral](imagens/SONAR-2026-12-01-67b86b15-visao-geral.png) com Quality Gate aprovado, 97,4% de cobertura geral, 3,9% de duplicação geral, zero issues e zero hotspots. | O SHA e a hora exata da análise vêm da API oficial; a captura isolada não os exibe por completo. |
| Q-02 | SonarCloud, medidas de cobertura por pasta | **Recebida:** [medidas da `main`](imagens/SONAR-2026-12-01-67b86b15-cobertura-por-pasta.png), com 98,3% backend, 95,3% frontend, 95,2% `deploy/hml`, 100% `.github` e 97,6% código novo. | Denominadores e linhas descobertas foram conferidos na [API de componentes](https://sonarcloud.io/api/measures/component_tree?component=ramirespaes_Gestao_Epi_Fabricas&metricKeys=coverage,line_coverage,lines_to_cover,uncovered_lines&qualifiers=DIR&strategy=children&ps=100). |
| Q-03 | SonarCloud, condições do Quality Gate e inventário de issues | **Parcial visual:** [avaliações de qualidade](imagens/SONAR-2026-12-01-67b86b15-qualidade.png) e Q-01 mostram os totais zero. A [API de issues](https://sonarcloud.io/api/issues/search?componentKeys=ramirespaes_Gestao_Epi_Fabricas&branch=main&resolved=false&ps=1) retorna zero não resolvidas; a [API do gate](https://sonarcloud.io/api/qualitygates/project_status?analysisId=fd233580-30b3-450c-8d1a-0550e8a7b1dd) confirma as seis condições aprovadas. | Ainda falta a captura da tela com as seis condições individuais; a medição oficial já foi conferida. |
| G-01 | GitHub Actions, [CI `46666083296`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46666083296) | **Recebida:** `main`, SHA abreviado `67b86b1`, `Success` e dois jobs aprovados; [ver imagem](imagens/CI-2026-12-01-PR165-67b86b15.png). | Não indica publicação em AWS. |
| G-02 | GitHub Actions, artefatos do mesmo CI | **Parcial na imagem G-01:** contador de quatro artefatos e três nomes visíveis. Os quatro nomes foram conferidos no registro do workflow. | Falta captura da lista completa; artefatos LCOV não substituem leitura do SonarCloud. |
| G-03 | GitHub Actions, [SonarCloud `46670561252`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46670561252) e [HML `46670561293`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46670561293) | **Pendente:** job Sonar aprovado e job de publicação HML `skipped`, com SHA/branch. | Pode usar duas capturas se uma só não mostrar ambos os runs. |

Os quatro PNG públicos contêm um recorte restrito aos **76 pixels superiores** das capturas HEIC, removendo os favoritos pessoais do navegador. A comparação de pixels confirmou que o conteúdo técnico remanescente é idêntico ao das conversões originais; nenhum indicador foi alterado. Os quatro arquivos HEIC originais permanecem preservados fora da Wiki e não integram a publicação. A captura G-01 está em [Testes e Cobertura](Testes-e-Cobertura). SHA-256 dos HEIC originais Q-01, Q-03, Q-02 e G-01, respectivamente: `e93c77cbc51097bc0575098d479c79179f12009436af544ee43e23e8a3cb9f7c`, `85d6ad062e953f1d3245c22f556a6e118a4ad6c686382e51f4e41b9c105323c5`, `72af1928e09b4505fa560c84e4159dd13f043ae7479ee4e014a18491ccd50f73` e `96a8c346f3757e61c20505e2d4e6fee5f6120c047f2c0a8e8e24422cd8b8c4aa`. Permanecem pendentes as capturas complementares das seis condições individuais do gate, da lista completa de artefatos e dos workflows SonarCloud/HML. As respostas oficiais identificadas acima documentam os resultados já obtidos.

## Complemento da PR #165 — 01/12/2026

Conferi a integração da [PR #165](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/165) à `main` no commit [`67b86b15`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/67b86b15ec0ecc045125957086a8295b2e67e74c). A descrição da PR registra **107 testes locais aprovados** e **703/703 linhas (100%) de cobertura focal local** em seis scripts da pasta `.github`; naquele registro, o resultado oficial ainda estava pendente. A análise oficial posterior registrou **100% de cobertura de linhas da pasta `.github` (703/703)**. Distingo a evidência local da medição oficial da pasta e da cobertura geral atual de 97,4%. Preservo os percentuais da E4 com seu commit e identificador na [cronologia de qualidade](Evolucao-SonarCloud-e-CI-2026).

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

A documentação histórica de [R1/R2 do D-ORF-6](TDD-Correcoes-R1-R2-D-ORF-6) registra a reprodução RED com mutantes, o GREEN que aguarda corretamente as rejeições e o REFACTOR de R2 em quatro subtestes nomeados. Nos relatórios locais, o RED incluiu 32 execuções, o GREEN incluiu 17 e o REFACTOR incluiu 25, com logs e manifestos SHA-256. A execução final local teve 8.276 testes, 8.147 aprovados, 129 TODO e zero falhas. A aprovação posterior do CI Linux foi conferida no GitHub. Essas provas de testes não ativam o projeto de backup.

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
