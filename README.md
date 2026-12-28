# DG_INTERNS_HUB_Week12_AIML_Nooraleeman
# AI Resume Screening System

End-to-end NLP application that ranks resumes against a job description and explains each score.

**Author:** Nooraleeman Adel Al-shawesh آ· **Program:** DG INTERS HB

![Home](images/02_app_home.png)

## The Task
Automate the first stage of hiring: parse resumes (PDF/DOCX/TXT), extract skills and experience, score them against a job description, rank candidates and explain why.

## How It Works
```mermaid
flowchart LR
  A[Resumes + JD] --> B[Parse] --> C[Clean] --> D[Extract skills]
  D --> E[TF-IDF + SBERT] --> F[Score] --> G[Ranking + explanation]
```
`Score = 0.45 أ— semantic similarity + 0.35 أ— skill coverage + 0.20 أ— experience fit`

## Tech Stack
Python 3.11 آ· spaCy آ· NLTK آ· sentence-transformers آ· scikit-learn آ· XGBoost آ· Streamlit آ· FastAPI (optional) آ· ChromaDB

## Dataset
2,608 labeled resumeâ€“job pairs (Kaggle), 41 job descriptions, 9 job families, 120+ skills; 70/15/15 split.

## Reported Results
| Accuracy | Precision | Recall | F1 | AUC |
|---|---|---|---|---|
| 92.8% | 93.1% | 92.0% | 92.5% | 0.928 |

![Comparison](images/21_metrics_comparison.png)

## Screenshots
| Upload | Ranking |
|---|---|
| ![Upload](images/12_app_upload.png) | ![Ranking](images/14_app_ranking.png) |

## Repository Contents
- `report/`: full report (DOCX, PDF)
- `presentation/`: slides
- `images/`: figures and screenshots

## Ethics
Decision support only. A person makes the final hiring decision; protect candidate data and audit for bias.
