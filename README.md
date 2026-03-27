# TaskBoard - B2B SaaS Task Management Application

A full-stack B2B SaaS task management application built with FastAPI and React, featuring organization-based task boards with role-based access control.

## Tech Stack

### Frontend
- **React 19** - UI framework
- **Vite** - Build tool
- **React Router** - Client-side routing
- **Clerk** - Authentication & organization management
- **CSS Modules** - Styling

### Backend
- **FastAPI** - Python web framework
- **SQLAlchemy** - ORM
- **SQLite** - Database (development)
- **Clerk Backend API** - Auth verification
- **Svix** - Webhook handling

## Project Structure

```
├── frontend/                 # React frontend
│   ├── src/
│   │   ├── components/      # Reusable UI components
│   │   │   ├── Layout.jsx
│   │   │   ├── KanbanBoard.jsx
│   │   │   ├── TaskCard.jsx
│   │   │   ├── TaskColumn.jsx
│   │   │   └── TaskForm.jsx
│   │   ├── pages/           # Page components
│   │   │   ├── HomePage.jsx
│   │   │   ├── DashboardPage.jsx
│   │   │   ├── PricingPage.jsx
│   │   │   ├── SignInPage.jsx
│   │   │   └── SignUp.jsx
│   │   ├── services/        # API client
│   │   │   └── api.js
│   │   ├── styles/          # CSS styles
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── .env                 # Frontend environment variables
│   └── package.json
│
├── backend/                  # FastAPI backend
│   ├── app/
│   │   ├── api/             # API routes
│   │   │   ├── tasks.py
│   │   │   └── webhooks.py
│   │   ├── core/            # Core modules
│   │   │   ├── config.py
│   │   │   ├── database.py
│   │   │   ├── auth.py
│   │   │   └── clerk.py
│   │   ├── models/          # SQLAlchemy models
│   │   │   └── task.py
│   │   ├── schemas/         # Pydantic schemas
│   │   │   └── task.py
│   │   └── main.py
│   ├── .env                 # Backend environment variables
│   ├── pyproject.toml       # Python dependencies
│   └── start.py
│
└── README.md
```

## Features

- **User Authentication** - Sign up, sign in, and sign out via Clerk
- **Organization Management** - Create and manage organizations
- **Role-Based Access Control** - Admin, Editor, and Viewer roles
- **Kanban Board** - Visual task management with drag-and-drop
- **Task Management** - Create, edit, delete, and update tasks
- **Task Statuses** - Pending, Started, Completed
- **Subscription Tiers** - Free tier with member limits, Pro tier with unlimited members

## Prerequisites

- **Node.js** >= 18
- **Python** >= 3.13
- **uv** - Python package manager
- **Clerk Account** - For authentication

## Environment Setup

### Backend (.env)

```env
CLERK_SECRET_KEY=your_clerk_secret_key
CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_JWKS_URL=https://your-instance.clerk.accounts.dev/.well-known/jwks.json
CLERK_WEBHOOK_SECRET=your_webhook_secret

DATABASE_URL=sqlite:///./taskboard.db

FRONTEND_URL=http://localhost:5173
```

### Frontend (.env)

```env
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
VITE_API_URL=http://localhost:8000
```

## Installation & Running

### Backend

```bash
cd backend

# Install dependencies
uv sync

# Run development server
uv run python start.py
# or
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The API will be available at `http://localhost:8000`

### Frontend

```bash
cd frontend

# Install dependencies
npm install

# Run development server
npm run dev
```

The app will be available at `http://localhost:5173`

## API Endpoints

### Tasks

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/tasks` | List all tasks for org | View permission |
| POST | `/api/tasks` | Create a new task | Create permission |
| GET | `/api/tasks/{task_id}` | Get a specific task | View permission |
| PUT | `/api/tasks/{task_id}` | Update a task | Edit permission |
| DELETE | `/api/tasks/{task_id}` | Delete a task | Delete permission |

### Webhooks

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/webhooks/clerk` | Handle Clerk webhook events |

## Permissions

Clerk organizations support custom permissions:

| Permission | Description |
|------------|-------------|
| `org:tasks:view` | View tasks in organization |
| `org:tasks:create` | Create new tasks |
| `org:tasks:edit` | Edit existing tasks |
| `org:tasks:delete` | Delete tasks |

## Task Statuses

| Status | Label |
|--------|-------|
| `pending` | To Do |
| `started` | In Progress |
| `completed` | Done |

## Subscription Management

The application integrates with Clerk's billing webhooks to manage organization member limits:

- **Free Tier**: 2 members maximum
- **Pro Tier**: Unlimited members

Webhook events handled:
- `subscription.created`
- `subscription.updated`
- `subscription.deleted`
- `subscription.cancelled`

## Building for Production

### Frontend

```bash
cd frontend
npm run build
```

Builds to `frontend/dist/`

### Backend

Ensure environment variables are set in production. The backend can be deployed to any platform supporting Python/FastAPI (Railway, Render, Fly.io, etc.).

## License

MIT