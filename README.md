# Influence Trading House

**An automatic trade journal for MetaTrader 5.** Connect MT5 once and every trade you open or close is saved for you. ITH then shows you which of your strategies really makes money.

![CI](https://github.com/MairoPedroIsaac/influence-trading-house/actions/workflows/ci.yml/badge.svg)
![Django](https://img.shields.io/badge/Django-5.2-092E20?logo=django&logoColor=white)
![React](https://img.shields.io/badge/React-19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

<p>
  <img src="docs/screenshots/home-laptop.webp" alt="ITH home page on a laptop" width="74%" />
  <img src="docs/screenshots/home-phone.webp" alt="ITH home page on a phone" width="22%" />
</p>

---

## Why I built it

I have traded forex for six years. Writing every trade down by hand was slow and stressful, and I kept skipping it, so I never really knew which of my setups were working. ITH fixes that. MetaTrader 5 sends each trade to ITH by itself, and ITH keeps the numbers for every strategy apart.

It is also my cloud engineering project. The app runs locally today, and the next phase puts it on AWS with Terraform (see [Roadmap](#roadmap)).

---

## What it does

| Feature | Status |
|---|---|
| **Automatic journal.** MT5 sends every opened and closed trade to ITH. No typing. | Live |
| **Stats for every strategy.** Win rate, profit and average risk to reward per strategy. | Live |
| **Manual journal.** Add, edit and close trades by hand when you need to. | Live |
| **Accounts.** Email and Google sign in, password reset, profile photo. Each user only sees their own data. | Live |
| **Strategy alerts.** BTMM indicator sends setups with entry, stop loss, take profit and lot size. | Indicator built, alerts in the app planned |
| **Expert Advisors.** EAs that trade a strategy's rules with risk limits. | In testing on demo |

<p>
  <img src="docs/screenshots/journal-laptop.webp" alt="Trade journal with trades synced from MT5" width="74%" />
  <img src="docs/screenshots/journal-phone.webp" alt="Trade journal on a phone" width="22%" />
</p>

---

## How MT5 sync works

```mermaid
sequenceDiagram
    participant MT5 as MetaTrader 5 (ITH Reporter EA)
    participant API as ITH API (Django)
    participant DB as PostgreSQL
    participant Web as ITH website (React)

    MT5->>API: POST /api/v1/mt5/trades/ with header X-ITH-Key
    API->>API: Hash the key (SHA-256) and find its owner
    API->>DB: Save the trade, or update it if the ticket already exists
    API-->>MT5: 200 OK
    Web->>API: GET the journal and strategy stats (JWT)
    API-->>Web: Only this user's trades
```

1. In ITH, the user makes a private MT5 key on the Profile page. ITH stores only a SHA-256 hash of it, never the key itself.
2. The user adds `ITH_Reporter.mq5` to one MT5 chart and pastes the key. One chart reports every trade on the account.
3. Every time a trade opens or closes, the Reporter sends it to the API. Trades are matched by their MT5 ticket, so sending the same trade twice never makes a duplicate.

**Security:** keys are hashed and can be replaced at any time (a new key cancels the old one), each key only writes to its owner's journal, and the sync endpoint is rate limited to 120 requests a minute.

<img src="docs/screenshots/connect-mt5-laptop.webp" alt="Connect MT5 steps on the Profile page" width="74%" />

---

## Tech stack

| Part | Tools |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS v4, React Router |
| Backend | Django 5.2, Django REST Framework, SimpleJWT, Google sign in |
| Database | PostgreSQL 16 |
| File storage | S3 API (RustFS locally, Amazon S3 on AWS) |
| Trading | MQL5: the ITH Reporter EA (sends trades from MT5 to the API) |
| DevOps | Docker Compose, GitHub Actions CI (tests, migrations check, lint, build) |
| Cloud (next) | AWS, Terraform |

---

## Run it locally

You need Docker Desktop, Python 3.12 or newer, and Node 22.

```bash
# 1. Database and file storage
cp .env.example .env            # then fill in your own values
docker compose up -d

# 2. Backend
cd backend
cp .env.example .env            # then fill in your own values
python -m venv venv
source venv/Scripts/activate    # Windows Git Bash. On Mac or Linux: source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver      # http://127.0.0.1:8000

# 3. Frontend (new terminal)
cd frontend
npm install
npm run dev                     # http://localhost:5173
```

Run the backend tests with `python manage.py test`.

**MT5 sync on your machine:** in MT5 go to Tools > Options > Expert Advisors, tick "Allow WebRequest for listed URL" and add `http://127.0.0.1:8000`. Then follow the Connect MT5 steps on your Profile page.

---

## Project structure

```
influence-trading-house/
├── backend/            Django API
│   ├── apps/users/     accounts, Google sign in, profile photos
│   └── apps/journal/   trades, strategies, MT5 keys and sync
├── frontend/           React website
├── mql5/               ITH_Reporter.mq5 (sends MT5 trades to the API)
├── docker-compose.yml  PostgreSQL and S3 storage for local work
└── .github/workflows/  CI
```

---

## Roadmap

**Next: AWS (coming next)**

| Running locally now | On AWS |
|---|---|
| Django dev server | Docker container on ECS Fargate |
| PostgreSQL in Docker | Amazon RDS in a private subnet |
| RustFS storage | Amazon S3 |
| React dev server | S3 and CloudFront |
| `.env` files | AWS Secrets Manager |
| Emails printed in the console | Amazon SES |

The AWS build will follow these rules:

1. Everything in Terraform. Nothing clicked by hand, and the whole setup can be destroyed and rebuilt with one command.
2. The database sits in a private network the internet cannot reach.
3. HTTPS with a real domain.
4. No passwords in code or on servers. Secrets live in AWS Secrets Manager.
5. GitHub Actions deploys with OIDC, so no AWS keys are stored in GitHub.
6. Logs and alerts in CloudWatch.
7. A cost alarm that emails before money is spent.
8. An architecture diagram in this README, with the reason for each choice.

**After AWS**

- Strategy alerts sent from the app to your phone
- A mobile app (React Native)
- EAs that pass demo testing

---

## Disclaimer

ITH is a journaling and analytics tool, not financial advice. Trading carries risk. Past results do not promise future results.

## Author

**Mairo Pedro Isaac** · [mairopedro.com](https://mairopedro.com) · [mairopedroisaac@gmail.com](mailto:mairopedroisaac@gmail.com)
