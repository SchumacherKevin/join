# Join

Join is a Kanban-style task manager built with **Angular 22**. Users can create tasks, assign them to contacts, split them into subtasks and move them across a drag-and-drop board.

The frontend talks to a **Django REST API** (separate `join-backend` project), which replaced the previous Supabase backend.

## Features

- **Authentication**: sign up, log in, guest login, session handling via token
- **Summary**: dashboard with task counts per status, urgent tasks and next due date
- **Board**: Kanban board (`To do`, `In progress`, `Await feedback`, `Done`) with drag & drop (Angular CDK) and search
- **Tasks**: create, edit and delete tasks with priority, category, due date, assigned contacts and subtasks
- **Contacts**: manage contacts with colored avatars
- **Help, legal notice and privacy policy** pages
- Responsive layout for desktop and mobile

## Tech Stack

| Area       | Technology                                      |
| ---------- | ----------------------------------------------- |
| Frontend   | Angular 22 (standalone components, lazy routes) |
| UI         | SCSS, Angular CDK (drag & drop)                 |
| HTTP       | `HttpClient` + functional interceptor           |
| Backend    | Django REST Framework (token authentication)    |
| Tests      | Vitest + jsdom                                  |
| Formatting | Prettier                                        |
| CI         | GitHub Actions                                  |

## Getting Started

### Prerequisites

- Node.js 20+ and npm
- A running instance of the Join Django backend (e.g. `http://localhost:8000/api`)

### Installation

```bash
npm install
```

### Environment configuration

The environment files are not committed. Create them from the template:

```bash
cp src/environments/environment.template.ts src/environments/environment.development.ts
cp src/environments/environment.template.ts src/environments/environment.ts
```

Then set `apiUrl` to the base URL of the Django REST API:

```ts
export const environment = {
  production: false,
  apiUrl: 'http://localhost:8000/api',
};
```

For `environment.ts` (production build) set `production: true` and the URL of the deployed API.

### Development server

```bash
npm start
```

Opens the app at `http://localhost:4200/` and reloads on file changes.

## Scripts

| Command                  | Description                               |
| ------------------------ | ----------------------------------------- |
| `npm start`              | Start the dev server and open the browser |
| `npm run build`          | Production build into `dist/`             |
| `npm run watch`          | Development build in watch mode           |
| `npm test`               | Run unit tests with Vitest                |
| `npx prettier --check .` | Check code formatting (also run in CI)    |

## Backend API

All requests go through `ApiService` (`src/app/core/services/api.service.ts`), a promise-based wrapper around `HttpClient` that converts errors into a readable `ApiError`.

The `authInterceptor` attaches the token to every API request as both `Authorization: Token <token>` and `X-Auth-Token` (some shared hosting setups strip the `Authorization` header). A `401` response ends the session and redirects to the login page.

Endpoints used by the frontend (relative to `apiUrl`):

| Resource | Endpoints                                                                |
| -------- | ------------------------------------------------------------------------ |
| Auth     | `POST auth/signup`, `POST auth/login`, `POST auth/logout`, `GET auth/me` |
| Contacts | `GET/POST contacts`, `PATCH/DELETE contacts/:id`                         |
| Tasks    | `GET/POST tasks`, `GET/PATCH/DELETE tasks/:id`, `POST tasks/positions`   |
| Subtasks | `GET subtasks?task_id=`, `POST subtasks`, `PATCH/DELETE subtasks/:id`    |

## Project Structure

```
src/
├── app/
│   ├── core/
│   │   ├── models/       # Task, Subtask, Contact interfaces
│   │   ├── services/     # API, auth (service, token, guard, interceptor), data services, toast
│   │   └── utils/        # date, task, contact and validation helpers
│   ├── shared/           # avatar, toast, priority selector, subtask list, contact dropdown, directives
│   ├── login/ signup/    # authentication pages
│   ├── summary/          # dashboard
│   ├── board/ task/      # Kanban board and task detail
│   ├── add-task/ edit-task/
│   ├── contacts/ contact-dialog/
│   ├── header/ navbar/
│   └── help/ legal-notice/ privacy-policy/
├── environments/         # environment.template.ts (+ local, git-ignored env files)
└── styles/               # global SCSS (variables, layout, forms, fonts, reset)
```

## Continuous Integration

The GitHub Actions workflow (`.github/workflows/ci.yml`) runs on pushes and pull requests to `main`/`master`:

1. `npm ci`
2. Prettier format check
3. Production build (type check & bundle)
4. Unit tests with Vitest
