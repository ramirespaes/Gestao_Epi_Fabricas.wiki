# Execução e demonstração acadêmica

**Leitura em 01/12/2026:** o roteiro é uma proposta de apresentação. As execuções e capturas de 10–11/11 abaixo permanecem como histórico; para os checks do commit `67b86b15`, consulte [Evidências e Auditoria](Evidencias-e-Auditoria). Não interpreto o Quality Gate reprovado de 11/11 como estado atual da `main`.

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
6. Apresento os três processos independentes exigidos para a demonstração, com seus resultados e limites.
7. Mostro o histórico da ficha e o controle de acesso entre perfis.
8. Explico a arquitetura por meio dos diagramas C4.
9. Apresento Git, commits, CI, CD, cobertura, SonarCloud e Grafana com evidências identificadas por data e versão.

## Checklist pré-apresentação

- [ ] Portal, Painel e API respondem na HML.
- [ ] Contas fictícias e dados demonstrativos estão preparados.
- [ ] Três fluxos operam de ponta a ponta e têm prints sanitizados.
- [x] Componentes lógicos dos diagramas C4 foram relacionados aos diretórios da `main`; topologia e versões efetivamente servidas na HML ainda exigem conferência.
- [x] A E4 do SonarCloud no commit `69b73171` registrou cobertura de backend 98,3% e frontend 94,9%, acima dos limiares acadêmicos de 75% e 25% no escopo analisado.
- [x] Anexei [capturas reais das medidas do SHA `67b86b15`](Testes-e-Cobertura); a auditoria isolada de 10/11 fica como histórico metodológico. A escolha da versão a demonstrar operacionalmente permanece uma etapa distinta.
- [x] O CI da `main` no commit `67b86b15` passou no [run #46666083296](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46666083296); a análise SonarCloud concluiu o [run #46670561252](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46670561252) com sucesso.
- [x] Anexei uma [captura real do CI](Testes-e-Cobertura), com os dois jobs aprovados e o contador de quatro artefatos; ela não mostra todas as métricas SonarCloud.
- [x] Anexei [capturas reais do SonarCloud](Testes-e-Cobertura) com gate aprovado, zero issues e cobertura de 100% da pasta `.github` no mesmo SHA.
- [ ] Obter captura complementar das seis condições individuais do Quality Gate, se a apresentação exigir sua exibição visual; a [API oficial](Evidencias-e-Auditoria) já registra o resultado.
- [x] A Wiki-base foi publicada no commit `68ab8492`; os links internos desta revisão foram conferidos no pacote preparado.
- [ ] Demonstrar os três fluxos na versão escolhida e confirmar a disponibilidade atual da HML.
- [ ] Obter captura atual do Grafana se for necessário comprovar observabilidade da versão apresentada. OBS-01 é de 11/11 e não prova alertas/logs.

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

## Registro histórico — 11/11/2026

Conferi a [PR #109](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/109), a [CI da main](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43054244942) e o [CD HML](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/43057796912) no commit `e22e30f7702ced926c50b60ca3f65a20c4275e51`. Naquele SHA, o SonarCloud da PR passou, enquanto o Quality Gate da `main` falhou. Esse resultado foi superado pelas análises posteriores datadas em [Evolução do SonarCloud e do CI](Evolucao-SonarCloud-e-CI-2026). A demonstração de navegador da versão agora escolhida continua uma verificação distinta.


---

[Voltar ao índice](Home) · [Matriz de evidências](Evidencias-e-Auditoria)
