<div align="center">

# OptimizerAi

**Personal finance tracking with a multi-model local LLM advisor**

OptimizerAi is a FastAPI and MySQL app for tracking accounts and transactions, importing bank CSV exports and generating monthly PDF reports. Its AI layer classifies each financial question and routes it to one of four local Ollama models (or Groq in the cloud), with your real numbers built into the prompt.

*Built as a submission for the AMD hackathon.*

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white)

[**Demo Video**](https://www.youtube.com/watch?v=6C9dWa64vZw) · [Getting Started](#getting-started) · [API](#api-reference) · [Roadmap](#roadmap)

<a href="https://www.youtube.com/watch?v=6C9dWa64vZw">
  <img width="720" height="405" alt="OptimizerAi demo video: click to watch on YouTube" src="docs/demo-thumbnail.png" />
</a>

</div>

---

## Table of Contents

- [About](#about)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Security](#security)
- [API Reference](#api-reference)
- [Database Design](#database-design)
- [Testing](#testing)
- [Known Limitations](#known-limitations)
- [Roadmap](#roadmap)

---

## About

OptimizerAi has two parts. `fintracker_base` is a finance tracker: users register, add accounts in different currencies, record or import transactions, and view dashboards and monthly reports. `backend` is an AI routing layer on top of it. It turns a user's transactions into a structured financial snapshot and health score, then sends each question to a model sized for the task, so simple questions go to a small fast model and planning questions go to a larger one.

**What this project demonstrates:**

- Rule-based task classification that routes queries across several LLMs, with local-first inference and a cloud fallback
- Building LLM prompts from structured financial data (cash flow, category totals, recurring charges, statistical anomalies)
- A session-authenticated FastAPI backend over a pooled MySQL data access layer, with streaming responses over Server-Sent Events

---

## Features

<table>
<tr>
<td width="50%" valign="top">

### Accounts and transactions
- Create, edit and delete accounts with a type, balance, currency and platform name
- Deleting an account requires re-entering your password
- Add, edit and delete transactions with a category, amount and date

</td>
<td width="50%" valign="top">

### CSV import
- Upload a bank export with `Value date`, `Text` and `Amount` columns (extra columns are ignored)
- `.csv` only, up to 5 MB, delimiter detected automatically
- Each row is hashed so re-importing the same file skips duplicates

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Reports and charts
- Monthly PDF report: executive summary, daily income vs expenses, top merchants and largest expenses
- Weekly income and expense chart data
- Balances converted to a base currency using rates from exchangerate-api.com, cached for 12 hours

</td>
<td width="50%" valign="top">

### Financial health
- Score out of 100 with a letter grade, weighted across savings (30%), cash flow (35%), spending stability (20%) and anomaly risk (15%)
- Flags transactions more than 2.5 standard deviations above their category's average
- Proactive alerts for spending spikes, negative cash flow and many recurring charges

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### AI advisor
Classifies questions into nine task types (spending summary, trends, anomalies, subscriptions, forecasting, what-if, health score, recommendations, general) · Routes them to Phi-3 Mini, Gemma 3 4B, Qwen 2.5 7B or LLaMA 3 8B · Switch to Groq with one environment variable · Pick a specific model per user · Streams answers token by token

</td>
</tr>
</table>

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | Python 3.10+, FastAPI, Starlette sessions, Pydantic, httpx |
| **AI** | Ollama (Phi-3 Mini, Gemma 3 4B, Qwen 2.5 7B, LLaMA 3 8B), Groq API |
| **Database** | MySQL via `mysql-connector-python` connection pool |
| **Data and reports** | pandas, NumPy, Matplotlib, ReportLab |
| **Frontend** | HTML templates, vanilla JavaScript, CSS |

---

## Architecture

```text
┌──────────────┐  HTTP + SSE        ┌──────────────┐        ┌──────────────┐
│   Frontend   │ ─────────────────► │   FastAPI    │ ─────► │     DAOs     │
│ (HTML + JS)  │                    │  main.py +   │        │ (databaseDAO)│
└──────────────┘                    │  /api/ai     │        └──────┬───────┘
                                    └──────┬───────┘               │
                                           │                       ▼
                         classify → context → health score  ┌──────────────┐
                                           │                │    MySQL     │
                                           ▼                └──────────────┘
                                   ┌──────────────┐
                                   │ Ollama/Groq  │
                                   └──────────────┘
```

<details>
<summary><b>Project structure</b></summary>

```text
OptimizerAi/
├── backend/                  # AI routing layer, mounted at /api/ai
│   ├── router.py             # AI endpoints
│   ├── classifier.py         # Keyword rules that pick a task type and model
│   ├── financial_context.py  # Builds the financial snapshot from the DAOs
│   ├── healthScore.py        # Health score, alerts and strengths
│   ├── agent.py              # Prompt templates per task type, proactive alerts
│   ├── ollama_client.py      # Ollama/Groq calls, model tables, per-user override
│   └── metrics.py            # Token counts and estimated cost
└── fintracker_base/
    ├── main.py               # FastAPI app: pages, auth, accounts, transactions, CSV, reports
    ├── databaseDAO/          # MySQL connection pool and data access (users, accounts, transactions)
    ├── Visuals/              # Weekly chart data, currency conversion, PDF reports
    ├── frontend/             # HTML templates and static JS/CSS
    └── requirements.txt
```

</details>

---

## Getting Started

**Prerequisites:** Python 3.10+, a running MySQL server, and [Ollama](https://ollama.com) with the models pulled (or a Groq API key instead)

```bash
ollama pull phi3:mini
ollama pull gemma3:4b
ollama pull qwen2.5:7b
ollama pull llama3
```

```bash
git clone https://github.com/singhabhiav-21/OptimizerAi.git
cd OptimizerAi
pip install -r fintracker_base/requirements.txt
# Create a .env file in the project root (see Environment Variables below)
uvicorn fintracker_base.main:app --reload
```

The app runs at **http://localhost:8000**.

The database schema is not in this repository, so create the database and the tables listed under [Database Design](#database-design) before you first run the app.

---

## Environment Variables

| Variable | Required | Description |
|---|:---:|---|
| `SECRET_KEY` | Yes | Signs session cookies. The app refuses to start without it |
| `DB_USER` | Yes | MySQL user (falls back to `MYSQL_USER`) |
| `DB_PASSWORD` | Yes | MySQL password (falls back to `MYSQL_PASSWORD`) |
| `DB_NAME` | Yes | MySQL database name (falls back to `MYSQL_DB`) |
| `DB_HOST` | | MySQL host (default `localhost`) |
| `DB_PORT` | | MySQL port (default `3306`) |
| `LLM_BACKEND` | | `ollama` or `groq` (default `ollama`) |
| `OLLAMA_BASE_URL` | | Ollama server URL (default `http://localhost:11434`) |
| `GROQ_API_KEY` | | Needed for Groq; Groq models are hidden without it |
| `CORS_ORIGINS` | | Comma-separated allowed origins (default `http://localhost:8000,http://127.0.0.1:8000`) |

<details>
<summary><b>Example <code>.env</code></b></summary>

```env
SECRET_KEY=change-me-to-a-long-random-string
DB_HOST=localhost
DB_PORT=3306
DB_USER=fintracker
DB_PASSWORD=change-me
DB_NAME=fintracker
LLM_BACKEND=ollama
OLLAMA_BASE_URL=http://localhost:11434
GROQ_API_KEY=
CORS_ORIGINS=http://localhost:8000
```

</details>

---

## Security

- **Password hashing:** new passwords are hashed with bcrypt. Older salted SHA-256 hashes are still accepted and upgraded to bcrypt on the next successful login.
- **Password rules:** at least 8 characters, with an uppercase letter, a lowercase letter, a number and a special character.
- **Sessions:** signed cookies with `https_only` and `SameSite=Lax`, valid for 24 hours. All data endpoints are scoped to the logged-in user.
- **Login rate limit:** 5 failed attempts per email lock that email out for 15 minutes.
- **CORS:** only the origins in `CORS_ORIGINS` are allowed.
- **SQL:** every query uses parameterised statements.
- **CSV upload:** extension, MIME type, filename and 5 MB size checks before parsing.

> [!NOTE]
> Session cookies are `https_only`, so logging in over plain `http://localhost` may not keep you signed in in every browser; serve the app over HTTPS outside local testing. The login rate limit is held in memory, so it resets on restart and isn't shared between workers.

---

## API Reference

All endpoints except registration, login and exchange rates need a logged-in session.

<details>
<summary><b>Auth and user</b></summary>

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/register` | Create a user |
| `POST` | `/login` | Log in and start a session |
| `POST` | `/logout` | End the session |
| `GET` | `/auth/status` | Check whether the session is logged in |
| `GET` | `/me` | Current user's id and email |
| `PUT` | `/update-user` | Change name or email |
| `PUT` | `/update-password` | Change password (needs the old password) |

</details>

<details>
<summary><b>Accounts</b></summary>

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/accounts` | List your accounts |
| `GET` | `/accounts/{account_id}` | Get one account |
| `POST` | `/accounts` | Create an account |
| `PUT` | `/accounts/{account_id}` | Update an account |
| `DELETE` | `/accounts/{account_id}` | Delete an account (needs your password in the body) |

</details>

<details>
<summary><b>Transactions and import</b></summary>

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/transactions` | List your transactions |
| `GET` | `/transactions/{transaction_id}` | Get one transaction |
| `POST` | `/transactions` | Create a transaction |
| `PUT` | `/transactions/{transaction_id}` | Update a transaction |
| `DELETE` | `/transactions/{transaction_id}` | Delete a transaction |
| `POST` | `/import-csv` | Import transactions from a CSV file |

</details>

<details>
<summary><b>Charts and currency</b></summary>

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/weekly-chart?weeks=8&base_currency=USD` | Weekly income and expense totals |
| `GET` | `/api/currency/dashboard?base_currency=USD` | Dashboard totals with balances converted |
| `GET` | `/api/currency/accounts/converted?base_currency=USD` | Accounts converted to a base currency |
| `GET` | `/api/currency/rates?base_currency=USD` | Current exchange rates (no login needed) |

</details>

<details>
<summary><b>Reports</b></summary>

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/reports` | List your generated reports |
| `POST` | `/api/reports/generate` | Generate a report for a month (`YYYY-MM`) |
| `GET` | `/api/reports/{report_id}` | Report details |
| `GET` | `/api/reports/download?month=YYYY-MM` | Download the PDF, regenerating it if missing |
| `DELETE` | `/api/reports/{report_id}` | Delete a report |

</details>

<details>
<summary><b>AI (<code>/api/ai</code>)</b></summary>

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/ai/analyze` | Answer a question; returns the answer, routing decision, health score, tokens and latency |
| `POST` | `/api/ai/analyze/stream` | Same, streamed as Server-Sent Events (`meta`, `token`, `error`, `done`) |
| `POST` | `/api/ai/classify` | Show which task type and model a question would be routed to |
| `GET` | `/api/ai/health-score` | Health score, sub-scores, alerts and a financial snapshot |
| `GET` | `/api/ai/models` | Available Ollama and Groq models and your current choice |
| `POST` | `/api/ai/model-preference` | Pin a model for your session, or send `null` for automatic routing |
| `GET` | `/api/ai/status` | Whether Ollama is reachable and Groq is configured |

</details>

<details>
<summary><b>Pages</b></summary>

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Login and registration page |
| `GET` | `/dashboard` | Dashboard |
| `GET` | `/accounts.html` | Accounts page |
| `GET` | `/transactions.html` | Transactions page |
| `GET` | `/import.html` | CSV import page |
| `GET` | `/reports.html` | Reports page |
| `GET` | `/ai` | AI advisor page |

</details>

---

## Database Design

| Table | Purpose |
|---|---|
| **users** | `user_id`, `name`, `email`, `password` (bcrypt or legacy `salt:sha256` hash) |
| **account** | `account_id`, `user_id`, `account_name`, `account_type`, `account_balance`, `currency`, `platform_name` |
| **transactions** | `transaction_id`, `user_id`, `category_id`, `name`, `amount`, `description`, `transaction_date`, `balance`, `transaction_hash` (for duplicate detection), `created_at` |
| **category** | `category_id`, `user_id`, `name`, `type`, `created_at`, `updated_on` |
| **reports** | `report_id`, `user_id`, `report_month`, `total_spending`, `transaction_count`, `generated_at` |

These columns come from the queries in the DAOs. No schema file is included, so column types and constraints are up to you. The CSV importer assigns imported rows to `category_id` 1, so that category must exist.

---

## Testing

Unit tests for the user, account, transaction and CSV import DAOs are in `fintracker_base/databaseDAO/test/`. They use `unittest` with mocks, and there is no CI workflow.

```bash
python -m pytest fintracker_base/databaseDAO/test
```

> [!WARNING]
> The tests currently fail to collect: they import from `financial_Tracker`, the package's old name. Change those imports to `fintracker_base` before running them.

---

## Known Limitations

- No database schema or migrations are included.
- The test suite needs its imports updated before it runs, and the AI layer has no tests.
- The classifier is keyword-based, and the routing explanations it returns are fixed text, not measurements.
- Income and expense totals in the AI context are not currency-converted (only account balances are).
- Any positive amount counts as income, and a "recurring charge" is any description seen in two or more months.
- Imported CSV rows all go to one default category.

---

## Roadmap

- [ ] Add-money and account-to-account transfer endpoints (written, but commented out in `main.py`)
- [ ] Monthly category budgets (drafted in `BudgetMonitor.py`, not wired up)
- [ ] Commit the database schema
- [x] Multi-model routing across Ollama and Groq with per-user model choice
- [x] Streaming AI responses
- [x] bcrypt password hashing with automatic upgrade of old hashes

---

<div align="center">

Built by [Abhinav Singh](https://github.com/singhabhiav-21)

</div>
