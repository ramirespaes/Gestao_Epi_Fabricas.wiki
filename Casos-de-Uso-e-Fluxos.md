# Casos de uso e três fluxos de negócio — demonstração em HML

**Data da demonstração:** 11/11/2026. **Ambiente:** SafeWork HML, empresa de demonstração. **Natureza da prova:** capturas de interface e trilha de auditoria. Não executei testes de backend adicionais nesta rodada documental.

Neste documento apresento três processos de negócio distintos e identifico as operações que realizei em cada um. As imagens exibem os resultados observados; os dados usados para a simulação, inclusive CAs `HML-DEMO`, não representam certificados oficiais nem entregas trabalhistas reais.

## Fluxo 1 — Solicitação, aprovação e entrega de EPI

**Atores:** solicitante autorizado, Segurança do Trabalho e responsável pela entrega. **Pré-condições:** colaborador ativo, material cadastrado e permissões operacionais aplicáveis.

1. Registrei o **Pedido nº 8** em 11/11/2026 às 15h58, para 1 par de sapato de segurança tamanho 35. O sistema apresentou situação **Pendente**.
2. Analisei e aprovei o pedido pela SST às 16h01. A solicitação passou à área de entregas, mas permaneceu **Aguardando estoque**.
3. Constatei a ausência de saldo do tamanho 35 e a indisponibilidade do botão de preparação da entrega.
4. Após a entrada do lote de demonstração nº 157, a solicitação passou a **Disponível para entrega**.
5. Registrei a entrega às 16h32, com **aceite presencial simulado**, e o sistema apresentou **Entregue**, 1 par entregue, 0 pendente e **Ficha nº 4**.
6. Conferi na trilha de auditoria as ações `SOLICITACAO_EPI_CRIADA`, `SOLICITACAO_EPI_DECIDIDA`, `SOLICITACAO_EPI_ENTREGUE` e `ENTREGA_REGISTRADA`, vinculadas ao pedido/ficha.

![Pedido registrado](imagens/F1-01-pedido-criado.png)
*Figura 1 — Registro da solicitação.*

![Decisão SST](imagens/F1-02-aprovacao-sst.png)
*Figura 2 — Aprovação concluída.*

![Bloqueio inicial](imagens/F1-03-bloqueio-estoque.png)
*Figura 3 — Restrições de disponibilidade antes da reposição.*

![Disponibilidade após entrada](imagens/F1-04-pedido-liberado.png)
*Figura 4 — Solicitação liberada após entrada de estoque.*

![Entrega concluída](imagens/F1-05-entrega-final.png)
*Figura 5 — Entrega registrada e ficha nº 4 identificada.*

**Evidência complementar, transação diferente:** também entreguei o **Pedido nº 3**, com protetor auricular, e consultei a **Ficha nº 3** com CA, quantidade e aceite presencial. Não confundo essa ficha com a nº 4 do Pedido nº 8.

![Ficha de entrega complementar](imagens/F1-06-ficha-comprovacao.png)
*Figura 6 — Registro documental de entrega do Pedido nº 3.*

**Resultado observado:** jornada do Pedido nº 8 concluída em tela. **Limite:** os prints não substituem auditoria de banco ou teste automatizado das regras de autorização.

## Fluxo 2 — Gestão do colaborador e histórico de situação

**Atores:** administrador autorizado. **Pré-condição:** empresa de demonstração selecionada.

1. Cadastrei `COLABORADOR TESTE ACADÊMICO`, matrícula `TESTE-ACADEMICO-001`, cargo Auxiliar de Almoxarifado, setor Almoxarifado e **GHE-002**.
2. Consultei o cadastro recém-criado, com situação **Ativo** e histórico inicial registrado às **16h17**.
3. Registrei a alteração **Ativo → Afastado** às **16h22** e consultei o histórico.
4. Registrei **Afastado → Ativo** às **16h25** e conferi a preservação cronológica dos três eventos, incluindo responsável e data efetiva.

![Cadastro e consulta](imagens/F2-01-colaborador-cadastrado.png)
*Figura 7 — Colaborador fictício localizado na listagem.*

![Histórico inicial](imagens/F2-02-historico-inicial.png)
*Figura 8 — Histórico cadastral e vínculo inicial.*

![Afastamento](imagens/F2-03-afastamento.png)
*Figura 9 — Histórico da primeira mudança de situação.*

![Retorno](imagens/F2-04-retorno.png)
*Figura 10 — Histórico preservado após retorno a Ativo.*

**Resultado observado:** cadastro, consulta, alteração e histórico em HML comprovados. **Limite:** exportação em PDF e alterações de GHE posteriores ao cadastro não foram exercitadas.

## Fluxo 3 — Entrada de estoque por lote e reflexo operacional

**Atores:** gestor autorizado de estoque. **Pré-condição:** material `Sapato de Segurança — HML-DEMO-014` cadastrado.

1. Consultei o estoque, que apresentava **3 pares físicos**, **1 bloqueado** e **2 disponíveis**, sem lote para o tamanho 35.
2. Registrei entrada de **10 pares tamanho 35** em lote de demonstração com CA fictício `HML-DEMO-0043`, vencimento simulado em **11/11/2027**.
3. O sistema confirmou a operação e criou o **lote nº 157**. O estoque do material passou a **13 físicos**, **1 bloqueado** e **12 disponíveis**; tamanho 35 com **10 pares disponíveis**.
4. Verifiquei que o Pedido nº 8 mudou de **Aguardando estoque** para **Disponível para entrega**.
5. O registro de auditoria apresentou `ESTOQUE_ENTRADA` com referência ao lote nº 157, além dos eventos de entrega do pedido.

![Saldo anterior](imagens/F3-01-estoque-inicial.png)
*Figura 11 — Saldos anteriores à entrada do tamanho 35.*

![Entrada concluída](imagens/F3-02-entrada-registrada.png)
*Figura 12 — Entrada confirmada e novo saldo por lote.*

![Preparação de entrega](imagens/F3-03-entrega-lote.png)
*Figura 13 — Lote nº 157 disponibilizado à solicitação.*

![Auditoria](imagens/F3-04-auditoria.png)
*Figura 14 — Ações registradas na trilha de auditoria.*

**Resultado observado:** entrada e atualização de saldo comprovadas; integração com pedido comprovada visualmente. **Limite:** falta neste conjunto um print independente do saldo final do lote **após** a entrega do Pedido nº 8; não declaro a reconciliação posterior de 10 para 9 como verificada.

## Critérios de conclusão e publicação

Os três fluxos possuem entradas, operações persistidas e resultados consultáveis demonstrados em homologação. Para publicar na Wiki, farei uma última inspeção visual de privacidade das imagens completas, conferirei vínculos e referências das imagens e preservarei uma cópia de referência dos arquivos originais. Publicação e operações Git dependem de autorização específica.

[Voltar ao índice](Home) · [Evidências e auditoria](Evidencias-e-Auditoria)
