# Especificações do Projeto

Esta etapa apresenta as especificações do projeto **SGB Magiver**, definidas a partir das necessidades identificadas no contexto do Buteco do Magaiver. São apresentadas as personas, as histórias de usuários, os requisitos funcionais e não funcionais e as restrições consideradas durante o desenvolvimento da solução.

Para a definição das especificações foram utilizadas técnicas de levantamento e organização de requisitos, como **personas**, **histórias de usuários** e **classificação de requisitos funcionais e não funcionais**. A priorização dos requisitos foi realizada considerando principalmente a importância de cada funcionalidade para o funcionamento básico do sistema.

## Personas

### Persona 1 — José, responsável pelo estabelecimento

**Nome:** José  
**Idade:** 60 anos  
**Ocupação:** Proprietário do Buteco do Magaiver  
**Perfil:** Responsável pela administração e pelo acompanhamento das atividades do estabelecimento.

José possui experiência prática na administração do negócio, mas não possui necessariamente conhecimentos técnicos avançados em informática. Por isso, necessita de uma solução simples, objetiva e de fácil utilização.

Entre suas principais necessidades estão consultar os produtos disponíveis, acompanhar o estoque, registrar informações relacionadas às vendas e consultar os valores que ainda precisam ser recebidos de clientes.

**Objetivos:**
- Ter maior controle sobre os produtos disponíveis.
- Consultar informações do estoque de maneira rápida.
- Registrar e acompanhar vendas realizadas para pagamento posterior.
- Reduzir a dependência de controles manuais.
- Encontrar as informações necessárias sem utilizar processos complexos.

**Dificuldades:**
- Necessidade de controlar diversas informações durante a rotina do estabelecimento.
- Pouco tempo disponível para atividades administrativas.
- Necessidade de utilizar uma ferramenta simples e intuitiva.
- Possível dificuldade com sistemas muito complexos ou com excesso de funcionalidades.

### Persona 2 — Maria, auxiliar do estabelecimento

**Nome:** Maria  
**Idade:** 58 anos  
**Ocupação:** Auxiliar no Buteco do Magaiver  
**Perfil:** Atua juntamente com o proprietário nas atividades diárias do estabelecimento.

Maria participa da rotina operacional do estabelecimento e pode precisar consultar ou registrar informações relacionadas aos produtos, estoque e vendas. Assim como o proprietário, necessita de uma interface que seja simples e facilite a execução das tarefas.

**Objetivos:**
- Consultar os produtos cadastrados.
- Verificar informações relacionadas ao estoque.
- Registrar informações durante o atendimento.
- Consultar registros de vendas e valores pendentes.
- Utilizar o sistema sem necessidade de conhecimentos técnicos avançados.

**Dificuldades:**
- Necessidade de realizar tarefas administrativas sem interromper a rotina do estabelecimento.
- Possível dificuldade na utilização de sistemas complexos.
- Necessidade de acesso rápido às informações.

## Histórias de Usuários

Com base na análise das personas e nas necessidades identificadas para o estabelecimento, foram definidas as seguintes histórias de usuários:

### Controle de acesso

| EU COMO... | QUERO/PRECISO... | PARA... |
|---|---|---|
| Usuário do sistema | Realizar login | Acessar as funcionalidades do sistema de forma segura |
| Administrador | Cadastrar usuários | Permitir que outras pessoas autorizadas utilizem o sistema |
| Administrador | Alterar dados de usuários | Manter as informações dos usuários atualizadas |
| Administrador | Excluir usuários | Remover acessos que não sejam mais necessários |

### Controle de estoque

| EU COMO... | QUERO/PRECISO... | PARA... |
|---|---|---|
| Usuário do sistema | Cadastrar produtos | Registrar os produtos comercializados pelo estabelecimento |
| Usuário do sistema | Alterar produtos | Manter os dados dos produtos atualizados |
| Usuário do sistema | Excluir produtos | Remover produtos que não são mais utilizados |
| Usuário do sistema | Consultar produtos | Encontrar rapidamente as informações dos produtos |
| Usuário do sistema | Controlar a quantidade dos produtos | Acompanhar os itens disponíveis no estoque |
| Usuário do sistema | Organizar produtos por categoria | Facilitar a localização e organização dos produtos |

### Controle de fiado

| EU COMO... | QUERO/PRECISO... | PARA... |
|---|---|---|
| Usuário do sistema | Registrar uma venda fiada | Controlar compras realizadas para pagamento posterior |
| Usuário do sistema | Consultar valores pendentes | Saber quanto ainda precisa ser recebido |
| Usuário do sistema | Atualizar informações de um registro | Manter os dados das vendas atualizados |
| Usuário do sistema | Excluir um registro | Remover informações cadastradas incorretamente ou que não sejam mais necessárias |
| Usuário do sistema | Registrar a data de vencimento | Acompanhar quando um pagamento deverá ser realizado |

