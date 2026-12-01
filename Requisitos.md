# Requisitos do SafeWork — proposta e implementação

## Critério e fontes

Comparei a [RFC-V1 original, datada de 12/04/2026](https://github.com/ramirespaes/Gestao_Epi_Fabricas/blob/main/RFC-V1), sobretudo §§ 1.5, 1.6, 3.2 e 3.3, com a `main` [`67b86b15`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/commit/67b86b15ec0ecc045125957086a8295b2e67e74c), as [rotas do backend](https://github.com/ramirespaes/Gestao_Epi_Fabricas/tree/main/backend/src/routes), as [interfaces](https://github.com/ramirespaes/Gestao_Epi_Fabricas/tree/main/frontend) e os contratos de [estoque e solicitações](https://github.com/ramirespaes/Gestao_Epi_Fabricas/blob/main/docs/sistema/estoque-e-solicitacoes.md), [segurança](https://github.com/ramirespaes/Gestao_Epi_Fabricas/blob/main/docs/sistema/seguranca.md) e [testes/PostgreSQL](https://github.com/ramirespaes/Gestao_Epi_Fabricas/blob/main/docs/sistema/testes-e-postgresql.md). Preservei os identificadores RF-01 a RF-11 e RNF-01 a RNF-08 da página anterior e acrescentei RNF-09 a RNF-11 nesta revisão; são uma síntese da Wiki, não numeração da RFC. A proposta e os pareceres permanecem no arquivo original, sem alteração.

**Implementado** significa que encontrei código e contrato para o comportamento descrito, sem presumir publicação ou uso em produção. **Parcialmente implementado** indica que apenas parte do alcance proposto tem código. **Parcialmente validado** significa que o recurso tem implementação ou evidência histórica, mas falta comprovação no ambiente/versão atual. **Não implementado** indica ausência de implementação correspondente na referência examinada. **Descontinuado** exige registro de retirada; não classifico uma projeção da RFC como descontinuada apenas porque ainda não foi realizada.

## Requisitos funcionais da Wiki

| ID | Requisito | Estado na `main` | Limite da comprovação |
|---|---|---|---|
| RF-01 | Autenticar usuários no Portal e no Painel | Implementado | Há rotas de autenticação, sessão e MFA do Painel; não revalidei login no ambiente publicado. |
| RF-02 | Restringir recursos e ações por RBAC | Implementado | O backend avalia permissões efetivas; a interface não é a autoridade final. |
| RF-03 | Cadastrar e consultar colaboradores e GHE | Implementado | Há rotas, serviços e interface; a demonstração HML desta Wiki pertence a 11/11. |
| RF-04 | Cadastrar e consultar materiais de EPI | Implementado | Há catálogo, classificação, grade e materiais por empresa. |
| RF-05 | Registrar solicitações | Implementado | Há fluxos internos e de autoatendimento; criação não reserva estoque. |
| RF-06 | Decidir solicitações pela SST | Implementado | Aprovação, reprovação e decisão por item exigem autoridade efetiva; o solicitante não decide o próprio pedido. |
| RF-07 | Registrar entrega por solicitação ou direta | Implementado | As duas origens têm regras próprias; uma entrega por solicitação pode atender parcialmente o aprovado. |
| RF-08 | Registrar confirmação e histórico da ficha | Implementado | Há `DESENHO` e `ACEITE_PRESENCIAL`; isso não equivale a assinatura digital ICP. |
| RF-09 | Vincular lote, saldo e entrega | Implementado | O saldo utilizável exclui CA ausente/vencido; a baixa da entrega é transacional. Não declaro reconciliação atual da HML. |
| RF-10 | Auditar operações e preservar histórico | Implementado | Há trilhas e relatórios de auditoria; completude de todos os eventos em produção não foi auditada. |
| RF-11 | Recuperar e trocar senha | Implementado | Há rotas e telas; SMTP, DNS e entrega real de mensagens dependem do ambiente. |

## Alcance da RFC-V1 que a tabela anterior não explicitava

| Proposta da RFC-V1 | Estado na `main` | O que encontrei e o que falta |
|---|---|---|
| Solicitação pelo trabalhador, com sugestão por função/PGR | Parcialmente implementado | Portal/Totem e regras de GHE oferecem seleção e restrições. Não localizei integração com um PGR ou motor que sugira EPIs a partir dele. |
| Alertas automáticos de reposição, baixo estoque e validade | Parcialmente implementado | Há indicadores/relatórios de estoque mínimo e CA, alerta manual de falta e processamento do aviso de disponibilidade após entrada de estoque. Este último depende de agendador externo e e-mail configurado; código e testes não comprovam sua operação em HML. Não localizei automação integral de reposição, compra e aviso de CA a vencer nos termos da RFC. |
| Disponibilizar apenas EPI com CA válido | Parcialmente implementado | As regras operacionais excluem lote com CA ausente ou vencido da entrega. Não encontrei verificação automática do número do CA em cadastro oficial externo; a regra de data local não comprova validade jurídica do certificado. |
| Ficha de EPI gerada na entrega | Implementado | Entrega, confirmação, ficha e histórico têm código. A suficiência de todos os campos para conformidade legal requer validação específica. |
| Assinatura eletrônica ou digital | Parcialmente implementado | Há confirmação por desenho ou aceite presencial. Não encontrei assinatura digital ICP-Brasil nem prova de equivalência jurídica de ambas as modalidades. |
| Relatórios gerenciais, operacionais e exportação | Parcialmente implementado | Há dashboard, relatórios e CSV; o histórico do colaborador tem PDF/XLSX. Não atribuo PDF/Excel a todos os relatórios. O pacote de fiscalização em ZIP foi implementado em código, mas sua configuração, migration e execução em ambiente persistente não foram comprovadas nesta revisão. |
| Regras de fornecimento integradas ao PGR | Não implementado | Encontrei regras por GHE e cadastro, mas nenhuma integração identificável com dados ou sistema de PGR. |
| Autenticação biométrica ou assinatura digital ICP | Não implementado como opção futura | A RFC as apresenta como possibilidade de evolução, não como requisito de aceite original. Campo cadastral relacionado à biometria não demonstra autenticação biométrica. |

## Requisitos não funcionais

| ID | Requisito | Estado | Limite da comprovação |
|---|---|---|---|
| RNF-01 | Separação entre frontend, API e persistência | Implementado | Estrutura de código e [arquitetura](Arquitetura-C4) conferidas. |
| RNF-02 | Persistência PostgreSQL e migrations | Implementado no código | CI usa PostgreSQL 16 efêmero; migrations versionadas não provam aplicação em HML ou produção. |
| RNF-03 | Autenticação, autorização e segurança HTTP | Implementado no código | Testes e análise estática não substituem auditoria de segurança em ambiente publicado. |
| RNF-04 | Rastreabilidade de operações críticas | Implementado no código | Evidências de fluxo HML são históricas; não medi completude de todos os eventos atuais. |
| RNF-05 | Testes automatizados e cobertura | Implementado | O CI [`46666083296`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/46666083296) registrou 19.539 testes contabilizados nas quatro suítes, 19.376 aprovados, zero falhas e quatro artefatos LCOV. O backend tem gate de 75% de linhas; o frontend não tem gate próprio de 25%. |
| RNF-06 | Hospedagem pública de homologação | Parcialmente validado | Há CD histórico e URLs documentadas, mas não confirmei disponibilidade atual nem todos os fluxos no navegador. |
| RNF-07 | Publicação reproduzível sem SSH/FTP manual | Parcialmente implementado/validado | O CD do frontend foi exercitado historicamente; no SHA `67b86b15` o job de publicação ficou `skipped`. Há código e guardas para o backend, mas sua instalação permanece bloqueada sem a coordenação operacional homologada prevista no [contrato de publicação](https://github.com/ramirespaes/Gestao_Epi_Fabricas/blob/main/docs/sistema/publicacao-homologacao-componentes.md). |
| RNF-08 | Observabilidade com Grafana | Parcialmente validado | OBS-01 mostra métricas de infraestrutura HML em 11/11; não comprova alertas, logs, traces nem estado atual. |
| RNF-09 | Interface responsiva em desktop, tablet/kiosk | Parcialmente validado | Portal, Painel e Totem possuem interfaces e testes; a validação visual atual nos dispositivos propostos não foi reunida nesta Wiki. |
| RNF-10 | Isolamento multiempresa | Implementado no código | Contexto da empresa na sessão, RBAC e vínculos/constraints por empresa; não deduzo aplicação das migrations em todo ambiente persistente. |
| RNF-11 | Conformidade normativa NR-01/NR-06 | Parcialmente validado | Há rastreabilidade, ficha e controles de CA; não apresento parecer jurídico, certificação ou aceitação formal que ateste conformidade integral. |

## Descontinuações e metas

Não identifiquei requisito formal da proposta acadêmica original expressamente descontinuado. O indicador **“fichas sem assinatura”** e sua rota foram retirados do relatório de auditoria porque `ACEITE_PRESENCIAL` e `DESENHO` são modalidades válidas no modelo implementado; isso é uma retirada de componente de relatório, não revogação da meta de comprovar recebimento. Preservo o registro no [contrato de estoque e relatórios](https://github.com/ramirespaes/Gestao_Epi_Fabricas/blob/main/docs/sistema/estoque-e-solicitacoes.md).

Os KPIs da RFC — 100% das entregas registradas, redução de erros e rupturas, histórico em menos de 30 segundos, auditoria 70% mais rápida, 100% dos registros disponíveis e adoção por todos os perfis em 60 dias — **são metas**. Não encontrei nesta Wiki medições de campo que comprovem esses resultados. A disciplina também exige ao menos 75% de cobertura do backend e 25% do frontend: as medições e seus escopos estão em [Testes e Cobertura](Testes-e-Cobertura). Cobertura de código não mede aqueles KPIs operacionais.

[Voltar ao índice](Home) · [Casos de uso](Casos-de-Uso-e-Fluxos) · [Evidências](Evidencias-e-Auditoria)
