# Specification-Driven Design (SDD) v1

**Project:** Contract Q&A Bot with a Golden Test Set  
**Owner:** Enny Rodríguez  
**Status:** Spec only (no implementation in v1 of this document)  
**Primary eval skill practiced:** Golden datasets (test design, expert labels, edge cases, coverage, versioning)

---

## 1. Problem and goal

### Problem

Retrieval-augmented Q&A over legal contracts is easy to demo and hard to trust. Small changes to chunking, prompts, models, or retrieval top-*k* can improve headline accuracy while silently breaking citation fidelity or failing on “no answer in corpus” cases. Without a fixed, versioned benchmark, releases cannot be compared fairly and regressions go unnoticed.

### Goal

Build a **portfolio-grade** system that:

1. Ingests a **fixed corpus** of **50 public contracts** filed as exhibits on [SEC EDGAR](https://www.sec.gov/edgar/search/).
2. Answers natural-language questions with **short exact answers** and **traceable clause citations** (contract id, section, and excerpt span).
3. Maintains a **golden test set** of **100 questions**, each with a reference answer and expected citation(s), mixed across difficulty and category.
4. Runs **automated scoring** on every bot release; supports **human calibration** on a 30-question subset (second labeler, disagreement analysis).
5. **Versions** the golden set with a **changelog** and treats eval results as the release scorecard.

Success for the portfolio is not “perfect legal advice,” but **demonstrable eval engineering**: reproducible data, measurable metrics, gated releases, and near-zero cost for day-to-day development via mock/offline modes.

---

## 2. Scope and non-goals

### In scope

| Area | Scope |
|------|--------|
| Corpus | Exactly 50 contracts; public SEC EDGAR exhibit filings only; manifest with stable ids and download metadata |
| Bot | Ingest → chunk → embed → retrieve → generate answer + citations; CLI and optional minimal HTTP API |
| Golden set | 100 items: question, golden answer, golden citation(s), category, difficulty; JSON + CSV export |
| Labeling workflow | Label Studio project config; export/import; 30-item dual-label subset for agreement metrics |
| Eval runner | Deterministic checks where possible; optional LLM-assisted grading behind a flag; pandas reports |
| Versioning | Semantic versioning for golden set (`golden-v1.0.0`); changelog; bot release tags scored against a pinned golden version |
| CI | Run unit tests + golden eval in offline/mock mode without API keys; optional live job (manual or scheduled) |

### Non-goals

- Production legal product, attorney-client advice, or deployment for third parties
- Proprietary, employer, or client documents; **no real API keys or secrets in the repo**
- Multi-tenant auth, billing, or SLA monitoring (latency/cost tracking is a **future** optional milestone, not v1)
- Hallucination judge as primary metric (golden exact-match and citation checks are primary; LLM judge is optional/auxiliary)
- Covering all SEC filings or dynamic corpus updates without a new golden version bump

---

## 3. Architecture

### High-level flow

```mermaid
flowchart TB
  subgraph sources["Public data only"]
    EDGAR["SEC EDGAR exhibits\n(50 contracts)"]
    MANIFEST["corpus/manifest.json"]
  end

  subgraph ingest["Ingestion pipeline"]
    FETCH["fetch_edgar.py"]
    PARSE["parse_contracts.py\n(HTML/PDF → text)"]
    CHUNK["chunk.py\n(section-aware)"]
    EMBED["embed.py\n(batch, cache)"]
  end

  subgraph store["Storage"]
    PG[("PostgreSQL + pgvector\nchunks + embeddings")]
    FS["data/processed/\n text + chunks JSONL"]
  end

  subgraph bot["Q&A bot"]
    RET["retriever.py"]
    GEN["answer_generator.py\n(provider abstraction)"]
    API["cli.py / optional FastAPI"]
  end

  subgraph golden["Golden dataset"]
    GS["data/golden/golden_vX.Y.Z.jsonl"]
    LS["Label Studio\n(labeling UI)"]
    CAL["calibration subset\n(30 items)"]
  end

  subgraph eval["Eval harness"]
    RUN["run_golden_eval.py"]
    METRICS["metrics.py\n+ pandas report"]
    GATE["ci_gate.py\n(thresholds)"]
  end

  EDGAR --> FETCH
  MANIFEST --> FETCH
  FETCH --> PARSE --> CHUNK --> EMBED
  PARSE --> FS
  CHUNK --> FS
  EMBED --> PG
  EMBED --> FS

  API --> RET
  RET --> PG
  RET --> GEN
  GEN --> API

  GS --> RUN
  API --> RUN
  RUN --> METRICS --> GATE
  LS --> GS
  CAL --> GS
```

### Design principles

- **Provider-agnostic LLM layer:** one interface (`LLMClient`) with implementations: `MockLLM`, `OpenAICompatible`, `Anthropic` (or env-selected).
- **Reproducibility:** pinned corpus manifest; frozen golden version for each release score; embedding model name + dimension recorded in run metadata.
- **Fail closed on eval gates:** CI fails if mandatory metrics fall below thresholds (see §6).
- **Offline-first:** default `BOT_MODE=mock` and `EMBED_MODE=hash` (or fixed local model) so tests and CI need no paid API calls.

---

## 4. Components and interfaces

### 4.1 Corpus ingestion

| Component | Responsibility |
|-----------|----------------|
| `scripts/fetch_edgar.py` | Download filings per manifest; respect SEC fair-access (User-Agent, rate limits); idempotent cache under `data/raw/` |
| `scripts/parse_contracts.py` | Normalize to UTF-8 plain text; preserve section headings where possible |
| `scripts/chunk.py` | Section-first chunking with max token/char size and overlap; stable `chunk_id` = hash(contract_id, start_offset, end_offset) |
| `scripts/embed.py` | Write vectors to pgvector; optional file cache `data/embeddings/` for offline reload |

**Manifest record (example shape):**

```json
{
  "contract_id": "exhibit-10-1-acme-2023",
  "cik": "0000320193",
  "accession": "0000320193-23-000123",
  "exhibit": "10.1",
  "source_url": "https://www.sec.gov/Archives/edgar/data/...",
  "sha256": "<hex>",
  "retrieved_at": "2026-12-10T00:00:00Z"
}
```

### 4.2 Retrieval and Q&A

| Component | Responsibility |
|-----------|----------------|
| `src/retriever.py` | Vector search (+ optional BM25 hybrid later); return top-k chunks with scores |
| `src/prompts.py` | System/user templates requiring JSON output: `answer`, `citations[]`, `confidence`, `abstain` |
| `src/answer_generator.py` | Orchestrate retrieve → prompt → parse/validate response (Pydantic) |
| `src/providers/base.py` | `complete(messages, **kwargs) -> str` |
| `src/providers/mock.py` | Deterministic answers from golden lookup when `question_id` present (eval/debug) |

**Bot response contract:**

```json
{
  "answer": "string (short, exact where possible)",
  "citations": [
    {
      "contract_id": "string",
      "section": "string | null",
      "chunk_id": "string",
      "quote": "verbatim excerpt"
    }
  ],
  "abstain": false,
  "abstain_reason": null
}
```

### 4.3 Golden dataset and Label Studio

| Component | Responsibility |
|-----------|----------------|
| `data/golden/schema.json` | JSON Schema for golden items |
| Label Studio config | `labeling/label_studio_config.xml` — fields: question, answer, citations, category, difficulty |
| `scripts/export_label_studio.py` | Merge annotations into canonical JSONL |
| `scripts/sample_calibration.py` | Draw stratified 30 items for second labeler |

**Golden item (canonical):**

```json
{
  "id": "gq-042",
  "question": "What is the notice period for termination without cause?",
  "golden_answer": "90 days written notice",
  "golden_citations": [
    {
      "contract_id": "exhibit-10-1-acme-2023",
      "section": "8.2 Termination",
      "quote_span": "ninety (90) days prior written notice"
    }
  ],
  "category": "termination",
  "difficulty": "easy",
  "expects_abstain": false,
  "notes": "optional author note"
}
```

### 4.4 Eval harness

| Component | Responsibility |
|-----------|----------------|
| `eval/run_golden_eval.py` | Load golden version; run bot per question; write `reports/run_<timestamp>.json` and `.csv` |
| `eval/metrics.py` | Compute aggregate and per-category metrics |
| `eval/ci_gate.py` | Exit non-zero if gates fail (for CI) |
| `eval/normalize.py` | Text normalization for answer comparison (lowercase, whitespace, number words) |

---

## 5. Data and datasets

### 5.1 Corpus (public only)

| Source | Use |
|--------|-----|
| [SEC EDGAR](https://www.sec.gov/edgar/search/) | Exhibit contracts (e.g. Exhibit 10.x material contracts) from 10-K, 10-Q, 8-K filings |
| SEC indexing APIs / bulk index | Discovery only; actual files from `sec.gov` Archives URLs in manifest |

**Selection criteria (document in `docs/corpus-selection.md` when implementing):**

- 50 distinct contracts across issuers/industries (diversity for coverage)
- Prefer HTML exhibit text; PDF only when no HTML
- Exclude filings that are clearly not contracts (e.g. cover pages only)
- Record CIK, accession, exhibit number, and SHA-256 for each file

**No synthetic contracts required for v1;** optional `data/synthetic/` may hold 1–2 tiny fake contracts for unit tests only (clearly labeled `synthetic-test-fixture`).

### 5.2 Golden test set (100 questions)

Built per reel step 02–03:

| Dimension | Target mix (approximate) |
|-----------|---------------------------|
| **Difficulty** | easy ~40%, multi-clause ~25%, trick ~20%, no-answer ~15% |
| **Category** | e.g. termination, indemnity, confidentiality, IP, payment, governing law, assignment, force majeure, warranties, misc |

**Question types:**

- **Easy:** single clause, direct span
- **Multi-clause:** requires combining two sections or a definition + operative clause
- **Trick:** plausible distractor in another section; tests precision
- **No-answer:** not stated in corpus → bot must **abstain** (`expects_abstain: true`)

### 5.3 Calibration subset (30 questions)

- Stratified sample across difficulty and category
- Second labeler (portfolio collaborator or future self) labels independently in Label Studio
- Store both labels; compute disagreement rates (see §6.3)

### 5.4 Versioning

- Golden set directory: `data/golden/versions/golden-v1.0.0.jsonl`
- `data/golden/CHANGELOG.md` — added/changed/removed items with rationale
- Each eval run records: `golden_version`, `bot_version` (git tag or commit), `embedding_model`, `llm_model`, `mode` (mock/live)

---

## 6. Eval design and metrics

### 6.1 Per-question checks

| Check | Applies when | Pass rule |
|-------|----------------|-----------|
| **Abstain correctness** | `expects_abstain=true` | `abstain=true` and empty or generic “not found” answer |
| **Answer match** | `expects_abstain=false` | Normalized string match OR token F1 ≥ threshold vs `golden_answer` |
| **Citation contract** | not abstain | At least one citation with correct `contract_id` |
| **Citation section** | not abstain, section provided | Predicted section matches golden (normalized) OR chunk overlap ≥ threshold |
| **Quote overlap** | not abstain | Predicted `quote` token overlap with golden span ≥ threshold |

Recommended normalization: lowercase, collapse whitespace, unify punctuation, map common number forms (`90` / `ninety`).

### 6.2 Aggregate metrics (release scorecard)

| Metric | Definition | Initial gate (CI offline + mock) | Stretch gate (live LLM, manual/release) |
|--------|------------|-----------------------------------|----------------------------------------|
| **Overall pass rate** | Fraction of items passing all applicable checks | ≥ **85%** on mock baseline | ≥ **75%** live (model-dependent) |
| **No-answer precision** | Of items with `expects_abstain`, fraction correct abstain | ≥ **90%** | ≥ **85%** |
| **No-answer recall** | Of bot abstentions on answerable items, avoid over-abstain | Answerable abstain rate ≤ **10%** | ≤ **15%** |
| **Citation contract accuracy** | Correct `contract_id` on answered items | ≥ **80%** mock | ≥ **70%** live |
| **Category worst-case** | Min pass rate across categories with ≥5 items | ≥ **60%** | ≥ **50%** |

Gates are tunable in `eval/thresholds.yaml`; v1 documents defaults above. **CI must use mock mode** and the **pinned mock baseline** so merges do not require API spend.

### 6.3 Human agreement (calibration)

On the 30-item dual-labeled set:

| Metric | Purpose | Reporting |
|--------|---------|-----------|
| **Answer agreement** | % exact or normalized match between labelers | Report in `docs/calibration-report.md` |
| **Citation agreement** | Same contract_id + section | Flag items below pairwise agreement for golden fixes |
| **Cohen’s κ** (optional) | Answer match treated as categorical | κ ≥ 0.6 “acceptable”; κ < 0.4 triggers golden review |

Disagreements **do not block CI** in v1 but **must** be listed in the changelog when resolved.

### 6.4 Regression policy

- Store `eval/baselines/baseline_mock.json` (overall pass rate + per-id pass flags)
- On PR: fail if overall pass rate drops more than **2 percentage points** vs baseline or any previously passing **no-answer** item regresses to wrong abstain behavior
- On release tag: attach full CSV/JSON report as CI artifact

---

## 7. Repository layout

```
contract-qa-golden-set/
├── README.md
├── docs/
│   ├── SDD.md                    # this document
│   ├── corpus-selection.md       # (impl) how the 50 contracts were chosen
│   └── calibration-report.md     # (impl) dual-label results
├── data/
│   ├── raw/                      # downloaded EDGAR files (gitignored or LFS — prefer gitignore)
│   ├── processed/                # parsed text, chunks JSONL (gitignored large blobs)
│   ├── golden/
│   │   ├── schema.json
│   │   ├── CHANGELOG.md
│   │   └── versions/
│   │       └── golden-v1.0.0.jsonl
│   ├── synthetic/                # tiny fixtures for unit tests only
│   └── corpus/
│       └── manifest.json         # 50 contracts metadata (committed)
├── labeling/
│   └── label_studio_config.xml
├── scripts/
│   ├── fetch_edgar.py
│   ├── parse_contracts.py
│   ├── chunk.py
│   ├── embed.py
│   ├── export_label_studio.py
│   └── sample_calibration.py
├── src/
│   ├── __init__.py
│   ├── retriever.py
│   ├── prompts.py
│   ├── answer_generator.py
│   └── providers/
│       ├── base.py
│       ├── mock.py
│       └── openai_compatible.py  # optional live backends
├── eval/
│   ├── run_golden_eval.py
│   ├── metrics.py
│   ├── normalize.py
│   ├── ci_gate.py
│   ├── thresholds.yaml
│   └── baselines/
│       └── baseline_mock.json
├── tests/
│   ├── test_chunk.py
│   ├── test_normalize.py
│   ├── test_metrics.py
│   └── test_mock_bot.py
├── docker-compose.yml            # Postgres + pgvector for local dev
├── pyproject.toml                # or requirements.txt + lock
├── .env.example                  # no secrets; documents BOT_MODE, DATABASE_URL, LLM_* 
└── .github/workflows/
    └── eval.yml                  # offline eval on PR
```

---

## 8. Milestones and tasks

Milestones are ordered; each task has acceptance criteria (AC).

### M0 — Repo scaffolding

| Task | AC |
|------|-----|
| M0.1 Python package layout + `pyproject.toml` | `pip install -e .` works; `pytest` discovers `tests/` |
| M0.2 `.env.example` + config loader | App reads `BOT_MODE`, `DATABASE_URL`; missing live keys does not crash in mock mode |
| M0.3 `docker-compose.yml` for Postgres/pgvector | `docker compose up -d` yields healthy DB; extension enabled |

### M1 — Corpus manifest and ingestion

| Task | AC |
|------|-----|
| M1.1 `docs/corpus-selection.md` + `data/corpus/manifest.json` with 50 entries | Each entry has `contract_id`, URL, SHA-256 after fetch |
| M1.2 `fetch_edgar.py` with disk cache and SEC User-Agent | Re-run skips unchanged files; rate limit documented |
| M1.3 `parse_contracts.py` | ≥95% of manifest files produce non-empty `data/processed/{id}.txt` |
| M1.4 `chunk.py` | JSONL with stable `chunk_id`; unit test on synthetic fixture |

### M2 — Embeddings and retrieval

| Task | AC |
|------|-----|
| M2.1 `embed.py` with `EMBED_MODE=hash` or local model | Vectors stored in pgvector; metadata table links chunk_id → contract_id |
| M2.2 `retriever.py` | Given a question embedding, returns top-k with contract_id; integration test uses synthetic DB |
| M2.3 (Optional live) API embedding provider behind flag | Document cost; not required for CI |

### M3 — Q&A bot (mock + live)

| Task | AC |
|------|-----|
| M3.1 Pydantic schemas for request/response | Invalid LLM JSON fails validation with clear error |
| M3.2 `MockLLM` + `answer_generator.py` | CLI answers synthetic questions deterministically |
| M3.3 Live provider adapter (one of OpenAI-compatible / Anthropic) | Works with env vars; **not** invoked in default CI |
| M3.4 `cli.py ask "..."` | Prints JSON response; exit code 0 |

### M4 — Golden dataset v1.0.0

| Task | AC |
|------|-----|
| M4.1 `data/golden/schema.json` + empty template | Validates example items in tests |
| M4.2 Author 100 questions with answers + citations | File `golden-v1.0.0.jsonl` has 100 rows; category/difficulty populated |
| M4.3 Label Studio export pipeline | Round-trip: JSONL → LS import → export → same canonical fields |
| M4.4 Calibration subset 30 + second labels | `calibration_v1.0.0.jsonl`; disagreement table in `docs/calibration-report.md` |
| M4.5 `CHANGELOG.md` for golden v1.0.0 | Initial release entry dated and signed by owner |

### M5 — Eval harness and CI gate

| Task | AC |
|------|-----|
| M5.1 `metrics.py` + `normalize.py` | Unit tests cover abstain, F1, citation overlap |
| M5.2 `run_golden_eval.py` | Produces JSON + pandas CSV under `reports/` |
| M5.3 `ci_gate.py` + `thresholds.yaml` | Exits 1 when gates fail; 0 on mock baseline |
| M5.4 GitHub Actions `eval.yml` | PR runs pytest + mock golden eval without secrets |
| M5.5 `baseline_mock.json` | Checked in; regression rule enforced in CI |

### M6 — Release scorecard (portfolio polish)

| Task | AC |
|------|-----|
| M6.1 Version tag `bot-v0.1.0` + eval artifact | README table: golden version, pass rate, date |
| M6.2 One-page `docs/demo.md` | Commands for mock demo and optional live run with cost note |

---

## 9. Risks and mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| SEC rate limiting / blocking | Ingestion fails | Conservative rate limits; cache; manual manifest updates |
| PDF parsing quality | Poor chunks, bad citations | Prefer HTML exhibits; validate chunk stats in M1.3 |
| Golden set author bias | Overfit metrics | Category/difficulty mix; trick + no-answer; dual-label 30 |
| LLM cost during dev | Budget overrun | Default `BOT_MODE=mock`; hash embeddings; live eval manual only |
| pgvector ops complexity | Setup friction | `docker-compose`; document one-command reset |
| Non-deterministic live runs | Flaky release scores | Pin temperature=0; retry policy; separate mock CI from live scorecard |
| Legal interpretation drift | Wrong “golden” answers | Portfolio disclaimer; cite spans not legal opinions; changelog fixes |

---

## 10. Cost controls

| Control | Description |
|---------|-------------|
| **BOT_MODE=mock** | Bot uses retrieval + rule/lookup or canned JSON; golden eval runs full pipeline logic without LLM fees |
| **EMBED_MODE=hash** | Deterministic local vectors for CI (not semantically strong; sufficient for wiring tests) |
| **Optional EMBED_MODE=local** | e.g. `sentence-transformers` model on CPU for better retrieval in local demos (one-time download) |
| **Live LLM** | Explicit `BOT_MODE=live`; require `LLM_API_KEY` in env only; never commit keys |
| **Caching** | Disk cache for embeddings and LLM responses keyed by (model, prompt hash) under `data/cache/` (gitignored) |
| **Eval subsampling** | `eval/run_golden_eval.py --tags smoke` runs 10 stratified items on PR; full 100 on main/tag |
| **No paid services in CI** | GitHub Actions uses mock + hash only |
| **Spend ceiling (manual)** | Document soft cap (e.g. $5) for one-time live embedding of 50 contracts + one full golden run |

---

## 11. Security and compliance

- Repository contains **only public SEC data** and **synthetic test fixtures**.
- `.env` gitignored; `.env.example` lists variable names only.
- User-Agent string for SEC requests includes contact comment per SEC guidance (owner email in docs, not a secret).
- README disclaimer: educational portfolio project, not legal advice.

---

## 12. Technology alignment (reference stack)

The inspiration card lists: **Python, Claude API, pgvector, Label Studio, pandas**. This SDD keeps those as **reference implementations** but mandates **provider abstractions** so Enny can swap LLM or embedding vendors without changing golden data or metric definitions.

---

## 13. Document history

| Version | Date | Author | Summary |
|---------|------|--------|---------|
| v1 | 2026-12-10 | Enny Rodríguez (spec by agent) | Initial SDD for Contract Q&A Bot + golden test set |

---

## Appendix A — Category list (golden set taxonomy)

Suggested `category` enum (extend via changelog):

`termination`, `indemnification`, `confidentiality`, `intellectual_property`, `payment_fees`, `governing_law`, `assignment`, `force_majeure`, `representations_warranties`, `definitions`, `misc`

## Appendix B — CLI sketch (non-normative)

```bash
# Offline / CI
export BOT_MODE=mock EMBED_MODE=hash
python -m src.cli ingest --manifest data/corpus/manifest.json
python -m eval.run_golden_eval --golden data/golden/versions/golden-v1.0.0.jsonl
python -m eval.ci_gate reports/latest.json

# Optional live (user-supplied keys)
export BOT_MODE=live LLM_PROVIDER=anthropic LLM_MODEL=claude-sonnet-4-5
python -m src.cli ask "What is the confidentiality term?"
```