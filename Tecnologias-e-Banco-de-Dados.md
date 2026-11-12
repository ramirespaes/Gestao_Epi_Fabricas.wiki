# Tecnologias e banco de dados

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

Mantenho frontend e backend em estruturas separadas. No backend, a documentação registra módulos ligados a autorização, solicitações, entregas, fichas e acesso a dados. A documentação operacional distingue o Portal do Cliente, o Painel Privado e a API.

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
- Registrar a arquitetura do frontend e sua estratégia de distribuição estática.


---

[Voltar ao índice](Home) · [Matriz de evidências](Evidencias-e-Auditoria)
