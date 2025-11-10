> **Princípio do Blueprint**: Esta seção define a linguagem visual e os princípios de interação do BranchLift. O objetivo é criar uma experiência de usuário coesa, intuitiva e esteticamente agradável, garantindo consistência em toda a plataforma.

# 5. Design System

## 5.1. Filosofia de Design

O design do BranchLift segue três princípios fundamentais:

1.  **Clareza Acima de Tudo**: A interface deve ser limpa e autoexplicativa. A informação mais importante deve ser facilmente acessível, e as ações do usuário devem ter resultados previsíveis.
2.  **Eficiência do Desenvolvedor**: O design deve ser otimizado para o fluxo de trabalho de um desenvolvedor. Isso significa menos cliques, atalhos de teclado e uma alta densidade de informações úteis sem sobrecarregar a tela.
3.  **Consistência Visual**: Todos os componentes, desde botões até tabelas, devem seguir um conjunto consistente de regras visuais, criando uma experiência de usuário unificada e profissional.

## 5.2. Paleta de Cores

O tema principal é um **tema escuro com tons de azul**, projetado para ser moderno e confortável para longas sessões de uso. As cores são baseadas em uma escala semântica.

| Categoria | Cor (Hex) | Nome Tailwind | Uso Principal |
| :--- | :--- | :--- | :--- |
| **Fundo Principal** | `#0f172a` | `slate-900` | Cor de fundo de toda a aplicação. |
| **Fundo Secundário** | `#1e293b` | `slate-800` | Fundo de componentes como cards e modais. |
| **Primária** | `#3b82f6` | `blue-500` | Cor principal para elementos interativos como botões, links e ícones ativos. |
| **Primária (Hover)** | `#2563eb` | `blue-600` | Estado de hover para elementos primários. |
| **Texto Principal** | `#f1f5f9` | `slate-100` | Cor para o texto principal e títulos. |
| **Texto Secundário** | `#94a3b8` | `slate-400` | Cor para texto de apoio, placeholders e metadados. |
| **Bordas** | `#334155` | `slate-700` | Cor para bordas de inputs, cards e divisórias. |
| **Sucesso** | `#22c55e` | `green-500` | Cor para indicar sucesso, como builds concluídos e status "Pronto". |
| **Aviso** | `#f59e0b` | `amber-500` | Cor para avisos, como builds em andamento. |
| **Erro** | `#ef4444` | `red-500` | Cor para indicar falhas, como builds com erro e mensagens de validação. |

## 5.3. Tipografia

- **Fonte Principal**: A pilha de fontes do sistema é usada para garantir um desempenho rápido e uma aparência nativa em diferentes sistemas operacionais: `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, Cantarell, sans-serif`.
- **Hierarquia de Texto**:
    - **Títulos de Página (h1)**: 36px, Bold
    - **Títulos de Seção (h2)**: 24px, Bold
    - **Corpo de Texto (p)**: 16px, Regular
    - **Texto Pequeno/Metadados**: 14px, Regular

## 5.4. Componentes da UI

### Botões

- **Primário**: Fundo com gradiente azul, texto branco. Usado para a ação principal em uma tela (ex: "Criar Ambiente").
- **Secundário**: Fundo transparente com borda azul, texto azul. Usado para ações secundárias (ex: "Cancelar").
- **Destrutivo**: Fundo vermelho, texto branco. Usado para ações perigosas (ex: "Excluir Repositório").

### Inputs

- **Padrão**: Fundo escuro (`slate-800`), borda sutil (`slate-700`).
- **Estado de Foco**: A borda muda para a cor primária (`blue-500`) com um brilho suave para indicar foco claro.

### Cards

- Usados para agrupar informações relacionadas (ex: um card para cada repositório).
- Possuem um fundo `slate-800`, borda `slate-700` e um leve `box-shadow` para criar profundidade.
- O estado de hover adiciona uma borda na cor primária para indicar interatividade.

### Badges de Status

- Pequenos indicadores visuais usados para mostrar o status de builds e ambientes.
- **Verde (`green-500`)**: para "Pronto" ou "Sucesso".
- **Amarelo (`amber-500`)**: para "Em Andamento" ou "Pendente".
- **Vermelho (`red-500`)**: para "Erro" ou "Falha".
- **Cinza (`slate-500`)**: para "Cancelado" ou "Inativo".

### Tabelas

- Usadas para exibir dados densos, como listas de branches ou ambientes.
- Design limpo, com linhas alternadas em cores ligeiramente diferentes para melhorar a legibilidade.
- Cabeçalhos fixos para permitir a rolagem do conteúdo.

## 5.5. Ícones

- **Biblioteca**: **Lucide Icons**, por seu estilo limpo, moderno e consistente.
- **Uso**: Os ícones são usados para reforçar a compreensão de ações e status, mas nunca como o único indicador. Eles devem sempre ser acompanhados por texto.

## 5.6. Animações e Transições

- As animações são usadas de forma sutil para melhorar a experiência do usuário, não para distrair.
- **Transições de Estado**: Mudanças de cor e sombra em botões e links são suaves (ex: `transition: all 0.2s ease-in-out;`).
- **Carregamento de Página**: Animações de fade-in são usadas para carregar novos conteúdos na tela, evitando mudanças bruscas.
