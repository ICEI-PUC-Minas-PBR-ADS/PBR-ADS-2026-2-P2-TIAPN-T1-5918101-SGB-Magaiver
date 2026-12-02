## 4. Projeto da Solução

### 4.1. Arquitetura da solução

A solução adotada segue o modelo **Cliente-Servidor** em camadas, separando a interface de usuário (*Frontend*), as regras de negócio e persistência (*Backend / API REST*) e o banco de dados relacional, orquestrados em ambiente conteinerizado via **Docker Compose**.

```mermaid
flowchart LR
    subgraph Cliente["Camada de Apresentação (Frontend)"]
        UI["Aplicação Web SPA\n(React + Vite + Tailwind CSS)"]
        AuthCtx["AuthContext &\nRotaProtegida"]
        UI --- AuthCtx
    end

    subgraph Servidor["Camada de Aplicação (API REST - Node.js)"]
        Middleware["Middleware de Autenticação\n(auth.js)"]
        Controllers["Controllers\n(Rotas HTTP)"]
        Services["Services\n(Orquestração)"]
        Domain["Domain\n(Regras de Negócio)"]
        ORM["Prisma ORM\n(prisma.js)"]

        Middleware --> Controllers
        Controllers --> Services
        Services --> Domain
        Services --> ORM
    end

    subgraph Dados["Camada de Dados (Docker)"]
        DB[("Banco de Dados\nRelacional")]
    end

    UI <-->|"Requisições HTTP / JSON"| Middleware
    ORM <-->|"Consultas SQL"| DB
```

#### Descrição dos módulos

* **Frontend (Camada de Apresentação):** Desenvolvido em **React** com **Vite** e estilizado com **Tailwind CSS**. Possui gerenciamento de sessão via `AuthContext`, proteção de rotas (`RotaProtegida`) e um layout padrão (`MainLayout`) que organiza a navegação entre os módulos operacionais.
* **Backend / API (Camada de Aplicação):** Construído em **Node.js**, estruturado em arquitetura em camadas para facilitar manutenção e testabilidade:
  * **Infraestrutura (`infra/`):** Concentra a conexão com o banco de dados (`prisma.js`) e o controle de acesso às rotas (`middleware/auth.js`).
  * **Controllers (`controllers/`):** Recebem as requisições HTTP, extraem parâmetros e retornam as respostas padronizadas.
  * **Services (`services/`):** Coordenam os fluxos de cada caso de uso, integrando as validações de domínio com o acesso aos dados via Prisma.
  * **Domain (`domain/`):** Isola as regras de negócio puras de cada entidade (como validações de comanda, estoque, cardápio e fiado), acompanhadas de testes unitários.
* **Banco de Dados (Camada de Persistência):** Banco de dados relacional gerenciado pelo **Prisma ORM** (com *migrations* e *seed* inicial), garantindo integridade referencial entre vendas, estoque, cardápio, fiados e usuários.

---

### 4.2. Protótipos de telas

A interface do sistema foi projetada com foco em agilidade no atendimento (balcão e salão) e clareza na visualização de dados, utilizando componentes reutilizáveis em formato de *cards* e navegação centralizada pelo `MainLayout`.

O fluxo de interação do usuário atende diretamente aos requisitos funcionais e às atividades mapeadas nos processos de negócio:

* **Tela de Login (`Login`):** Realiza a autenticação do usuário e libera o acesso às rotas protegidas de acordo com as credenciais cadastradas.
* **Tela Inicial (`Home`):** Ponto central de navegação com acesso rápido aos módulos operacionais do estabelecimento.
* **Gestão de Comandas (`Comanda` e `ItensComanda`):** Permite abrir, consultar e encerrar comandas, bem como adicionar, editar e remover itens pedidos pelos clientes no salão/balcão.
* **Gestão de Fiados (`Fiado`):** Registra dívidas de clientes que optam pelo pagamento posterior, exibindo valores, status de pagamento e permitindo a quitação.
* **Controle de Estoque (`Estoque`):** Exibe os insumos cadastrados e suas quantidades atuais, facilitando a conferência de itens em nível baixo e o registro de reposições junto a fornecedores.
* **Cardápio e Categorias (`Cardapio` e `Categoria`):** Permite cadastrar, organizar por categoria e atualizar os produtos e preços disponibilizados aos clientes.
* **Gestão de Usuários (`Usuarios`):** Controla o cadastro e os perfis de acesso dos colaboradores que operam o sistema.

---

### Diagrama de Classes

O diagrama abaixo representa as classes de domínio do sistema, seus principais atributos, operações e relacionamentos:

