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

## Deployment

The app reads `PORT` from the environment, so it's compatible with platforms like EC2, Railway, or Render:

```bash
gunicorn app:app
```
