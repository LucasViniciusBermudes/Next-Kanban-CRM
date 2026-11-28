# Sistema de Gestão de Atendimentos

Sistema web desenvolvido para organizar e gerenciar chamados de suporte técnico por meio de um quadro Kanban interativo.

A aplicação oferece recursos para gerenciamento de chamados, classificação de atendimentos, atribuição de analistas, acompanhamento de atividades e monitoramento de SLA, simulando o fluxo operacional de uma equipe de suporte técnico.

**[Demonstração Online](https://next-kanban-crm.vercel.app/)** · **[Repositório GitHub](https://github.com/LucasViniciusBermudes/Next-Kanban-CRM)**

## Funcionalidades

### Gerenciamento de Chamados

- Visualização de chamados em um quadro Kanban.
- Criação e edição de chamados.
- Movimentação de chamados entre as etapas do atendimento.
- Visualização de detalhes e informações dos clientes.
- Acompanhamento dos responsáveis e envolvidos em cada chamado.
- Histórico de alterações e movimentações na timeline.

### Classificação de Atendimentos

- Classificação por tipo: Problema, Dúvida ou Solicitação.
- Categorias, subcategorias e motivos organizados hierarquicamente.
- Seleção de marcadores por meio de campos relacionados.
- Validação da classificação antes da conclusão de um chamado.

### Controle de Equipe

- Atribuição de analistas aos chamados.
- Gerenciamento dos membros envolvidos.
- Identificação do responsável atual.
- Registro das atribuições no histórico do chamado.

### Monitoramento e Indicadores

- Monitoramento do tempo de permanência dos chamados nas etapas configuradas.
- Identificação visual de chamados que ultrapassam o limite de tempo definido.
- Indicadores de atendimento por tipo de chamado.
- Histórico de atividades para acompanhamento das operações.

### Simulação de Atendimento

- Geração de chamados de exemplo por meio de templates predefinidos.
- Simulação de transferência de conversas para a fila de atendimento.
- Dados fictícios para demonstrar o fluxo operacional sem depender de uma integração externa.

## Tecnologias

| Tecnologia | Finalidade |
|---|---|
| Next.js 14 | Framework React e estrutura da aplicação |
| React 18 | Construção da interface e gerenciamento de componentes |
| TypeScript | Tipagem estática e organização do código |
| CSS | Estilização e layout responsivo |
| LocalStorage | Persistência local de sessões e chamados |
| JSON | Armazenamento de dados estáticos e configurações |

## Arquitetura

A aplicação foi estruturada para separar a interface, as regras de negócio, o gerenciamento de estado e os dados estáticos.

Essa organização facilita a manutenção e permite evoluir funcionalidades sem concentrar toda a lógica nos componentes visuais.

### Gerenciamento de Estado

Os hooks personalizados centralizam as principais operações da aplicação.

**`useAuth.ts`**

Responsável pelo fluxo de autenticação demonstrativo, gerenciamento de sessão e operações de login e logout.

**`useCards.ts`**

Centraliza o gerenciamento dos chamados, incluindo:

1. Carregamento dos chamados armazenados.
2. Criação e edição de registros.
3. Movimentação entre colunas.
4. Atribuição de analistas.
5. Atualização dos marcadores de classificação.
6. Registro de eventos na timeline.
7. Monitoramento do tempo de permanência nas etapas configuradas.

### Persistência de Dados

A aplicação utiliza o LocalStorage para manter as informações entre sessões do navegador.

O acesso ao armazenamento dos chamados é centralizado em `lib/storeCards.ts`, evitando que os componentes precisem manipular diretamente os dados persistidos.

As chaves de armazenamento são centralizadas em `lib/config.ts`, facilitando futuras alterações na estratégia de persistência.

### Organização dos Dados

Os dados estáticos são separados dos componentes e das regras de negócio.

Os arquivos JSON em `data/` armazenam informações como:

- Usuários de demonstração.
- Colunas do Kanban.
- Tags disponíveis.
- Configurações da equipe.
- Árvore de classificação.
- Templates de transferência.
- Dados de clientes e conversas de exemplo.

Essa abordagem permite modificar dados e configurações sem precisar alterar a lógica principal da aplicação.

## Regras de Negócio

O sistema implementa regras para representar um fluxo de atendimento técnico:

- **Monitoramento de SLA:** chamados que permanecem além do limite configurado em uma coluna monitorada recebem indicação visual.
- **Atribuição de analista:** movimentações podem exigir a definição de um responsável, conforme as regras do fluxo.
- **Classificação obrigatória:** chamados precisam ter os marcadores essenciais preenchidos antes de serem concluídos.
- **Histórico de atividades:** alterações importantes são registradas na timeline de cada chamado.
- **Transferência simulada:** templates predefinidos permitem reproduzir a chegada de novos atendimentos à fila.

Os limites de tempo, colunas monitoradas e cores de classificação são centralizados em `lib/config.ts`.

## Getting Started

### Pré-requisitos

- Node.js 18.17 ou superior
- npm

### 1. Clone o repositório

```bash
git clone https://github.com/LucasViniciusBermudes/Next-Kanban-CRM.git

cd Next-Kanban-CRM
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Execute a aplicação

```bash
npm run dev
```

Acesse a aplicação em:

```text
http://localhost:3000
```

### Usuários de demonstração

O projeto possui usuários predefinidos no arquivo `data/usuarios.json`.

| Usuário | Senha | Perfil |
|---|---|---|
| `admin` | `admin` | Administrador |
| `lucas` | `lucas123` | Analista |

**Observação:** a autenticação é demonstrativa. As credenciais são armazenadas em JSON e não devem ser utilizadas em um ambiente de produção.

## Estrutura do Projeto

```text
Next-Kanban-CRM/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   └── globals.css
│
├── components/
│   ├── LoginScreen.tsx
│   ├── TelaInicial.tsx
│   ├── TelaKanban.tsx
│   ├── KanbanCard.tsx
│   ├── ModalDetalhe.tsx
│   ├── ModalIndicadores.tsx
│   ├── ModalAtribuirAnalista.tsx
│   ├── ModalClassificarMarcadores.tsx
│   ├── ModalHistorico.tsx
│   ├── DialogChamado.tsx
│   ├── MarcadoresSelects.tsx
│   ├── PopoverMembros.tsx
│   └── Lightbox.tsx
│
├── data/
│   ├── usuarios.json
│   ├── colunas.json
│   ├── tags.json
│   ├── team.json
│   ├── arvore-classificacao.json
│   ├── templates-transferencia.json
│   ├── cliente-padrao.json
│   └── conversa-exemplo.json
│
├── hooks/
│   ├── useAuth.ts
│   └── useCards.ts
│
├── lib/
│   ├── types.ts
│   ├── utils.ts
│   ├── config.ts
│   ├── auth.ts
│   └── storeCards.ts
│
├── package.json
└── tsconfig.json
```

## Evolução da Arquitetura

A estrutura atual foi preparada para permitir uma futura migração para uma solução com persistência centralizada e autenticação adequada.

Os principais pontos de evolução estão isolados:

- **Autenticação:** substituir a validação demonstrativa em `lib/auth.ts` por um serviço de autenticação.
- **Persistência:** substituir a implementação de `lib/storeCards.ts` por operações em um banco de dados.
- **Dados:** migrar os arquivos JSON de configuração para estruturas gerenciáveis no backend.

Essa separação reduz o acoplamento entre a interface e a camada de armazenamento.

## Sobre o Projeto

Este projeto foi desenvolvido como uma aplicação prática para explorar o desenvolvimento de sistemas de gerenciamento, organização de estado, componentização e implementação de regras de negócio utilizando o ecossistema Next.js.

O foco foi construir uma aplicação que reproduzisse um fluxo de atendimento técnico, com gerenciamento de chamados, acompanhamento de atividades e organização de equipes em uma interface Kanban.
