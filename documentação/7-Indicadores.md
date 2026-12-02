## 7. Indicadores de desempenho

| **Indicador** | **Objetivos** | **Descrição** | **Fonte de dados** | **Fórmula de cálculo** |
| --- | --- | --- | --- | --- |
| Taxa de quitação de fiado (Adimplência) | Reduzir a inadimplência e garantir previsibilidade de caixa, atingindo a **meta de no mínimo 90% de quitação** no mês | Mede o percentual de contas de fiado quitadas em relação ao total de fiados registrados no período | Tabela `Fiado` | (número de fiados quitados / número total de fiados registrados) * 100 |
| Taxa de fechamento de comandas | Agilizar o fluxo de atendimento e evitar perdas por comandas esquecidas em aberto, com a **meta de encerrar 98% das comandas** no mesmo dia da abertura | Mede a porcentagem de comandas finalizadas em relação ao total de comandas abertas no período | Tabela `Comanda` | (número de comandas fechadas / número total de comandas abertas) * 100 |
| Ticket médio por comanda | Elevar o faturamento por atendimento, alcançando a **meta de crescimento de 15%** no valor médio das comandas fechadas em relação ao mês anterior | Calcula o valor médio consumido por comanda encerrada no período analisado | Tabelas `Comanda`, `ItemComanda` e `Cardapio` | soma do valor total das comandas fechadas / número total de comandas fechadas |
| Taxa de ruptura de estoque | Evitar a indisponibilidade de produtos do cardápio, mantendo a **meta de no máximo 5% de itens** em nível zerado ou crítico | Mede o percentual de itens no estoque com saldo zerado ou abaixo do mínimo em relação ao total de itens cadastrados | Tabela `Estoque` | (número de itens com estoque zerado ou crítico / número total de itens no estoque) * 100 |
| Participação de vendas por categoria | Direcionar reposição de estoque e promoções, com a **meta de aumentar em 10% a participação** das categorias de maior margem no volume total vendido | Mede o percentual de itens vendidos de cada categoria em relação ao total de itens consumidos nas comandas | Tabelas `ItemComanda`, `Cardapio` e `Categoria` | (quantidade de itens vendidos da categoria / quantidade total de itens vendidos) * 100 |

### 7.1. Gráficos dos Indicadores de desempenho

```mermaid
xychart-beta
    title "Taxa de Quitação de Fiado (%) - Meta: 90%"
    x-axis ["Jan", "Fev", "Mar", "Abr", "Mai", "Jun"]
    y-axis "Quitação (%)" 0 --> 100
    bar [78, 82, 85, 88, 91, 93]
    line [90, 90, 90, 90, 90, 90]
```

```mermaid
xychart-beta
    title "Taxa de Ruptura de Estoque (%) - Meta Máxima: 5%"
    x-axis ["Jan", "Fev", "Mar", "Abr", "Mai", "Jun"]
    y-axis "Ruptura (%)" 0 --> 15
    bar [12, 9, 7, 5, 4, 3]
    line [5, 5, 5, 5, 5, 5]
```

```mermaid
pie showData
    title Participação de Vendas por Categoria (%)
    "Bebidas" : 45
    "Porções" : 30
    "Lanches" : 18
    "Sobremesas" : 7
```
