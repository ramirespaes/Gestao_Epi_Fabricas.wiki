# Segurança e observabilidade

## Segurança implementada e documentada

Desenvolvi controles de autenticação e autorização para separar o uso do Portal do Cliente e do Painel Privado. A documentação da `main` registra RBAC, proteção dos fluxos de senha, MFA TOTP do Painel e registros de auditoria ligados a operações sensíveis.

Entre as bibliotecas listadas no backend estão Argon2, Helmet, CORS, Express Rate Limit e Zod. A existência dessas dependências não prova isoladamente que todas as rotas estejam protegidas; por isso, apresentarei testes e exemplos concretos.

## Controles que pretendo comprovar

| Controle | Evidência desejada |
|---|---|
| Autenticação | Login válido e rejeição de login inválido |
| Autorização RBAC | Usuário sem perfil não executa função reservada |
| MFA do Painel Privado | Fluxo de segundo fator em conta de demonstração |
| Recuperação de senha | Uso único e expiração de link em teste controlado |
| Validação de entrada | Rejeição de payload inválido |
| Auditoria | Registro de uma operação identificável sem expor dados pessoais |
| HTTPS | Acesso público à HML por canal seguro |

## Análise estática — resultado verificado em 11/11/2026

Conferi os checks vinculados à PR #109 e ao commit `main` `e22e30f7702ced926c50b60ca3f65a20c4275e51`:

| Análise | Resultado | Evidência |
|---|---|---|
| SonarCloud da [PR #109](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/109) | **Quality Gate passed**; zero novos apontamentos e zero novos hotspots | [Análise da PR](https://sonarcloud.io/dashboard?id=ramirespaes_Gestao_Epi_Fabricas&pullRequest=109) |
| SonarCloud da `main` | **Quality Gate failed** | [Painel da main](https://sonarcloud.io/dashboard?id=ramirespaes_Gestao_Epi_Fabricas&branch=main) |

Na `main`, a condição que reprovou o gate foi **Security Rating on New Code = C**, quando o requisito era **A**. A análise da `main` considera seu próprio período de referência e pode incluir alterações anteriores à PR #109. Não concluo que a falha tenha sido causada pelas correções R1/R2.

A PR #109 corrigiu cinco chamadas de `assert.rejects()` sem `await`, anteriormente associadas à regra `S8780`. A aprovação da PR não demonstra, isoladamente, que as cinco issues anteriores constem como fechadas no inventário global do SonarCloud. Essa conferência individual permanece pendente.

Não alterei critérios de segurança nem reduzi exigências do Quality Gate para produzir aprovação artificial. A classificação C precisa ser investigada antes de definir o menor tratamento correto.

## Observabilidade com Grafana — evidência visual em 11/11/2026

Verifiquei, por captura do painel **SafeWork HML — Monitoramento AWS**, que o Grafana Cloud apresenta séries temporais das últimas seis horas para CPU, memória RAM, uso de disco e disponibilidade da instância de homologação. O indicador de disponibilidade exibiu `up = 1` no intervalo visualizado. Essas séries são evidência do recebimento e da visualização de métricas da infraestrutura HML.

![Painel Grafana Cloud da HML: CPU, RAM, disco e disponibilidade (legendas de instância ocultadas)](imagens/OBS-01-grafana-hml-metricas.png)

*Evidência OBS-01 — captura fornecida em 11/11/2026. A versão destinada à Wiki oculta identificadores de instância nas legendas; o arquivo original permanece preservado fora do pacote público.*

**Limites:** a captura não comprova alertas configurados, retenção de logs, coleta de traces, monitoramento de endpoints da aplicação ou ausência de interrupções fora das seis horas exibidas. Também não comprova configuração ou estado atual do serviço Alloy no Linux; comprova os dados visíveis no dashboard naquele momento.

## Segurança das evidências

Não publicarei tokens, senhas, chaves AWS, identificadores pessoais de colaboradores nem logs com dados sensíveis. Vou usar contas fictícias e capturas sanitizadas para o trabalho acadêmico.

## Pendências

- Verificação independente das configurações de alertas e logs, caso sejam necessárias ao escopo acadêmico; a prova de métricas HML está anexada como OBS-01.
- Identificação dos apontamentos que causam o Quality Gate C na `main` e conferência individual das cinco ocorrências S8780.
- Registro dos resultados de testes de segurança mais relevantes.

## Correções da CSP e do iframe do Totem — 10/11/2026

Concluí duas correções em homologação. Na [PR #106](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/106), ajustei a CSP, as regras de `X-Frame-Options` e os modelos do Nginx para permitir a prévia do Totem na origem autorizada, mantendo restrições de incorporação para as demais páginas. A PR foi incorporada à `main` pelo commit `320ec865e3cacec9572969ac9359279c70323884`.

Na [PR #107](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/107), corrigi a exibição das fotografias dos EPIs: a prévia não autorizava URLs `blob:` na CSP e o renderizador utilizava `URL.createObjectURL(blob)`. Substituí esse mecanismo por leitura com `FileReader` para produzir imagens `data:image/webp`, compatíveis com a política definida. A PR foi incorporada à `main` pelo commit `6597d17e6058adc174e1723ccd1f57b8293fe064`.

O check `SonarCloud Code Analysis` foi informado como aprovado na validação final da PR #107. Ainda preciso anexar os indicadores detalhados de qualidade e segurança; um check bem-sucedido não equivale à ausência de todos os alertas. O ambiente publicado e verificado foi a HML, não a produção.


---

[Voltar ao índice](Home) · [Matriz de evidências](Evidencias-e-Auditoria)
