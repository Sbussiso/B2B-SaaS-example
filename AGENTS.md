# AGENTS.md

This file provides guidance for AI agents working with this codebase.

## Project Overview

This is a B2B SaaS task management application with:
- **Frontend**: React + Vite + Clerk authentication
- **Backend**: FastAPI + SQLAlchemy + SQLite

## Common Commands

### Frontend (from `frontend/` directory)

| Command | Description |
|---------|-------------|
| `npm install` | Install dependencies |
| `npm run dev` | Start development server (port 5173) |
| `npm run build` | Build for production |
| `npm run lint` | Run ESLint |
| `npm run preview` | Preview production build |

### Backend (from `backend/` directory)

| Command | Description |
|---------|-------------|
| `uv sync` | Install dependencies |
| `uv run python start.py` | Start development server (port 8000) |
| `uv run uvicorn app.main:app --reload` | Start with hot reload |

## Architecture

### Frontend Architecture

```
src/
├── components/     # Reusable UI components
├── pages/          # Route-level page components
├── services/       # API client functions
├── styles/         # CSS files organized by component/page
├── App.jsx         # Main app with routing
└── main.jsx        # Entry point with Clerk provider
```

**Key Patterns:**
- All API calls go through `src/services/api.js`
- Components use className-based CSS styling
- Authentication handled by Clerk (`@clerk/clerk-react`)
- Protected routes use `<SignedIn>` and `<SignedOut>` components

### Backend Architecture

```
app/
├── api/            # API route handlers
│   ├── tasks.py    # Task CRUD endpoints
│   └── webhooks.py # Clerk webhook handler
├── core/           # Core configuration
│   ├── config.py   # Environment settings
│   ├── database.py # SQLAlchemy setup
│   ├── auth.py     # Authentication dependencies
│   └── clerk.py    # Clerk client
├── models/         # SQLAlchemy models
├── schemas/        # Pydantic schemas
└── main.py         # FastAPI app initialization
```

**Key Patterns:**
- FastAPI dependency injection for auth (`get_current_user`, `require_view`, etc.)
- Pydantic schemas for request/response validation
- SQLAlchemy ORM for database operations
- Clerk JWT verification for authentication

## Authentication Flow

1. Frontend authenticates user via Clerk
2. Clerk returns JWT token
3. Frontend includes token in `Authorization: Bearer <token>` header
4. Backend validates token using Clerk's JWKS endpoint
5. Backend extracts `user_id`, `org_id`, and `permissions` from token claims

## Code Style

### Frontend
- React functional components with hooks
- JSX with double-quoted attributes (`className={"btn"}`)
- Named exports preferred (`export default Component`)
- No prop-types (TypeScript not used)

### Backend
- Python 3.13 with type hints
- FastAPI route handlers as functions
- Pydantic models for schemas
- SQLAlchemy ORM models

## Database Schema

### Tasks Table

| Column | Type | Description |
|--------|------|-------------|
| id | String (UUID) | Primary key |
| title | String | Task title |
| description | Text | Optional description |
| status | Enum | pending/started/completed |
| org_id | String | Organization ID (indexed) |
| created_by | String | User ID who created task |
| created_at | DateTime | Creation timestamp |
| updated_at | DateTime | Last update timestamp |

## Environment Variables

### Backend Required

| Variable | Description |
|----------|-------------|
| `CLERK_SECRET_KEY` | Clerk backend secret key |
| `CLERK_PUBLISHABLE_KEY` | Clerk publishable key |
| `CLERK_JWKS_URL` | Clerk JWKS URL for token verification |
| `CLERK_WEBHOOK_SECRET` | Svix webhook secret |
| `DATABASE_URL` | Database connection string |
| `FRONTEND_URL` | Frontend URL for CORS |

### Frontend Required

| Variable | Description |
|----------|-------------|
| `VITE_CLERK_PUBLISHABLE_KEY` | Clerk publishable key |
| `VITE_API_URL` | Backend API URL (optional, defaults to localhost:8000) |

## Common Tasks

### Adding a new API endpoint

1. Create route handler in `backend/app/api/tasks.py`
2. Add Pydantic schema in `backend/app/schemas/task.py` if needed
3. Add frontend API function in `frontend/src/services/api.js`
4. Use the function in components

### Adding a new page component

1. Create file in `frontend/src/pages/NewPage.jsx`
2. Add CSS if needed in `frontend/src/styles/pages/newPage.css`
3. Import CSS in `frontend/src/index.css`
4. Add route in `frontend/src/App.jsx`

### Modifying database schema

1. Update model in `backend/app/models/task.py`
2. Update schema in `backend/app/schemas/task.py`
3. Delete `backend/taskboard.db` to recreate database

## Testing

Currently no automated tests. Manual testing:

1. Start backend: `cd backend && uv run python start.py`
2. Start frontend: `cd frontend && npm run dev`
3. Open http://localhost:5173
4. Sign up/sign in via Clerk
5. Create organization
6. Create, edit, delete tasks

## Troubleshooting

### Frontend won't start
- Check `.env` has `VITE_CLERK_PUBLISHABLE_KEY`
- Run `npm install`

### Backend won't start
- Check `.env` has all required variables
- Run `uv sync`
- Delete `taskboard.db` if schema changed

### CORS errors
- Ensure `FRONTEND_URL` in backend `.env` matches frontend URL
- Ensure CORS middleware is configured in `main.py`

### Authentication errors
- Verify Clerk keys are correct
- Check JWT token is being sent in Authorization header
- Verify JWKS URL is accessible

## Reference

Based on tutorial by Tech With Tim:
https://github.com/techwithtim/React-FastAPI-B2B-SaaS