# Integração contínua, entrega contínua e implantação

## Execuções do commit `67b86b15` — 01/12/2026

Conferi no GitHub o [CI #46666083296](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46666083296), com os dois jobs aprovados e quatro artefatos `cobertura-*`, e o [workflow SonarCloud #46670561252](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46670561252), com o job de análise aprovado. Uma [captura real do CI](imagens/CI-2026-12-01-PR165-67b86b15.png), com a faixa de favoritos pessoais recortada, mostra os dois jobs, o contador de quatro artefatos e o SHA abreviado; a lista completa de nomes veio do registro do workflow. As [capturas reais do SonarCloud](Testes-e-Cobertura) documentam a análise atual. No [workflow HML #46670561293](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46670561293), os jobs de validação, geração de pacotes e preparo do backend passaram, mas o job **“Publicar frontend aprovado e aguardar verificações” ficou `skipped`**. Portanto, essa execução não comprova nova publicação do frontend ou do backend em AWS.

## Referência após a PR #165 — 01/12/2026

Integrei à `main` pela [PR #165](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/165) a correção de coleta da cobertura dos scripts `.github` em subprocessos. Na PR, os **107 testes locais** e as **703/703 linhas focais** passaram; a análise oficial posterior confirmou **100% de cobertura de linhas da pasta `.github`** e **97,4% no projeto inteiro**. O CI publica os quatro LCOV e o workflow separado importa a cobertura automaticamente, sujeito às guardas de integridade descritas em [Evolução do SonarCloud e do CI](Evolucao-SonarCloud-e-CI-2026). Não atribuo à PR #165 uma implantação em AWS.

## Atualização do CI — 30/11/2026

Na `main` `69b73171`, confirmei o [CI 46514668589, tentativa 2](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46514668589) aprovado em dois jobs. Executo backend unitário com gate de 75% de linhas, checksums de migrations, frontend e scripts HML no primeiro; integração serializada em PostgreSQL 16 efêmero no segundo. Publico quatro artefatos LCOV com TAP e `SHA256SUMS`, conferidos antes do upload. Separei a análise SonarCloud por `workflow_run` com controles A1/A2: o run 46517904129 ficou `skipped` antes da E4; na E4, confirmei o [run 46536743146](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46536743146) com sucesso e Quality Gate OK em seis condições. Na reexecução do CI, o [Deploy HML 46536743187](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46536743187) recusou `PUBLICACAO_DUPLICADA` antes dos jobs de publicação; não publiquei nada na AWS. Detalho resultados e limites em [Evolução do SonarCloud e do CI](Evolucao-SonarCloud-e-CI-2026) e preservo abaixo o registro de implantação de 11/11.

## Estrutura e ambientes

Mantenho o código do SafeWork no GitHub. O processo de integração contínua executa testes automatizados e verificações de integridade no GitHub Actions. A homologação utiliza AWS Lightsail, Linux, Nginx e PostgreSQL 16. A publicação é controlada por workflow e mecanismos de validação, sem considerar o simples acesso SSH como processo de deploy.

## CI — execução histórica comprovada em 11/11/2026

Em 11/11/2026, a [PR #109](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/109) foi integrada no merge commit [`e22e30f7702ced926c50b60ca3f65a20c4275e51`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/e22e30f7702ced926c50b60ca3f65a20c4275e51). Conferi as execuções:

| Execução | Referência | Resultado |
|---|---|---|
| [CI #43042141669](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43042141669) | PR #109 | Aprovado |
| [CI #43054244942](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43054244942) | `main` / `e22e30f7702c` | Aprovado |

No CI da `main`, os logs registraram **8.276 testes de backend, 4.248 de frontend e 490 de homologação, todos sem falhas**. Os testes de integração com PostgreSQL 16 efêmero e os checksums das migrations também foram aprovados. A cobertura de linhas do backend foi de 86,47%.

O check SonarCloud da PR #109 foi aprovado, mas o Quality Gate da `main` falhou por classificação C de segurança no código novo, frente ao mínimo A. Registro essa diferença porque o CI do GitHub e o Quality Gate de análise estática têm resultados próprios.

## CD — publicação automatizada em homologação

A execução [HML #43057796912](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43057796912), referente ao mesmo commit `e22e30f7702ced926c50b60ca3f65a20c4275e51`, terminou com `success`. O workflow confirmou três jobs aprovados: validação do commit/CI/posição na `main`, geração dos pacotes do Portal e do Painel com manifestos e publicação do frontend com verificações.

**Limite da evidência:** a execução confirma a publicação automatizada dos artefatos abrangidos pelo workflow. Não considero esse resultado como prova de atualização do backend nem de teste manual de todos os fluxos do SafeWork. A correção do Totem, publicada anteriormente no [CD #42907668289](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/42907668289), teve abertura da prévia e imagens validadas manualmente conforme o relatório operacional.

## Procedimento de publicação controlada

1. Identifico o commit e a execução de CI que o validou.
2. Confiro os manifests, hashes e controles do pipeline aplicáveis.
3. Executo ou autorizo o fluxo de publicação conforme o gate específico do ambiente.
4. Registro os jobs e o resultado efetivo do CD.
5. Valido os componentes publicados e mantenho um caminho de reversão.

Operações manuais de Git e aprovação de produção permanecem sob meu controle. CI verde não é autorização automática para mudanças de produção. A evidência de implantação acadêmica é o fluxo automatizado, e não uma transferência manual de arquivos por SSH/FTP.

## Pendências documentais

Ainda preciso anexar demonstrações atualizadas dos três fluxos completos em homologação, a validação manual de funcionamento na versão escolhida e o procedimento operacional de instalação conferido contra a configuração atual. Não publico segredos ou credenciais no material acadêmico.


---

[Voltar ao índice](Home) · [Matriz de evidências](Evidencias-e-Auditoria)

## Conferência pública pontual — 11/11/2026

Na [página pública da execução #43057796912](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43057796912), o GitHub exibe `Status Success` para `e22e30f`, acionamento por `workflow_run`, três jobs de validação/empacotamento/publicação e um artefato `release-hml-20261111T162323-e22e30f` com digest `sha256:ef65fcd7ce36bc7d1551daeba4f0d43bb417b645998badb38052eb2e907ce581`. A página registra aprovação humana do ambiente de homologação. Essa conferência é limitada à página de execução, não substitui leitura dos logs privados nem validação funcional no navegador.
