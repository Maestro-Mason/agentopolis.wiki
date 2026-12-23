# Running locally

## Requirements

- Python 3.12
- Node.js 20+ for frontend development
- No GPU required

## Backend

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn backend.app:app --reload --host 0.0.0.0 --port 8181
```

## Frontend development

```bash
cd frontend
npm install
npm run dev
```

The production frontend is served by FastAPI from `frontend/dist`. Keep `.env` local and use `.env.example` as the safe template.

## Checks

`curl http://127.0.0.1:8181/health` should return a JSON health response.

For the live map, open the root URL and allow the page to refresh state from the backend.