```mermaid
classDiagram
    class Usuario {
        +int id
        +string nome
        +string email
        +string senha
        +string perfil
        +autenticar()
    }

    class Categoria {
        +int id
        +string nome
        +string descricao
    }

    class Cardapio {
        +int id
        +string nome
        +string descricao
        +decimal preco
        +boolean disponivel
        +int categoriaId
    }

    class Estoque {
        +int id
        +string nomeInsumo
        +int quantidade
        +int quantidadeMinima
        +string unidadeMedida
        +datetime atualizadoEm
        +verificarEstoqueBaixo()
        +reporEstoque(qtd)
    }

    class Comanda {
        +int id
        +int numeroMesa
        +string status
        +decimal valorTotal
        +datetime dataAbertura
        +datetime dataFechamento
        +int usuarioId
        +calcularTotal()
        +fecharComanda()
    }

    class ItemComanda {
        +int id
        +int comandaId
        +int cardapioId
        +int quantidade
        +decimal precoUnitario
        +calcularSubtotal()
    }

    class Fiado {
        +int id
        +int comandaId
        +string nomeCliente
        +string telefoneCliente
        +decimal valor
        +string status
        +datetime dataRegistro
        +datetime dataQuitacao
        +quitarFiado()
    }

    Categoria "1" --> "0..*" Cardapio : classifica
    Usuario "1" --> "0..*" Comanda : registra
    Comanda "1" *-- "1..*" ItemComanda : contém
    Cardapio "1" --> "0..*" ItemComanda : compõe
    Comanda "1" --> "0..1" Fiado : pode gerar
    Cardapio "0..*" --> "0..*" Estoque : consome
```
---

### 4.3. Modelo de dados

Para suportar de forma integrada os processos de **Controle e Reposição de Estoque**, **Atendimento, Gestão de Pedidos e Fiado**, além do controle de cardápio e acessos, foi modelada uma base de dados relacional única contemplando todas as entidades do sistema.

#### 4.3.1 Modelo ER

```mermaid
erDiagram
    USUARIO ||--o{ COMANDA : registra
    CATEGORIA ||--o{ CARDAPIO : possui
    COMANDA ||--|{ ITEM_COMANDA : contem
    CARDAPIO ||--o{ ITEM_COMANDA : referencia
    COMANDA ||--o| FIADO : gera
    ESTOQUE ||--o{ CARDAPIO : abastece

    USUARIO {
        int id PK
        varchar nome
        varchar email UK
        varchar senha
        varchar perfil
    }

    CATEGORIA {
        int id PK
        varchar nome
        varchar descricao
    }

    CARDAPIO {
        int id PK
        varchar nome
        varchar descricao
        decimal preco
        boolean disponivel
        int categoria_id FK
        int estoque_id FK
    }

    ESTOQUE {
        int id PK
        varchar nome
        int quantidade
        int quantidade_minima
        varchar unidade_medida
        datetime atualizado_em
    }

    COMANDA {
        int id PK
        int numero_mesa
        varchar status
        decimal valor_total
        datetime data_abertura
        datetime data_fechamento
        int usuario_id FK
    }

    ITEM_COMANDA {
        int id PK
        int comanda_id FK
        int cardapio_id FK
        int quantidade
        decimal preco_unitario
    }

    FIADO {
        int id PK
        int comanda_id FK
        varchar nome_cliente
        varchar telefone_cliente
        decimal valor
        varchar status
        datetime data_registro
        datetime data_quitacao
    }
```

#### 4.3.2 Esquema Relacional

A representação relacional das tabelas, chaves primárias (**PK**) e chaves estrangeiras (**FK**) é definida abaixo:

* **Usuario** (<u>id</u>, nome, email, senha, perfil)
* **Categoria** (<u>id</u>, nome, descricao)
* **Estoque** (<u>id</u>, nome, quantidade, quantidade_minima, unidade_medida, atualizado_em)
* **Cardapio** (<u>id</u>, nome, descricao, preco, disponivel, *categoria_id* → Categoria.id, *estoque_id* → Estoque.id)
* **Comanda** (<u>id</u>, numero_mesa, status, valor_total, data_abertura, data_fechamento, *usuario_id* → Usuario.id)
* **ItemComanda** (<u>id</u>, *comanda_id* → Comanda.id, *cardapio_id* → Cardapio.id, quantidade, preco_unitario)
* **Fiado** (<u>id</u>, *comanda_id* → Comanda.id, nome_cliente, telefone_cliente, valor, status, data_registro, data_quitacao)
---

#### 4.3.3 Modelo Físico

O script SQL abaixo define a criação das tabelas, restrições de integridade e relacionamentos do banco de dados (salvo em `src/bd/script.sql`):

