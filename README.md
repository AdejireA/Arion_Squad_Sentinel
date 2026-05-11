# Sentinel

> AI-powered payroll fraud detection and verified payment release system for Nigerian state governments.

Built for **Squad Hackathon 3.0 — Challenge 01: Proof of Life**  
Team **Arion**

---

## The Problem

Nigerian state governments lose an estimated ₦200 billion annually to ghost workers — employees on government payrolls who do not exist, are deceased, or have long since left service. Payroll processing is manual, siloed, and has no intelligent verification layer between data entry and payment disbursement.

## The Solution

Sentinel analyzes payroll records using machine learning to generate a **trust score (0–100)** for every worker. That score directly controls whether a salary payment fires through **Squad's Transfer API** or is blocked pending HR review.

- Score **≥ 75** → Squad Transfer API fires, worker is paid
- Score **50–74** → Payment held, HR officer notified for manual review  
- Score **< 50** → Payment blocked, reason codes generated, flagged for audit

The AI doesn't just detect fraud — it enforces the consequence automatically.

---

## Features

- **CSV Payroll Upload** — HR officer uploads a payroll batch, analysis runs automatically
- **AI Trust Scoring** — Isolation Forest model scores every worker with explainable reason codes
- **Conditional Payment Release** — Squad Transfer API gated by trust score
- **Squad Virtual Accounts** — every verified worker has an identity-linked payment account
- **Webhook Confirmation** — Squad payment events feed back into the model in real time
- **HR Dashboard** — real-time worker table, score badges, payment status, audit log

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14, Tailwind CSS |
| Backend | FastAPI (Python 3.11) |
| Database | PostgreSQL 15 |
| Cache | Redis 7 |
| ML | scikit-learn (Isolation Forest) |
| Payments | Squad API |
| Containers | Docker + Docker Compose |

---

## Squad APIs Used

| API | Role |
|---|---|
| Virtual Accounts | Creates identity-linked account per verified worker |
| Transfer API | Executes salary disbursement for trust score ≥ 75 |
| Webhooks | Confirms payments, feeds back into ML model |

---

## Project Structure

```
sentinel/
├── frontend/               # Next.js dashboard
│   ├── app/                # Pages (App Router)
│   ├── components/         # UI components
│   ├── lib/                # API client
│   └── README.md
├── backend/                # FastAPI application
│   ├── app/
│   │   ├── main.py         # App entrypoint
│   │   ├── routers/        # Route handlers
│   │   ├── services/       # Business logic + Squad integration
│   │   ├── models.py       # SQLAlchemy ORM models
│   │   └── schemas.py      # Pydantic schemas
│   ├── ml/
│   │   ├── generate_data.py  # Synthetic dataset generator
│   │   ├── train.py          # Model training script
│   │   └── seed/             # Generated datasets (git-ignored)
│   ├── requirements.txt
│   └── README.md
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## Getting Started

### Prerequisites

- Node.js >= 18
- Python 3.11
- Docker Desktop
- A Squad sandbox account — [sandbox.squadco.com](https://sandbox.squadco.com)

---

### 1. Clone the repo

```bash
git clone https://github.com/yourusername/sentinel.git
cd sentinel
```

---

### 2. Set up environment variables

```bash
cp .env.example .env
```

Fill in your values:

```env
DATABASE_URL=postgresql://sentinel:sentinel@localhost:5432/sentinel_db
REDIS_URL=redis://localhost:6379
SQUAD_SECRET_KEY=your_sandbox_key_here
SQUAD_BASE_URL=https://sandbox-api-d.squadco.com
SQUAD_WEBHOOK_SECRET=your_webhook_secret_here
```

---

### 3. Start the database and Redis

```bash
docker-compose up -d
```

---

### 4. Set up the backend

```bash
cd backend
python -m venv venv
source venv/bin/activate       # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Run database migrations
alembic upgrade head

# Generate synthetic payroll dataset (500 workers, 50 ghost seeds)
python ml/generate_data.py

# Train the Isolation Forest model
python ml/train.py

# Start the API server
uvicorn app.main:app --reload --port 8000
```

API runs at `http://localhost:8000`  
Docs at `http://localhost:8000/docs`

---

### 5. Set up the frontend

```bash
cd frontend
npm install
cp .env.local.example .env.local
# Set NEXT_PUBLIC_API_URL=http://localhost:8000
npm run dev
```

Dashboard runs at `http://localhost:3000`

---

### 6. Webhook setup (local development)

Squad webhooks cannot reach localhost directly. Use ngrok:

```bash
ngrok http 8000
# Copy the https://xxxx.ngrok.io URL
# Register https://xxxx.ngrok.io/webhooks/squad in your Squad sandbox dashboard
```

---

## How It Works

```
HR uploads payroll CSV
        ↓
Feature engineering runs on every worker record
        ↓
Isolation Forest model generates trust score (0–100)
        ↓
Score ≥ 75 → Squad Transfer API fires → Worker paid
Score 50–74 → Payment held → HR review triggered
Score < 50  → Payment blocked → Reason codes generated
        ↓
Squad webhook confirms payment
        ↓
Audit log updated → Model fed positive signal
```

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/payroll/upload` | Upload and analyze a payroll CSV |
| GET | `/api/v1/payroll/{batch_id}/results` | Get scored results for a batch |
| POST | `/api/v1/payroll/{batch_id}/process` | Trigger payment release for verified workers |
| POST | `/api/v1/workers/register` | Register a worker and create Squad virtual account |
| GET | `/api/v1/workers/{worker_id}` | Get worker profile and trust score history |
| POST | `/webhooks/squad` | Squad webhook listener |
| GET | `/api/v1/audit` | Paginated audit log |

---

## The ML Model

Sentinel uses an **Isolation Forest** — an unsupervised anomaly detection algorithm that does not require labelled fraud data to train.

**Features used per worker:**

| Feature | What it detects |
|---|---|
| `bvn_duplicate_flag` | Same BVN appearing across multiple records |
| `salary_grade_zscore` | Salary far above grade-level average |
| `account_sharing_count` | Multiple workers sharing one bank account |
| `attendance_missing` | No attendance record in current pay period |
| `age_grade_mismatch` | Grade level inconsistent with worker age |
| `tenure_anomaly` | Service years exceed what is possible given age |

**Trust score thresholds:**

| Score | Status | Action |
|---|---|---|
| 75–100 | Verified | Squad Transfer fires automatically |
| 50–74 | Grey Zone | Payment held, HR review required |
| 0–49 | Flagged | Payment blocked, reason codes generated |

---

## Environment Variables Reference

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `REDIS_URL` | Redis connection string |
| `SQUAD_SECRET_KEY` | Squad API secret key (sandbox or live) |
| `SQUAD_BASE_URL` | Squad API base URL |
| `SQUAD_WEBHOOK_SECRET` | Secret for verifying Squad webhook signatures |

---

## Team Arion

Built for Squad Hackathon 3.0 — May 2025

| Name | Role |
|---|---|
| [Your Name] | Project Manager |
| Pere | Frontend + ML Engineer |
| Ayooluwa | Backend Engineer |

---

## Licence

MIT
