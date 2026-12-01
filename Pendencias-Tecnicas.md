# Pendências técnicas e limites das evidências

Registro aqui as pendências que continuam verificáveis na documentação e nas evidências consultadas em 01/12/2026. Para a cronologia e os indicadores, consulte [Evolução do SonarCloud e do CI](Evolucao-SonarCloud-e-CI-2026).

| Área | Situação documentada | Próxima comprovação necessária |
|---|---|---|
| Duplicação | A E4 mediu 3,9% de duplicação geral; a meta de ≤ 2% permanece. A duplicação do código novo foi 0,0% e passou no Quality Gate. | Reduzir e medir novamente a duplicação geral sem confundir as duas métricas. |
| Testes | O CI da E4 passou nas quatro suítes, mas registrou casos TODO e pulados. A PR #165 teve 107 testes locais aprovados; o responsável confirmou depois 100% da pasta `.github` no SonarCloud. | Tratar os casos TODO/pulados conforme prioridade e vincular novas medições aos seus commits. |
| Homologação funcional | Existem capturas e fluxos demonstrados em 11/11. CI e CD bem-sucedidos não comprovam todas as jornadas na versão hoje implantada. | Revalidar Portal, Painel e Totem na versão escolhida para apresentação, com revisão de privacidade e acessibilidade das capturas. |
| PostgreSQL | Migrations e checksums são versionados e testados em instância efêmera. | Conferir quais migrations foram efetivamente aplicadas em cada ambiente persistente; verificar separadamente a migration 097. |
| Backup e desastre | D-ORF-6 tem implementação e ensaios locais, mas permanece desativado. | Decidir RPO/RTO, retenção e custódia; executar T2/T3 em AWS isolada e demonstrar restauração em ambiente novo. |
| Observabilidade | OBS-01 mostra métricas de infraestrutura HML em 11/11. | Verificar alertas, logs, traces e estado atual dos coletores se forem necessários ao aceite operacional. |
| Análise estática | A E4 terminou com zero issues e gate OK. O aviso de encoding U+FFFD foi localizado; a origem do erro Protobuf não foi confirmada. | Corrigir ou justificar os diagnósticos remanescentes e conferir nova análise no SHA correspondente. |
| Proteção da `main` | As regras RS-1 e RS-2 foram documentadas; no merge #160, RS-2 registrou bypass do responsável. | Se necessário, ensaiar explicitamente a recusa de merge com checks pendentes ou falhos. |

Os resultados históricos de 10–11/11 e da E4 têm escopos próprios. Não deduzo execução, homologação ou publicação de código, testes ou configuração versionados. As fontes técnicas estão em [Evidências e Auditoria](Evidencias-e-Auditoria), [Backup e Recuperação](Backup-e-Recuperacao) e nos [contratos do repositório](https://github.com/ramirespaes/Gestao_Epi_Fabricas/tree/main/docs/sistema).

[Voltar ao índice](Home)