```sql
-- Criação da tabela Usuario
CREATE TABLE Usuario (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(120) NOT NULL UNIQUE,
    senha VARCHAR(255) NOT NULL,
    perfil VARCHAR(30) NOT NULL DEFAULT 'ATENDENTE'
);

-- Criação da tabela Categoria
CREATE TABLE Categoria (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(80) NOT NULL UNIQUE,
    descricao VARCHAR(200)
);

-- Criação da tabela Estoque
CREATE TABLE Estoque (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    quantidade INTEGER NOT NULL DEFAULT 0,
    quantidade_minima INTEGER NOT NULL DEFAULT 5,
    unidade_medida VARCHAR(20) NOT NULL,
    atualizado_em TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Criação da tabela Cardapio
CREATE TABLE Cardapio (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    descricao VARCHAR(255),
    preco DECIMAL(10, 2) NOT NULL,
    disponivel BOOLEAN NOT NULL DEFAULT TRUE,
    categoria_id INTEGER NOT NULL,
    estoque_id INTEGER,
    FOREIGN KEY (categoria_id) REFERENCES Categoria(id),
    FOREIGN KEY (estoque_id) REFERENCES Estoque(id)
);

-- Criação da tabela Comanda
CREATE TABLE Comanda (
    id SERIAL PRIMARY KEY,
    numero_mesa INTEGER,
    status VARCHAR(20) NOT NULL DEFAULT 'ABERTA',
    valor_total DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
    data_abertura TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    data_fechamento TIMESTAMP,
    usuario_id INTEGER NOT NULL,
    FOREIGN KEY (usuario_id) REFERENCES Usuario(id)
);

-- Criação da tabela ItemComanda
CREATE TABLE ItemComanda (
    id SERIAL PRIMARY KEY,
    comanda_id INTEGER NOT NULL,
    cardapio_id INTEGER NOT NULL,
    quantidade INTEGER NOT NULL DEFAULT 1,
    preco_unitario DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (comanda_id) REFERENCES Comanda(id) ON DELETE CASCADE,
    FOREIGN KEY (cardapio_id) REFERENCES Cardapio(id)
);

-- Criação da tabela Fiado
CREATE TABLE Fiado (
    id SERIAL PRIMARY KEY,
    comanda_id INTEGER UNIQUE,
    nome_cliente VARCHAR(120) NOT NULL,
    telefone_cliente VARCHAR(20),
    valor DECIMAL(10, 2) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'PENDENTE',
    data_registro TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    data_quitacao TIMESTAMP,
    FOREIGN KEY (comanda_id) REFERENCES Comanda(id)
);
```
---

### 4.4. Tecnologias

Para implementar a solução foram escolhidas tecnologias modernas baseadas em JavaScript no *frontend* e no *backend*, priorizando produtividade, padronização e facilidade de manutenção.

| **Dimensão** | **Tecnologia** |
| --- | --- |
| Front end | React, Vite, Tailwind CSS, PostCSS, HTML5, CSS3, JavaScript |
| Back end | Node.js, JavaScript (Arquitetura em Camadas: Controllers, Services, Domain) |
| ORM / Acesso a Dados | Prisma ORM |
| SGBD | Banco de Dados Relacional (PostgreSQL / MySQL via Docker) |
| Infraestrutura / Conteinerização | Docker e Docker Compose |
| Qualidade e Testes | ESLint e Testes Unitários de Domínio |
| Versionamento e IDE | Git, GitHub e Visual Studio Code |

#### Fluxo de interação entre as tecnologias

O diagrama abaixo ilustra como uma requisição do usuário percorre as tecnologias da solução até retornar a resposta na tela:

```mermaid
sequenceDiagram
    actor Usuario as Atendente / Gestor
    participant Front as Frontend (React + Vite + Tailwind)
    participant Auth as Middleware Auth (Node.js)
    participant API as Controller / Service / Domain
    participant Prisma as Prisma ORM
    participant DB as Banco de Dados (Docker)

    Usuario->>Front: Interage com a tela (ex.: abre comanda ou repõe estoque)
    Front->>Auth: Envia requisição HTTP (JSON + Token)
    Auth->>API: Valida autenticação e encaminha requisição
    API->>API: Aplica regras de negócio (Domain)
    API->>Prisma: Solicita leitura/gravação de dados
    Prisma->>DB: Executa comando SQL
    DB-->>Prisma: Retorna registros atualizados
    Prisma-->>API: Retorna objetos mapeados
    API-->>Front: Responde com status HTTP e JSON
    Front-->>Usuario: Atualiza a interface na tela
```
