# PriceWise AI · Fase 0

[Voltar à visão geral do projeto](../README.md)

O objetivo desta fase é definir o problema de compra, desenhar o fluxo de comparação e documentar os dados trocados entre os componentes.

## Entregáveis

| Item | Artefato | Situação |
| --- | --- | --- |
| KAI-001 | [Product Brief](product/product-brief.md) | Arquivo vazio. Faltam a descrição do problema e os riscos. |
| KAI-002 | [Contexto](architecture/context.md) e [sequência da comparação](architecture/comparison-sequence.md) | Diagramas disponíveis para revisão. |
| KAI-003 | [OpenAPI](contracts/openapi.yaml) e [exemplos de contratos](contracts/examples/) | Apenas o [exemplo de erro](contracts/examples/error-response.json) está preenchido. |
| ADRs 001–004 | [Decisões de arquitetura](decisions/) | Pendentes. O arquivo sobre a ordem de implementação está vazio. |

## Critério de aceite da Fase 0

Apresentar a arquitetura em 10 minutos, cobrindo:

1. **O problema de negócio** — ver [Product Brief](product/product-brief.md)
2. **Os componentes da arquitetura e o fluxo ponta a ponta** — ver [Arquitetura](architecture/context.md) e [Sequência da comparação](architecture/comparison-sequence.md)
3. **Os contratos de dados usados entre as camadas** — ver [OpenAPI](contracts/openapi.yaml) e [exemplos de payload](contracts/examples/)
4. **Três riscos identificados** — a documentar no [Product Brief](product/product-brief.md)
5. **Por que o sistema não deve começar pelo agente** — a justificar na [decisão de arquitetura](decisions/why-not-start-with-agent.md)
