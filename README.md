# Shift Manager API

Backend for planning restaurant work shifts. Staff sign in with a Polish phone number and a one-time SMS code. Managers create shifts and collect each employee's availability for the next month.

**Stack:** Python 3.12 · FastAPI · SQLModel / SQLAlchemy 2 · PostgreSQL 16 · Alembic · JWT · Docker Compose · Poetry

**Status:** MVP backend, work in progress. The React frontend in `frontend/` is only a skeleton.

## Features

- **Phone + OTP login.** 6-digit codes, stored only as a hash, valid for 5 minutes with 5 attempts. A successful check returns a JWT. In development the code is printed to the console instead of sent by SMS.
- **Restaurants and roles.** Each restaurant has `owner`, `manager` and `employee` members, and every endpoint checks membership and role.
- **Invite links.** The owner creates a single-use invite that expires after 7 days and sets the new member's role. Only a hash of the invite token is stored.
- **Shifts.** Only owners and managers can create shifts. The API rejects a shift that ends before it starts, or that overlaps another shift of the same employee (409). Overnight shifts are allowed.
- **Monthly availability.** A manager opens an availability window for a month, and employees submit or update the days they can work while it's open. Managers see the results by day or by month, grouped by employee.
- **Database rules.** The schema is managed with Alembic migrations and protected by unique and check constraints.

## Run it locally

You need Docker and Poetry.

1. Start PostgreSQL:

```bash
docker compose up -d
```

2. Create `backend/.env` with your own values:

```
DATABASE_URL=postgresql+psycopg://postgres:postgres@localhost:5432/shiftplanner
JWT_SECRET=change-me-to-a-long-random-string
CORS_ORIGINS=http://localhost:5173
```

3. Install the backend, run the migrations and start the API:

```bash
cd backend && poetry install && poetry run alembic upgrade head && poetry run uvicorn app.main:app --reload
```

4. Open http://127.0.0.1:8000/docs for the interactive API docs.

[API_CURL_TESTS.md](API_CURL_TESTS.md) has copy-paste `curl` commands for the whole flow: log in, create a restaurant, invite an employee, create shifts, and collect availability.

## API (`/v1`)

| Method | Path | Who |
|---|---|---|
| GET | `/health`, `/health/db` | anyone |
| POST | `/auth/otp/request`, `/auth/otp/verify` | anyone |
| GET | `/me` | signed in |
| POST, GET | `/restaurants` | signed in |
| POST | `/restaurants/{id}/invites` | owner |
| POST | `/invites/accept` | signed in |
| POST | `/restaurants/{id}/shifts` | owner, manager |
| GET | `/restaurants/{id}/shifts` | member |
| POST | `/restaurants/{id}/availability/requests` | owner, manager |
| GET | `/availability/requests/{id}/my-submission` | member |
| PUT | `/availability/submissions/{id}` | the employee |
| GET | `/restaurants/{id}/availability/by-day`, `/by-month` | owner, manager |

## Project layout

```
backend/
  app/api/v1/     routes (auth, restaurants, invites, shifts, availability)
  app/models/     SQLModel tables
  app/core/       settings and JWT helpers
  alembic/        migrations
frontend/         React + Vite skeleton (not started)
```

## Next steps

- Automated tests (pytest + httpx) for auth, permissions and shift overlaps
- A real SMS provider for OTP codes
- Shift swap requests between employees
- The frontend: login, schedule and availability screens
