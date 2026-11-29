# AI-101 Machine Learning Assignment

**Student:** Haya M.Ali  
**Roll No.:** 70177822  
**Section:** BSRAI C  
**Instructor:** Dr. Muhammad Awais

## Selected tasks
- Pool A: A1 — Breast Cancer Diagnosis
- Pool B: B1 — Fraudulent Job Posting Detection
- Pool C: C1 — English-to-Urdu Neural Machine Translation

## Repository structure
- `A1_Breast_Cancer/` — numerical classification notebook and report source
- `B1_Fake_Job_Postings/` — mixed numerical/text classification notebook and report source
- `C1_English_Urdu_Translation/` — sequence-to-sequence notebook and report source
- `requirements.txt` — Python dependencies
- `AI_DISCLOSURE.md` — AI-use disclosure

## Setup
Use Python 3.11. Create a virtual environment and install dependencies:

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate
pip install -r requirements.txt
```

Run each notebook from top to bottom. A1 uses scikit-learn's built-in dataset. B1 expects the Kaggle EMSCAD CSV at `B1_Fake_Job_Postings/data/fake_job_postings.csv`. C1 downloads OPUS-100 using Hugging Face Datasets.

## Important
The B1 and C1 notebooks must be run in an environment with internet access. C1 is compute-intensive; use a GPU runtime (Google Colab/Kaggle). Do not submit any placeholder metric. Reports must be updated from the actual executed notebook outputs.

## Dataset instructions
See each task folder's `data/README.md`.

## GitHub submission
Keep the repository private while working. Make at least five meaningful commits per task. Before submission, tag the final commit, make the repository public, test the URL in a private browser window, and send the link plus roll number/name/section/task IDs to the CR.
