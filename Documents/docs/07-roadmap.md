> **Princípio do Blueprint**: Esta seção descreve a trajetória futura do BranchLift, transformando a visão do produto em um plano de ação incremental. O roadmap não é estático; ele deve ser revisado e adaptado com base no feedback dos usuários e nas mudanças do mercado.

# 7. Roadmap de Desenvolvimento

O desenvolvimento do BranchLift seguirá uma abordagem iterativa e incremental, focada em entregar valor contínuo aos usuários. O roadmap está dividido em fases, cada uma construindo sobre a anterior.

## Fase 1: Protótipo Funcional (Estado Atual)

O objetivo desta fase foi validar a ideia central com uma implementação mínima e sem backend. O estado atual da aplicação reflete a conclusão desta fase.

- **Frontend**: Vue.js 3 com carregamento via CDN.
- **Backend**: Simulado com `localStorage`.
- **Funcionalidades**: Cadastro/login local, busca de repositórios e branches via API pública do GitHub, e uma UI para simular o gerenciamento de ambientes.
- **Status**: ✅ **Concluído**

## Fase 2: Produto Mínimo Viável (MVP)

O objetivo do MVP é lançar uma versão funcional e segura do produto, substituindo todas as simulações por uma arquitetura de backend real.

| Prioridade | Funcionalidade | Descrição | Status |
| :--- | :--- | :--- | :--- |
| **1** | **Backend Real com Node.js/NestJS** | Substituir o `localStorage` por uma API RESTful com banco de dados PostgreSQL. | 🚧 A Fazer |
| **2** | **Autenticação Segura com JWT** | Implementar hashing de senhas (bcrypt) e gerenciamento de sessão com JSON Web Tokens. | 🚧 A Fazer |
| **3** | **Integração com GitHub OAuth** | Permitir que os usuários se conectem com suas contas do GitHub de forma segura. | 🚧 A Fazer |
| **4** | **Worker de Build Básico** | Criar um worker que possa clonar um repositório, executar um comando de build simples (ex: `npm run build`) e armazenar os artefatos. | 🚧 A Fazer |
| **5** | **Deploy em Contêineres** | Conteinerizar a aplicação com Docker e implantar em um serviço como AWS Fargate ou Google Cloud Run. | 🚧 A Fazer |

## Fase 3: Lançamento Beta

Após o MVP, a fase Beta se concentrará em refinar as funcionalidades principais e automatizar o fluxo de trabalho.

| Prioridade | Funcionalidade | Descrição | Status |
| :--- | :--- | :--- | :--- |
| **1** | **Webhooks do GitHub** | Implementar a recepção de webhooks para acionar builds automaticamente em eventos de `push` e `pull_request`. | 🚧 A Fazer |
| **2** | **Ambientes de Preview Reais** | Servir os artefatos de build em uma URL de preview única e funcional. | 🚧 A Fazer |
| **3** | **Configurações por Repositório** | Permitir que os usuários configurem comandos de build e variáveis de ambiente para cada projeto. | 🚧 A Fazer |
| **4** | **Dashboard de Analytics** | Adicionar um dashboard com estatísticas básicas, como número de builds e tempo médio de deploy. | 🚧 A Fazer |
| **5** | **Notificações por E-mail** | Enviar notificações por e-mail sobre o status de builds (sucesso ou falha). | 🚧 A Fazer |

## Fase 4: Produto Maduro

Nesta fase, o BranchLift evoluirá para uma plataforma mais robusta, com foco em escalabilidade, integrações e experiência do usuário avançada.

| Prioridade | Funcionalidade | Descrição | Status |
| :--- | :--- | :--- | :--- |
| **1** | **Suporte a Múltiplos Provedores Git** | Adicionar suporte para GitLab e Bitbucket. | 🚧 A Fazer |
| **2** | **Notificações em Tempo Real** | Implementar WebSockets para atualizações instantâneas na UI e integrações com Slack e Microsoft Teams. | 🚧 A Fazer |
| **3** | **Logs de Build em Streaming** | Transmitir os logs do processo de build em tempo real para a interface do usuário. | 🚧 A Fazer |
| **4** | **Organizações e Times** | Adicionar um sistema de permissões para que equipes possam colaborar em projetos compartilhados. | 🚧 A Fazer |
| **5** | **Otimização de Performance** | Refinar a performance dos builds e a escalabilidade da plataforma. | 🚧 A Fazer |

## Futuro (Pós-Lançamento)

- **Marketplace de Integrações**: Permitir que ferramentas de terceiros (análise de código, testes, etc.) se integrem ao fluxo de build.
- **Suporte a Monorepos**: Melhorar a detecção de projetos e dependências em repositórios monorepo.
- **Planos de Assinatura**: Introduzir diferentes níveis de serviço (gratuito, profissional, empresarial).
