> **Princípio do Blueprint**: Esta seção define como o BranchLift deve interagir com serviços externos de forma segura e eficiente. A implementação atual (protótipo) usa a API pública do GitHub, mas a arquitetura final deve ser projetada para usar autenticação robusta e lidar com webhooks para automação.

# 4. Integração com APIs Externas

## 4.1. Visão Geral da Integração

A principal integração externa do BranchLift é com provedores de repositórios Git, com o **GitHub** sendo o serviço primário e de referência. A interação é dividida em duas categorias principais:

1.  **Busca de Dados (Pull)**: Obtenção de informações sobre repositórios, branches e commits através da API REST do GitHub.
2.  **Recepção de Eventos (Push)**: Recebimento de notificações em tempo real sobre eventos (como `push` de código e criação de `pull requests`) através de **Webhooks**.

## 4.2. Autenticação com a API do GitHub

Para garantir a segurança e um limite de taxa adequado, todas as comunicações com a API do GitHub devem ser autenticadas.

- **Método de Autenticação**: O sistema utilizará um **Aplicativo OAuth do GitHub**. Quando um usuário se conecta ao BranchLift, ele autoriza nosso aplicativo a acessar seus repositórios.
- **Gerenciamento de Tokens**: O token de acesso OAuth de cada usuário será criptografado e armazenado de forma segura no banco de dados. Este token será usado para todas as requisições feitas à API do GitHub em nome do usuário.
- **Escopos Necessários**: O aplicativo OAuth solicitará os seguintes escopos para funcionar corretamente:
    - `repo`: Acesso total a repositórios públicos e privados. Necessário para ler o conteúdo do repositório e configurar webhooks.
    - `user:email`: Ler os endereços de e-mail do usuário para associar a conta do GitHub à conta do BranchLift.
    - `read:org`: Ler as organizações e equipes às quais o usuário pertence, para permitir a sincronização de repositórios de organizações.

## 4.3. Endpoints da API do GitHub Utilizados

O **Serviço de Integração Git** interagirá com os seguintes endpoints da API do GitHub:

| Endpoint | Método | Descrição | Justificativa |
| :--- | :--- | :--- | :--- |
| `/user/repos` | `GET` | Listar repositórios do usuário autenticado. | Para permitir que o usuário selecione quais repositórios adicionar ao BranchLift. |
| `/repos/{owner}/{repo}` | `GET` | Obter detalhes de um repositório específico. | Para sincronizar metadados como linguagem, estrelas e descrição. |
| `/repos/{owner}/{repo}/branches` | `GET` | Listar todos os branches de um repositório. | Para popular a lista de branches na interface do usuário. |
| `/repos/{owner}/{repo}/hooks` | `POST` | Criar um webhook para um repositório. | Para registrar o BranchLift para receber eventos em tempo real. |
| `/repos/{owner}/{repo}/hooks/{hook_id}` | `DELETE` | Remover um webhook. | Para limpar a integração quando um repositório é removido do BranchLift. |

## 4.4. Gerenciamento de Webhooks

Os webhooks são a espinha dorsal da automação do BranchLift.

- **Criação de Webhooks**: Quando um usuário adiciona um repositório ao BranchLift, o sistema automaticamente registrará um novo webhook nesse repositório. O `payload URL` do webhook apontará para um endpoint específico em nosso **Serviço de Integração Git**.
- **Segredo do Webhook**: Cada webhook será configurado com um segredo único, que será usado para verificar a autenticidade das requisições recebidas, garantindo que elas se originam do GitHub e não de um ator malicioso.
- **Eventos Assinados**: O webhook será inscrito para receber os seguintes eventos:
    - `push`: Acionado quando um commit é enviado para qualquer branch. Isso iniciará um novo build para o ambiente correspondente.
    - `pull_request`: Acionado quando um pull request é aberto, fechado ou sincronizado. Isso pode ser usado para criar e destruir ambientes automaticamente.
    - `delete`: Acionado quando um branch é excluído. Isso acionará a destruição do ambiente de preview associado.

## 4.5. Tratamento de Limites de Taxa (Rate Limiting)

A API do GitHub impõe limites de taxa para evitar abusos. A arquitetura do BranchLift deve ser resiliente a esses limites.

- **Requisições Autenticadas**: Ao usar tokens OAuth, o limite de taxa é significativamente maior (5.000 requisições por hora por usuário) em comparação com requisições não autenticadas (60 por hora por IP), o que é essencial para a operação em escala.
- **Cache Inteligente**: O **Serviço de Integração Git** implementará um cache (usando Redis) para armazenar temporariamente as respostas da API do GitHub. Por exemplo, a lista de branches de um repositório que não muda com frequência pode ser armazenada em cache por alguns minutos para evitar requisições repetidas.
- **Tratamento de Erros**: O sistema deve ser capaz de lidar com respostas `429 Too Many Requests`. Quando um limite de taxa for atingido, a requisição deve ser colocada em uma fila com um atraso exponencial (`exponential backoff`) para ser tentada novamente mais tarde.
