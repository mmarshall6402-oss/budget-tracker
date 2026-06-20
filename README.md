# Budget Tracker

A personal budget tracking web app built with Python and Flask. Track your balance, bills, and transactions with smart payment allocation — backed by Supabase for persistent storage.

## Features

- **Balance tracking** — set a cash balance and track it across income/expense transactions
- **Bills management** — add bills with categories, due dates, and partial payment tracking
- **Smart allocation** — auto-distributes your balance across unpaid bills by priority and due date
- **Transaction log** — view and delete recent income/expense entries
- **Priority categories** — household, phone, debt, ticket, other (sorted by urgency)

## Tech Stack

- **Backend:** Python, Flask
- **Database:** Supabase (PostgreSQL)
- **Frontend:** HTML, CSS (dark theme)

## Setup

1. Clone the repo and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Set environment variables (or let them fall back to defaults):
   ```bash
   export SUPABASE_URL=your_supabase_url
   export SUPABASE_KEY=your_supabase_anon_key
   ```

3. Run the app:
   ```bash
   python app.py
   ```

The app runs on `http://localhost:5000` by default.

## Supabase Tables

The app expects three tables in your Supabase project:

| Table | Key columns |
|-------|-------------|
| `settings` | `key`, `value` |
| `transactions` | `id`, `type`, `amount`, `label`, `date` |
| `bills` | `id`, `name`, `amount`, `remaining`, `paid_toward`, `due_date`, `category` |

## Design Decisions

**Flask over a heavier framework**
The app is a simple CRUD tool with no auth, no complex business logic, and one user. Flask keeps it minimal — no ORM, no migrations, no boilerplate. The entire backend fits in one file.

**Supabase instead of a local database**
The app runs on EC2, and a local SQLite file would get wiped on redeploys. Supabase provides a hosted Postgres database with a REST API that can be called with plain `requests` — no driver setup, no connection pooling to manage.

**Raw `requests` calls instead of the Supabase Python SDK**
The `db_get`, `db_insert`, `db_update`, `db_delete` helpers are thin wrappers around the Supabase REST API. This avoids an extra dependency and keeps the data layer transparent — you can see exactly what URL is being hit and what headers are sent.

**Millisecond timestamps as primary keys**
```python
id = int(datetime.now().timestamp() * 1000)
```
No database sequence or UUID library needed. Millisecond timestamps are unique enough for a single-user app and are naturally sortable.

**Smart allocation algorithm**
The `smart_allocate` function reflects a real personal finance priority order: household first, then phone, then debt, then tickets, then everything else. Within each category it sorts by due date. Given a balance, it tells you exactly which bills to pay first.

**Hardcoded priority order**
```python
PRIORITY = {"household": 1, "phone": 2, "debt": 3, "ticket": 4, "other": 5}
```
Simple and explicit. The order is hardcoded because it reflects real values and rarely changes — no admin UI needed.

**`b_remaining` fallback helper**
```python
def b_remaining(bill):
    return float(bill.get("remaining") or bill.get("amount") or 0)
```
Older bills in the database might not have a `remaining` field, so it falls back to `amount`. A migration-free way to handle schema drift in a live app.

**Everything in one `app.py`**
For a personal tool with one developer and one user, splitting into blueprints, services, and repositories would be over-engineering. The complexity lives in the allocation logic, not the plumbing.

---

## Deployment

The app reads `PORT` from the environment, so it's compatible with platforms like EC2, Railway, or Render:

```bash
gunicorn app:app
```
