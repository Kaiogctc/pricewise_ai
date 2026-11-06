# Fase 0 — Descoberta e desenho

# Artefatos

- [KAI-001 — Product Brief](product/product-brief.md)
- [KAI-002 — Arquitetura (contexto)](architecture/context.md)
- [KAI-002 — Sequência da comparação](architecture/comparison-sequence.md)
- [KAI-003 — Contratos (OpenAPI)](contracts/openapi.yaml)
- [KAI-003 — Exemplos de contratos](contracts/examples/)
- [Decisão — Por que não começar pelo agente](decisions/why-not-start-with-agent.md)

# Status

| Artefato | Status |
|---|---|
| Product Brief | Concluído |
| Arquitetura (contexto + sequência) | Em andamento |
| Contratos (OpenAPI + exemplos) | Em andamento |
| ADRs 001–004 | Pendente |

# Critério de aceite da Fase 0 (Gate de conclusão)

Apresentar a arquitetura em 10 minutos, cobrindo:

1. **O problema de negócio** — ver [Product Brief](product/product-brief.md)
2. **Os componentes da arquitetura e o fluxo ponta a ponta** — ver [Arquitetura](architecture/context.md) e [Sequência da comparação](architecture/comparison-sequence.md)
3. **Os contratos de dados usados entre as camadas** — ver [OpenAPI](contracts/openapi.yaml) e [exemplos de payload](contracts/examples/)
4. **Três riscos identificados** — ver seção "Riscos" no [Product Brief](product/product-brief.md)
5. **Por que o sistema não deve começar pelo agente** — ver [decisão registrada](decisions/why-not-start-with-agent.md)