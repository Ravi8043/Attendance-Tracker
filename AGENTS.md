# AGENTS.md

Guide for AI agents and developers working in this repo. Based on commit `050d078` (2026-03-14) plus the later fixes to local setup and the timetable API. Where this file and `README.md` disagree, this file follows the code; the differences are listed in [README inaccuracies](#readme-inaccuracies).

## What this is

A web app where a student registers, adds subjects, and marks each day present or absent per subject on a calendar. It shows attendance percentage per subject and overall.

- Source: https://github.com/Ravi8043/Attendance-Tracker (branch `main`)
- Live frontend: https://attendancetracker-bay.vercel.app
- Built as a learning project. There are no automated tests and no CI.

| Part | Stack |
|---|---|
| `backend/` | Django 5.2.10, Django REST Framework 3.16.1, SimpleJWT 5.5.1, PostgreSQL, WhiteNoise, Gunicorn |
| `frontend/` | React 19, TypeScript 5.9, Vite 7, React Router 7, Tailwind CSS 4, Axios |
| Hosting | Frontend on Vercel, backend on Render, database on Supabase |

## Read this first

These will trip you up before anything else does:

1. **The field for a subject's user is `owner`, never `user`.** Using `user` in a query crashes the request.
2. **Both `.env` files must exist before anything runs.** They are not in the repo. See [Local setup](#local-setup).
3. **The timetable is API only.** The endpoints work, but no page uses them.
4. **The backend cannot start without its database.** Render runs `migrate` before Gunicorn, so if the Supabase project is paused, the whole API goes down. See [Deployment](#deployment).

## Layout

```
├── package.json              # Only declares axios; no longer needed, frontend/ has its own
├── backend/
│   ├── manage.py
│   ├── Procfile              # web: gunicorn backend.wsgi:application
│   ├── requirements.txt      # UTF-16 encoded; pip reads it, many tools don't
│   ├── backend/              # Project config: settings.py, urls.py, middleware.py
│   ├── accounts/             # CustomUser, register, login, refresh, logout
│   ├── subjects/             # Subject model and CRUD
│   ├── attendance/           # Attendance model, marking, stats (utils.py)
│   ├── timetable/            # Weekly timetable (API only, no UI)
│   └── staticfiles/          # Committed collectstatic output; never edit by hand
└── frontend/
    ├── vite.config.ts        # React and Tailwind plugins; no dev proxy
    └── src/
        ├── main.tsx          # Mounts AuthProvider > App
        ├── App.tsx           # All routes
        ├── api/              # axios.ts (client + token refresh), auth.ts
        ├── context/          # AuthContext.tsx: tokens, login, logout
        ├── components/       # Route guards, calendar, stats, cards
        ├── pages/            # One file per route
        └── types/            # attendance.ts, auth.ts
```

These files exist but are empty: `src/App.css`, `src/api/attendance.ts`, `src/api/subject.ts`, `src/api/timetable.ts`, `src/types/timetable.ts`, `src/pages/TimeTable.tsx`. Pages call `api` directly instead.

## Local setup

Commands are for PowerShell on Windows. Use Python 3.11 through `py -3.11`, not plain `python` or `pip`. Node must be 20.19+ or 22.12+ (required by Vite 7).

### Backend

```powershell
cd backend
py -3.11 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe manage.py migrate
.venv\Scripts\python.exe manage.py runserver
```

The virtual environment lives at `backend/.venv` and is ignored by git. Always call its `python.exe` directly, as above; `py -3.11` skips it and uses the main install.

Create `backend/.env` before running `migrate`:

```env
DATABASE_URL=postgresql://user:password@host:6543/dbname
SECRET_KEY=any-long-random-string
```

| Variable | Notes |
|---|---|
| `DATABASE_URL` | Required; there is no fallback database. Settings force `ssl_require=True`, so a local Postgres without SSL is refused, and SQLite is not supported as configured. |
| `SECRET_KEY` | Falls back to an insecure hardcoded value if missing. Also signs the JWTs. |
| `RENDER` | Set by Render. When present, `ALLOWED_HOSTS` switches to the production hosts, `DEBUG` is forced off, and the localhost CORS origin is left out. |
| `DEBUG` | Optional, local only. On by default; set `DEBUG=False` to turn it off. Ignored on Render, where it is always off. |

Check which database `DATABASE_URL` points to before running `migrate` or creating test data. It may be the live Supabase one.

### Frontend

```powershell
cd frontend
npm install
npm run dev
```

Create `frontend/.env` first:

```env
VITE_API_BASE_URL=http://localhost:8000
```

Open the app at `http://localhost:5173`. The backend accepts that exact origin when it is not running on Render; `http://127.0.0.1:5173` or another port is blocked by CORS.

### Checks

| Command | Where | Current state |
|---|---|---|
| `npm run build` | `frontend/` | Passes. Also does the type check. |
| `npm run lint` | `frontend/` | 1 existing error: `react-refresh/only-export-components` at `AuthContext.tsx:52` |
| `.venv\Scripts\python.exe manage.py test` | `backend/` | No tests exist; every `tests.py` is a stub |

## Data model

```
CustomUser 1──* Subject 1──* Attendance
                        1──* Timetable
```

Every relation is `on_delete=CASCADE`: deleting a subject deletes its attendance and timetable.

| Model | Fields | Rules |
|---|---|---|
| `accounts.CustomUser` | Django's `AbstractUser` plus `id_card_number` (max 20) | `id_card_number` is unique. Login uses `username`. This is `AUTH_USER_MODEL`. |
| `subjects.Subject` | `subject_name` (100), `subject_code` (20, optional), `owner` | Unique `(subject_name, owner)`; ordered by name |
| `attendance.Attendance` | `subject`, `date`, `status` | Unique `(subject, date)`; newest first. Status: `PRESENT`, `ABSENT`, `NO_CLASS` |
| `timetable.Timetable` | `subject`, `day_of_week`, `start_time`, `end_time` (times optional) | Unique `(subject, day_of_week)`. Days: `MON` to `SUN`. Sorted alphabetically, not by weekday. |

Refer to the user model with `get_user_model()` or `settings.AUTH_USER_MODEL`.

## API

Base path is `/api/v1/`. Everything needs `Authorization: Bearer <access>` except register, token and token refresh. Trailing slashes matter.

| Method | Path | Body | Returns |
|---|---|---|---|
| POST | `accounts/register/` | `username`, `id_card_number`, `password`, `password2` | 201, the user (no tokens) |
| POST | `accounts/token/` | `username`, `password` | `access`, `refresh` |
| POST | `accounts/token/refresh/` | `refresh` | `access` |
| POST | `accounts/logout/` | `refresh` | Blacklists the refresh token. Not called by the frontend. |
| GET, POST | `subjects/` | `subject_name`, `subject_code` | List or create |
| GET, PUT, PATCH, DELETE | `subjects/{id}/` | same | One subject |
| POST | `attendance/mark/` | `subject`, `date` (YYYY-MM-DD), `status` | Creates or updates that day's record |
| DELETE | `attendance/mark/` | `subject`, `date` in the request body | 204, even if nothing matched |
| GET | `attendance/subject/{id}/records/` | | All records for a subject |
| GET | `attendance/subject/{id}/stats/` | | `present`, `absent`, `total`, `percentage` |
| GET | `attendance/overall-stats/` | | Same shape, across all subjects |
| POST | `timetable/subject/{id}/add/` | `day_of_week`, `start_time`, `end_time` (times optional) | Creates or updates that day. The subject comes from the URL. Omitted times are cleared. |
| POST | `timetable/subject/{id}/bulk/` | `days`: `["MON", "WED"]` | Replaces the subject's days: adds missing ones, deletes the rest, keeps times on days that stay. Any invalid day gives a 400 and changes nothing. |
| GET | `timetable/subject/{id}/` | | The subject's timetable entries |
| GET | `timetable/today/` | | Today's entries across all your subjects |

Django admin is at `/admin/`, with all four models registered.

## How it works

**Login and tokens.** The login page posts to `accounts/token/`, and `AuthContext` stores `{access, refresh}` in `localStorage` under `auth_tokens`. SimpleJWT defaults apply: access lasts 5 minutes, refresh lasts 1 day, no rotation.

**Token refresh** (`src/api/axios.ts`). On a 401, the client refreshes once, queues any other failing requests, then retries them. If the refresh fails, it clears the tokens and redirects to `/`. The refreshed token goes to `localStorage` only, so `tokens` in `AuthContext` can be stale. Read the current token from `localStorage`, not the context.

**Marking attendance.** Clicking a calendar day cycles: unmarked → `PRESENT` → `ABSENT` → unmarked. The last step deletes the record. The UI never writes `NO_CLASS`, although the backend accepts it. `pages/Subject.tsx` holds the records and updates them after the request succeeds.

**Percentage** = present / (present + absent). `NO_CLASS` is excluded, and no records gives 0. This is calculated in two places: `attendance/utils.py` (dashboard, 2 decimals) and `components/SubjectStats.tsx` (subject page, whole number). Change both together. Labels on the subject page: 75% and up is Safe, 50% and up is Warning, below that is Critical.

**CSRF.** `DisableCSRFForAPI` turns off CSRF checks for `/api/` paths. The admin still enforces them.

### Frontend routes

| Path | Page | Access |
|---|---|---|
| `/` | `LandingPage` | Everyone |
| `/login`, `/register` | `Login`, `Register` | Logged out only; otherwise goes to `/dashboard` |
| `/dashboard` | `Dashboard` | Logged in |
| `/subjects/add` | `AddSubject` | Logged in |
| `/subjects/:id` | `Subject` (dashboard and calendar tabs) | Logged in |

There is no UI for logging out, or for editing or deleting a subject.

## Conventions

- **Scope every query to the logged-in user**: `owner=request.user` on subjects, `subject__owner=request.user` on anything linked to a subject. This is the only thing keeping users' data apart.
- Backend: one Django app per feature. Subjects use a `ModelViewSet`; the other features use `APIView` classes. Errors are returned as `{"detail": "..."}`.
- Create a migration for every model change and commit it.
- Frontend: function components with default exports. Always use the `api` client from `src/api/axios.ts`, never plain `axios`, or the token and refresh are skipped.
- Import types with `import type`; the TypeScript config requires it. Unused variables fail the build.
- Styling is Tailwind classes only, with a dark `neutral` palette and `indigo-500` accents. Tailwind 4 loads through the Vite plugin, so there is no `tailwind.config.js`.
- Build dates from local date parts, as `formatDate` in `CalendarView.tsx` does. `toISOString()` can shift the day.
- Never commit `.env` files, `node_modules`, virtual environments or `.pyc` files.

## Known issues

The API errors below were confirmed by running the backend on Python 3.11 with an in-memory SQLite database. Registering, logging in, adding a subject and marking a day were also checked in a browser. PostgreSQL and the live deployment were not tested.

**Security**

- The `SECRET_KEY` fallback is public in this repo. If production ever ran without the variable, anyone could forge login tokens.
- Logging out in the frontend would not blacklist the refresh token, because `accounts/logout/` is never called.

**Wrong error responses**

- The attendance views use `Subject.objects.get()` without handling a miss, so an unknown or someone else's subject ID gives a 500 instead of a 404. Use `get_object_or_404`, as `timetable/views.py` does.
- `attendance/mark/` does not validate `status` or `date`. A made-up status of up to 10 characters is saved; a bad date gives a 500.
- Creating a subject with a name you already use gives a 500 instead of a 400. `AddSubject` only logs the failure to the console, so the user sees nothing.

**Smaller things**

- `CalendarView` compares the clicked date as UTC midnight. In India, today cannot be marked before 05:30, although the cell looks clickable.
- `timetable/today/` uses the server's date (UTC), so it can return the wrong day for users elsewhere.
- `createsuperuser` does not ask for `id_card_number` and saves it empty. A second superuser then fails the unique check.
- `STATICFILES_STORAGE` was removed in Django 5.1 and is ignored. Use the `STORAGES` setting to get WhiteNoise compression.
- `requirements.txt` lists `psycopg2`, `psycopg2-binary` and `psycopg` 3. Only one driver is needed.
- `babel-plugin-react-compiler` is installed but not enabled in `vite.config.ts`.
- 14 `.pyc` files are tracked in git despite `.gitignore`. They are Python 3.11 files, so running the backend can make them show up as modified.
- Leftover debug output: `print` in `subjects/views.py:15`, `console.log` in `main.tsx` and `App.tsx`.
- `types/auth.ts` has an unused `AuthContextType` that does not match the real one in `AuthContext.tsx`. `register()` is typed as returning tokens, but the API returns the user.

## Deployment

The repo holds little deployment config: only the `Procfile`. Build commands and environment variables live in the Render and Vercel dashboards.

- **Backend (Render)**: needs `DATABASE_URL` and `SECRET_KEY`. The root directory is `backend/` and the start command is `python manage.py migrate && gunicorn backend.wsgi:application`; the `Procfile` is not used. `DEBUG` is off there, so errors show only in Render's logs. Run `collectstatic` and commit the result when static files change. Auto-deploy did not run after a push in December 2026, so check that each push deploys. A new host must be added to `ALLOWED_HOSTS`.
- **Database (Supabase)**: free projects are paused when unused. The backend then fails to start with `tenant/user ... not found`. Resume the project in Supabase and wait until it shows Healthy before starting the backend. Use the connection pooler on port 6543. The README notes that direct connections failed on Render because of IPv6.
- **Frontend (Vercel)**: needs `VITE_API_BASE_URL`, which is fixed at build time, so redeploy after changing it. `frontend/vercel.json` sends every path that is not a file to `index.html`, so refreshing a page like `/dashboard` works.
- **A new frontend URL** must be added to both `CORS_ALLOWED_ORIGINS` and `CSRF_TRUSTED_ORIGINS`.

## README inaccuracies

- It says React 18; the project uses React 19.
- It lists `GET` and `POST /api/v1/attendance/`; neither exists. Use the `mark/` and `records/` paths above.
- It lists timetable management as a feature; only the API exists, with no UI.
- Its backend commands use plain `python` and `pip`; on this laptop use the commands above.
