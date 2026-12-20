# PriceWise AI

O PriceWise AI é um projeto para comparar ofertas de notebooks em lojas simuladas. A proposta é mostrar quanto o comprador pagaria à vista ou parcelado, considerando frete, disponibilidade e prazo de entrega, e explicar a ordem das ofertas.

**Fase 0 · Descoberta e desenho.** O repositório contém diagramas de arquitetura, contratos em elaboração e dados de teste. Ainda não há aplicação ou API executável.

## Exemplo de comparação de custos

Na [oferta do Notebook Aurora 14 na loja A](tools/store_a/fixture/notebook_aurora.json), o frete custa R$ 29,90. Considerando o mesmo frete nas duas formas de pagamento, sem juros sobre o frete, temos os seguintes totais.

| Pagamento | Valor do produto | Total com frete |
| --- | ---: | ---: |
| À vista | R$ 4.499,90 | R$ 4.529,80 |
| 10 parcelas de R$ 479,90 | R$ 4.799,00 | R$ 4.828,90 |

Nesse exemplo, parcelar custa **R$ 299,10 a mais**. Os valores monetários no JSON são inteiros em centavos.

## Como a comparação deve funcionar

1. O comprador descreve o notebook desejado na interface React.
2. A interface envia `POST /v1/comparisons`. A API registra a solicitação no DynamoDB, envia o trabalho ao SQS e responde com `202 Accepted` e um `comparisonId`.
3. O worker consome a mensagem e aciona o agente no Amazon Bedrock AgentCore. O agente recupera preferências, consulta as lojas e ordena as ofertas após normalizar os dados e calcular os custos.
4. O worker salva o resultado. A interface consulta `GET /v1/comparisons/{id}` para exibir as ofertas e a explicação.

O [diagrama de contexto](docs/architecture/context.md) mostra as integrações previstas. A [sequência da comparação](docs/architecture/comparison-sequence.md) detalha as chamadas e os estados `PENDING`, `PROCESSING` e `COMPLETED`.

## Como validar os dados de teste

Com Python 3 instalado, execute o comando abaixo na raiz do repositório. Ele verifica a sintaxe de cada JSON em [tools/](tools/), lista os resultados e retorna um código de saída diferente de zero se algum arquivo falhar.

```sh
python3 - <<'PY'
import json
from pathlib import Path

falhas = 0
for arquivo in sorted(Path("tools").rglob("*.json")):
    try:
        json.loads(arquivo.read_text(encoding="utf-8"))
    except (ValueError, OSError) as erro:
        print(f"ERRO  {arquivo} — {erro}")
        falhas += 1
    else:
        print(f"OK    {arquivo}")
raise SystemExit(1 if falhas else 0)
PY
```

A verificação atual deve apontar erro na [loja C](tools/store_c/fixtures/notebook_aurora.json), cujo arquivo está vazio. A [loja B](tools/store_b/fixtures/notebook_aurora.json) passa na leitura, mas repete a oferta da loja A, inclusive o link e o identificador de evidência. A validação de sintaxe não detecta duplicações entre lojas nem verifica regras de negócio.

## Documentação

Consulte o [índice da Fase 0](docs/README.md) para acompanhar os entregáveis, as pendências e os critérios de conclusão.
