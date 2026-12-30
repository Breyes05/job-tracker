# Job Application Tracker

[![CI](https://github.com/Breyes05/job-tracker/actions/workflows/ci.yml/badge.svg)](https://github.com/Breyes05/job-tracker/actions/workflows/ci.yml)

A web app for tracking job applications: where you applied, what stage you're at, and how your search is going. The focus of the project is the REST API behind it.

- **Live app:** https://jobtracker-breyes.vercel.app
- **Live API docs:** https://job-tracker-t7rk.onrender.com/docs

The API runs on Render's free tier, so the first request after a quiet period can take 30 to 60 seconds while it wakes up.

The API is built with **Python, FastAPI, SQLAlchemy, and PostgreSQL**, secured with **JWT authentication**, migrated with **Alembic**, and tested with **pytest**. The frontend is **React + Vite**, built with AI assistance (Claude Code).

## Features
- User accounts: register, log in, and get a JWT access token
- Each user can only see and change their own applications
- Passwords are hashed with bcrypt and never stored or returned in plain text
- Forgot-password emails with single-use links that expire in an hour; resetting logs out every other session
- Users can delete their account, which removes all of their applications and history
- Import applications from a spreadsheet (CSV, with common column names recognized) and export them back to CSV
- Follow-up reminders for applications that haven't heard back in two weeks
- Login is rate limited: 5 failed attempts per email in 15 minutes, or 20 attempts per IP address per minute, returns `429` with a `Retry-After` header
- Create, view, update, and delete job applications
- Track status: `applied` → `interviewing` → `offer` / `rejected`
- Every status change is recorded with a timestamp; quickly undoing a change (within 5 minutes) is treated as a correction, not history
- Stats computed from that history: response rate, interview rate, offers, median time to first response, and applications per week
- Filter by status or company name, sort by date or company, paginate results
- Input validation (required fields, valid emails and URLs, valid statuses) with clear error messages
- Interactive API docs generated automatically at `/docs`
- A web app with a board view (drag applications between stages) and a list view (filters, search, sorting)

## Quick start (Docker Compose)
The fastest way to run everything (Postgres and the API) is one command:
```bash
docker compose up --build
```
Then open http://localhost:8000/docs. The API waits for Postgres to be ready, applies any database migrations, and then starts.

## Local development
To run the API directly on your machine (with auto-reload), start only the database in Docker:
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Create a .env file and put your own secret key in it
cp .env.example .env
python -c "import secrets; print(secrets.token_hex(32))"   # paste the output into .env as SECRET_KEY

docker compose up -d db                 # start Postgres
set -a; source .env; set +a             # load .env into this terminal (Alembic doesn't read it)
alembic upgrade head                    # create the tables
uvicorn app.main:app --reload --env-file .env
```
Then open http://127.0.0.1:8000/docs.

To run the frontend too, in a second terminal:
```bash
cd frontend
npm install
npm run dev
```
Then open http://localhost:5173. It calls the API at `VITE_API_URL` (default `http://localhost:8000`; see `frontend/.env.example`).

Without a `SECRET_KEY`, the app falls back to a development-only key. Production always sets a real one.

## Database migrations
The database schema is managed with Alembic. `create_all` can create tables but can't change existing ones, so every schema change is a migration file in `migrations/versions/`, committed to git like code.

After changing a model in `app/models.py`:
```bash
alembic revision --autogenerate -m "Describe the change"   # writes a new migration
# open the new file in migrations/versions/ and check it before applying
alembic upgrade head                                       # apply it
```
`alembic downgrade -1` undoes the most recent migration. The Docker image runs `alembic upgrade head` on every start, so deployed databases pick up new migrations automatically.

## Using the API
1. Create an account with `POST /auth/register` (`{"email": "...", "password": "..."}`, password at least 8 characters).
2. Click **Authorize** at the top of `/docs` and log in. Enter your email in the **username** field (that's the field name the OAuth2 standard uses).
3. All `/applications` endpoints now send your token automatically. Tokens expire after 7 days; log in again to get a new one.

Outside `/docs`, log in with `POST /auth/login` (form fields `username` and `password`) and send the returned token on each request:
```
Authorization: Bearer <access_token>
```

## Running tests
```bash
pytest
```
The 88 tests cover the endpoints, registration and login, password reset, account deletion, CSV import and export, follow-up reminders, rate limiting, status history, stats, invalid and missing tokens, CORS, and cross-user isolation (one user can't read, edit, or delete another user's applications). Each test gets a fresh database. By default that's in-memory SQLite, so plain `pytest` needs no setup.

To run the same tests against Postgres (the database production uses), point `TEST_DATABASE_URL` at a database whose name ends in `_test`:
```bash
docker compose up -d db
docker compose exec db createdb -U jobtracker jobtracker_test   # once
TEST_DATABASE_URL=postgresql+psycopg://jobtracker:jobtracker@localhost:5432/jobtracker_test pytest
```
Tests drop every table when they finish, so they refuse to run against a database whose name doesn't end in `_test`.

GitHub Actions runs the suite on every push to `main` and every pull request, twice in parallel: on SQLite and on a Postgres 17 service container. It also installs, lints, and builds the React app. If the tests pass, it starts the full Docker Compose stack (Postgres and the API), checks `/health`, and registers a user, which only succeeds if the migrations ran against Postgres. Alongside the tests, a separate job starts the same stack and runs an authorization scan with [bola-scanner](https://github.com/Breyes05/bola-scanner): two freshly registered users each try to read, list, change, and delete the other's applications through the running API, and the build fails if either succeeds. It's independent of the unit tests on purpose, so an ownership bug has to get past both. Findings also appear in the repository's Security tab.

## Deployment
Every merge to `main` deploys automatically:
```
push → GitHub Actions (tests + Postgres smoke test) → merge to main → Render builds the Docker image
                                                               → alembic upgrade head → Neon Postgres
```
- **Frontend:** [Vercel](https://vercel.com), built from `frontend/` with `VITE_API_URL` set to the Render URL. `frontend/vercel.json` sends every path to `index.html` so refreshing on a page like `/login` works.
- **API:** [Render](https://render.com) web service, built from the `Dockerfile`, with the health check path set to `/health`
- **Database:** [Neon](https://neon.tech) serverless Postgres
- **Configuration:** `DATABASE_URL` (the Neon connection string, starting with `postgresql+psycopg://`), `SECRET_KEY`, and `CORS_ORIGINS` (the Vercel URL, so browsers allow the frontend to call the API) are set as environment variables in Render's dashboard and are never committed
- **Email (password reset):** `FRONTEND_URL` (where reset links point) and `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `EMAIL_FROM`. Without `SMTP_HOST`, emails are written to the server log instead, which is handy locally.

## API overview
| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/auth/register` | | Create an account |
| `POST` | `/auth/login` | | Log in and get an access token |
| `POST` | `/auth/forgot-password` | | Email a single-use reset link (same response whether or not the account exists) |
| `POST` | `/auth/reset-password` | | Set a new password with a reset link's token; logs out other sessions |
| `GET` | `/auth/me` | ✅ | Get the logged-in user |
| `DELETE` | `/auth/me` | ✅ | Delete your account and all your data (requires your password) |
| `POST` | `/applications` | ✅ | Create an application |
| `GET` | `/applications` | ✅ | List your applications (`?status=`, `?company=`, `?sort_by=`, `?order=`, `?limit=`, `?offset=`) |
| `GET` | `/applications/{id}` | ✅ | Get one of your applications |
| `GET` | `/applications/export` | ✅ | Download all your applications as CSV |
| `POST` | `/applications/import` | ✅ | Import applications from a CSV (Company and Role columns required) |
| `GET` | `/applications/follow-ups` | ✅ | Applications still in Applied two weeks after applying (or after the last follow-up) |
| `POST` | `/applications/{id}/follow-up` | ✅ | Mark an application as followed up, hiding its reminder for two weeks |
| `GET` | `/applications/{id}/history` | ✅ | Every status change for an application, oldest first |
| `PATCH` | `/applications/{id}` | ✅ | Update some fields of an application |
| `DELETE` | `/applications/{id}` | ✅ | Delete an application |
| `GET` | `/stats` | ✅ | Response rate, interview rate, offers, median days to first response, applications per week |
| `GET` | `/health` | | Health check |

Requests without a valid token get `401`. Requests for another user's application get `404`.

## Project structure
```
app/
  main.py               # creates the FastAPI app and registers routes
  database.py           # database connection and per-request sessions
  models.py             # database tables (SQLAlchemy)
  schemas.py            # request/response validation (Pydantic)
  auth.py               # password hashing, JWT creation, current-user lookup
  routers/
    applications.py     # the /applications endpoints
    auth.py             # the /auth endpoints (register, login, me)
migrations/
  env.py                # connects Alembic to DATABASE_URL and the app's models
  versions/             # one file per schema change
tests/
  conftest.py           # fresh in-memory database per test, plus login helpers
  test_applications.py  # application endpoint and cross-user isolation tests
  test_auth.py          # registration, login, and token tests
  test_cors.py          # which browser origins may call the API
frontend/               # React app (see frontend/SPEC.md)
  src/api.js            # every API call: base URL, token header, error handling
  src/pages/            # landing, login, register, applications
  src/components/       # board, list, form, dialogs
alembic.ini             # Alembic configuration
docker-compose.yml      # local Postgres + API
Dockerfile              # production image (runs migrations, then the server)
```

## Roadmap
- [x] Core CRUD API with filtering, sorting, pagination
- [x] Automated tests
- [x] User accounts with JWT authentication
- [x] Docker + GitHub Actions CI
- [x] PostgreSQL + Alembic migrations
- [x] Cloud deployment
- [x] React frontend
- [ ] Stats endpoint (response rate, applications per week)

See [DECISIONS.md](DECISIONS.md) for the reasoning behind the technical choices.
