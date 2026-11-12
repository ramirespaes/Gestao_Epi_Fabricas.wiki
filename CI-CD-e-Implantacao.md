# Integração contínua, entrega contínua e implantação

## Estrutura e ambientes

Mantenho o código do SafeWork no GitHub. O processo de integração contínua executa testes automatizados e verificações de integridade no GitHub Actions. A homologação utiliza AWS Lightsail, Linux, Nginx e PostgreSQL 16. A publicação é controlada por workflow e mecanismos de validação, sem considerar o simples acesso SSH como processo de deploy.

## CI — execução comprovada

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
