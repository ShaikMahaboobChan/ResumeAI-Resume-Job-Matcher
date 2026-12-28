# RESUME AI

**Beyond Keywords. Discover True Potential.**

*An NLP-Driven Framework for Resume-to-Job Semantic Matcher with Automated Text Understanding and Analytics.*

RESUME AI is a full-stack, research-oriented recruitment intelligence platform built as a final-year major project. It combines **TF-IDF**, **Sentence-BERT (`all-MiniLM-L6-v2`)**, and **Cosine Similarity** inside a transparent, fairness-aware matching architecture with automated PDF/DOCX extraction, explainable skill-gap intelligence, candidate ranking, live Recharts recruitment analytics, and a distinctive dark-luxury Next.js interface.

---

## Core NLP Matching Architecture (Strict Scope)

RESUME AI's matching engine uses **only** three techniques:

1. **TF-IDF Vectorization** (`scikit-learn` `TfidfVectorizer`, unigrams & bigrams, sublinear TF scaling, L2-normalized, stopword removal) for exact keyword precision and dot-product term attribution.
2. **Sentence-BERT Embeddings** (`sentence-transformers/all-MiniLM-L6-v2`, 384-dimensional dense vectors) for contextual semantic understanding across synonyms and phrasing variations.
3. **Cosine Similarity & Configurable Hybrid Fusion**:

```text
Final Match Score = (w_tfidf × TF-IDF Cosine Similarity) + (w_sbert × Sentence-BERT Cosine Similarity)
Default Weights   : 40% TF-IDF + 60% Sentence-BERT (configurable in UI & API)
```

> **Responsible AI Note:** Similarity scores measure lexical and contextual text alignment only—they are **not** hiring probabilities. Protected attributes, candidate names, and contact details are stripped prior to scoring, and human review is mandatory before any hiring decision. No BM25, Cross-Encoder, BGE, Qwen, or Reciprocal Rank Fusion is used. If `all-MiniLM-L6-v2` cannot be loaded, the API returns an honest HTTP `503` configuration error instead of generating fake scores.

---

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, Framer Motion, Recharts, Lucide Icons |
| Backend | Python 3.10+, FastAPI, Pydantic v2, Uvicorn |
| NLP Engine | `scikit-learn` TF-IDF, `sentence-transformers` (`all-MiniLM-L6-v2`), NumPy Cosine Similarity |
| Document Processing | PyMuPDF (`pymupdf`), `python-docx`, `pytesseract` OCR fallback |
| Database | PostgreSQL + SQLAlchemy 2.0 + Alembic migrations (+ optional `pgvector` HNSW index) |
| Analytics | Pandas, NumPy, Recharts |
| Auth & Security | Argon2id password hashing, JWT Bearer tokens, Role-Based Access Control (RBAC), SHA-256 & magic-byte upload checks |
| Testing | Pytest + FastAPI `TestClient` |

---

## Project Structure

```text
NLP-PROJECT-2/
├── docker-compose.yml            # PostgreSQL 16 + pgvector
├── .env.example                  # Environment variable template
├── docs/
│   ├── ARCHITECTURE.md           # System, NLP, database, & fairness architecture
│   ├── API.md                    # Complete FastAPI endpoint reference
│   └── EVALUATION.md             # Synthetic benchmark P@K, R@K, NDCG@K report
├── backend/
│   ├── requirements.txt
│   ├── alembic.ini & alembic/    # Normalized schema migrations
│   ├── data/
│   │   ├── skills_taxonomy.json
│   │   └── evaluation_dataset.json
│   ├── scripts/
│   │   ├── seed_demo_data.py     # Generates real PDF/DOCX synthetic resumes & runs real NLP matching
│   │   ├── evaluate_matcher.py   # Reproducible TF-IDF vs SBERT vs Hybrid IR evaluation
│   │   └── init_pgvector.sql
│   ├── app/
│   │   ├── main.py, config.py, database.py, models.py, schemas.py, security.py
│   │   ├── nlp/                  # preprocessor, tfidf_matcher, sbert_matcher, hybrid_matcher
│   │   ├── services/             # document_processor, resume_parser, job_parser, skill_analyzer, fairness, analytics, audit
│   │   └── routers/              # health, auth, users, resumes, jobs, matching, ranking, analytics, fairness
│   └── tests/                    # Full Pytest suite
└── frontend/
    └── src/
        ├── app/                  # /, /login, /register, /candidate, /recruiter
        ├── components/           # AmbientBackdrop, BrandLogo, MotionPrimitives, Charts, Modals
        └── lib/                  # api client, auth-context, toast-context, types
```

