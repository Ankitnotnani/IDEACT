<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=180&section=header&text=IDEACT&fontSize=42&fontColor=fff&animation=twinkling&fontAlignY=32&desc=Intelligent%20SDG-oriented%20hackathon%20advisor%20%7C%20NLP%20%2B%20FastAPI&descAlignY=55&descSize=16"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=58A6FF&center=true&vCenter=true&width=800&lines=IDEACT;Map%2Bproblem%2Bstatements%2Bto%2BUN%2BSDGs;NLP%2B%252B%2Bscikit-learn%2B%252B%2BFastAPI;UPES%2BMinor%2BProject%2B2025-26" alt="Typing SVG" />

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/ankit-notnani-24b11823a)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ankitnotnani6497@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ankitnotnani/IDEACT)

</div>

---

## 1. Live URLs

| What | URL | Notes |
|---|---|---|
| Source code | https://github.com/Ankitnotnani/IDEACT | This repo |

There is no hosted deployment of IDEACT right now. Run the backend locally and open `frontend/index.html` (steps below).

---

## About the Project

> Minor Project | B.Tech CSE (AI & ML) | UPES Dehradun | 2025-26
> Mentor: Prof. Aryan Gupta, Department of CSE

IDEACT is a web-based platform that takes a hackathon problem statement, maps it to relevant UN Sustainable Development Goals using NLP, and generates structured project ideas with an execution roadmap.

## What It Does

Paste a problem statement. IDEACT:

1. Preprocesses it (tokenization, stopword removal, lemmatization)
2. Extracts top keywords using term frequency
3. Classifies it against the 17 UN SDGs with a trained Logistic Regression model (OneVsRest, multi-label)
4. Finds similar problems from the dataset with TF-IDF cosine similarity
5. Generates 1 to 5 structured project ideas (features, tech stack, SDG alignment, India scheme fit)
6. Builds a week-by-week execution roadmap (1 to 12 weeks, configurable)

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-154F5B?style=for-the-badge&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

| Layer | Tech |
|---|---|
| Backend | Python, FastAPI, Pydantic |
| NLP / ML | NLTK, scikit-learn (TF-IDF, Logistic Regression), NumPy |
| Frontend | Single HTML file with CSS and JavaScript |

---

## Architecture

```
frontend/
  index.html          <- Single-file UI in plain HTML/CSS/JS (no build step)

backend/
  main.py             <- FastAPI app entry point
  routes/
    analyze.py        <- POST /api/v1/analyze
    ideas.py          <- POST /api/v1/ideas
    roadmap.py        <- POST /api/v1/roadmap
  services/
    nlp.py            <- Preprocessing pipeline
    similarity.py     <- TF-IDF cosine similarity index
    recommender.py    <- Idea + roadmap generation engine
  model/
    train_model.py    <- Train the SDG classifier
    predict.py        <- Load model + run predictions
    model.pkl         <- Pre-trained Logistic Regression model
    vectorizer.pkl    <- TF-IDF vectorizer
    label_binarizer.pkl
  data/
    hackathon_dataset.json    <- 510 problem statements generated from templates (generate_dataset.py)
    sdg_knowledge_base.json   <- SDG definitions and keywords
```

---

## API Endpoints

| Method | Endpoint | What it does |
|--------|----------|-------------|
| GET | `/` | API info and available endpoints |
| GET | `/health` | Model and dataset load status |
| GET | `/api/v1/sdgs` | All 17 SDGs with names |
| POST | `/api/v1/analyze` | Preprocess + predict SDGs |
| POST | `/api/v1/ideas` | Generate project ideas |
| POST | `/api/v1/roadmap` | Generate execution roadmap |

---

---

## Setup & Running

### 1. Clone the repo

```bash
git clone https://github.com/Ankitnotnani/IDEACT.git
cd IDEACT
```

### 2. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate        # Mac/Linux
venv\Scripts\activate           # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Train the model

The pre-trained `.pkl` files are included. If you want to retrain:

```bash
cd backend
python model/train_model.py
```

### 5. Start the backend

```bash
cd backend
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Backend runs at: `http://localhost:8000`  
Swagger docs at: `http://localhost:8000/docs`

### 6. Open the frontend

Just open `frontend/index.html` in your browser. No build step, no npm, no setup.

Make sure the backend is running first.

---

---

## Sample API Usage

**Analyze a problem statement:**

```bash
curl -X POST http://localhost:8000/api/v1/analyze \
  -H "Content-Type: application/json" \
  -d '{"problem_statement": "Farmers in UP cannot access real-time mandi prices, causing 30% crop loss."}'
```

**Generate project ideas:**

```bash
curl -X POST http://localhost:8000/api/v1/ideas \
  -H "Content-Type: application/json" \
  -d '{"problem_statement": "Rural students lack access to quality digital education", "top_n": 3}'
```

**Generate a roadmap:**

```bash
curl -X POST http://localhost:8000/api/v1/roadmap \
  -H "Content-Type: application/json" \
  -d '{"problem_statement": "Air quality monitoring in Tier-2 cities", "duration_weeks": 4}'
```

---

---

## Model Results and Limits

`backend/model/metrics.json` from the training run: 433 training samples, 77 test samples, 884 features, 17 SDG labels, macro F1 0.9412.

These numbers come from a dataset that `backend/data/generate_dataset.py` builds from templates, so they describe that dataset only. They are not a measure of how well the model handles real hackathon problem statements.

---

## Team

| Name | Role |
|---|---|
| Ankit Notnani | AI/ML & Backend |
| Abhishree Panwar | Data & Research |
| Chaitanya Gaur | Frontend |
| Kshaunish Singh | Backend & APIs |

**Mentor:** Prof. Aryan Gupta, Department of CSE, UPES Dehradun

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer"/>

</div>
