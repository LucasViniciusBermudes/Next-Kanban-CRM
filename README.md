# Customer Support Management System

A web application developed to organize and manage technical support tickets through an interactive Kanban board.

The application provides features for ticket management, support request classification, analyst assignment, activity tracking, and SLA monitoring, simulating the operational workflow of a technical support team.

**[Live Demo](https://next-kanban-crm.vercel.app/)** · **[GitHub Repository](https://github.com/LucasViniciusBermudes/Next-Kanban-CRM)**

## Features

### Ticket Management

- View support tickets on a Kanban board.
- Create and edit tickets.
- Move tickets between support workflow stages.
- View ticket details and customer information.
- Track the analysts responsible for and involved in each ticket.
- Review changes and movements through an activity timeline.

### Support Request Classification

- Classify tickets by type: Issue, Question, or Request.
- Organize categories, subcategories, and reasons hierarchically.
- Select classification tags through dependent fields.
- Validate ticket classification before completion.

### Team Management

- Assign analysts to support tickets.
- Manage team members involved in each ticket.
- Identify the currently assigned analyst.
- Record assignments in the ticket history.

### Monitoring and Metrics

- Monitor how long tickets remain in configured workflow stages.
- Visually identify tickets that exceed the configured time limit.
- Display support metrics by ticket type.
- Track activities through an operational history.

### Support Workflow Simulation

- Generate sample tickets using predefined templates.
- Simulate conversation transfers into the support queue.
- Use fictional data to demonstrate the workflow without requiring external integrations.

## Technologies

| Technology | Purpose |
|---|---|
| Next.js 14 | React framework and application structure |
| React 18 | User interface development and component management |
| TypeScript | Static typing and code organization |
| CSS | Styling and responsive layouts |
| LocalStorage | Local persistence of sessions and tickets |
| JSON | Static data and configuration storage |

## Architecture

The application is structured to separate the user interface, business logic, state management, and static data.

This organization makes maintenance easier and allows features to evolve without concentrating all application logic inside visual components.

### State Management

Custom hooks centralize the application's main operations.

**`useAuth.ts`**

Responsible for the demonstration authentication flow, session management, and login and logout operations.

**`useCards.ts`**

Centralizes ticket management, including:

1. Loading stored tickets.
2. Creating and editing records.
3. Moving tickets between Kanban columns.
4. Assigning analysts.
5. Updating classification tags.
6. Recording events in the activity timeline.
7. Monitoring how long tickets remain in configured workflow stages.

### Data Persistence

The application uses LocalStorage to preserve information between browser sessions.

Access to ticket storage is centralized in `lib/storeCards.ts`, preventing components from directly manipulating persisted data.

Storage keys are centralized in `lib/config.ts`, making future changes to the persistence strategy easier.

### Data Organization

Static data is separated from components and business logic.

JSON files in the `data/` directory store information such as:

- Demo users.
- Kanban columns.
- Available tags.
- Team configurations.
- Classification hierarchy.
- Transfer templates.
- Sample customer and conversation data.

This approach allows data and configuration changes without modifying the application's core logic.

## Business Rules

The system implements business rules to represent a technical support workflow:

- **SLA Monitoring:** Tickets that remain in a monitored column beyond the configured time limit receive a visual warning.
- **Analyst Assignment:** Ticket movements may require an assigned analyst, depending on the workflow rules.
- **Required Classification:** Tickets must have the essential classification tags filled in before they can be completed.
- **Activity History:** Important changes are recorded in each ticket's timeline.
- **Simulated Transfers:** Predefined templates allow the simulation of new support requests entering the queue.

Time limits, monitored columns, and classification colors are centralized in `lib/config.ts`.

## Getting Started

### Prerequisites

- Node.js 18.17 or higher
- npm

### 1. Clone the repository

```bash
git clone https://github.com/LucasViniciusBermudes/Next-Kanban-CRM.git

cd Next-Kanban-CRM
```

### 2. Install dependencies

```bash
npm install
```

### 3. Run the application

```bash
npm run dev
```

Open the application at:

```text
http://localhost:3000
```

### Demo Accounts

The project includes predefined demo users in the `data/usuarios.json` file.

| Username | Password | Role |
|---|---|---|
| `admin` | `admin` | Administrator |
| `lucas` | `lucas123` | Analyst |

**Note:** Authentication is implemented for demonstration purposes. Credentials are stored in JSON and should not be used in a production environment.

## Project Structure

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

## Architecture Evolution

The current structure was designed to support a future migration to a solution with centralized data persistence and proper authentication.

The main areas for future improvements are isolated:

- **Authentication:** Replace the demonstration authentication logic in `lib/auth.ts` with a dedicated authentication service.
- **Persistence:** Replace the implementation in `lib/storeCards.ts` with database operations.
- **Data Management:** Migrate JSON configuration files to backend-managed data structures.

This separation reduces coupling between the user interface and the data storage layer.

## About the Project

This project was developed as a practical application to explore system development, state management, component-based architecture, and business rule implementation using the Next.js ecosystem.

The main goal was to build an application that simulates a technical support workflow, combining ticket management, activity tracking, and team organization through a Kanban interface.
