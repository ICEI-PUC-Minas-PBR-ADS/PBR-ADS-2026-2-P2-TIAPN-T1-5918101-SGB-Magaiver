# PROCESSO 3 – Fluxo de pedidos

## Descrição do processo

O fluxo de pedidos é o processo primário do Bar do Magaiver: da chegada do cliente ao salão até o pagamento. Ele acontece no salão e no balcão (com a cozinha) e começa quando o cliente chama o atendente. Termina quando o cliente paga ou deixa a conta no fiado. O dono atua como atendente, garçom e caixa, e a esposa prepara os alimentos na cozinha.

Os produtos vendidos são bebidas (cervejas, destilados, refrigerantes), alimentos frescos (tira-gostos como coxa de frango, bolinhos de carne e salgados) e alimentos prontos (chocolates, balas).

---

## Modelagem AS-IS (situação atual)

Hoje o processo é todo manual, sem nenhum sistema.

1. No **salão**, o cliente chama o atendente.
2. No **balcão**, o dono realiza o atendimento e anota o pedido.
3. O dono prepara o pedido do cliente: a cozinha prepara os alimentos e as bebidas são pegas no freezer.
4. O dono entrega o pedido ao cliente.
5. No **salão**, o cliente recebe o pedido e decide a forma de pagamento.
6. Se o cliente **não** optar pelo fiado, ele paga e o processo termina.
7. Se optar pelo **fiado**, o dono guarda as anotações do cliente e o processo termina. O controle da dívida é feito pelo Processo 1 (Controle do fiado).

![Modelo AS-IS – Fluxo de pedidos](../imagem/processo-3-as-is.png)

### Problemas identificados no AS-IS

- O pedido é anotado à mão, o que aumenta o risco de erros, esquecimentos e itens não cobrados na hora de fechar a conta.
- Não há registro do que foi vendido, e por isso não se sabe quais produtos saem mais nem quanto o bar vendeu no dia.
- Como a venda não é registrada, o estoque não pode ser atualizado a partir dos pedidos.
- Os dados do cliente que pede fiado ficam só em anotações, sem ligação com o pedido que originou a dívida.
- O dono faz todas as etapas ao mesmo tempo, então nos horários de maior movimento o atendimento pode demorar.

---

## Descrição geral da proposta (TO BE)

A proposta é registrar o pedido em um **sistema** com banco de dados. No balcão, o dono realiza o atendimento e anota o pedido no sistema. O restante do fluxo continua igual: preparo, entrega, escolha da forma de pagamento e pagamento. Quando o cliente opta pelo fiado, o sistema armazena os dados do cliente no banco de dados, e a dívida passa a ser controlada pelo Processo 1.

**Estado da implementação:** o banco possui as entidades `Cardapio` e `ItemComanda`, mas não possui o modelo completo `Comanda/Pedido`, o relacionamento entre os itens e uma comanda, nem telas de criação e fechamento de pedidos. Por isso, este processo continua sendo uma modelagem planejada e ainda não está integrado às telas de estoque e fiado.

**Limites da solução:** a implementação completa planejada registra pedidos e pagamentos, mas não substitui o atendimento pessoal nem o preparo dos itens. No estado atual, esse fluxo ainda não possui telas e não está integrado ao estoque ou ao fiado.

**Alinhamento com o negócio:** o bar se apoia em um ambiente acolhedor e sem formalidades. A proposta mantém o atendimento próximo e muda só o registro, que deixa de ser feito à mão.

![Modelo TO-BE – Fluxo de pedidos](../imagem/processo-3-to-be.png)

---

## Oportunidades de melhoria

| Problema no AS-IS | Melhoria no TO-BE |
|---|---|
| Pedido anotado à mão | Pedido registrado no sistema, com itens e quantidades |
| Sem registro de vendas | Histórico de pedidos guardado no banco de dados |
| Fiado anotado sem ligação com o pedido | Dados do cliente e do pedido guardados no banco de dados |
| Sem dados sobre os produtos mais vendidos | Planejado: consulta ao histórico para saber quais itens saem mais |
| Valor da conta calculado à mão | Planejado: total do pedido calculado pelo sistema |

---

## Detalhamento das atividades (TO-BE)

### Atividade 1 – Realizar o atendimento e anotar o pedido no sistema (planejada)

| Campo | Tipo | Restrições | Valor default |
|---|---|---|---|
| Mesa ou nome do cliente | Caixa de texto | Obrigatório, até 50 caracteres | |
| Produto | Seleção única | Obrigatório, produto cadastrado | |
| Quantidade | Número | Obrigatório, maior que zero | 1 |
| Observações | Área de texto | Opcional | |

| Comando | Destino | Tipo |
|---|---|---|
| Adicionar item | Mantém o pedido aberto para novos itens | default |
| Salvar pedido | Atividade 2 (preparo e entrega) | default |
| Cancelar | Início | cancel |

### Atividade 2 – Fechar a conta e registrar a forma de pagamento (planejada)

| Campo | Tipo | Restrições | Valor default |
|---|---|---|---|
| Pedido | Seleção única | Obrigatório, pedido em aberto | |
| Valor total | Número | Calculado pelo sistema, não editável | |
| Forma de pagamento | Seleção única | Obrigatório (dinheiro, Pix, cartão, fiado) | Dinheiro |

| Comando | Destino | Tipo |
|---|---|---|
| Confirmar pagamento | Encerra o pedido | default |
| Fiado | Armazena o cliente e o pedido no banco de dados e segue para o Processo 1 | default |
| Cancelar | Atividade 1 | cancel |

---

## Dados necessários para o modelo relacional

No estado atual, o banco implementado possui:

- **Cardapio**: id, nome, preço, disponibilidade e datas
- **ItemComanda**: id, id da comanda, id do cardápio, quantidade, preço unitário e datas

O modelo completo previsto para o processo precisa incluir:

- **Pedido/Comanda**: id, data e hora, mesa ou nome do cliente, forma de pagamento, status e valor total
- **ItemPedido**: id da comanda, id do item do cardápio, quantidade e preço unitário no momento da venda
- **Cliente**: id, nome, CPF ou telefone, ligado ao fiado e ao pedido que originou a dívida

Também será necessário criar relacionamentos no Prisma entre `Pedido/Comanda`, `ItemPedido`, `Cardapio`, `Cliente` e `Fiado`. Esse relacionamento permitirá que o fechamento da conta atualize o pedido, o histórico de vendas e, quando escolhido o fiado, a dívida do cliente.