## Requisitos

As tabelas a seguir apresentam os requisitos funcionais e não funcionais identificados para o projeto. A prioridade foi definida considerando o impacto de cada requisito para o funcionamento da solução.

A classificação utilizada foi:

- **ALTA:** requisito essencial para o funcionamento principal do sistema.
- **MÉDIA:** requisito importante, mas que não impede o funcionamento básico da solução.
- **BAIXA:** requisito desejável ou relacionado a melhorias complementares.

### Requisitos Funcionais

| ID | Descrição do Requisito | Prioridade |
|---|---|---|
| RF-001 | Permitir que o usuário realize login no sistema | ALTA |
| RF-002 | Permitir o cadastro de usuários | ALTA |
| RF-003 | Permitir a alteração dos dados de usuários | MÉDIA |
| RF-004 | Permitir a exclusão de usuários | MÉDIA |
| RF-005 | Permitir o cadastro de produtos | ALTA |
| RF-006 | Permitir a alteração de produtos | ALTA |
| RF-007 | Permitir a exclusão de produtos | ALTA |
| RF-008 | Permitir a consulta de produtos | ALTA |
| RF-009 | Permitir o controle da quantidade de produtos em estoque | ALTA |
| RF-010 | Permitir o cadastro de categorias de produtos | MÉDIA |
| RF-011 | Permitir a organização dos produtos por categoria | MÉDIA |
| RF-012 | Permitir o cadastro de registros de vendas fiadas | ALTA |
| RF-013 | Permitir a consulta de registros de vendas fiadas | ALTA |
| RF-014 | Permitir a alteração de registros de vendas fiadas | MÉDIA |
| RF-015 | Permitir a exclusão de registros de vendas fiadas | MÉDIA |
| RF-016 | Permitir o registro da data de vencimento de uma venda fiada | MÉDIA |
| RF-017 | Permitir o gerenciamento dos dados armazenados no banco de dados | ALTA |

### Requisitos Não Funcionais

| ID | Descrição do Requisito | Prioridade |
|---|---|---|
| RNF-001 | O sistema deve possuir uma interface simples e intuitiva | ALTA |
| RNF-002 | O sistema deve possuir autenticação para restringir o acesso às funcionalidades protegidas | ALTA |
| RNF-003 | As senhas dos usuários devem ser armazenadas de forma segura, utilizando hash | ALTA |
| RNF-004 | O sistema deve utilizar comunicação entre frontend e backend por meio de uma API | ALTA |
| RNF-005 | O sistema deve utilizar um banco de dados relacional | ALTA |
| RNF-006 | O sistema deve ser executável em ambiente local utilizando Docker | MÉDIA |
| RNF-007 | O sistema deve possuir organização modular entre frontend, backend e banco de dados | MÉDIA |
| RNF-008 | O sistema deve permitir manutenção e evolução de suas funcionalidades | MÉDIA |
| RNF-009 | A interface deve apresentar informações de maneira clara para usuários com diferentes níveis de familiaridade com tecnologia | ALTA |
| RNF-010 | O sistema deve possuir comunicação adequada entre os componentes da aplicação para evitar inconsistências nos dados | ALTA |

## Restrições

O projeto possui algumas restrições relacionadas ao contexto acadêmico, ao ambiente de desenvolvimento e aos recursos disponíveis para sua implementação.

| ID | Restrição |
|---|---|
| 01 | O projeto deve ser desenvolvido e entregue dentro do período estabelecido pela disciplina. |
| 02 | A solução deve ser desenvolvida utilizando as tecnologias e conhecimentos disponíveis ao grupo durante o período do projeto. |
| 03 | O projeto deve considerar a realidade de um pequeno estabelecimento com apenas dois funcionários. |
| 04 | A solução deve ser simples o suficiente para ser utilizada pelos responsáveis pelo estabelecimento. |
| 05 | O sistema deve ser executável em ambiente local, considerando a utilização do Docker para o banco de dados. |
| 06 | O projeto deve respeitar o escopo definido pelo grupo e o tempo disponível para desenvolvimento durante o semestre. |
| 07 | O desenvolvimento deve utilizar uma arquitetura composta por frontend, backend e banco de dados, respeitando as tecnologias definidas para o projeto. |
| 08 | O projeto deve utilizar o Prisma ORM para a comunicação e gerenciamento da estrutura do banco de dados, não tendo como foco a criação manual de scripts SQL. |