# Backup, restauração e recuperação de desastres

## Escopo e estado em 01/12/2026

Desenvolvi o D-ORF-6 para compor cópias consistentes do PostgreSQL e dos arquivos associados, cifrar o pacote, registrar inventário e recibos, encaminhar uma cópia a destino durável e permitir restauração em destino novo. A implementação inclui verificações de integridade, contenção do destino local, separação de papéis e modelos de operação. O [contrato técnico de operação](https://github.com/ramirespaes/Gestao_Epi_Fabricas/blob/main/docs/sistema/operacao.md) é a fonte de detalhe e prevalece sobre este resumo.

| Etapa | O que posso afirmar | Limite |
|---|---|---|
| Implementação | Há módulos e CLI versionados para composição, publicação, recuperação, evidência e monitoramento. | Código versionado não prova ativação nem uso em ambiente persistente. |
| Testes locais | Registrei testes de módulos, guardas e integração em PostgreSQL efêmero, incluindo a correção TDD de R1/R2 em [11/11](TDD-Correcoes-R1-R2-D-ORF-6). | As simulações e o banco efêmero não provam acesso real a S3/KMS nem restauração operacional. |
| Homologação operacional | O contrato define ensaios T2/T3 em AWS isolada, com dados sintéticos, verificação independente e recuperação em ambiente novo. | Não apresento esses ensaios como executados ou aprovados. |
| Produção | Depende dos portões próprios de segurança, configuração, credenciais, custódia, retenção e recuperação. | O executor continua desativado; não declaro backup durável ou restaurabilidade em produção. |

## Regras de consistência e recuperação

Para banco e imagens, exijo janela efetiva sem escrita sobre os dados relevantes, verificação da origem antes da cópia, captura do banco antes dos arquivos e manifesto de integridade. Uma divergência deve ser registrada como cópia inconsistente; um hash isolado não demonstra restaurabilidade. A restauração exige banco e diretório novos e autorizados. A operação real de backup, restauração, limpeza e AWS depende de autorização específica. A [documentação operacional versionada](https://github.com/ramirespaes/Gestao_Epi_Fabricas/blob/main/docs/sistema/operacao.md) preserva as condições completas.

## Pendências para validação

Permanecem a ativação controlada do executor, a configuração real de destino e credenciais, a cerimônia de custódia, as decisões de retenção, os objetivos RPO/RTO e os ensaios T2/T3 com evidências de integridade, contagens e tempo de recuperação. A migration 097 trata em código a pendência `PENDENCIA-SEG-TRG04`; sua presença no repositório não prova aplicação em banco persistente. Também não confundo a implantação comum da HML com a homologação operacional do D-ORF-6.

[Voltar ao índice](Home) · [Pendências técnicas](Pendencias-Tecnicas) · [Evidências](Evidencias-e-Auditoria)
