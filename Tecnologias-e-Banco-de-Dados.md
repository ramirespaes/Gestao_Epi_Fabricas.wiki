# Tecnologias e banco de dados

## Estado documental em 01/12/2026

Mantenho Node.js 22 no CI (mínimo declarado: 22), Express 5, frontend em HTML/CSS/JavaScript e PostgreSQL 16 no CI. Uso migrations SQL versionadas em [`backend/migrations/`](https://github.com/ramirespaes/Gestao_Epi_Fabricas/tree/main/backend/migrations), com checksums no CI; a última versão na árvore examinada é a **097**. Para testar integração e migrations, utilizo PostgreSQL real em instância efêmera no GitHub Actions, schema temporário exclusivo e `search_path` restrito; o teste não aplica migrations no schema `public` de um banco persistente. As migrations históricas permanecem imutáveis. A existência da 097 no Git demonstra versionamento, mas não sua aplicação em homologação ou produção.

No modelo multiempresa, associo as operações ao contexto da empresa e preservo vínculos e restrições que impedem cruzamento de dados entre empresas. A autorização por papéis e ações é avaliada no servidor. O contrato técnico de [testes, PostgreSQL e migrations](https://github.com/ramirespaes/Gestao_Epi_Fabricas/blob/main/docs/sistema/testes-e-postgresql.md) e o de [segurança](https://github.com/ramirespaes/Gestao_Epi_Fabricas/blob/main/docs/sistema/seguranca.md) detalham as garantias e os limites.

## Tecnologias verificadas

| Camada | Tecnologia | Evidência |
|---|---|---|
| Backend | Node.js 22+ e Express 5 | `backend/package.json` |
| Persistência | PostgreSQL, driver `pg` | Dependência e comandos de migrations do backend |
| Testes de API | Node Test Runner e Supertest | Scripts e dependências do backend |
| Frontend | Aplicação web em JavaScript, HTML e CSS | Organização descrita no README; `frontend/package.json` |
| Testes de frontend | Node Test Runner | `frontend/package.json` |
| Segurança HTTP | Helmet, CORS, limitação de requisições e validação | Dependências do backend |
| Autenticação | Argon2, mecanismos de sessão e TOTP | Dependências e histórico de implementação |
| Documentos | PDFKit | Dependência do backend |
| Integrações AWS | SDKs de S3, KMS e STS | Dependências do backend |

## Organização do sistema

Mantenho frontend e backend em estruturas separadas. No backend, a documentação registra módulos ligados a autorização, solicitações, entregas, fichas e acesso a dados. A documentação operacional distingue Portal do Cliente, Painel Privado, Totem e API. A presença dos SDKs AWS no manifesto de dependências não demonstra ativação do D-ORF-6 nem uso de backup em AWS.

## Modelo de dados — visão conceitual

```mermaid
erDiagram
  EMPRESA ||--o{ COLABORADOR : possui
  EMPRESA ||--o{ MATERIAL_EPI : gerencia
  COLABORADOR ||--o{ SOLICITACAO : realiza
  SOLICITACAO ||--o{ ENTREGA : pode_originar
  COLABORADOR ||--o{ FICHA_EPI : possui
  FICHA_EPI ||--o{ ENTREGA : registra
  ENTREGA ||--o{ ITEM_ENTREGA : contem
  MATERIAL_EPI ||--o{ ITEM_ENTREGA : referencia
```

**Importante:** este desenho é **conceitual e simplificado**. Não representa chaves, nomes físicos, cardinalidades completas nem o mapeamento exato das migrations. Esses detalhes dependem de conferência dos scripts SQL reais antes de apresentar o diagrama como modelo físico.

## Integridade e histórico

A documentação do repositório descreve entrega com confirmação, rastreabilidade e baixa de lote associadas à transação. Vou demonstrar essa integridade por um caso prático e pelo vínculo entre operação de entrega e ficha do trabalhador.

## Pendências para fechamento

- Consolidar a lista de migrations aplicadas no ambiente de demonstração.
- Extrair um modelo relacional conferido diretamente no esquema PostgreSQL.
- Conferir a distribuição efetiva de Portal, Painel e Totem no ambiente da apresentação; o código e os pacotes de publicação não comprovam, sozinhos, o que está servido na HML.


---

[Voltar ao índice](Home) · [Matriz de evidências](Evidencias-e-Auditoria)
