# AI Sentinel

AI Sentinel is a QA workbench for conversational AI agents. It simulates customer conversations, scores the transcripts against a rubric, and lets you inspect individual failures before reviewing a proposed prompt revision.

## Try the offline demo

1. Follow the [local setup](#run-locally) and open `http://localhost:8000`.
2. Load the sample retail returns assistant and run the sample validation. The sample uses bundled results and requires no Gemini key.
3. Open **Failure Explorer** to review the transcript, judge score, and suggested fix. Then open **Prompt Optimizer** to compare the original prompt with its proposed revision.

[Watch the recorded walkthrough](./Demo%20for%20AI%20Sentinal.mp4)

![Failure Explorer showing a conversation alongside its evaluation and suggested repair](./image-3.png)

## Interpreting scores

| Score | What it represents |
| --- | --- |
| Offline sample | Bundled results for the sample retail assistant |
| Live evaluation | Rubric scores assigned by an LLM judge to the conversations in that run |
| Projected prompt score | An estimate shown alongside the proposed revision |

To measure a prompt change, rerun both versions with the same scenarios, model, and judging rubric. Compare the resulting transcripts and scores, and record any failures that persist. The projected score can help prioritize a revision for review.

## How it works

`app.py` serves the interface and validation API. `evaluator.py` coordinates conversation simulation, transcript scoring, and prompt revision. The interface in `static/` presents the results, and `pdf_generator.py` exports the report.

## 🛠️ Tech Stack

* **Frontend & Dashboard**: Modern responsive HTML5 / CSS3 / Vanilla JS SPA with SVG telemetry charts.
* **Backend & Serverless API**: Python FastAPI (`app.py` exporting top-level `app` for Vercel & Uvicorn).
* **AI Orchestration**: Gemini API via `google-genai` Python SDK (`gemini-3.8-flash`).
* **Concurrency**: `ThreadPoolExecutor` for parallel scenario simulations.
* **Report Generation**: ReportLab PDF library (styled with cover pages, grids, and appendix traces).

---

## Run locally

### 1. Prerequisites
Make sure you have Python installed:
```bash
python --version  # Recommended Python 3.10+
```

### 2. Clone and Install Dependencies
Clone the repository and install its dependencies:
```bash
git clone https://github.com/SiddSynth/AI-Sentinal.git
cd AI-Sentinal
python -m pip install -r requirements.txt
```

### 3. Launch the Application
Run the FastAPI server locally:
```bash
uvicorn app:app --reload --port 8000
```
Then open `http://localhost:8000` in your browser.

### 4. Provide API Key (Optional)
* To run **Live Evaluations** using Gemini, input your API key in the sidebar text field, copy `.env.example` to `.env`, or set the environment variable:
  ```bash
  export GEMINI_API_KEY="your-api-key-here"
  ```
* Optionally override the Gemini model via `GEMINI_MODEL` (defaults to `gemini-3.8-flash`).
* Use **Offline Sample Demo Mode** to explore the bundled validation results without a key.

---

## ☁️ Deployment

### Vercel (Serverless FastAPI + Static Frontend)
1. Push this repository to GitHub and import it into Vercel.
2. `app.py` exports the top-level FastAPI `app` instance and `vercel.json` configures `maxDuration: 60` for live Gemini runs.
3. *(Optional)* In Vercel **Project Settings → Environment Variables**, add `GEMINI_API_KEY` (users can also enter their key in the UI sidebar).

### Docker (Cloud Run / Render / Railway / Self-Hosted)
```bash
docker build -t ai-sentinel .
docker run -p 8000:8000 -e GEMINI_API_KEY="your-api-key-here" ai-sentinel
```
The container exposes port `8000` (or respects `$PORT`) and includes a `/api/health` healthcheck.

### Running Tests
```bash
python -m unittest discover -s tests -v
```

---

## 📸 Demo Screenshots
* **Home & Configuration Panel**: Setup target agent prompt, knowledge base constraints, and select scenario types.

![Configuration panel with the sample agent template](image-1.png)

* **Evaluation Dashboard**: Visual summary of Overall Reliability, Prompt Robustness, Deployment Risk rating, and Plotly analytics.
![Evaluation dashboard with reliability scores and failure categories](image-2.png)
* **Prompt Optimizer**: Side-by-side prompt v1.0 vs v2.0 comparisons and PDF downloads.
![Prompt Optimizer comparing the original and proposed prompts](image-4.png)

---

## 🔮 Future Improvements

* **Voice Stress-Testing**: Simulate voice responses to measure latency, background noise resistance, word slurring, speech interruptions, and emotional tone matching.
* **CI/CD Quality Gates**: Integrate AI Sentinel as a GitHub Action or build step that runs automatically whenever prompts change, blocking deployments if reliability drops below a 90% threshold.
* **Human-in-the-Loop Override**: Allow QA leads to manually review and flag LLM-evaluator assessments, creating a fine-tuning dataset to customize evaluation rules over time.
