> **Princípio do Blueprint**: Esta seção detalha o comportamento esperado de cada funcionalidade do BranchLift do ponto de vista do usuário. Ela serve como um contrato entre o produto e a engenharia, garantindo que a implementação final atenda às necessidades e expectativas definidas.

# 3. Funcionalidades Detalhadas

## 3.1. Gerenciamento de Contas (Autenticação)

O sistema de autenticação é a porta de entrada para o BranchLift e deve ser seguro, intuitivo e robusto.

### 3.1.1. Cadastro de Usuário

- **Fluxo**: Um novo usuário pode se cadastrar fornecendo um nome completo, um endereço de e-mail válido e uma senha.
- **Validação de E-mail**: O e-mail deve ser único no sistema. Uma tentativa de cadastro com um e-mail já existente resultará em um erro claro, sugerindo que o usuário faça login.
- **Política de Senha**: A senha deve seguir uma política de complexidade para garantir a segurança da conta. A interface deve fornecer feedback em tempo real sobre os requisitos à medida que o usuário digita a senha:
    - Mínimo de 8 caracteres (em vez dos 6 do protótipo).
    - Pelo menos uma letra maiúscula.
    - Pelo menos uma letra minúscula.
    - Pelo menos um número.
    - Pelo menos um caractere especial (ex: `!@#$%^&*`).
- **Confirmação**: Após o cadastro, o usuário é automaticamente logado e redirecionado para o dashboard.

### 3.1.2. Login de Usuário

- **Fluxo**: Um usuário existente pode fazer login usando seu e-mail e senha.
- **Gerenciamento de Sessão**: Após o login bem-sucedido, um **JSON Web Token (JWT)** é gerado e armazenado de forma segura no cliente (em um cookie `HttpOnly` para proteção contra XSS). A sessão do usuário persistirá até que o token expire ou o usuário faça logout.
- **Tratamento de Erros**: Em caso de credenciais inválidas, uma mensagem de erro genérica ("E-mail ou senha inválidos") será exibida para evitar a enumeração de usuários.

### 3.1.3. Logout

- **Fluxo**: O usuário pode encerrar sua sessão a qualquer momento clicando no botão "Sair".
- **Ação**: Esta ação invalidará o JWT no lado do cliente (removendo o cookie) e redirecionará o usuário para a página de login.

### 3.1.4. Integração com GitHub (OAuth)

- **Fluxo Alternativo**: Os usuários podem se cadastrar e fazer login com um único clique usando sua conta do GitHub.
- **Processo**: Ao clicar em "Entrar com o GitHub", o usuário será redirecionado para a página de autorização do GitHub. Após a autorização, o BranchLift receberá um token de acesso que será usado para autenticar o usuário e interagir com a API do GitHub em seu nome.

## 3.2. Dashboard

O Dashboard é a página inicial após o login, fornecendo uma visão geral e acesso rápido às principais funcionalidades.

- **Boas-vindas**: Exibe uma mensagem de boas-vindas personalizada com o nome do usuário.
- **Atalhos Rápidos**: Cards interativos para as seções principais: "Gerenciar Repositórios", "Ver Branches Ativos" e "Criar Novo Ambiente".
- **Visão Geral da Atividade**: Uma seção que resume a atividade recente, como os últimos builds (bem-sucedidos ou com falha) e os ambientes mais recentes criados.

## 3.3. Gerenciamento de Repositórios

Esta seção permite que o usuário conecte e gerencie os repositórios Git que serão orquestrados pelo BranchLift.

- **Sincronização com GitHub**: O usuário pode sincronizar seus repositórios do GitHub. A plataforma buscará e exibirá uma lista de todos os repositórios aos quais o usuário tem acesso.
- **Adicionar Repositório**: O usuário pode "adicionar" ou "habilitar" repositórios específicos para serem gerenciados pelo BranchLift. Apenas repositórios adicionados serão monitorados.
- **Listagem de Repositórios**: A interface exibirá uma lista dos repositórios adicionados, mostrando informações chave como nome, linguagem principal e data da última atividade.
- **Configurações do Repositório**: Ao selecionar um repositório, o usuário poderá acessar uma página de configurações para definir variáveis de ambiente, comandos de build e outras configurações específicas do projeto.

## 3.4. Gerenciamento de Branches

O coração do BranchLift, onde os branches são monitorados para a criação de ambientes.

- **Sincronização Automática**: Uma vez que um repositório é adicionado, o BranchLift usará webhooks do GitHub para detectar automaticamente novos branches e pushes.
- **Listagem de Branches**: A interface listará todos os branches ativos de um repositório, mostrando o nome do branch, o autor do último commit e a data da última atualização.
- **Status do Ambiente**: Ao lado de cada branch, um indicador de status mostrará se um ambiente de preview está ativo, em construção, com erro ou não foi criado.

## 3.5. Gerenciamento de Ambientes

Esta funcionalidade lida com a criação e o ciclo de vida dos ambientes de preview.

- **Criação de Ambiente**: O usuário pode acionar manualmente a criação de um ambiente para qualquer branch que ainda não tenha um. O sistema também pode ser configurado para criar ambientes automaticamente para cada novo *pull request*.
- **Status do Build em Tempo Real**: Durante a criação de um ambiente, a interface exibirá o status do build em tempo real (ex: "Enfileirado", "Clonando repositório", "Executando build", "Implantando"). Logs detalhados do build estarão acessíveis.
- **Acesso ao Ambiente**: Uma vez que o ambiente esteja com o status "Pronto", uma URL única e segura (ex: `https://feature-xyz.meu-repo.branchlift.dev`) será fornecida para acesso.
- **Ciclo de Vida do Ambiente**: Os ambientes são efêmeros. Eles podem ser destruídos manualmente ou automaticamente quando o branch correspondente for mesclado ou excluído.
