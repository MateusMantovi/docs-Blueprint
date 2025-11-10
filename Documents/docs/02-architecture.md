> **Princípio do Blueprint**: Esta seção detalha a arquitetura técnica do BranchLift como um sistema de produção. As decisões aqui descritas visam escalabilidade, manutenibilidade e segurança, servindo como o esqueleto técnico sobre o qual a plataforma é construída.

# 2. Arquitetura do Sistema

## 2.1. Visão Geral da Arquitetura

A arquitetura do BranchLift é projetada como um sistema distribuído baseado em microsserviços, com uma clara separação entre o frontend (painel de controle), o backend (API Gateway e serviços) e a infraestrutura de orquestração (workers de build).

![Diagrama de Arquitetura](https://i.imgur.com/example.png)  <!-- Placeholder para um diagrama futuro -->

### Componentes Principais

1.  **Frontend (Single Page Application)**: Uma SPA reativa construída com **Vue.js 3**, responsável por toda a interação do usuário. Comunica-se exclusivamente com o API Gateway via REST.
2.  **API Gateway**: O ponto de entrada único para todas as requisições do frontend. É responsável por autenticação, rate limiting e roteamento de requisições para os microsserviços apropriados.
3.  **Serviço de Autenticação**: Gerencia o ciclo de vida dos usuários, incluindo cadastro, login (com JWTs) e integração com OAuth (GitHub).
4.  **Serviço de Projetos**: Responsável pela lógica de negócio relacionada a repositórios, branches e ambientes.
5.  **Serviço de Integração Git**: Isola a comunicação com APIs de provedores Git (ex: GitHub API), gerenciando tokens e webhooks.
6.  **Orquestrador de Builds**: Um componente que recebe eventos (ex: novo push) e despacha tarefas para os workers de build.
7.  **Workers de Build**: Ambientes de execução isolados (contêineres) que clonam o código, executam o build e implantam o ambiente de preview.
8.  **Banco de Dados**: Um banco de dados relacional (PostgreSQL) para persistir o estado da aplicação (usuários, projetos, etc.).
9.  **Cache**: Um cache em memória (Redis) para armazenar sessões, dados frequentemente acessados e para a fila de builds.

## 2.2. Arquitetura Frontend

O frontend é uma **Single Page Application (SPA)** desacoplada, construída com as seguintes tecnologias:

- **Framework**: Vue.js 3 (Composition API)
- **Gerenciamento de Estado**: Pinia, para um estado global reativo e modular.
- **Roteamento**: Vue Router, para navegação do lado do cliente.
- **Cliente HTTP**: Axios, com interceptadores para gerenciamento de tokens JWT e tratamento de erros.
- **Build Tool**: Vite, para desenvolvimento rápido e build otimizado.

## 2.3. Arquitetura Backend (Microsserviços)

O backend é construído em **Node.js com TypeScript**, utilizando o framework **NestJS** para uma arquitetura modular e escalável.

| Microsserviço | Responsabilidades | Tecnologias Chave |
| :--- | :--- | :--- |
| **API Gateway** | Autenticação (JWT), Rate Limiting, Roteamento | NestJS, Passport.js |
| **Serviço de Autenticação** | Gerenciamento de usuários, OAuth 2.0 | NestJS, TypeORM, bcrypt |
| **Serviço de Projetos** | CRUD de repositórios, branches, ambientes | NestJS, TypeORM |
| **Serviço de Integração Git** | Comunicação com GitHub API, Webhooks | NestJS, Octokit.js |
| **Orquestrador de Builds** | Enfileiramento de tarefas de build | NestJS, Bull (Redis Queue) |

## 2.4. Design do Banco de Dados

Utilizamos um banco de dados **PostgreSQL** devido à sua robustez e suporte a tipos de dados complexos. O esquema é gerenciado via **TypeORM** para garantir a consistência entre o código e o banco de dados.

### Diagrama Entidade-Relacionamento (ERD)

![Diagrama ERD](https://i.imgur.com/example_erd.png) <!-- Placeholder para um diagrama futuro -->

### Entidades Principais

- `User`: Armazena informações do usuário, incluindo credenciais e tokens de acesso.
- `Repository`: Repositórios sincronizados pelo usuário.
- `Branch`: Branches de um repositório, com referência ao último commit.
- `Environment`: Ambientes de preview, com status, URL e associação a um branch.
- `Build`: Registros de cada processo de build, com logs e status.

## 2.5. Fluxo de Dados

### Fluxo de Criação de um Ambiente

1.  **Usuário** clica em "Criar Ambiente" para um branch no frontend.
2.  **Frontend** envia uma requisição `POST /environments` para o **API Gateway**.
3.  **API Gateway** valida o token JWT e roteia a requisição para o **Serviço de Projetos**.
4.  O **Serviço de Projetos** cria um novo registro de `Environment` com status `PENDING` e publica um evento `build.requested` na fila do Redis.
5.  O **Orquestrador de Builds** consome o evento e despacha uma tarefa para um **Worker de Build** disponível.
6.  O **Worker de Build** executa o processo:
    a. Clona o repositório e faz checkout do branch específico.
    b. Instala dependências e executa o comando de build.
    c. Publica os artefatos em um serviço de armazenamento (ex: S3).
    d. Provisiona um contêiner para servir os artefatos, expondo uma URL única.
7.  O **Worker** atualiza o status do `Environment` para `READY` ou `ERROR` via API.
8.  O **Frontend** recebe a atualização em tempo real via WebSocket e notifica o usuário.

## 2.6. Infraestrutura e Orquestração

- **Conteinerização**: Toda a aplicação (backend e workers) é conteinerizada com **Docker**.
- **Orquestração**: **Kubernetes** é usado para gerenciar, escalar e garantir a alta disponibilidade dos serviços.
- **Provisionamento de Infraestrutura**: **Terraform** é utilizado para provisionar a infraestrutura na nuvem (AWS, GCP ou Azure) de forma declarativa e reprodutível.
- **Armazenamento de Artefatos**: **Amazon S3** (ou equivalente) para armazenar os artefatos de build de cada ambiente.
