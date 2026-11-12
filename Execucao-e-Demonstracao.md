# Execução e demonstração acadêmica

## Objetivo da apresentação

Vou demonstrar que o SafeWork é uma aplicação web funcional, com código-fonte versionado, arquitetura definida, persistência relacional, três fluxos operacionais, testes e processo de implantação controlado.

## Links para apresentação

- [Código-fonte no GitHub](https://github.com/ramirespaes/Gestao_Epi_Fabricas)
- [Portal de homologação](https://app-hml.safeworkengenharia.com.br)
- [Painel de homologação](https://admin-hml.safeworkengenharia.com.br)

Os endereços representam o ambiente HML informado no projeto; **devo confirmar sua disponibilidade na data da apresentação**. Não divulgarei credenciais de demonstração na Wiki pública.

## Roteiro proposto

1. Apresento o problema da gestão e rastreabilidade de EPIs e o objetivo da solução.
2. Mostro os diferentes perfis e a navegação entre telas.
3. Demonstro a **solicitação de EPI**, até a confirmação do pedido.
4. Demonstro a **análise e decisão pela SST**, incluindo o novo estado do pedido.
5. Demonstro a **entrega e o registro na ficha**, incluindo o efeito operacional pertinente.
6. Apresento os outros processos completos selecionados, se a banca exigir três fluxos independentes.
7. Mostro o histórico da ficha e o controle de acesso entre perfis.
8. Explico a arquitetura por meio dos diagramas C4.
9. Apresento Git, commits, CI, CD, cobertura, SonarQube/SonarCloud e Grafana com evidências atuais.

## Checklist pré-apresentação

- [ ] Portal, Painel e API respondem na HML.
- [ ] Contas fictícias e dados demonstrativos estão preparados.
- [ ] Três fluxos operam de ponta a ponta e têm prints sanitizados.
- [ ] Diagrama C4 está revisado contra a estrutura real do código.
- [x] Cobertura backend ≥75% registrada no CI #42824803852 (commit `fd4b5b7`).
- [x] Cobertura frontend ≥25% registrada no ZIP da auditoria isolada de 10/11/2026.
- [ ] Cobertura frontend: confirmar se o professor aceita a auditoria isolada de 10/11 como evidência da versão apresentada.
- [x] CI e CD têm execuções recentes identificadas por commit: CI #43054244942 e CD #43057796912.
- [x] SonarCloud tem resultado atual interpretado: PR #109 aprovada e `main` reprovada por Security Rating C.
- [x] Grafana mostra indicadores recentes da infraestrutura HML na captura OBS-01, coletada em 11/11/2026. Não equivale a prova de alertas/logs.
- [ ] Wiki publicada e links navegáveis.

## Entregáveis

Para o pôster e o Demo Day, vou utilizar capturas do sistema, evidência do histórico Git, diagramas, relatórios de testes e registros da publicação. A ausência de qualquer prova será apresentada como pendência, nunca como resultado confirmado.

## Evidências de testes e cobertura — 10/11/2026

Eu disponho de duas evidências distintas para o commit `fd4b5b72e30c249f129169aede3a09da194f8c77`:

- **Backend:** [GitHub Actions CI #42824803852](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/42824803852), execução concluída com sucesso, 86,47% de cobertura de linhas (meta 75%).
- **Frontend:** auditoria instrumentada registrada em `SafeWork-Cobertura-Frontend-20261110(1).zip`, com relatório HTML e LCOV, 83,07% de cobertura no escopo JavaScript próprio (meta 25%); aferição conservadora complementar de 82,46%.

Os critérios, a metodologia e as limitações estão detalhados em [Testes e Cobertura](Testes-e-Cobertura). Essas evidências não substituem a apresentação dos três fluxos completos na HML nem comprovam automaticamente o processo TDD histórico.

## Evidência adicional — Totem em homologação (10/11/2026)

Após a integração das PRs [#106](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/106) e [#107](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/107), publiquei o commit `6597d17e6058adc174e1723ccd1f57b8293fe064` em homologação pelo [workflow de CD #42907668289](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/42907668289), concluído com `success`. O relatório operacional registra validação manual da abertura da prévia em iframe e da exibição das fotografias dos EPIs.

Essa verificação não equivale a uma nova prova completa do processo de solicitação de EPI até a entrega. A evidência se restringe às duas funcionalidades corrigidas e ao deploy de homologação.

## Registros mais recentes — 11/11/2026

Conferi a [PR #109](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/109), a [CI da main](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43054244942) e o [CD HML](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43057796912) no commit `e22e30f7702ced926c50b60ca3f65a20c4275e51`. A validação de navegador e a existência de três fluxos independentes comprovados são verificações distintas e permanecem para a demonstração. O SonarCloud da PR foi aprovado, mas o Quality Gate da main permanece reprovado.


---

[Voltar ao índice](Home) · [Matriz de evidências](Evidencias-e-Auditoria)
