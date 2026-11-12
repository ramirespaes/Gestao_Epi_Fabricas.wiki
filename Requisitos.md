# Requisitos do SafeWork

## Escopo

Desenvolvi o SafeWork como uma plataforma para gerenciar o ciclo de vida dos Equipamentos de Proteção Individual (EPIs). O processo principal engloba identificação dos trabalhadores, solicitações, análise pela Segurança do Trabalho, entrega, confirmação de recebimento e rastreabilidade. O controle de materiais e lotes apoia esse processo; não constitui a finalidade isolada do projeto.

## Requisitos funcionais

| ID | Requisito | Referência funcional |
|---|---|---|
| RF-01 | Autenticar usuários nos portais conforme seu perfil | Login do Portal e Painel Privado |
| RF-02 | Restringir funcionalidades por papéis, recursos e ações | RBAC e provisionamento de permissões |
| RF-03 | Cadastrar e consultar colaboradores e seu contexto de GHE | Gestão de colaboradores |
| RF-04 | Cadastrar e consultar materiais de EPI | Catálogo de materiais |
| RF-05 | Registrar solicitações de EPI | Pedido de EPI |
| RF-06 | Permitir análise e decisão de solicitações pela Segurança do Trabalho | Aprovação SST |
| RF-07 | Registrar entregas originadas de solicitação ou entrega direta, conforme regras de autorização | Operação de entrega |
| RF-08 | Registrar confirmação de recebimento e histórico na ficha de EPI | Ficha de EPI |
| RF-09 | Vincular movimentação dos lotes à entrega, preservando consistência | Estoque por lote como suporte operacional |
| RF-10 | Manter registros de auditoria e histórico das operações | Rastreabilidade |
| RF-11 | Permitir recuperação e troca de senha com controles de segurança | Ciclo de credenciais |

**Critério de comprovação:** para cada requisito, devo apresentar tela ou API, papel autorizado, entrada, comportamento esperado e evidência da operação na homologação. A tabela é um inventário funcional baseado no README da `main`; não substitui a validação ponta a ponta.

## Requisitos não funcionais

| ID | Requisito | Como vou demonstrar |
|---|---|---|
| RNF-01 | Separação modular de frontend, backend e persistência | Estrutura do repositório e diagrama arquitetural |
| RNF-02 | Persistência em banco relacional PostgreSQL | Configuração e migrations |
| RNF-03 | Segurança de autenticação e autorização | RBAC, controles HTTP e testes correspondentes |
| RNF-04 | Rastreabilidade de operações críticas | Auditoria e histórico da ficha |
| RNF-05 | Testabilidade automatizada | Pipeline CI e relatórios de cobertura |
| RNF-06 | Disponibilidade por hospedagem pública | Demonstração de acesso ao ambiente HML |
| RNF-07 | Implantação reproduzível sem transferência manual por SSH/FTP | Evidência do fluxo de CD |
| RNF-08 | Observabilidade operacional | Evidência de coleta e visualização no Grafana |

## Rastreabilidade e aceite

A disciplina exige **75% de cobertura no backend e 25% no frontend**. O backend apresentou **86,47% de linhas cobertas** no [CI #42824803852](https://github.com/ramirespaes/Gestao_Epi_Fabricas/actions/runs/42824803852), com gate mínimo de 75%. A auditoria isolada do frontend registrou **83,07%**, conforme o ZIP de evidências de 10/11/2026. O gate automático de 25% para o frontend não foi confirmado. Os métodos, escopos e limites das duas medições constam em [Testes e Cobertura](Testes-e-Cobertura).

A matriz relaciona o requisito à função correspondente. **Ainda preciso vincular cada RF à história de usuário, aos testes e à evidência de execução**, além de conferir a matriz contra a versão integral do RFC. Os requisitos aqui descritos foram sintetizados a partir da documentação do repositório; não são uma transcrição verificada de todo o RFC.


---

[Voltar ao índice](Home) · [Matriz de evidências](Evidencias-e-Auditoria)