---

## Installation & Setup

### 1. Environment Configuration

Copy `.env.example` to `.env` in the repository root and update `RESUME_AI_SECRET_KEY` and `DATABASE_URL`.

### 2. Database Setup (PostgreSQL + pgvector)

Recommended production setup via Docker Compose:

```bash
docker compose up -d
```

Then run Alembic migrations inside `backend/`:

```bash
cd backend
alembic upgrade head
```

> **Local Environment Fallback Note:** On machines without PostgreSQL or Docker installed, you may explicitly set `DATABASE_URL=sqlite:///./resume_ai.db` in `.env` (which is also the default when `.env` is absent) so SQLAlchemy runs locally with the identical normalized relational schema and JSON-stored 384-d embeddings. Check `GET /api/health` to confirm the active database dialect (`postgresql` vs `sqlite`) and whether `pgvector` is enabled.

### 3. Backend Setup & Model Setup

```bash
python -m venv --system-site-packages backend/.venv
backend\.venv\Scripts\python.exe -m pip install -r backend\requirements.txt
```

On Windows, Tesseract-OCR is optional for native PDF/DOCX resumes and required **only** for scanned image-only PDFs. If installed, either add `tesseract.exe` to `PATH` or set `TESSERACT_CMD` in `.env`. When absent, RESUME AI reports OCR unavailability transparently in `processing_logs` and `/api/health`.

**Sentence-BERT Model (`all-MiniLM-L6-v2`):**
The model downloads automatically from Hugging Face on first use (or loads offline from `~/.cache/huggingface/hub/models--sentence-transformers--all-MiniLM-L6-v2` when already cached). Set `SBERT_LOCAL_FILES_ONLY=true` for offline demonstrations.

### 4. Seed Synthetic Demonstration Data

```bash
backend\.venv\Scripts\python.exe backend\scripts\seed_demo_data.py
```

This creates real PDF and DOCX synthetic resumes (clearly tagged `is_synthetic=True`), parses them through PyMuPDF/`python-docx`, creates 4 synthetic jobs, and computes **32 genuine NLP match evaluations** using TF-IDF + `all-MiniLM-L6-v2`.

**Evaluator Demo Accounts (Synthetic Data):**

| Role | Email | Password |
| --- | --- | --- |
| Recruiter | `recruiter@resume-ai-demo.example` | `ResumeAIDemo!2026` |
| Candidate | `aarav.sharma@resume-ai-demo.example` | `ResumeAIDemo!2026` |

### 5. Frontend Setup

```bash
npm --prefix frontend install
```

---

## Execution Guide

**Start Backend (FastAPI):**

```bash
cd backend
.venv\Scripts\python.exe -m uvicorn app.main:app --reload --port 8000
```

Interactive OpenAPI docs: `http://localhost:8000/api/docs`

**Start Frontend (Next.js):**

```bash
cd frontend
npm run dev
```

Application URL: `http://localhost:3000`

---

## Testing & Evaluation

**Run Pytest Suite:**

```bash
cd backend
.venv\Scripts\python.exe -m pytest -v
```

**Run IR Benchmark Evaluation (Precision@K, Recall@K, NDCG@K):**

```bash
backend\.venv\Scripts\python.exe backend\scripts\evaluate_matcher.py
```

See [docs/EVALUATION.md](docs/EVALUATION.md) for measured results on the synthetic benchmark dataset.

---

## Honest Known Limitations

- **PostgreSQL / pgvector & Tesseract local runtime:** In this development environment neither PostgreSQL nor Tesseract-OCR binaries were installed locally, so local verification uses the SQLAlchemy SQLite dialect fallback and verifies OCR fallback via mocked unit tests plus honest runtime detection in `/api/health`. All PostgreSQL migrations, `pgvector` HNSW indexes, and `docker-compose.yml` are provided ready for deployment.
- **Fairness proxy signals:** Removing explicit protected attributes, names, and contacts mitigates direct discrimination, but cannot guarantee complete elimination of indirect proxy correlations inside free-form resume text.
- **Small synthetic evaluation set:** The included labeled benchmark demonstrates lexical vs semantic behavior transparently; production hiring validation requires domain-specific, IRB/legal-reviewed datasets.
