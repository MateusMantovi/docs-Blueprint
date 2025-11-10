> **Princípio do Blueprint**: A segurança não é uma funcionalidade, mas um requisito fundamental. Esta seção descreve as diretrizes e práticas que devem ser implementadas em todo o sistema BranchLift para proteger os dados dos usuários e a integridade da plataforma. A implementação atual (protótipo) não segue a maioria dessas práticas, tornando este documento um guia crítico para o desenvolvimento futuro.

# 6. Segurança

## 6.1. Modelo de Ameaças

O modelo de ameaças do BranchLift considera os seguintes riscos principais:

| Ameaça | Vetor de Ataque Potencial | Mitigação |
| :--- | :--- | :--- |
| **Acesso Não Autorizado à Conta** | Credenciais fracas, roubo de token JWT, força bruta. | Política de senha forte, JWTs com vida curta, bloqueio de conta após tentativas falhas. |
| **Vazamento de Código-Fonte** | Acesso indevido a repositórios privados, tokens do GitHub comprometidos. | Criptografia de tokens de acesso, escopos OAuth mínimos, auditoria de acesso. |
| **Execução de Código Malicioso** | Código malicioso em um repositório que é executado pelos workers de build. | Execução de builds em ambientes de contêiner isolados e sem privilégios, com recursos limitados. |
| **Ataques de Negação de Serviço (DoS)** | Sobrecarga da API ou dos workers de build. | Rate limiting no API Gateway, limites de recursos nos contêineres de build. |
| **Cross-Site Scripting (XSS)** | Injeção de scripts maliciosos através de nomes de repositórios ou branches. | Validação e sanitização de todas as entradas do usuário, uso de cookies `HttpOnly` para JWTs. |
| **Cross-Site Request Forgery (CSRF)** | Forçar um usuário autenticado a executar ações indesejadas. | Implementação de tokens anti-CSRF em todas as requisições que modificam o estado. |

## 6.2. Segurança na Autenticação

- **Hashing de Senhas**: As senhas dos usuários NUNCA devem ser armazenadas em texto plano. Elas devem ser "hasheadas" usando um algoritmo forte e lento como o **bcrypt**.
- **JSON Web Tokens (JWTs)**:
    - **Vida Curta**: Os tokens de acesso devem ter uma vida útil curta (ex: 15 minutos).
    - **Refresh Tokens**: Tokens de atualização com vida útil mais longa (ex: 7 dias) devem ser usados para obter novos tokens de acesso sem exigir que o usuário faça login novamente.
    - **Armazenamento Seguro**: O token de acesso deve ser armazenado em memória, enquanto o refresh token deve ser armazenado em um cookie `HttpOnly` e `Secure` para mitigar o risco de XSS.
- **Proteção contra Força Bruta**: Implementar um mecanismo de bloqueio de conta ou CAPTCHA após um número excessivo de tentativas de login falhas a partir de um mesmo endereço IP.

## 6.3. Segurança da Infraestrutura

- **Isolamento de Rede**: Os diferentes componentes da arquitetura (banco de dados, cache, serviços) devem estar em redes privadas (VPC), com regras de firewall estritas que permitem a comunicação apenas nos portos necessários.
- **Execução com Menor Privilégio**: Os contêineres que executam os serviços e os builds devem rodar com usuários não-root e com o mínimo de privilégios necessários para sua função.
- **Gerenciamento de Segredos**: Todos os segredos (chaves de API, senhas de banco de dados, segredos de webhook) devem ser gerenciados por um serviço de gerenciamento de segredos, como **AWS Secrets Manager** ou **HashiCorp Vault**, e nunca devem ser codificados no código-fonte.

## 6.4. Segurança do Build

Os workers de build são um ponto crítico, pois executam código de fontes externas.

- **Ambientes de Contêiner Efêmeros**: Cada build deve ser executado em um contêiner Docker completamente novo e isolado, que é destruído imediatamente após a conclusão do build.
- **Limites de Recursos**: Cada contêiner de build deve ter limites estritos de CPU, memória e tempo de execução para prevenir ataques de DoS.
- **Sem Acesso à Rede Interna**: Por padrão, os contêineres de build não devem ter acesso à rede interna da aplicação. O acesso a recursos externos (ex: gerenciadores de pacotes) deve ser feito através de um proxy, se necessário.

## 6.5. Boas Práticas de Desenvolvimento Seguro

- **Validação de Entrada**: Validar e sanitizar rigorosamente todas as entradas provenientes do usuário e de APIs externas para prevenir ataques de injeção (XSS, SQL Injection).
- **Princípio do Menor Privilégio**: Conceder apenas as permissões mínimas necessárias para cada componente e usuário.
- **Dependências Seguras**: Usar ferramentas como **Snyk** ou **GitHub Dependabot** para escanear continuamente as dependências do projeto em busca de vulnerabilidades conhecidas.
- **Cabeçalhos de Segurança HTTP**: A aplicação frontend deve retornar cabeçalhos de segurança, como `Content-Security-Policy` (CSP), `Strict-Transport-Security` (HSTS) e `X-Frame-Options`.

## 6.6. Auditoria e Logs

- **Logs de Auditoria**: Registrar todas as ações sensíveis, como logins, alterações de permissões e criação/exclusão de recursos.
- **Monitoramento**: Implementar um sistema de monitoramento e alerta (ex: Prometheus, Grafana, Datadog) para detectar atividades anômalas em tempo real.
