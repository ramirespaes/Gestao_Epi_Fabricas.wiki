# TDD — Correção da prévia e das imagens do Totem

> **Registro histórico de 10/11/2026.** As execuções e a validação da prévia pertencem às PRs #106/#107 e ao commit daquele período; não representam um teste novo do Totem na versão atualmente implantada.

**Data:** 10/11/2026  
**Referência:** PRs [#106](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/106) e [#107](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/107)  
**Status:** evidências de testes e correção; ciclo completo de TDD **não comprovado**.

## Correções realizadas

Corrigi as políticas CSP e X-Frame-Options que bloqueavam a prévia do Totem em iframe, limitando a incorporação à origem autorizada. Em seguida, corrigi a exibição de fotografias dos EPIs que utilizavam URLs `blob:` incompatíveis com a CSP da prévia; substituí o carregamento por imagens `data:image/webp` obtidas com `FileReader`.

## RED — evidência de falha

O [CI #42892277112](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/42892277112) falhou em um teste de integridade do SHA-256 de `totem.js`, pois o código funcional já havia mudado e o pino do teste continuava antigo. **Não foi um RED de TDD anterior à implementação.** Não tenho evidência suficiente de um teste das regras de iframe ou das imagens executado em estado RED antes da correção.

## GREEN — testes aprovados

Atualizei o pino de integridade no commit `32b121a`; o relatório operacional registra cinco testes específicos aprovados, sem falhas, e checks finais aprovados na PR #107. O [deploy #42907668289](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/42907668289) concluiu com sucesso para `6597d17`. A prévia e as fotografias foram verificadas manualmente em HML.

## REFACTOR — limite

A substituição de `URL.createObjectURL(blob)` por `FileReader` foi uma **correção funcional**, e não uma refatoração comprovadamente posterior. Não encontrei registro de uma etapa independente de REFACTOR acompanhada por testes antes e depois.

## Parecer acadêmico

Apresento este caso como correção real acompanhada por testes automatizados, análise SonarCloud e validação em HML. **Não o apresento como prova da sequência completa RED → GREEN → REFACTOR.** Para cumprir esse requisito integralmente, devo encontrar evidências históricas adicionais ou registrar um novo ciclo pequeno de TDD com os três estágios executados e documentados em ordem.

## Referências

- [PR #106](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/106), merge `320ec865e3cacec9572969ac9359279c70323884`.
- [PR #107](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/107), merge `6597d17e6058adc174e1723ccd1f57b8293fe064`.
- [CI inicial com falha #42892277112](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/42892277112).
- [CD HML aprovado #42907668289](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/42907668289).


---

[Voltar ao índice](Home) · [Matriz de evidências](Evidencias-e-Auditoria)
