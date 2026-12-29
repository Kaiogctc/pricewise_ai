```mermaid
flowchart LR
    USER["Pessoa: Comprador consciente"]
    PRICEWISE["Sistema: PriceWise AI"]

    COGNITO["Sistema externo: Amazon Cognito"]
    BEDROCK["Sistema externo: Amazon Bedrock"]
    STORES["Sistemas externos: Lojas simuladas"]
    EMAIL["Sistema externo: Serviço de notificações"]

    USER -->|"Pesquisa notebooks e consulta resultados"| PRICEWISE
    PRICEWISE -->|"Autentica usuários"| COGNITO
    PRICEWISE -->|"Interpreta intenção e gera explicações"| BEDROCK
    PRICEWISE -->|"Consulta ofertas e disponibilidade"| STORES
    PRICEWISE -->|"Envia alertas de preço"| EMAIL
```
