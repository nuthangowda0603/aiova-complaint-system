# AIVOA — AI-Powered Customer Complaint Management System

Round 1 Full Stack Developer Assessment submission scaffold: a pharmaceutical API/FDF
customer complaint intake system with an AI copilot that extracts structured fields from
uploaded/pasted complaints, checks completeness, classifies risk, summarizes, and flags
possible duplicates.

## Stack
- **Frontend**: React + Redux Toolkit (Vite), Google Inter font
- **Backend**: FastAPI
- **AI orchestration**: LangGraph
- **LLMs**: Groq — `gemma2-9b-it` (extraction/completeness/summary), `llama-3.3-70b-versatile` (risk + duplicate reasoning)
- **Database**: PostgreSQL

## Quick start
See **[SETUP_GUIDE.md](./SETUP_GUIDE.md)** for full from-scratch instructions (installing
Node/Python/Postgres, getting a Groq key, running both servers, and a step-by-step demo script).

Short version, once prerequisites are installed:
```bash
# Terminal 1 — backend
cd backend
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # then fill in GROQ_API_KEY and DATABASE_URL
uvicorn app.main:app --reload --port 8000

# Terminal 2 — frontend
cd frontend
npm install
npm run dev
```
Visit http://localhost:5173.

## How it works
See **[ARCHITECTURE.md](./ARCHITECTURE.md)** for the LangGraph workflow diagram, why it's
structured as a graph rather than one prompt, and what's implemented vs. left as an extension
for the optional bonus features.

## Project layout
```
backend/
  app/
    main.py            FastAPI app, CORS, startup table creation
    config.py           env-based settings
    database.py          SQLAlchemy engine/session
    models.py             Complaint table
    schemas.py             Pydantic request/response models
    routers/
      complaints.py        CRUD for saved complaints
      ai.py                  /api/ai/extract and /api/ai/chat
    ai/
      graph.py                LangGraph workflow (the core AI logic)
      prompts.py                system prompts per node
      groq_client.py             Groq API wrapper + JSON parsing
      document_parser.py          PDF/DOCX/EML/TXT -> plain text
frontend/
  src/
    App.jsx               two-panel layout
    components/
      ComplaintForm.jsx      the Log Customer Complaint form
      AICopilot.jsx             upload/paste/chat panel
    store/
      complaintSlice.js          Redux state + async thunks
    api/client.js                 axios instance
    styles/global.css               visual styling
sample_data/
  sample_complaint_email.txt   for testing the extraction flow
```

## Status
This is a working scaffold, not a finished product — see the "Not implemented" section of
ARCHITECTURE.md for what's intentionally left for you to build out (e.g. CAPA recommendation,
smarter duplicate pre-filtering) so you can genuinely explain and extend it in the interview,
per the assignment's requirement that you understand the code rather than just paste it in.
