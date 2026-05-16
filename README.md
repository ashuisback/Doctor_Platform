# Reliable Medical Chat System (production-style)

Doctor-facing Q&A from **trusted sources only**: **Streamlit** + **FastAPI**, **PubMed** (allowlisted journals), **PDF upload** with **Chroma** + **sentence-transformers** for chunk retrieval. Answers are **verbatim excerpts** with `[pmid:…]` / `[user PDF]` — **no OpenAI, no Gemini, no generative LLM.**

> **Not a regulated medical device.** For research, education, and engineering demonstration only.

## Quick start

```bash
cd medical-chat-system
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env        # set NCBI_EMAIL for PubMed etiquette
```

**Terminal 1 — API**

```bash
cd medical-chat-system
source .venv/bin/activate
python -m uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

**Terminal 2 — UI**

```bash
cd medical-chat-system
source .venv/bin/activate
streamlit run frontend/app.py
```

Open **http://localhost:8501**. Set **API base URL** in the sidebar if needed (`http://127.0.0.1:8000`).  
First API start may download the **sentence-transformers** model for ranking.

## Project layout

```
medical-chat-system/
├── frontend/           # Streamlit client
├── backend/            # FastAPI + pipeline
├── agents/             # Heuristic query expansion, retrieval, ranking, extractive answer, citations
├── retrieval/          # PubMed + trusted journal policy
├── vectorstore/        # Ephemeral Chroma + local embeddings
├── pdf_pipeline/       # PyMuPDF + LangChain chunking
├── docs/               # Architecture + trust policies
├── requirements.txt
└── README.md
```

## API

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | Liveness |
| POST | `/api/v1/chat` | Multipart: `message`, `session_id`, optional `recency_years`, optional PDF `file` |
| POST | `/api/v1/chat/json` | JSON body for text-only chat |

Response JSON: `answer`, `confidence` (`High` \| `Medium` \| `Low`), `sources[]`, `pubmed_query`, `retrieval_note`, `query_intent`, `evidence_context_ids`.

## Environment

- **`NCBI_EMAIL`** — recommended for NCBI E-utilities.
- No third-party **LLM API keys**.

## Troubleshooting

### `503 — Embeddings model unavailable`

That message is from an **old** API process. Current code **does not** return 503 when embeddings fail; it uses keyword ranking instead.

1. **Stop every server on port 8000** (macOS):

   ```bash
   lsof -ti :8000 | xargs kill -9
   ```

2. From the **`medical-chat-system`** folder, start the API again (use **`python3`** on Mac):

   ```bash
   cd ~/Desktop/amir_project/medical-chat-system
   source ~/Desktop/amir_project/.venv/bin/activate
   python3 -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
   ```

3. **Check you’re on the new build** — in a browser or terminal:

   ```bash
   curl http://127.0.0.1:8000/health
   ```

   You should see JSON like `"api_version":"2.1.0"` and `"chat_works_without_embeddings":"yes"`.  
   If you only see `{"status":"ok"}` and nothing else, you’re still hitting an old process.

4. Streamlit on **8502** is fine; keep **API base URL** as `http://127.0.0.1:8000` (unless you changed the API port).

## Documentation

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- [docs/ANTI_HALLUCINATION.md](docs/ANTI_HALLUCINATION.md)
- [docs/TRUSTED_SOURCES_AND_PAYWALL.md](docs/TRUSTED_SOURCES_AND_PAYWALL.md)
- [docs/RECORDING_DEMO.md](docs/RECORDING_DEMO.md) — **screen recording for submissions** (use port **8501** for the doctor UI)

## License

MIT (adjust for your institution if needed).
# Doctor_Platform
