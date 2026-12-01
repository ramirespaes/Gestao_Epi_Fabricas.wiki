# Arquitetura do SafeWork — visão C4

## Estado documental em 01/12/2026

Na `main` após a [PR #165](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/165), mantenho três interfaces: **Portal do Cliente**, **Painel Privado** e **Totem**, este último com fluxo próprio de atendimento e prévia controlada. Elas consomem a API Node.js 22/Express 5; no servidor, separei controladores HTTP, serviços de negócio e repositórios SQL. PostgreSQL 16 persiste os dados. As regras de autorização e o isolamento por empresa são aplicados no backend. O diagrama abaixo representa as três interfaces sem afirmar que compartilham o mesmo caminho de publicação na HML.

Os fluxos cobrem colaboradores e GHE, catálogo e estoque de EPIs por lote, solicitações, decisão da Segurança do Trabalho, entregas, ficha de recebimento, relatórios e auditoria. Para o desenho técnico versionado, consulte [o contrato de arquitetura](https://github.com/ramirespaes/Gestao_Epi_Fabricas/blob/main/docs/sistema/arquitetura.md) e [os casos de uso desta Wiki](Casos-de-Uso-e-Fluxos). A descrição do código não equivale à comprovação de cada fluxo na versão atualmente implantada.

## Organização

Organizei o SafeWork com interfaces web, API Node.js/Express e persistência PostgreSQL. As regras de negócio e as autorizações ficam no backend. Conferi os componentes principais contra a árvore da `main`:

| Componente lógico | Implementação versionada |
|---|---|
| Portal, Painel e Totem | [`frontend/portal/`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/tree/main/frontend/portal), [`frontend/painel-privado/`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/tree/main/frontend/painel-privado) e [`frontend/totem/`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/tree/main/frontend/totem), com código compartilhado do frontend. |
| API e regras operacionais | [`backend/src/routes/`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/tree/main/backend/src/routes), `controllers/` e `services/`. |
| Dados e evolução do esquema | `backend/src/repositories/` e [`backend/migrations/`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/tree/main/backend/migrations). |
| Integração e análise | [CI](https://github.com/ramirespaes/Gestao_Epi_Fabricas/blob/main/.github/workflows/ci.yml) e [SonarCloud](https://github.com/ramirespaes/Gestao_Epi_Fabricas/blob/main/.github/workflows/sonarcloud.yml) em workflows separados. |

Os diagramas abaixo mostram a arquitetura em níveis progressivos. O mapeamento de código não comprova a topologia efetivamente servida na HML.

## Nível 1 — Contexto do sistema

```mermaid
flowchart LR
  CO[Colaborador] -->|Solicita e consulta EPIs| SW[SafeWork — Gestão de EPIs]
  SST[Segurança do Trabalho] -->|Analisa solicitações| SW
  EN[Responsável pela entrega] -->|Registra entregas| SW
  AD[Administrador] -->|Administra acessos| SW
```

Neste nível, o SafeWork aparece como um único sistema. O banco de dados não é representado como sistema externo, pois faz parte da solução.

## Nível 2 — Contêineres

```mermaid
flowchart TB
  US[Usuários autorizados] -->|HTTPS| NG[Nginx — entrada HML]
  NG --> PO[Portal do Cliente — HTML/CSS/JS]
  NG --> PA[Painel Privado — HTML/CSS/JS]
  NG --> TO[Totem — HTML/CSS/JS]
  NG --> API[API — Node.js/Express]
  PO -->|HTTPS / API| NG
  PA -->|HTTPS / API| NG
  TO -->|HTTPS / API| NG
  API -->|SQL| PG[(PostgreSQL 16)]
```

O ambiente de homologação documentado usa Nginx para as interfaces e a API. PostgreSQL mantém os dados do sistema. O desenho é simplificado: não afirma que cada chamada utilize um caminho ou host específico, nem comprova a publicação atual dos três frontends.

## Nível 3 — Componentes lógicos da API

```mermaid
flowchart TB
  RT[Rotas e controladores HTTP] --> SV[Serviços e regras de negócio]
  RT --> AU[Autenticação e autorização RBAC]
  SV --> RP[Repositórios de dados]
  RP --> BD[(PostgreSQL)]
  SV --> LG[Registros de auditoria]
```

A API contém componentes para autenticação, permissões, solicitações, entregas, fichas de EPI e auditoria. Esta é uma visão lógica, não um inventário exaustivo do código.

## Decisões técnicas documentadas

- Separei frontend e backend para manter autorização e regras operacionais no servidor.
- Utilizo PostgreSQL e migrations para preservar integridade e evolução do modelo de dados.
- Organizei permissões por recurso e ação para separar consulta, aprovação e entrega.
- Integrei testes automatizados ao fluxo de CI do repositório.

## Revisão documental em 11/11/2026

Conferi a coerência **lógica** dos três níveis do C4 com a descrição técnica disponível: atores, interfaces web, Nginx, API Node.js/Express, PostgreSQL e responsabilidades de autenticação, serviços, persistência e auditoria. Os diagramas não afirmam que Grafana seja um componente de negócio da API; Grafana Cloud e Alloy integram a observabilidade externa da HML, comprovada na [evidência OBS-01](Seguranca-e-Observabilidade).

Essa revisão é **documental**, não validação exaustiva de arquivos, rotas e configuração efetiva do Nginx no commit implantado. Mantenho essa correspondência detalhada como pendência explícita, sem representar o C4 como homologado.

## Conferências antes da apresentação

- Conferir caminhos efetivos de acesso entre Portal, Painel, proxy e API na HML.
- Confirmar a versão publicada de cada interface, do backend e das migrations aplicadas.
- Exportar os diagramas para o pôster ou apresentação, se necessário.


---

[Voltar ao índice](Home) · [Matriz de evidências](Evidencias-e-Auditoria)
