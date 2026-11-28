# 3. Modelagem dos Processos de Negócio

## 3.1. Modelagem da situação atual (Modelagem AS IS)

No Bar do Magaiver nenhum processo conta com sistema de informação. Tudo é feito de forma manual pelo proprietário, que atua como atendente, garçom, caixa e gestor geral, enquanto a esposa cuida da cozinha. Para este projeto foram escolhidos três processos: o controle do fiado, o controle de estoque e o fluxo de pedidos.

### Controle do fiado

O fiado é a venda a prazo oferecida a clientes antigos, baseada na confiança e na palavra. Hoje ele é controlado em um **caderno escrito à mão**. Quando o cliente pede para pagar depois, o dono decide se libera, procura (ou cria) a página do cliente no caderno, anota os itens, os valores e a data, e soma o total à mão. Quando o cliente volta para pagar, o dono localiza a página, confere os itens, recebe o valor e anota a baixa.

Esse modelo tem riscos claros: o caderno pode ser perdido ou danificado, as somas à mão geram erros, localizar o cliente é demorado e não há como saber rapidamente quanto o bar tem a receber nem quem deve há mais tempo.

![Modelo AS-IS – Controle do fiado](imagem/processo-1-as-is.png)

### Controle de estoque

O dono confere o estoque de alimentos e bebidas à mão e decide, pela própria percepção, se o estoque está baixo. Se estiver, ele repõe o estoque junto ao fornecedor. Não há registro de quantidades nem de custos, o que dificulta saber o custo real de cada item para definir o preço de venda.

![Modelo AS-IS – Controle de estoque](imagem/processo-2-as-is.png)

### Fluxo de pedidos

É o processo principal do bar. O cliente chama o atendente no salão, o dono anota o pedido, a cozinha prepara os alimentos, as bebidas são pegas no freezer e o pedido é entregue. Ao final, o cliente decide a forma de pagamento: se paga, o processo termina; se pede o fiado, o dono guarda as anotações do cliente.

Como o pedido é anotado à mão, há risco de erros e esquecimentos na hora de fechar a conta, e as vendas não ficam registradas.

![Modelo AS-IS – Fluxo de pedidos](imagem/processo-3-as-is.png)

## 3.2. Descrição geral da proposta (Modelagem TO BE)

Os principais gargalos encontrados no AS-IS são a falta de registro das informações (pedidos, estoque e dívidas), os cálculos feitos à mão e o fato de todo o conhecimento do negócio depender do proprietário e de anotações em papel.

A proposta é um **sistema web com banco de dados** para apoiar o controle das informações do bar. Nesta versão, o sistema já oferece cadastro e consulta de produtos em estoque, categorias e registros de fiado, além de autenticação e gerenciamento de usuários.

As funcionalidades completas dos três processos ainda não estão todas implementadas. O registro de pedidos, o relacionamento entre pedido e fiado, os pagamentos parciais e o histórico de reposições permanecem previstos na modelagem.

**Limites da solução:** o sistema registra e organiza as informações e faz os cálculos. Ele não substitui o atendimento pessoal, o preparo dos alimentos nem as decisões do dono, como liberar o fiado ou escolher quando e de quem comprar. O sistema também não faz o pedido ao fornecedor.

**Alinhamento com o negócio:** o bar tem como missão oferecer um ambiente acolhedor e amigável, e entre seus valores estão a hospitalidade, a simplicidade e a confiança. A proposta mantém o atendimento próximo e sem formalidades, e o fiado continua existindo. O que muda é que o dono passa a ter os dados organizados, o que economiza o tempo de quem acumula várias funções.

### Oportunidades de melhoria por processo

- **Controle do fiado:** no estado atual da implementação, o valor, o CPF, o nome e a data de vencimento são guardados no banco. Ainda não existem cliente separado, descrição dos itens, pagamento parcial, histórico de pagamentos ou cálculo automático do saldo após baixa.
- **Controle de estoque:** quantidade atual e estoque mínimo já são registrados e podem ser cadastrados, consultados, alterados e removidos pela interface. Custos unitários, fornecedores e histórico de reposições ainda não estão implementados.
- **Fluxo de pedidos:** o modelo já possui entidades de cardápio e itens de comanda no banco, mas o relacionamento completo com pedidos, pagamentos e fiado ainda não está disponível em uma tela ou fluxo integrado.

### Situação atual da implementação

| Processo | Implementado | Ainda não implementado |
|---|---|---|
| Controle do fiado | CRUD de registros com nome, CPF, valor e data de vencimento | Cliente separado, itens consumidos, baixa parcial, histórico e vínculo com pedido |
| Controle de estoque | CRUD de itens, quantidade atual, estoque mínimo e categorias | Cadastro de fornecedores, custos unitários e histórico de reposições |
| Fluxo de pedidos | Cadastro parcial de cardápio e itens de comanda no banco | Tela de pedido, comanda completa, fechamento da conta e integração com pagamento/fiado |

### Modelos TO-BE

**Controle do fiado**

![Modelo TO-BE – Controle do fiado](imagem/processo-1-to-be.png)

**Controle de estoque**

![Modelo TO-BE – Controle de estoque](imagem/processo-2-to-be.png)

**Fluxo de pedidos**

![Modelo TO-BE – Fluxo de pedidos](imagem/processo-3-to-be.png)

## 3.3. Modelagem dos processos

[PROCESSO 1 - Controle do fiado](./processos/processo-1-Controle-do-fiado.md "Detalhamento do Processo 1.")

[PROCESSO 2 - Controle de estoque](./processos/processo-2-Controle-de-estoque.md "Detalhamento do Processo 2.")

[PROCESSO 3 - Fluxo de pedidos](./processos/processo-3-Fluxo-de-pedidos.md "Detalhamento do Processo 3.")

