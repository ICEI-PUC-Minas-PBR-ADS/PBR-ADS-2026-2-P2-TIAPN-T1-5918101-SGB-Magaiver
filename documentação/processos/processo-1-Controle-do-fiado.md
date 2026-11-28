# PROCESSO 1 – Controle do fiado

## Descrição do processo

O fiado é a venda a prazo que o Bar do Magaiver oferece a clientes antigos, baseada em confiança e na palavra. O processo começa quando o cliente, ao fechar a conta no *Fluxo de pedidos*, pede para pagar depois, e termina quando a dívida é quitada. Quem executa o processo é o proprietário, que atua como atendente, caixa e gestor.

---

## Modelagem AS-IS (situação atual)

Hoje não existe nenhum sistema. Todo o controle é feito em um **caderno com anotações à mão**.

1. O cliente pede para pagar depois.
2. O dono decide, pela confiança que tem no cliente, se libera o fiado. Se não liberar, o cliente paga na hora.
3. O dono procura a página do cliente no caderno. Se o cliente ainda não tem página, cria uma.
4. O dono anota os itens consumidos, os valores e a data.
5. O dono soma o valor devido à mão.
6. Dias depois, o cliente volta para pagar. O dono localiza a página, confere os itens, recebe o valor (total ou parcial) e anota a baixa no caderno.

![Modelo AS-IS – Controle do fiado](../imagem/CadernoFiado.jpeg)

### Diagrama AS-IS

![Modelo AS-IS – Controle do fiado](../imagem/processo-1-as-is.png)

### Problemas identificados no AS-IS

- O caderno pode ser perdido, molhado ou danificado, e com ele se perde todo o histórico das dívidas.
- A letra ilegível, as rasuras e as somas feitas à mão geram erros nos valores.
- Para achar a página de um cliente é preciso folhear o caderno, o que atrasa o atendimento em horários de movimento.
- Não há como saber rapidamente quanto o bar tem a receber no total nem quem está devendo há mais tempo.
- A cobrança depende da memória do dono, porque não há alerta de datas.
- O dono é a única pessoa que acessa as informações.

---

## Descrição geral da proposta (TO BE)

A proposta é substituir o caderno por um **sistema web** em que o dono cadastra os clientes que têm fiado, registra cada consumo, registra os pagamentos e consulta os saldos. O sistema calcula o saldo devedor automaticamente e guarda todo o histórico.

**Estado da implementação:** nesta versão, o sistema já permite cadastrar, listar, editar e excluir registros de fiado com nome do cliente, CPF, valor devido e data de vencimento. A separação de Cliente/Fiado/Pagamento, os pagamentos parciais, a descrição dos itens consumidos e o vínculo com o pedido ainda não foram implementados.

**Limites da solução:** o sistema cuida apenas do controle do fiado. A decisão de liberar ou não o crédito continua sendo do dono, com base na confiança, porque ela faz parte dos valores do bar. O sistema só apoia essa decisão, mostrando o saldo atual e o histórico do cliente.

**Alinhamento com o negócio:** o fiado reflete o valor de *confiança e proximidade* com a clientela local. A proposta mantém esse costume e dá mais segurança ao dono, que passa a ter os dados organizados.

### Diagrama TO-BE

![Modelo TO-BE – Controle do fiado](../imagem/processo-1-to-be.png)

---

## Oportunidades de melhoria

| Problema no AS-IS | Melhoria no TO-BE |
|---|---|
| Caderno pode ser perdido ou danificado | Dados guardados no banco de dados, com histórico completo |
| Letra ilegível e erro nas somas | Valores digitados e saldo calculado automaticamente |
| Demora para achar a página do cliente | Busca do cliente pelo nome, em segundos |
| Não se sabe o total a receber | Consulta de todos os saldos em aberto em uma única tela |
| Cobrança depende da memória | Lista de clientes com fiado em aberto ordenada por data |

---

## Detalhamento das atividades (TO-BE)

### Atividade 1 – Buscar ou cadastrar cliente

Nesta versão do sistema, a tela não possui cadastro separado de clientes. Ela utiliza um único registro de fiado com os seguintes campos:

| Campo | Tipo | Restrições | Valor default |
|---|---|---|---|
| Nome do cliente | Caixa de texto | Obrigatório | |
| CPF | Caixa de texto | Obrigatório na criação e válido | |
| Valor devido | Número decimal | Obrigatório | |
| Data de vencimento | Data | Obrigatória e posterior à data atual | |

| Comando | Destino | Tipo |
|---|---|---|
| Buscar | Filtra os registros pelo nome | default |
| Cadastrar | Salva o registro de fiado | default |
| Cancelar | Início | cancel |

### Atividade 2 – Registrar fiado (planejada)

A funcionalidade planejada separará o cadastro do cliente dos registros de cada consumo. Os dados abaixo ainda não existem na tela atual nem no banco implementado.

| Campo | Tipo | Restrições | Valor default |
|---|---|---|---|
| Cliente | Seleção única | Obrigatório, cliente já cadastrado | |
| Data | Data | Obrigatório | Data de hoje |
| Descrição dos itens consumidos | Área de texto | Obrigatório | |
| Valor | Número | Obrigatório, maior que zero | |
| Data prevista de pagamento | Data | Opcional, não pode ser anterior à data do fiado | |

| Comando | Destino | Tipo |
|---|---|---|
| Salvar | Exibe o novo saldo do cliente | default |
| Cancelar | Início | cancel |

### Atividade 3 – Registrar pagamento (planejada)

Esta atividade ainda não está implementada. Ela representará uma baixa parcial ou total do saldo devedor.

| Campo | Tipo | Restrições | Valor default |
|---|---|---|---|
| Cliente | Seleção única | Obrigatório | |
| Valor pago | Número | Obrigatório, maior que zero e não maior que o saldo devedor | |
| Data do pagamento | Data | Obrigatório | Data de hoje |
| Forma de pagamento | Seleção única | Obrigatório (dinheiro, Pix, cartão) | Dinheiro |

| Comando | Destino | Tipo |
|---|---|---|
| Salvar | Exibe o saldo atualizado do cliente | default |
| Cancelar | Início | cancel |

### Atividade 4 – Consultar saldos em aberto

Esta atividade ainda não está implementada. Na versão atual, a tela apresenta os registros de fiado e permite buscar pelo nome.

| Campo | Tipo | Restrições | Valor default |
|---|---|---|---|
| Nome do cliente | Caixa de texto | Opcional | |
| Situação | Funcionalidade planejada | Em aberto, quitado ou todos | Em aberto |

| Comando | Destino | Tipo |
|---|---|---|
| Filtrar | Lista de clientes com saldo e data do fiado mais antigo | default |
| Ver histórico | Funcionalidade planejada: histórico de fiados e pagamentos do cliente | default |

---

## Dados necessários para o modelo relacional

No estado atual, o banco implementado possui uma entidade única `Fiado` com: id, nome, CPF, valor, data de vencimento e datas de criação e alteração.

Para representar integralmente o processo planejado e permitir pagamentos parciais e histórico, o modelo relacional precisa incluir:

- **Cliente**: id, nome, telefone, observações
- **Fiado**: id, id do cliente, data, descrição dos itens, valor, data prevista de pagamento
- **Pagamento**: id, id do cliente, data, valor, forma de pagamento

O saldo devedor de um cliente é a soma dos valores de *Fiado* menos a soma dos valores de *Pagamento*.