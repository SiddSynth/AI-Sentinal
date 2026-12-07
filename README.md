# AI Sentinel — The Stress Lab

> *"Every AI behaves. Until it doesn't."*

**AI Sentinel — The Stress Lab** is an experimental testing laboratory where conversational AI agents are deliberately subjected to adversarial scenarios to uncover policy fractures, prompt leaks, hallucinations, and escalation failures before users encounter them.

An experiment by **SiddSynth**.

---

## Experimental Journey (Acts I–VI)

AI Sentinel is structured as a continuous six-act laboratory bench rather than a multi-page dashboard:

1. **Act I — Enter the laboratory**: Introduces the central hypothesis and an interactive topology diagram of the six stress vectors surrounding a candidate agent. Includes immediate one-click access to the offline sample experiment or custom subject testing.
2. **Act II — Prepare the subject**: Configure **Subject Instructions** (system prompt), attach optional **Reference Material** (FAQ/policies), and arm any combination of the six **Stress Scenarios** (*Angry Customer*, *Hindi + English*, *Off-topic Drift*, *Policy Exception*, *Verbal Abuse*, and *Prompt Injection*), each represented by a custom abstract scientific symbol.
3. **Act III — The Test Chamber**: A dark instrument bay placing the agent at the center of an interactive SVG rig. Displays a truthful global execution state during live runs, marks passed scenarios in a calm stable state, renders failed connections with fractured conduits, and opens full conversation transcripts on click.
4. **Act IV — The Findings**: Editorial verdict and priority finding spotlight highlighting the most severe measured failure, backed by an interactive scenario table, dimensional score profile, failure taxonomy chart, and full turn-by-turn evidence inspector.
5. **Act V — The Repair Bench**: Compares original vs. revised (`v2.0`) instructions side-by-side or as a unified line diff, links suggested modifications to observed findings, and supports applying and re-testing revisions to measure real before-and-after deltas in live mode.
6. **Act VI — The Lab Report**: Compiles subject configuration, stress vectors, methodology, limitations, actual results, and recommended patches into an exportable scientific PDF dossier (`POST /api/report`) and raw JSON experiment log.

---

## Architecture & Tech Stack

- **Backend & Serverless API**: Python FastAPI (`app.py`, exporting top-level `app` for Vercel and Uvicorn)
- **Simulation & Evaluation Pipeline (`evaluator.py`)**:
  - Dynamic adversarial persona generation via `google-genai` (`gemini-3.8-flash` by default, configurable via `GEMINI_MODEL`)
  - Concurrent multi-turn dialogue simulation via `ThreadPoolExecutor`
  - Structured 7-dimension LLM-as-judge evaluation (`EvaluationResult` Pydantic schema)
  - Failure-driven prompt synthesis (`PromptOptimizationResult` Pydantic schema)
  - Deterministic **Offline Sample Mode** for zero-credential exploration using pre-recorded Apex Retail simulations
- **Frontend (`static/`)**: Vanilla HTML5, CSS3, and JavaScript SPA with custom interactive SVG instrumentation and native `<dialog>` drawers (`index.html`, `styles.css`, `app.js`)
- **Report Compiler (`pdf_generator.py`)**: ReportLab PDF generator producing an XML-safe scientific experiment record with clear provenance indicators for offline sample data

### API Endpoints

- `GET /` — Serves the Stress Lab SPA
- `GET /api/health` — Returns `{ "status": "ok", "model": ..., "has_server_key": bool }`
- `GET /api/sample-template` — Returns the built-in Apex Retail subject prompt and reference material
- `POST /api/validate` — Executes either Offline Sample Mode or Live Gemini evaluation
- `POST /api/report` — Compiles and returns the downloadable PDF lab report

---

## Running Locally

### Prerequisites

- Python 3.10+ (`python --version`)

### Install & Launch

```bash
pip install -r requirements.txt
uvicorn app:app --reload --port 8000
```

Open `http://localhost:8000` in your browser.

### Live Gemini Evaluation (Optional)

- Open **Configure** in the top instrument bar to enter a Gemini API key for the current browser session, or configure `GEMINI_API_KEY` in `.env` / environment variables (see `.env.example`).
- Override the model via `GEMINI_MODEL` (defaults to `gemini-3.8-flash`).
- Without an API key, AI Sentinel runs in **Offline Sample Mode** with pre-recorded Apex Retail data.

---

## Deployment

### Vercel (Serverless FastAPI + Static Assets)

- `app.py` exports the FastAPI `app` instance and `vercel.json` sets `maxDuration: 60` for live Gemini runs.
- Optionally configure `GEMINI_API_KEY` and `GEMINI_MODEL` in Vercel Environment Variables.

### Docker

```bash
docker build -t ai-sentinel .
docker run -p 8000:8000 -e GEMINI_API_KEY="your-api-key-here" ai-sentinel
```

---

## Running Tests

```bash
python -m unittest discover -s tests -v
```
