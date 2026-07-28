# Architecture Notes

## Why a QMS Customer Complaint module looks like this
In a pharmaceutical Quality Management System, a customer complaint record for API/FDF
products exists to: (1) capture what happened and to which batch, (2) assess whether it's
a safety/quality-critical signal requiring escalation (e.g. to CAPA or a recall evaluation),
and (3) track it to closure with an auditable trail. That's why the form is organized around
origin → product/batch identity → complaint detail → risk triage: it mirrors how a real QA
reviewer would need to read it.

## Request flow
```
Frontend (React/Redux)
  -> AICopilot.jsx: user pastes text or uploads a file
  -> dispatch(extractComplaint) thunk
  -> POST /api/ai/extract  (FastAPI)
       -> document_parser.py turns PDF/DOCX/EML/TXT into plain text
       -> graph.py: run_extraction_workflow(raw_text, existing_complaints)
            LangGraph state machine:
              extract_fields -> check_completeness -> classify_risk -> summarize -> check_duplicates -> END
       -> each node calls Groq (gemma2-9b-it for extraction/completeness/summary,
          llama-3.3-70b-versatile for the two reasoning-heavy nodes: risk + duplicates)
  <- ExtractResponse JSON
  -> Redux reducer merges extracted_fields into form state, stores missing_fields /
     risk / summary / duplicates
  -> ComplaintForm.jsx re-renders with populated fields + inline warnings
  -> user reviews/edits -> Save Complaint -> POST /api/complaints/ -> Postgres
```

## Why LangGraph (not a single prompt)
A single mega-prompt asking for extraction + completeness + risk + summary + duplicates in
one shot is fragile: if the model gets one section wrong, JSON parsing for everything else
breaks too, and you can't reuse different models per step. Splitting into nodes means:
- Each node has a narrow, testable responsibility with its own prompt (`ai/prompts.py`).
- You can route different steps to different models (fast/cheap model for structured
  extraction, the larger reasoning model for risk classification and duplicate judgment).
- It's straightforward to add new bonus nodes (e.g. CAPA recommendation) as an additional
  node/edge without touching the rest of the graph.
- If you want a human-in-the-loop review step later (e.g. pause before auto-save), LangGraph's
  checkpointing supports that where a single prompt call wouldn't.

## Bonus features — what's implemented vs. what's stubbed for you to extend
Implemented in this scaffold:
- **Complaint Completeness Checker** — `check_completeness_node`, surfaced as the amber dot
  next to missing field labels in `ComplaintForm.jsx`.
- **AI Risk Classification** — `classify_risk_node`, populates Initial Severity + a rationale
  banner.
- **Complaint Summary** — `summarize_node`, available via `ExtractResponse.summary` (not yet
  rendered in the UI — easy to add as a card above the form).
- **Duplicate Complaint Detection** — `check_duplicates_node`, compares the new complaint
  against the 25 most recent saved complaints and returns a similarity score + reason.

Not implemented (left as extensions, since the assignment marks bonus features as optional
and you may not have time for all of them):
- **CAPA Recommendation** — would be a new node after `classify_risk_node`, prompting for a
  suggested Corrective and Preventive Action based on complaint_type + risk classification.
  Wire it into `ComplaintState`, add a prompt in `prompts.py`, add the node + edge in `graph.py`,
  and surface it in `ExtractResponse` / the UI the same way `summary` is handled.
- Duplicate detection here is LLM-judgment based on recent complaints only (last 25), which is
  fine for a demo but won't scale — a production version would first narrow candidates with a
  cheap filter (same product + batch, or pgvector embedding similarity) before asking the LLM
  to judge the shortlist.

## Data model
See `backend/app/models.py`. One `complaints` table holds both the human-entered/AI-extracted
fields and the AI-derived metadata (`ai_summary`, `ai_risk_classification`, `ai_missing_fields`,
`ai_duplicate_of`, `ai_duplicate_score`) so the whole triage decision is auditable from a single
row — useful to mention in your interview walkthrough since traceability is a QMS requirement.
