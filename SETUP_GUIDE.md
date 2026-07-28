# Setup Guide — From a Completely Empty Machine

This assumes you have nothing installed yet. Follow in order. Estimated time: 45–75 min.

## 0. What you're building
- **Frontend**: React + Redux (Vite), two-panel UI — complaint form + AI copilot.
- **Backend**: FastAPI serving REST endpoints.
- **AI**: LangGraph workflow calling Groq (`gemma2-9b-it` for extraction, `llama-3.3-70b-versatile` for reasoning).
- **DB**: Postgres storing saved complaints.

---

## 1. Install prerequisites

### Node.js (v18+)
- Download from https://nodejs.org (LTS version). Verify: `node -v` and `npm -v`.

### Python (3.11+)
- Download from https://www.python.org/downloads/. Verify: `python3 --version`.

### PostgreSQL
- Easiest: install **Postgres.app** (Mac) or the official installer (Windows/Linux) from https://www.postgresql.org/download/.
- Alternative (recommended if you have Docker): skip installing Postgres directly and run:
  ```bash
  docker run --name aivoa-postgres -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres:16
  ```

### Create the database
Using `psql` or a GUI tool (pgAdmin / TablePlus):
```sql
CREATE DATABASE aivoa_complaints;
```

---

## 2. Get a Groq API key
1. Go to https://console.groq.com and sign up (free).
2. Go to **API Keys** → **Create API Key**. Copy it — you won't see it again.
3. Confirm the model names still match what's mandated in the assignment at
   https://console.groq.com/docs/models (`gemma2-9b-it`, `llama-3.3-70b-versatile`).

---

## 3. Backend setup

```bash
cd backend
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
```

Edit `.env` and fill in:
```
GROQ_API_KEY=<your real key>
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/aivoa_complaints
```
(adjust user/password/port if your Postgres setup differs)

Run the server:
```bash
uvicorn app.main:app --reload --port 8000
```
- Tables are auto-created on startup (`Base.metadata.create_all`).
- Visit http://localhost:8000/docs to see the interactive API docs (Swagger UI) — use this
  to sanity-check `/api/ai/extract` and `/api/complaints/` directly before touching the frontend.
- Health check: http://localhost:8000/api/health should return `{"status": "ok"}`.

**Common issues:**
- `psycopg2` fails to install → make sure you're using `psycopg2-binary` (already in requirements.txt), and on Mac you may need `brew install postgresql` first for build headers.
- `GROQ_API_KEY` errors at request time → double check `.env` is in the `backend/` folder (same level as `requirements.txt`), not inside `app/`.

---

## 4. Frontend setup

In a second terminal:
```bash
cd frontend
npm install
npm run dev
```
Open http://localhost:5173. The Vite dev server proxies `/api/*` calls to `localhost:8000` (see `vite.config.js`), so the backend must be running first.

---

## 5. Try the end-to-end flow
1. Open http://localhost:5173.
2. In the right panel, paste the contents of `sample_data/sample_complaint_email.txt`
   (or drag-and-drop the `.txt` file itself) and click **Analyze Pasted Text**.
3. Watch the extraction progress bar, then check that the left form populates:
   source, customer, product, batch, dates, complaint type, description, severity/priority.
4. Read the AI assistant's message about missing fields / duplicates.
5. Try asking a question in the "Ask me anything about this complaint..." box.
6. Click **Save Complaint** — check it appears via `GET http://localhost:8000/api/complaints/`.
7. Submit the same email again — the duplicate-detection node should flag it against the first save.

---

## 6. Preparing your demo video
Per the assignment, you need 2 videos (5–10 min each) covering:
- Live walkthrough of every implemented feature (upload → extraction → form fill → save → bonus AI features).
- A code walkthrough: frontend component → API call → FastAPI route → LangGraph node → Groq call → response → Redux state → form re-render.

A suggested walkthrough order that matches this codebase:
`AICopilot.jsx` (upload/paste) → `complaintSlice.js` (`extractComplaint` thunk) →
`routers/ai.py` (`/api/ai/extract`) → `ai/graph.py` (LangGraph nodes) →
`ai/prompts.py` (what each node asks Groq) → back to `complaintSlice.js` reducer →
`ComplaintForm.jsx` (rendering) → `routers/complaints.py` (save).

---

## 7. Things worth customizing before submission
- Add 2–3 more sample complaints (PDF/DOCX/EML) with varying completeness so the
  "missing fields" and "duplicate detection" behaviors are visibly demoed.
- Consider tightening the risk-classification prompt with 1–2 worked examples (few-shot)
  if the model's severity/priority calls feel inconsistent — see `ai/prompts.py`.
- The extraction progress bar currently jumps 10% → 100% (no real streaming). If you want a
  more granular animation, you can fake incremental progress client-side while the request
  is in flight, or restructure the backend to stream partial LangGraph state.
