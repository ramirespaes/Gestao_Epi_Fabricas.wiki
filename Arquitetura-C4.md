# Arquitetura do SafeWork — visão C4

## Estado documental em 01/12/2026

Na `main` após a [PR #165](https://github.com/ramirespaes/Gestao_Epi_Fabricas/pull/165), mantenho três interfaces: **Portal do Cliente**, **Painel Privado** e **Totem**, este último com fluxo próprio de atendimento e prévia controlada. Elas consomem a API Node.js 22/Express 5; no servidor, separei controladores HTTP, serviços de negócio e repositórios SQL. PostgreSQL 16 persiste os dados. As regras de autorização e o isolamento por empresa são aplicados no backend. Em homologação, Nginx serve as interfaces e encaminha chamadas da API. O diagrama histórico abaixo representa Portal e Painel; acrescento o Totem a esta descrição sem inferir que todas as três interfaces tenham o mesmo caminho de publicação.

Os fluxos cobrem colaboradores e GHE, catálogo e estoque de EPIs por lote, solicitações, decisão da Segurança do Trabalho, entregas, ficha de recebimento, relatórios e auditoria. Para o desenho técnico versionado, consulte [o contrato de arquitetura](https://github.com/ramirespaes/Gestao_Epi_Fabricas/blob/main/docs/sistema/arquitetura.md) e [os casos de uso desta Wiki](Casos-de-Uso-e-Fluxos). A descrição do código não equivale à comprovação de cada fluxo na versão atualmente implantada.

## Organização

Organizei o SafeWork com interfaces web, API Node.js/Express e persistência PostgreSQL. As regras de negócio e as autorizações ficam no backend. Os diagramas abaixo mostram a arquitetura em níveis progressivos. Os nomes dos componentes são descritivos; a correspondência com todos os diretórios e módulos da `main` ainda precisa de revisão final.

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
  NG --> API[API — Node.js/Express]
  PO -->|HTTPS / API| NG
  PA -->|HTTPS / API| NG
  API -->|SQL| PG[(PostgreSQL 16)]
```

O ambiente de homologação usa Nginx para acesso ao Portal, ao Painel e à API. PostgreSQL mantém os dados do sistema. O desenho é simplificado: não afirma que cada chamada utilize um caminho ou host específico.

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

- Relacionar os componentes desenhados aos arquivos reais da `main`.
- Conferir caminhos efetivos de acesso entre Portal, Painel, proxy e API na HML.
- Exportar os diagramas para o pôster ou apresentação, se necessário.


---

[Voltar ao índice](Home) · [Matriz de evidências](Evidencias-e-Auditoria)
