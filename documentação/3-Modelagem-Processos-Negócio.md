## 3. Modelagem dos Processos de Negócio

### 3.1. Modelagem da situação atual (Modelagem AS IS)

Atualmente, a operação do estabelecimento ocorre de forma majoritariamente manual, sem o apoio de um sistema informatizado ou de uma base de dados centralizada. Esse modelo de trabalho gera retrabalho, falhas de comunicação entre as áreas e dificuldade de controle financeiro e de insumos.

Os dois processos críticos mapeados na situação atual funcionam da seguinte maneira:

* **Processo 1 – Controle e Reposição de Estoque (AS-IS):** O acompanhamento dos insumos é feito por conferência visual e manual no balcão. O colaborador verifica se o estoque está baixo e, caso positivo, solicita a reposição ao fornecedor; caso contrário, o processo é encerrado sem registro histórico. Por não haver uma base de dados integrada às vendas, a equipe frequentemente percebe a falta de produtos apenas quando o item já acabou, causando rupturas de estoque e compras emergenciais.
* **Processo 2 – Atendimento, Gestão de Pedidos e Pagamento/Fiado (AS-IS):** No salão, o cliente chama o atendente, que vai até o balcão, realiza o atendimento e anota o pedido manualmente (em papel ou comanda física). Em seguida, o balcão prepara e entrega o pedido ao cliente. Ao final, o cliente escolhe a forma de pagamento: se pagar na hora, a operação se encerra; se optar por comprar fiado, o atendente apenas guarda as anotações do cliente manualmente. Esse fluxo está sujeito a extravio de comandas, erros de soma, esquecimento de cobranças e falta de controle sobre quem está inadimplente.

![Processo 1 - Controle de Estoque AS-IS](./imagem/estoque-as-is.jpg)

![Processo 2 - Atendimento e Fiado AS-IS](./imagem/atendimento-fiado-as-is.jpg)

---

### 3.2. Descrição geral da proposta (Modelagem TO BE)

A solução proposta consiste na implementação de uma aplicação web integrada a um banco de dados relacional para digitalizar e centralizar a rotina do estabelecimento — contemplando gestão de comandas, itens de pedido, cardápio, categorias, controle de estoque, contas de fiado e usuários. Com a introdução do sistema, as anotações manuais são substituídas por registros estruturados em banco de dados, eliminando perdas de informação e viabilizando o acompanhamento de indicadores estratégicos.

**Alinhamento com estratégias e objetivos do negócio**

A informatização atende diretamente aos objetivos de aumentar a agilidade no atendimento, elevar o controle financeiro e reduzir perdas operacionais. Ao centralizar os dados de vendas, fiados e estoque, a gestão passa a contar com informações confiáveis para atingir metas como manter a taxa de quitação de fiado acima de 90%, encerrar 98% das comandas no mesmo dia e limitar a ruptura de estoque a no máximo 5%.

**Limites da solução**

* O sistema foca na gestão interna do estabelecimento (balcão, salão, estoque e fiado), não incluindo integração direta com sistemas externos de fornecedores para pedidos automáticos de compra.
* A cobrança efetiva de pagamentos e o processamento bancário (maquininha de cartão, emissão de boletos ou Pix automático) ocorrem fora da aplicação, cabendo ao usuário registrar o pagamento ou a quitação do fiado no sistema.
* A acuracidade do estoque ainda depende do registro correto das entradas de reposição realizadas pela equipe do balcão.

**Oportunidades de melhoria nos processos propostos (TO-BE)**

* **Processo 1 – Controle e Reposição de Estoque (TO-BE):** A conferência de estoque passa a consultar diretamente o banco de dados do sistema, permitindo identificar rapidamente itens em nível baixo ou crítico. Ao acionar o fornecedor e realizar a reposição, o saldo é atualizado na base de dados, criando histórico de movimentação, reduzindo o tempo gasto com contagens manuais e prevenindo a falta de produtos no cardápio.
* **Processo 2 – Atendimento, Gestão de Pedidos e Pagamento/Fiado (TO-BE):** Quando o cliente chama o atendente no salão, o balcão registra o atendimento e anota o pedido diretamente no sistema (com gravação imediata no banco de dados), garantindo clareza no preparo e na entrega. No momento do pagamento, caso o cliente opte por comprar fiado, seus dados e o valor devido são armazenados de forma estruturada no banco de dados, eliminando cadernos e papéis avulsos, reduzindo erros de cobrança e facilitando o controle de inadimplência.

![Processo 1 - Controle de Estoque TO-BE](./imagem/estoque-to-be.jpg)

![Processo 2 - Atendimento e Fiado TO-BE](./imagem/atendimento-fiado-to-be.jpg)
