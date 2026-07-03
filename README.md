# VisionDesk AI — Milestone 2: Document Intelligence & Knowledge Base

Builds a searchable knowledge base from workplace safety PDFs. Ingests documents,
splits + embeds them with Gemini, stores vectors in ChromaDB, and exposes a single
`retrieve(query)` function that Milestone 3 calls.

## What this milestone owns

```
safety PDFs  ->  extract  ->  chunk  ->  embed (Gemini)  ->  ChromaDB
                                                                 |
                                                    retrieve(query) -> relevant rules
                                                                 |
                                                        (Milestone 3 calls this)
```

Your input is a folder of PDFs. Your output is `retrieve()`. Nothing here depends
on the Milestone 1 vision code, so you can build and test it fully on your own.

## Setup (~15 min)

1. **Get a Gemini API key** (free): https://aistudio.google.com/apikey
2. Copy `.env.example` to `.env` and paste your key in.
3. Install deps:
   ```bash
   pip install -r requirements.txt
   ```
4. Drop 2–4 safety PDFs into `safety_docs/`. For testing, free OSHA construction /
   PPE manuals work well. Use digital (text) PDFs, not scanned images (see OCR note).

## Run

```bash
python ingest.py                                   # build the knowledge base (run once)
python retrieve.py "are helmets required on site?" # query it
python check.py                                    # evaluation + smoke test
```

## Hitting the Week-4 evaluation criteria

**"Document extraction accuracy ≥95%"** — `check.py` reports extraction coverage
(pages with real text ÷ total pages). For digital PDFs this is ~99%+. If any pages
come back empty they're scanned images and need OCR (add Tesseract) — that's the only
thing that drops this number.

**"Searchable knowledge repository generated successfully"** — show `retrieve.py`
returning the correct chunk with the right source file + page for several queries.
`check.py` runs a few automatically for the demo.

## The Milestone 3 hand-off contract (agree on this with the team NOW)

```python
from retrieve import retrieve

results = retrieve("worker detected without helmet", k=5)
# -> [{"text": str, "source": str, "page": int, "score": float}, ...]
#    score is a distance: LOWER = more relevant
```

Lock this signature early. Once it's fixed, M3 can build against it before your
internals are even finished, and swapping models/DB later changes nothing for them.

## Tuning knobs (all in `config.py`)

| Setting | Effect |
|---|---|
| `CHUNK_SIZE` / `CHUNK_OVERLAP` | Smaller = more precise, larger = more context per hit |
| `EMBED_DIM` | 768 is a good default. **Don't change after first ingest** — Chroma locks it |
| `TOP_K` | How many chunks come back per query |

## Files

| File | Purpose |
|---|---|
| `config.py` | All settings in one place |
| `ingest.py` | Load → chunk → embed → store (run once) |
| `retrieve.py` | `retrieve()` — the query interface / M3 contract |
| `check.py` | Extraction coverage + retrieval smoke test |

## Notes

- **Rebuilding:** delete the `chroma_db/` folder, then re-run `ingest.py`. Re-running
  without deleting appends duplicates.
- **DB choice:** the written brief specifies ChromaDB (used here). The architecture
  diagram mentions PostgreSQL — that's for the *relational* metadata (the `Documents`
  and `Knowledge_Chunks` tables), a separate concern handled at integration time. Your
  M2 core is the Chroma vector store.