# Pendências técnicas e limites das evidências

Registro aqui as pendências que continuam verificáveis na documentação e nas evidências consultadas em 01/12/2026. Para a cronologia e os indicadores, consulte [Evolução do SonarCloud e do CI](Evolucao-SonarCloud-e-CI-2026).

| Área | Situação documentada | Próxima comprovação necessária |
|---|---|---|
| Duplicação | A análise atual de `67b86b15` mediu 3,9% de duplicação geral; a meta de ≤ 2% permanece. A duplicação do código novo foi 0,0% e passou no Quality Gate. | Reduzir e medir novamente a duplicação geral sem confundir as duas métricas. |
| Testes | O CI de `67b86b15` contabilizou 19.539 testes nas quatro suítes: 19.376 aprovados, zero falhas, 9 pulados e 154 TODO. A PR #165 teve 107 testes focais locais aprovados; a análise oficial posterior mediu 100% de cobertura de linhas da pasta `.github`. | Tratar os casos TODO/pulados conforme prioridade e vincular novas medições aos seus commits. |
| Homologação funcional | Existem capturas e fluxos demonstrados em 11/11. CI e CD bem-sucedidos não comprovam todas as jornadas na versão hoje implantada. | Revalidar Portal, Painel e Totem na versão escolhida para apresentação, com revisão de privacidade e acessibilidade das capturas. |
| PostgreSQL | Migrations e checksums são versionados e testados em instância efêmera. | Conferir quais migrations foram efetivamente aplicadas em cada ambiente persistente; verificar separadamente a migration 097. |
| Observabilidade | OBS-01 mostra métricas de infraestrutura HML em 11/11. | Verificar alertas, logs, traces e estado atual dos coletores se forem necessários ao aceite operacional. |
| Análise estática e evidência visual | A análise oficial de `67b86b15` terminou com zero issues totais, 97,4% de cobertura geral, 97,6% no código novo, 100% na pasta `.github` e gate OK em seis condições. Anexei as capturas reais do CI e do SonarCloud. O aviso U+FFFD foi localizado na E4; a origem do erro Protobuf não foi confirmada. | Obter, se necessário, a [captura complementar](Evidencias-e-Auditoria) das seis condições individuais do gate; tratar os avisos remanescentes conforme nova evidência. |
| Proteção da `main` | As regras RS-1 e RS-2 foram documentadas; no merge #160, RS-2 registrou bypass do responsável. | Se necessário, ensaiar explicitamente a recusa de merge com checks pendentes ou falhos. |

**Arquivo histórico, fora das pendências ativas:** o [D-ORF-6](Backup-e-Recuperacao) teve implementação e ensaios locais, mas não foi ativado nem homologado operacionalmente. Seu histórico permanece acessível; qualquer retomada dependeria de decisão e escopo próprios.

Os resultados históricos de 10–11/11 e da E4 têm escopos próprios. Não deduzo execução, homologação ou publicação de código, testes ou configuração versionados. As fontes técnicas estão em [Evidências e Auditoria](Evidencias-e-Auditoria) e nos [contratos do repositório](https://github.com/ramirespaes/Gestao_Epi_Fabricas/tree/main/docs/sistema).

[Voltar ao índice](Home)
