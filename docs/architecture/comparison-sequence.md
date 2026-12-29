```mermaid
sequenceDiagram
    actor U as Usuário
    participant F as Front-end React
    participant A as API Gateway
    participant B as Lambda BFF
    participant D as DynamoDB
    participant Q as SQS
    participant W as Comparison Worker
    participant R as AgentCore Runtime
    participant M as AgentCore Memory
    participant G as AgentCore Gateway
    participant T as Tools das lojas

    U->>F: Informa intenção de compra
    F->>A: POST /v1/comparisons
    A->>B: Requisição autenticada

    B->>D: Salva comparação como PENDING
    B->>Q: Publica job
    B-->>F: 202 Accepted + comparisonId
    F-->>U: Exibe processamento

    Q->>W: Entrega job
    W->>D: Atualiza status para PROCESSING
    W->>R: Invoca agente

    R->>M: Recupera preferências
    M-->>R: Preferências do usuário

    R->>G: Invoca ferramentas
    G->>T: Consulta lojas e frete
    T-->>G: Ofertas
    G-->>R: Resultados das ferramentas

    R->>R: Normaliza, calcula e ordena
    R-->>W: ComparisonResult
    W->>D: Salva resultado como COMPLETED

    F->>A: GET /v1/comparisons/{id}
    A->>B: Consulta comparação
    B->>D: Recupera resultado
    D-->>B: Resultado
    B-->>F: ComparisonResult
    F-->>U: Exibe ofertas e explicação
```
