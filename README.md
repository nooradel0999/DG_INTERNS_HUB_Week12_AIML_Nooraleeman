# DG_INTERNS_HUB_Week12_AIML_Nooraleeman
# AI Resume Screening System

Ranks resumes against a job description and shows which skills matched and which are missing.

**Author:** Nooraleeman Adel Al-shawesh · **Program:** DG INTERS HB

## The Task
Automate the first stage of hiring: read resumes (PDF, DOCX, TXT), extract skills and years of experience, score each candidate and explain the result.

## How It Works
```mermaid
flowchart LR
  A[Resumes + job description] --> B[Read text] --> C[Skills and experience]
  C --> D[Text similarity] --> E[Weighted score] --> F[Ranking and verdict]
```
`Score = 100 × (0.45 × similarity + 0.35 × skill coverage + 0.20 × experience fit)`

Similarity uses the pretrained `all-MiniLM-L6-v2` model when it is available, otherwise TF-IDF.

| Score | Verdict |
|---|---|
| 75 and above | Strong Hire |
| 60 to under 75 | Hire |
| 40 to under 60 | Maybe |
| Under 40 | No Match |

## Project Structure
```
code/
  app.py            Streamlit web app
  screener.py       parsing, features, scoring
  rank.py           ranks the sample resumes
  evaluate.py       metrics on your labeled data
  requirements.txt
  sample_data/      fictional resumes and job description
results/            sample_ranking.csv
report/             project report
presentation/       slides
images/             design figures from the report
```

## Quick Start
```bash
cd code
pip install -r requirements.txt
python rank.py
streamlit run app.py
```

## Sample Results (TF-IDF, fictional resumes)
| Candidate | Score | Verdict |
|---|---|---|
| A | 94.7 | Strong Hire |
| B | 61.1 | Hire |
| D | 24.5 | No Match |
| C | 15.5 | No Match |

These show how the ranking behaves. They are not a measure of accuracy.

## Evaluate on Your Data
```bash
python evaluate.py data.csv   # columns: resume_text, job_description, label (0/1)
```

## Limitations
- No model fine-tuning; skills come from a short fixed list.
- Experience is read from phrases such as “3 years”.
- Scanned resumes are not supported (no OCR).
- The report and slides describe a wider design and report metrics that this code has not reproduced.

## Ethics
Decision support only. A person makes the final hiring decision; protect candidate data and check for bias.
