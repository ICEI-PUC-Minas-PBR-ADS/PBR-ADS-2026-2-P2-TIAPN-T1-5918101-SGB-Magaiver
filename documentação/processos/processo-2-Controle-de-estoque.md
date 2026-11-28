# PROCESSO 2 – Controle de estoque

## Descrição do processo

O controle de estoque é o processo de suporte que cuida dos insumos do bar (alimentos e bebidas), dos custos usados na precificação e do abastecimento. Ele começa quando o dono confere o estoque e termina quando ele decide que não precisa repor nada ou quando a reposição é feita. Quem executa é o proprietário, que também atua como atendente, caixa e gestor.

---

## Modelagem AS-IS (situação atual)

Hoje não existe sistema para esse controle: tudo é feito de forma manual pelo proprietário, no balcão.

1. O dono **confere o estoque** à mão.
2. O dono decide se o **estoque está baixo**.
3. Se não estiver, o processo termina.
4. Se estiver, o dono **repõe o estoque**, fazendo o pedido ao fornecedor.

![Modelo AS-IS – Controle de estoque](../imagem/processo-2-as-is.png)

### Problemas identificados no AS-IS

- Sem registro das quantidades, o dono só sabe que algo acabou quando confere ou quando falta.
- Não há histórico do que foi comprado, de quem e por quanto, o que dificulta saber o custo real de cada item para definir o preço de venda.
- A decisão de que o estoque está baixo depende da memória e da percepção do dono.
- Como o dono também atende, o caixa e cuida do salão, a conferência do estoque compete com todas as outras tarefas.

---

## Descrição geral da proposta (TO BE)

A proposta é guardar o estoque em um **banco de dados**. Na atividade *Conferir o estoque*, o dono consulta no sistema as quantidades atuais de cada item, em vez de conferir tudo à mão. A partir dessa consulta ele decide se o estoque está baixo e, em caso positivo, registra uma reposição.

**Estado da implementação:** nesta versão, o sistema permite cadastrar itens com nome, categoria, quantidade atual e estoque mínimo. Também permite consultar, editar e excluir esses itens. Não há fornecedor, custo unitário, unidade de medida nem histórico de reposições.

**Limites da solução:** o sistema atual registra e mostra as quantidades e o estoque mínimo, mas não registra custos nem fornecedores. A decisão de quando e de quem comprar continua sendo do dono, e o sistema não faz o pedido ao fornecedor.

**Alinhamento com o negócio:** o dono acumula funções e tem pouco tempo. Com as informações organizadas, ele gasta menos tempo conferindo o estoque e tem os custos à mão para precificar os produtos.

![Modelo TO-BE – Controle de estoque](../imagem/processo-2-to-be.png)

---

## Oportunidades de melhoria

| Problema no AS-IS | Melhoria no TO-BE |
|---|---|
| Quantidades não são registradas | Quantidade de cada produto guardada no banco de dados |
| Decisão de "estoque baixo" depende da percepção | Estoque mínimo por produto, para comparar com a quantidade atual |
| Sem histórico de compras | Planejado: registro de cada reposição, com data, fornecedor e custo |
| Custo de cada item difícil de saber | Ainda não implementado no banco atual |
| Conferência demorada | Consulta ao estoque em uma única tela |

---

## Detalhamento das atividades (TO-BE)

### Atividade 1 – Conferir o estoque

| Campo | Tipo | Restrições | Valor default |
|---|---|---|---|
| Nome do produto | Caixa de texto | Opcional, usado como filtro | |
| Categoria | Seleção única | Opcional, categoria cadastrada no sistema | Todas |
| Somente estoque baixo | Planejado e ainda não implementado | Opcional | Desmarcada |

| Comando | Destino | Tipo |
|---|---|---|
| Consultar | Lista de produtos com quantidade atual, estoque mínimo e situação | default |
| Repor | Planejado e ainda não implementado: atividade 2 | default |

### Atividade 2 – Repor estoque (planejada)

| Campo | Tipo | Restrições | Valor default |
|---|---|---|---|
| Produto | Seleção única | Obrigatório | |
| Fornecedor | Seleção única | Obrigatório | |
| Quantidade comprada | Número | Obrigatório, maior que zero | |
| Custo unitário | Número | Obrigatório, maior que zero | |
| Data da reposição | Data | Obrigatório | Data de hoje |

| Comando | Destino | Tipo |
|---|---|---|
| Salvar | Atualiza a quantidade do produto e volta à lista | default |
| Cancelar | Atividade 1 | cancel |

---

## Dados necessários para o modelo relacional

No estado atual, o banco implementado possui:

- **Categoria**: id, nome
- **Estoque/Produto**: id, nome, categoria, quantidade atual e estoque mínimo

O modelo completo previsto para o processo inclui:

- **Produto**: unidade de medida e custo unitário atual
- **Fornecedor**: id, nome e telefone
- **Reposição**: id do produto, id do fornecedor, data, quantidade e custo unitário