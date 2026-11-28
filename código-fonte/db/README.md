## Arquivo .sql

Este projeto não possui um arquivo contendo scripts SQL, pois foi utilizado um **ORM (Object-Relational Mapping)** para realizar a comunicação entre a aplicação e o banco de dados.

A aplicação utiliza o **Prisma ORM**, responsável pelo mapeamento das entidades da aplicação para as tabelas do banco de dados. Dessa forma, as operações relacionadas à criação e alteração da estrutura do banco são realizadas por meio do ORM e de suas ferramentas de migração, não sendo necessário manter scripts SQL escritos manualmente.

Nesta pasta está disponível o **Docker responsável pelo banco de dados**, contendo a configuração necessária para sua execução em ambiente local.

Portanto, não foi disponibilizado um arquivo `.sql`, pois o banco de dados é gerenciado pelo Prisma ORM e sua execução é realizada por meio do Docker disponibilizado nesta pasta.