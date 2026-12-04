# AutoGuard — Smart Subscription & Auto-Pay Tracker

AutoGuard is a web-based subscription tracking and personal-finance dashboard that helps users organize recurring subscriptions, review upcoming renewal dates, monitor recorded spending, and explore subscription-cost insights in one place.

The application includes a Flask backend, a Vanilla JavaScript frontend, and a SQLite database. It also provides three on-demand, rule-based insight agents: Subscription Monitoring, Spending Analysis, and Financial Recommendation.

> **Important:** AutoGuard is a tracking and demonstration project, not a banking or payment application. It does not execute real payments, cancel real subscriptions or bank mandates, connect to a payment gateway, or send email/SMS/push notifications. A “demo payment” is only a simulated record inside the application. Never enter card numbers, CVV, UPI PINs, banking passwords, or other sensitive financial credentials.

## Table of contents

- [Project objectives](#project-objectives)
- [Features](#features)
- [Smart Agents](#smart-agents)
- [Technology stack](#technology-stack)
- [Application architecture](#application-architecture)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Windows setup](#windows-setup)
  - [macOS and Linux setup](#macos-and-linux-setup)
- [Environment configuration](#environment-configuration)
- [Application pages](#application-pages)
- [API overview](#api-overview)
- [Database](#database)
- [Testing](#testing)
- [Security and privacy](#security-and-privacy)
- [Current limitations](#current-limitations)
- [Future enhancements](#future-enhancements)
- [Author](#author)

## Project objectives

The main objective of AutoGuard is to provide a single place to track recurring subscription expenses and their payment schedules.

The project aims to:

1. Keep subscription details and renewal dates organized.
2. Show upcoming payments so users can review them before their due dates.
3. Calculate monthly and yearly spending equivalents across different billing cycles.
4. Maintain a record of subscription changes and simulated payment activity.
5. Present spending breakdowns and useful cost observations.
6. Provide agent-based, rule-driven insights for renewal monitoring, spending analysis, and cost reviews.
7. Demonstrate full-stack development using a browser frontend, REST API, database, authentication, and automated tests.

## Features

| Module | Description |
|---|---|
| **Dashboard** | Displays monthly and yearly spending equivalents, active subscription count, upcoming payment count, nearest payment dates, and recent activity. |
| **My Subscriptions** | Add, view, edit, delete, search, and filter subscription records. |
| **Upcoming Payments** | Lists upcoming renewal dates in date order and highlights overdue, due-today, and near-due records. |
| **Payment History** | Displays recorded subscription activity and simulated payment entries, with filtering and sorting. |
| **Analytics** | Shows monthly/yearly totals, highest and lowest monthly-equivalent costs, application-wise spending, and billing-cycle breakdowns. |
| **Cancelled** | Keeps cancelled tracking records available for review. |
| **Smart Agents** | Presents insights from the three rule-based agents described below. |
| **Notifications** | Provides in-app reminders for tracked subscription renewal dates, with unread counts and read/dismiss actions. |
| **Accounts** | Supports registration, login, logout, and a clearly labelled demo experience. |
| **Theme** | Supports dark and light display themes. |
| **Demo payment workflow** | Adds a clearly marked simulated payment record and advances the tracked renewal date by one billing cycle; it does not process money. |

## Screenshots

The following screenshots show the main AutoGuard interface.

### 1. Dashboard
"C:\Users\reddy\Downloads\1..jpeg"


### 2. My Subscriptions

"C:\Users\reddy\Downloads\2..jpeg"

### 3. Upcoming Payments

"C:\Users\reddy\Downloads\3..jpeg"

### 4. Payment History

"C:\Users\reddy\Downloads\4..jpeg"
### 5. Analytics

"C:\Users\reddy\Downloads\5..jpeg"

> **Screenshot note:** Five screenshot files were available in this conversation. Add the sixth screenshot (for example, the Cancelled or Smart Agents page) to `assets/screenshots/` and include another image entry here when it is available.
### 6. For example
"C:\Users\reddy\Downloads\6..jpeg"

## Smart Agents

AutoGuard includes three deterministic, on-demand agents implemented in `backend/agents.py`. They analyze the signed-in user's active subscription records and return structured summaries, metrics, and insights for the Smart Agents page.

### 1. Subscription Monitoring Agent

**Purpose:** Track payment dates and upcoming renewals.

- Finds the nearest upcoming renewal.
- Counts active subscriptions due within seven days.
- Identifies records whose tracked payment dates have passed.
- Produces in-app review prompts for relevant dates.

### 2. Spending Analysis Agent

**Purpose:** Analyze recorded subscription expenses and billing cycles.

- Calculates monthly-equivalent and yearly-equivalent spending.
- Compares active subscriptions by monthly-equivalent cost.
- Identifies the largest monthly-equivalent subscription cost.
- Summarizes the mix of monthly, yearly, and weekly billing cycles.

### 3. Financial Recommendation Agent

**Purpose:** Suggest possible subscription-cost reviews.

- Identifies the highest monthly-equivalent subscription as a review candidate.
- Flags repeated active records with the same subscription name for manual checking.
- Encourages users to decide whether a service is still useful.

Recommendations are educational prompts based on saved records. The agents do not know actual service usage, cannot confirm duplicate billing, and do not estimate guaranteed savings or provide investment advice.

**Agent implementation note:** These are rule-based agents, not autonomous LLM agents. They run when the insights endpoint is requested; they do not continuously run in the background or take actions such as cancelling subscriptions or making payments.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Backend | Python, Flask |
| API | Flask REST endpoints, JSON, Fetch API |
| Database | SQLite |
| ORM | Flask-SQLAlchemy, SQLAlchemy |
| Authentication and security | Werkzeug password hashing, Flask sessions, CSRF protection |
| Configuration | python-dotenv |
| Cross-origin support | Flask-CORS |
| Testing | pytest |
| Optional deployment server | Gunicorn |

The frontend does not require React, Angular, Vue, Bootstrap, or a Node.js server.

## Application architecture

```text
                 User / Browser
                       |
                       v
       frontend/index.html + style.css + app.js
                       |
                Fetch API (JSON)
                Session cookie
                 CSRF token
                       |
                       v
              Flask application
                 backend/app.py
                       |
                       v
               backend/routes.py
                 /       |       \
                v        v        v
             models   agents   database
                \        |        /
                 \       |       /
                       v
                    SQLite
          backend/instance/autoguard.db
```

Flask serves the frontend and the REST API from the same origin. The browser communicates with the backend through `/api/...` endpoints. Subscription, payment, and notification records are stored in SQLite rather than browser local storage.

## Project structure

```text
autoguard/
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   ├── app.js
│   └── manus-routes.json
│
├── backend/
│   ├── __init__.py
│   ├── app.py
│   ├── config.py
│   ├── database.py
│   ├── models.py
│   ├── routes.py
│   ├── agents.py
│   ├── requirements.txt
│   └── .env.example
│
├── tests/
│   ├── __init__.py
│   └── test_api.py
│
├── scripts/
│   └── smoke_api.py
│
├── metadata/
│   └── autoguard-logo.svg
│
├── API_CONTRACT.md
├── FRONTEND_PRESERVATION.md
├── TODO.md
├── VALIDATION.md
├── Dockerfile
├── .gitignore
└── README.md
```

## Getting started

### Prerequisites

- Python 3.10 or newer (Python 3.12 is recommended).
- Visual Studio Code or another code editor.
- A modern web browser.
- Git (optional, for version control).

### Windows setup

Run the following commands in the VS Code terminal from the project root folder (the folder containing `frontend`, `backend`, and `tests`).

**1. Check Python**

```powershell
python --version
```

If `python` is not recognized, try `py --version`.

**2. Create a virtual environment**

```powershell
python -m venv venv
```

**3. Activate the virtual environment**

PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

Command Prompt:

```bat
venv\Scripts\activate
```

**4. Install dependencies**

```powershell
python -m pip install --upgrade pip
pip install -r backend/requirements.txt
```

**5. Create the environment file**

```powershell
Copy-Item backend/.env.example backend/.env
```

Generate a secret key:

```powershell
python -c "import secrets; print(secrets.token_hex(32))"
```

Open `backend/.env` and set `AUTOGUARD_SECRET_KEY` to the generated value. For local HTTP development, use the following settings (keep the generated secret value):

```dotenv
AUTOGUARD_ENV=development
AUTOGUARD_SECRET_KEY=YOUR_GENERATED_SECRET_KEY
AUTOGUARD_COOKIE_SECURE=false
AUTOGUARD_COOKIE_SAMESITE=Lax
AUTOGUARD_TRUSTED_ORIGINS=http://127.0.0.1:5000,http://localhost:5000
HOST=127.0.0.1
PORT=5000
```

Do not commit `backend/.env` or share your secret key.

**6. Initialize the database and demo data**

```powershell
python backend/app.py --init-db
```

This creates the database tables and initializes the demo data if it has not already been created. It is safe to run during initial setup; it does not intentionally duplicate the seed records.

**7. Start the application**

```powershell
python backend/app.py
```

**8. Open AutoGuard**

Visit:

```text
http://127.0.0.1:5000/
```

Keep the terminal running while using the website. Use the **Explore demo** option to enter the demo experience, or use **Create account** to register an account. Stop the server with `Ctrl + C`.

> Opening `frontend/index.html` directly does not start the Flask backend. Start the backend first and use the Flask URL above.

### macOS and Linux setup

From the project root:

```bash
python3 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
pip install -r backend/requirements.txt
cp backend/.env.example backend/.env
python -c "import secrets; print(secrets.token_hex(32))"
```

Add the generated value to `AUTOGUARD_SECRET_KEY` in `backend/.env`, then initialize and run:

```bash
python backend/app.py --init-db
python backend/app.py
```

Open `http://127.0.0.1:5000/` in your browser.

## Environment configuration

The backend reads configuration from `backend/.env`.

| Variable | Purpose |
|---|---|
| `AUTOGUARD_ENV` | Application environment, such as `development` or `production`. |
| `AUTOGUARD_SECRET_KEY` | Secret used to sign application sessions. Set a strong private value. |
| `AUTOGUARD_DATABASE_URL` | Optional SQLAlchemy database URL. The default is the local SQLite database. |
| `AUTOGUARD_COOKIE_SECURE` | Set to `false` for local HTTP; use `true` when deployed over HTTPS. |
| `AUTOGUARD_COOKIE_SAMESITE` | Session cookie SameSite policy. |
| `AUTOGUARD_TRUSTED_ORIGINS` | Comma-separated trusted frontend origins. |
| `DEMO_PASSWORD` | Optional password for the default demo account during its initial creation. |
| `HOST` | Local server host; defaults to `127.0.0.1`. |
| `PORT` | Local server port; defaults to `5000`. |

For production, configure a strong secret, HTTPS, secure cookies, and an appropriate database URL. Do not use development settings for a public deployment.

## Application pages

| Page | Route |
|---|---|
| Dashboard | `/` |
| My Subscriptions | `/subscriptions` |
| Upcoming Payments | `/upcoming-payments` |
| Payment History | `/payment-history` |
| Analytics | `/analytics` |
| Cancelled | `/cancelled` |
| Smart Agents | `/insights` |
| Notifications | `/notifications` |
| Login | `/login` |
| Register | `/register` |

## API overview

The API is served under `/api`. Requests use JSON, and authenticated browser requests use the session cookie and CSRF token.

Main API groups include:

- **Authentication:** registration, login, logout, current-user session, demo entry, and CSRF token.
- **Subscriptions:** list, create, view, update, delete, cancel, renew, and record a simulated payment.
- **Dashboard:** subscription totals, upcoming payment count, upcoming records, and recent activity.
- **Payments:** payment/activity history with filtering and sorting.
- **Analytics:** spending totals, subscription cost breakdown, and billing-cycle summaries.
- **Notifications:** list reminders, mark a reminder as read, and mark all as read.
- **Insights:** retrieve the three agents' structured summaries, metrics, and recommendations.
- **Health:** check backend and database availability.

For request and response formats, validation rules, and endpoint details, see [`API_CONTRACT.md`](API_CONTRACT.md).

## Database

AutoGuard uses SQLite with SQLAlchemy models. The local database is created at:

```text
backend/instance/autoguard.db
```

The database stores user accounts, subscription records, payment/activity records, and in-app notifications. Each user's records are associated with that user's account, and the backend checks record ownership when handling authenticated requests.

## Testing

Install the project dependencies first, activate the virtual environment, and run the backend tests from the project root:

```powershell
python -m pytest
```

The test suite is located in `tests/test_api.py`.

A lightweight API smoke-check script is also included:

```powershell
python scripts/smoke_api.py
```

Run the application locally before using the smoke-check script if it expects a running server. See `VALIDATION.md` for the project's validation notes.

## Security and privacy

- Passwords are stored as password hashes, not as plain-text passwords.
- Authenticated sessions use HTTP-only cookies.
- State-changing API requests use CSRF protection.
- Subscription and payment records are scoped to the authenticated user.
- API responses are configured not to cache sensitive account data.
- The application does not request bank login credentials, card numbers, CVV, or UPI PINs.
- Keep `.env`, generated secret-key files, database files, and personal data out of public source control.
- Use HTTPS and secure cookie settings when deploying publicly.

This project is a personal subscription-record tracker. Its stored records are user-entered tracking information and should not be treated as verified bank statements or proof of payment.

## Current limitations

- No real bank, UPI, card, or payment-gateway integration.
- No real subscription cancellation or mandate management.
- No email, SMS, push, or operating-system notifications.
- In-app reminder generation occurs during application/API use; there is no separate background scheduler.
- The three insight agents are deterministic and rule-based, not LLM-powered autonomous agents.
- Agent recommendations are based only on the subscription information recorded in AutoGuard; they cannot infer actual usage or whether a service is essential.

## Future enhancements

Possible future improvements include:

1. Add an optional LLM-powered assistant with clear boundaries and explanations.
2. Add a background scheduler for checking upcoming renewal dates.
3. Add opt-in email or push reminders through a properly configured notification service.
4. Add richer analytics, monthly spending trends, and downloadable reports.
5. Add configurable budgets and spending alerts.
6. Add agent activity logs and explanations showing which records informed each insight.
7. Add deployment automation, monitoring, and additional integration tests.
8. Improve accessibility and responsive behavior across more screen sizes.

Any future payment or financial integrations would require appropriate security, consent, compliance, and provider support.

## Author

**Kiranmayi Reddy**

- GitHub: [rkiranmayisai](https://github.com/rkiranmayisai)
- Portfolio: [Personal Portfolio](https://rkiranmayisai.github.io/portfolio/)
- LeetCode: [rkiranmayisai](https://leetcode.com/u/rkiranmayisai/)

---

If you find this project useful, feel free to explore the code, report issues, or suggest improvements.
