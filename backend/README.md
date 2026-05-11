# Sentinel — Backend

FastAPI application for payroll ingestion, ML scoring, and Squad payment orchestration.

## Prerequisites

- Python 3.11
- PostgreSQL 15 and Redis 7 running (see root `docker-compose.yml`)

## Install

```bash
python -m venv venv
source venv/bin/activate     # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Environment Variables

Copy the root `.env.example` to `.env` at the project root and fill in your values:

```env
DATABASE_URL=postgresql://sentinel:sentinel@localhost:5432/sentinel_db
REDIS_URL=redis://localhost:6379
SQUAD_SECRET_KEY=your_sandbox_key_here
SQUAD_BASE_URL=https://sandbox-api-d.squadco.com
SQUAD_WEBHOOK_SECRET=your_webhook_secret_here
```

## Run Migrations

```bash
alembic upgrade head
```

## Generate Synthetic Data

Generates a 500-worker payroll dataset with 50 seeded ghost workers for model training:

```bash
python ml/generate_data.py
```

Output is written to `ml/seed/` (git-ignored).

## Train the Model

Trains the Isolation Forest on the generated dataset and saves the model artifact:

```bash
python ml/train.py
```

## Run the API

```bash
uvicorn app.main:app --reload --port 8000
```

API runs at `http://localhost:8000`  
Interactive docs at `http://localhost:8000/docs`
